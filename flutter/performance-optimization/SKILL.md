---
name: flutter-performance-optimization
description: Find and fix frame-rate problems in a Flutter app or game on real devices, and make it scale across slow and fast CPUs and GPUs with a measured quality ladder. Use for "app is laggy", "low FPS", "jank", "optimize performance", "runs badly on old phones", shader or raster cost, or device-specific slowdowns.
---

# Flutter Performance Optimization

Goal: hit the frame budget on the slowest supported device without changing the look on fast ones. Decide by measurement on the device, never by device name.

## Rules

1. **Measure on the device before changing code.** Code reading can rank suspects but cannot size them. Host tests measure Dart work only and say nothing about raster time.
2. **Profile mode only** (`flutter run --profile`). Debug numbers are meaningless. Use a physical device; emulators do not represent GPU cost.
3. **Find the pass that owns the time before touching code.** One change, one re-measure, same scene, keep both logs.
4. **Adapt to measured frame time, not to hardware identity.** No SoC, GPU or model allowlists. A device you never tested must land on a sensible level by itself.
5. **Top quality level is the original code path.** Reduced levels only add branches, so fast devices cannot regress.
6. **Report what was not measured.** A fix without a "before" number is a guess; label it as one.

## 1. Recon (read the codebase cheaply)

List and grep before reading; read only the matching line range; skip `build/`, `.dart_tool/`, generated files and lockfiles.

- Render path: grep `CustomPainter|drawVertices|drawAtlas|FragmentProgram|saveLayer|BackdropFilter|ImageFilter|Opacity\(|ClipPath|ShaderMask`.
- Frame loop: grep `Ticker|AnimationController|addPersistentFrameCallback|setState|notifyListeners`.
- Existing instrumentation: grep `FrameTiming|addTimingsCallback|PERF|dart-define|Timeline`.
- Per-frame allocation: grep `PictureRecorder|toImage|Paint\(\)|Path\(\)|List\.generate|\.toList\(\)` inside paint, build and update functions.
- Shaders: list `shaders/` and the `shaders:` block in `pubspec.yaml`.
- Project rules: read `CLAUDE.md` or equivalent for constraints such as allocation bans.

## 2. Record the device

```
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.soc.model
adb shell wm size
adb shell dumpsys display | grep -m1 DisplayDeviceInfo
```

Record model, SoC and GPU, OS version, physical resolution, refresh modes, and the rendering backend. The `flutter run` log line `Using the Impeller rendering backend (...)` names the backend (Vulkan, OpenGLES, Metal). If `adb` is not on `PATH`, look in the Android SDK `platform-tools` directory. If a phone does not appear: enable USB debugging, accept the prompt, set USB mode to file transfer, and disable vendor blockers (Samsung Auto Blocker).

Frame budget = 1000 ms / active refresh rate (16.67 ms at 60 Hz, 8.33 ms at 120 Hz). Build and raster each need to fit inside it.

## 3. Instrument

If the app has no readout, add one behind a compile-time flag (`--dart-define=PERF_HUD=true`) so release builds carry no cost.

- Source: `SchedulerBinding.instance.addTimingsCallback`; use `FrameTiming.buildDuration` and `rasterDuration`.
- Print one line every 2 s and show the same line on screen: smoothed build ms, smoothed raster ms, frames seen, frames over budget, worst frame, current quality level, and scene tags (level, weather, effect on or off).
- Real FPS = frame-count difference between two lines / interval. Build and raster run on different threads, so "build + raster over budget" overstates dropped frames.

```
flutter run --profile --dart-define=PERF_HUD=true 2>&1 | tee perf.log
grep perf perf.log
```

Quit with `q`. Do not pipe `flutter run` straight into `grep`; lines can be lost on exit. Use DevTools (Performance, CPU profiler) when the readout points at the UI thread.

## 4. Diagnose

Read the readout on a plain scene and on the heaviest scene.

| Symptom | Limit | Look at |
|---|---|---|
| Raster high, build low | GPU | section 5 sweep |
| Build high, raster low | CPU, UI thread | rebuild scope, layout, per-frame allocation, particle and entity counts, draw distance, physics catch-up steps |
| Both low, single long frames | Stalls | shader or asset work on first use, image decode, GC, synchronous I/O, native object creation mid-scene |
| Fine at start, worse after minutes | Heat | long-session run; thermal throttling |
| Smooth at 60 Hz device, poor at 120 Hz | Refresh rate | section 6, refresh cap |

## 5. Diagnostic sweep

For GPU-bound scenes, add a debug draw mode behind a second flag (`--dart-define=PERF_TEST=true`) that cycles every few seconds and tags the readout with the mode number. Each mode removes or simplifies one pass:

- normal (baseline)
- each fragment shader replaced by a flat fill
- each geometry batch skipped
- each full-screen overlay skipped
- textures off (untextured geometry)
- cheapest possible frame (floor for this device)

Cost of a pass = baseline minus the mode without it. The floor shows what no optimization can beat. Then classify:

- Cost stays high at the shader's cheapest setting: **fill rate**. Cut pixels (resolution, covered area, overdraw), not shader math.
- Cost falls with simpler shader math: **shader complexity**. Add cheaper branches.
- Cost falls with geometry off: **vertex or draw-call load**. Batch, cull, shorten draw distance.
- Cost falls with textures off: **sampling**. Smaller atlas, fewer samples, lower filter quality.

Reference case: on an Adreno 512 (OpenGLES) a water shader cost about 52 ms even at its cheapest setting, while geometry cost about 2 ms. Simplifying shader math barely helped; rendering the pass at 0.38 resolution per axis moved raster from 61 ms to 7-12 ms.

## 6. Fixes, in order of typical yield

1. **Cut pixels on expensive full-screen passes.** Render the pass to an offscreen image at reduced scale and draw it scaled up. Largest win on weak GPUs. It allocates per frame, so restrict it to the lowest level.
2. **Cap the refresh rate when the simulation is fixed-rate.** Rendering at 120 Hz with 60 Hz physics doubles GPU work for no visible gain. Request the display mode in the platform layer and confirm it took in `DisplayDeviceInfo` (`modeId`, `renderFrameRate`) with the app in front.
3. **Shader quality uniform.** One `uQuality` float with cheaper branches per level. Keep it the last uniform, and test that the Dart uniform order matches the shader block; uniforms are set by index.
4. **Reduce overdraw and effects.** Remove `saveLayer`, blur and clip layers from hot paths; cap fog, particles and draw distance per level.
5. **CPU side.** Narrow rebuild scope, add `RepaintBoundary` around static layers, pool objects, no allocation in paint or update, move heavy setup to an isolate.
6. **Stalls.** Warm up on a loading screen: build atlases, decode images, create audio players and compile shader programs before the first interactive frame. Size native pools (audio players) up front.

## 7. Quality ladder

Makes one build run well on any processor.

- 3 to 5 levels. Level 0 = full quality, original path. Each level trims the passes the sweep ranked most expensive.
- **Step down** after about 10 consecutive frames over a threshold a little under the budget (14 ms for a 16.67 ms budget).
- **Step up** only after a clean window. After a failed step up, grow the window (x4) so the level does not oscillate.
- **Clamp outliers** in the average (about 2.5 budgets) so a single load hitch does not cost a level.
- Derive every threshold from the active refresh rate, not from a constant.
- Expose profiles in settings: `AUTO` (guard decides) plus fixed choices. Persist the choice.
- Do not cache the settled level as permanent truth; heat and background load change it.

## 8. Portability

- Shaders: constant loop bounds, no `break` or `continue`, no dynamic array indexing. Drivers differ; verify every shader edit on each backend the app ships on (OpenGLES, Vulkan, Metal).
- Test on at least one low-end and one current device, on different GPU vendors (Adreno, Mali, PowerVR, Xclipse, Apple).
- Check that quality branches reduce cost on the weak GPU; some drivers evaluate both sides of a branch.
- Scale by physical pixels, not logical size. A mid-range phone with a high-resolution panel can be fill-rate bound.
- Add a host snapshot test that compiles every shader and writes one image per scene and level. It checks appearance, not speed.

## 9. Verify

```
flutter analyze
flutter test
```

Then on each device: same scenes, same route, compare against the earlier log. Check the plain scene, the heaviest scene, a cold start, and a session long enough to heat the device.

## 10. Report

Table per device: model, SoC and GPU, OS, backend, before and after (FPS, build ms, raster ms, settled level). Then: changes with file and measured effect, trade-offs accepted (per-frame allocation, visual loss per level), and an explicit "not measured" list (devices, scenes, long sessions, stalls not investigated).
