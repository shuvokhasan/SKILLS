---
name: ui-design
description: Design and build marketing or product UI that looks hand-designed, not AI-generated, with exact desktop-to-mobile measurement mapping. Use for "design this page", "build a section", "make it look less generic", "AI slop", landing pages, service pages, responsive layout, cards, tabs, accordions, carousels, CTA bands, hover and scroll motion.
---

# UI Design (human-made look)

Goal: a page a senior designer would sign. Restraint, deliberate variation, exact numbers, and a mobile view that was designed, not shrunk.

Precedence: the project's own tokens, Figma values and components win over every number here. The numbers below are defaults for when the project has none. Colours are written as roles; map them to the project palette.

## 1. Procedure

1. **Recon, cheaply.** List before reading. Find tokens (`tailwind.config`, `globals.css`, `tokens.*`, `design-system/`), then list shared components. Grep for the pattern you need (`Accordion|Carousel|Tabs|Marquee|Cta|Kicker|Eyebrow`) and read only the hit.
2. **Reuse.** Find the closest existing section or component and reuse it. Do not write a second carousel, accordion, parallax or CTA.
3. **Write the page plan first**: one line per section with layout type, card type, band surface and mobile pattern. Check it against section 3 before coding.
4. **Build mobile-first.** Base styles = mobile, one breakpoint step (1024px) = desktop. Add a tablet step only where a layout breaks.
5. **Check at 360, 375, 1024 and 1440 wide.** Then run the checklist in section 12.
6. If the codebase is inconsistent (two gutters, two button styles), pick the majority rule, use it everywhere on the page, and report the drift. Do not copy both.

## 2. Never (the AI-slop list)

- Uppercase tracked-out eyebrows, or eyebrow pills with an icon.
- Multi-colour gradients, gradient text, rainbow glows.
- Emoji, or a generic icon in a coloured circle on every card.
- Large soft drop shadows as the default card style.
- Three equal centered cards (icon, title, two lines) as the default section.
- One radius on everything.
- Every section centered with the same header, grid and padding.
- `hover: scale` on whole cards; bounce, wiggle or pulse animation.
- Glass blur on text-heavy cards.
- Font weights the typeface does not ship (the browser fakes them).
- New colours outside the palette.
- Filler copy: "Unlock the power of", "Seamless", "Cutting-edge", "Elevate", "Lorem".
- Stock 3D blobs and generic illustrations in place of real photography or product imagery.
- Dot-grid backgrounds and decoration without a job.

## 3. What makes it look hand-made

- **One accent, used once per view.** Accent fill marks a single thing: active tab, open item, CTA band or one highlight card.
- **Hairlines over shadows.** Separate with 1px rules, ruled grids and fills.
- **Two weights only** (regular and semibold). Negative tracking that grows with size. Large headings may be regular weight: big but quiet.
- **Asymmetric grids** in `fr` ratios, such as 530/750, 700/500, 420/838, 530/200/530. Not 50/50 and not three equal columns everywhere.
- **Layout varies section to section**: centered, split, kicker-left, sticky column, bento. No two neighbours share a layout.
- **Mix 2 or 3 card types per page**, one type per grid, at most one highlight card per grid.
- **Bands alternate surface.** Never two identical dark bands in a row.
- **Editorial markers**: `01/` numerals, corner-tick brackets, 2px left-rule callouts, vertical-text panel titles.
- **Real photography with a dark scrim** under text.
- **Motion with a reason**, and a finished-looking state without it.
- **Specific copy.** Real nouns and numbers. Identical copy on desktop and mobile.

## 4. Measurement map (mobile to desktop)

| Element | Mobile (<1024) | Desktop (>=1024) |
|---|---|---|
| Page gutter | 16px (32px from 640) | 60px, one value per page |
| Container max width | 100% | about 1440px |
| Section padding, vertical | 56px | 68px |
| CTA band padding, vertical | 56px | 88px |
| Eyebrow to H2 to lead | 12px | 12px |
| Section header to content | 32px | 40px (up to 52px) |
| H2 | 28px / 1.16 / -0.018em | 48px / 1.2 / -0.02em |
| Lead and body | 14px / 1.48 / -0.006em | 16px / 1.52 / -0.008em |
| Eyebrow | 14px, 6px square dot | 16px (hero 20px) |
| Card label | 12px | 14px |
| Card grid gap | 12 to 16px | 20px |
| Card padding | 16px | 20 to 24px |
| Card icon to text | 20px | 20px (tall cells 52px) |
| Card title to body | 8px | 8px |
| Radius, card | 16px | 24px |
| Radius, control and small card | 12px | 16px |
| Radius, inset slab | 32px | 60px |
| Icon tile | 40px | 50px |
| Accordion item padding | 12px x 16px | 24px x 20px |
| Accordion icon tile | 36px, radius 8px | 48px, radius 12px |
| Photo card height | 380px | about 407px |
| Stat value (in card) | 28px | 48px |
| Stat value (in band) | 38px, 2 columns | 60px, 4 columns |
| Button | full width, 16px text, 12px x 24px padding | auto width, same |
| Carousel card | 266 to 292px, or `100% - 30px` so the next card peeks | becomes a grid |
| Carousel controls | 34px visual, below the track | hidden |
| Centered header max width | 100% | 880px |
| Vertical tab rail | horizontal scroll row | 310 to 420px wide |
| Sticky offset | static | header height + 24px |

Hit area: at least 44px on touch, even when the visual control is 34px (extend with padding).

Radii scale in pairs; do not use the mobile value on desktop. Line art has separate mobile and desktop files; never scale line art down. Force line breaks on desktop only.

## 5. Pattern map (desktop to mobile)

| Desktop | Mobile |
|---|---|
| 3 or more long cards in a row | snap carousel, buttons below |
| Up to 4 short items | 2 x 2 grid with hairline rules |
| Vertical tabs and panel | scroll tab row with a 30px edge fade; render the active panel only |
| Collage or multi-panel | accordion, first item open |
| Sticky column | static, stacked above the content |
| Media beside text | media below text |
| Floating note on a hero | stacked under the CTA |
| Hover reveal | always visible, or tap |
| Accordion without chevron | add a chevron |
| Desktop-only sticky in-page nav | removed |

No horizontal page scroll at 360. Clip sections that hold absolutely positioned art.

## 6. Section header

Stack: eyebrow, H2, lead. Eyebrow is sentence case with a 6px square dot in the accent colour; on an accent fill the dot is white. Card-level labels have no dot and read `01 / Category`.

Pick the header layout by what follows it:

- **Centered**, max 880px: before a carousel or grid.
- **Split**: H2 left, lead right (700fr / 500fr).
- **Kicker-left**: eyebrow alone in the left column, H2 and lead on the right (530fr / 639fr).
- **Sticky column**: header pinned while content scrolls. Static on mobile.

## 7. Cards

Choose one per section.

| Type | Build | Use for |
|---|---|---|
| Outline | 1px tint border, surface fill, tinted icon tile | feature lists |
| Tint fill | pale accent fill, no border | value props |
| Hairline grid cell | shared 1px rules, only outer corners rounded | 4 to 8 equal items |
| Numbered cell | `01/` in accent, regular-weight title, large gap | process, criteria |
| Ruled row | bottom rule only, no box | lists on dark bands |
| Photo | fixed height, scrim, text on top | case studies, industries |
| Solid accent | accent or ink fill, line-art icon | one highlight per grid |
| Stat cell | 1px border, corner ticks, accent value | proof numbers |

No drop shadow on cards. Open and active states change fill, not just border colour.

## 8. Components

- **Carousel**: native scroll-snap, hidden scrollbar, contained overscroll, snap-start cards, a peek of the next card. Usually mobile-only. A desktop carousel adds drag and a 2px progress bar.
- **Marquee**: about 48 s per loop, edge fade 48px mobile and 100px desktop, pauses off-screen and on hover, has a focusable pause control, becomes a static scroll row under reduced motion.
- **Accordion**: single-open, first item open, native inputs or `details` before JavaScript. Height animates with `grid-template-rows: 0fr` to `1fr`; the answer fades and rises 4px with a 100 ms delay; the chevron rotates 180 degrees.
- **Tabs**: one sliding active fill that moves between tabs, not a fill per tab. Inactive tabs are neutral with a slightly darker hover.
- **CTA band**: full-bleed accent or an inset rounded slab on a dark page; centered; one decoration only; one button style per page.
- **Inline callout**: tint fill with a 2px accent left rule.
- **Button**: colour change on hover only. No lift, scale or shadow.

## 9. Motion

| Effect | Value |
|---|---|
| Colour, background, opacity | 300 ms ease-out |
| CTA arrow glide | 4px on x, 500 ms `cubic-bezier(0.22,1,0.36,1)` |
| Image zoom inside a card | scale 1.05, 700 ms ease-out |
| Hover wash | opacity 0 to 1, 400 ms in, 600 ms out |
| Sliding hover or active pill | spring, about 300 ms, bounce 0.1, 70 to 120 ms hover-intent delay |
| Accordion open | 500 ms `cubic-bezier(0.16,1,0.3,1)` |
| Tab panel reveal | rise 8px, 450 ms in, 200 ms out, 35 ms stagger |
| Scroll card cascade, mobile | rise 40px + 8px per card, 600 ms, fade 400 ms |
| Scroll card cascade, desktop | rise 72px + 16px per card, 800 ms, fade 500 ms |
| Bar or progress fill | scaleX, 1100 ms, delay 90 ms per item + 150 ms, once |

Easing: default `cubic-bezier(0.22,1,0.36,1)`; long reveals `cubic-bezier(0.16,1,0.3,1)`; closing `cubic-bezier(0.4,0,0.2,1)`.

- Animate `transform` and `opacity` only.
- Gate hovers that move (zoom, lift, pill, expand) to `@media (hover: hover) and (pointer: fine)`. Colour-only hovers need no gate.
- Give touch an equivalent: tap state or always visible.
- `prefers-reduced-motion` and no-JavaScript states must look finished.

## 10. Surfaces, overlays and blur

- **Photo scrim**: angled dark gradient, solid at the text side to about 50% at the far side. Bottom fade into the next section: 100px mobile, 150px desktop.
- **Glow**: one radial gradient per section, accent colour at 0.08 to 0.2 opacity, from the top or bottom edge. Largest blob: 200px, opacity 0.2, blur 100px.
- **Blur** only on top of media: tags 7px, pills 10px, notes 20px, over a 10 to 14% white fill. On a solid colour use stacked translucent tints, which cost less to paint.
- **Video** only in heroes and banners: mount after load, skip under reduced motion, Save-Data and slow connections, serve 720p below 1024, keep a still fallback.
- **Patterns**: line-art SVG and corner ticks only.

## 11. Colour roles

Ink (text), body (ink at about 75%), accent, accent-pressed, tint (pale accent), wash (paler), neutral surface, rule (1px lines), dark surface. Map each to the project palette. Do not add hues. Rules on dark bands are white at 20%.

## 12. Checklist

- [ ] Existing component reused; nothing duplicated.
- [ ] Palette colours only; one accent highlight per view.
- [ ] Eyebrow is a square dot plus sentence case.
- [ ] Two weights only; type values from tokens or section 4.
- [ ] Each section's layout differs from its neighbours.
- [ ] Cards use hairlines or fills; radius pairs from section 4.
- [ ] At least one asymmetric grid; no default three-equal-cards section.
- [ ] Every motion uses section 9 values, is pointer-gated if it moves, and has a reduced-motion state.
- [ ] Blur only over media.
- [ ] Mobile pattern chosen from section 5; checked at 360, 375, 1024, 1440; no horizontal scroll.
- [ ] One gutter and one button style on the page.
- [ ] No filler phrases, emoji or gradient text.

Report: sections built with layout and card type each, components reused, any token gap or codebase drift found, widths checked and how (browser or code review only).
