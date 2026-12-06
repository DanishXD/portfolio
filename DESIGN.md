# Design plan

## Direction

An annotated specimen sheet, not a startup landing page. The cutout is the only
image. Thin detection boxes are the one loud gesture. Everything else is ruled
paper, lowercase type, and real results.

## Palette

| Token | Hex | Use |
|---|---|---|
| paper | `#F3F2ED` | page ground |
| ink | `#16181D` | text, rules |
| muted | `#5F636B` | secondary text |
| rule | `#D8D6CF` | hairlines |
| accent | `#C22D20` | detection boxes, active state, links |

Five colours, one accent. No gradients, no tinted cards, no glow.

## Type

Bricolage Grotesque variable, self-hosted latin subset (131 KB). Display at
weight 600, width 92%, tight tracking. Body at 400. Micro labels at 500, 10–13px.
No second typeface.

## Layout

```
┌────────────────────────────────────────────────────────────┐
│ danish hafid wibisono                  south tangerang     │
│                                        ai student, ipb     │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  the model is                         ┌─────────────┐      │
│  the easy part.                       │   cutout    │      │
│                                       │  + 4 boxes  │      │
│  I'm Danish. I work across AI         │             │      │
│  engineering, data science, and       │             │      │
│  security...                          │             │      │
│                                       │             │      │
│  ai engineer                    0.94  │             │      │
│  Beeonic ...                          └─────────────┘      │
│  EcoSmart ...                    hover, tap, or tab a box   │
│  Celengan ...                                              │
│                                                            │
├────────────────────────────────────────────────────────────┤
│ evidence                                                   │
│                                                            │
│ ai engineer                  data scientist                │
│ 3 ruled items                3 ruled items                 │
│                                                            │
│ ai/ml                        cyber security                │
│ 2 ruled items                2 ruled items                 │
│                                                            │
├────────────────────────────────────────────────────────────┤
│ contact                                                    │
│ danish.hafid@gmail.com                                     │
│ github        linkedin        south tangerang              │
└────────────────────────────────────────────────────────────┘
```

## Box map

| Box | Role | Score |
|---|---|---|
| head | ai engineer | 0.94 |
| chest emblem | data scientist | 0.91 |
| hands | ai/ml | 0.88 |
| full body, dashed | cyber security | 0.77 |

## What could go generic, and the revision

- **Risk:** red boxes over a person is a stock "AI detection" demo.
  **Revision:** no fake camera UI, no corner brackets, no scanning line, no
  status chrome. The boxes are thin annotations with real evidence attached.
- **Risk:** the hero readout becomes another rounded card with a shadow.
  **Revision:** it is a ruled readout, no fill, no radius, no shadow.
- **Risk:** evidence becomes four identical feature cards.
  **Revision:** one ledger with hairline rows, different item counts per role.
- **Risk:** motion everywhere.
  **Revision:** one ambient motion in the hero (the orbit), plus short eased
  reveals, hovers, and a readout fade. No parallax, no scroll hijacking, no
  cursor replacement. Every hidden state is gated on JavaScript and disabled by
  `prefers-reduced-motion`.

## Removed after review

The red square before the availability line. It was the only pure decoration in
the hero. Without it the line reads as a quiet status note instead of a badge.
The confidence scores stay because they are part of the detection language.

## Orbit rig

The hero gets one canvas-2D rig, one visible ring, six agent tiles. It is the
only ambient motion in the hero. The readout and ledger do not move; the cutout
and its boxes may tilt up to 4° with a fine pointer.

### Ring

| Radius x / z | Roll base | Roll swing | Period | Pitch | Angular speed | Agents |
|---|---|---|---|---|---|---|
| 1.00 rx / 1.00 rz | +18° | ±12° | 12.5 s | 72° | +0.20 rad/s | all six |

The ring is an ellipse in XZ, then Rz(roll), Rx(pitch), rig Ry(yaw), rig
Rx(pitch). Projection uses `d = 4rz` and `scale = d / (d − z)`, screen
`x = cx + x·scale`, `y = cy − y·scale`. Rig yaw precesses ±12° over 24 s, so the
ring leans left and right. The ring is sized to the cutout, not to the viewport:
`rx` is about 0.78 of the photo width, `rz` about 0.45 of its height, and the
centre sits at 38% of the cutout. The top of the ring clears the head and the
front arc crosses the thighs, which is what makes the logos read as circling the
body instead of sitting in a halo.

### Layers

1. contact shadow, `z-index: 0`
2. back canvas, `z-index: 0`, behind the cutout
3. cutout image, `z-index: 1`
4. front canvas, `z-index: 2`, above the cutout, below the boxes
5. detection buttons, `z-index: 3`. The full-body box stays at `z-index: 2`
   so the smaller boxes and labels stay above it and keep their clicks; it
   still follows the front canvas in DOM order.

Both canvases are inside `.photo`, `aria-hidden`, `pointer-events: none`, and
never focusable. A point with `z <= 0` is drawn on the back canvas; `z > 0` on the
front. The ring is an ink hairline, 96 segments, no dash, no second colour.
Segment alpha ramps from 0.35 at the back to 1 at the front, using
`z / (rz·cos pitch)` as depth so the pitch does not flatten the contrast. Tile
size and line width follow the projected scale. Agents are sorted by z before
drawing. Tiles are precomposed paper squares with a 1 px ink border and the logo
inside; ChatGPT uses its own dark background as the tile fill, so it is not boxed
twice. Names are drawn with `fillText` at 10 px in muted, at tile alpha.

### Radius and viewport

The canvas is a rectangle centred on the ring, not a viewport-sized square.
`tile = clamp(photo width × 0.12, 28, 42)`, `rx = min(photo width × 0.78,
horizontal edge distance − tile/2 − 14)`, `rz = min(photo height × 0.42, rx ×
1.6)`. The canvas is wide enough for the projected ellipse and the front
perspective, and clamped horizontally so it never crosses the viewport edge at
390, 820, 1024, 1280, or 1440. DPR is capped at 2.

### Interaction

Slow autorotation, drag with inertia and return to base motion, cursor tilt on
the rig (8°) and on `.photo` (4°), scroll impulse, live `yaw N°` in the hint.
Drag starts anywhere over the cutout except the four smaller detection boxes;
the full-body box works as a drag surface after a 5 px threshold, and a drag
suppresses its click. `prefers-reduced-motion` draws one static frame at 13.8 s
and yaw −7°, at the base roll; drag updates that frame without inertia. With no
JS or no canvas, the photo and boxes stay exactly as they are.

## Motion

The reference is noth.in. Rea on the live page and its `main.js` found GSAP with
ScrollTrigger, Lenis smooth scrolling, taxi page transitions, a custom cursor, a
loader, and marquees. The motion values follow Jakub Krehel's `better-motion`
skill (`skills/better-motion` in `jakubkrehel/skills`) and Hallmark's floor. This
page keeps the part that fits a single sheet and drops the rest.

Taken, first layer, the page rhythm:

- One easing, `cubic-bezier(0.16, 1, 0.3, 1)`.
- Reveal: opacity 0 to 1 and a 14 px rise, 600 ms.
- Mask: 112% translate to 0, 800 ms, one mask per word in the headline,
  staggered 50 ms from 60 ms, so all six words move.
- Section headings use a block mask, and the ledger rows stagger 60 ms.
- Smooth anchor scrolling with `scroll-behavior: smooth`.

Taken, second layer, the moments and the touch:

- Portrait enters from 16 px and 0.985 scale over 600 ms. Its contact shadow
  draws from 55% width, delayed 320 ms.
- Detection boxes enter from 0.96 scale and 0 opacity over 300 ms, 80 ms apart.
  A box label presses to 0.96 over 150 ms.
- Scroll parallax, at most 16 px on the portrait and 8 px on the copy, driven by
  one rAF-throttled passive listener.
- Each role heading rule draws left to right in 600 ms. A hovered ledger row
  grows a 2 px accent rule at its left edge in 220 ms.
- The readout block fades 3 px up over 220 ms when the active role changes, and
  its head flips from `rotateX(-45deg)` to flat in the same 220 ms.
- The readout tilts toward the pointer, at most 5° yaw and 4° pitch under a
  700 px perspective, and eases back in 160 ms.
- Detection labels shift against the photo tilt, up to about 7 px, so they read
  as floating above the plane rather than painted on it.
- The email widens its tracking by 0.015 em and follows the pointer by up to
  8 px horizontally and 4 px vertically, easing back in 320 ms.

Dropped, with the reason: Lenis scroll smoothing (native scroll keeps keyboard
and trackpad behaviour, and the orbit already consumes the scroll delta), the
custom cursor (the detection boxes are the cursor language), the loader and
marquee (no content needs them), and shader backgrounds (the page is flat paper,
and a shader would be the loudest thing on it).

Progressive enhancement: hidden starting states exist only after the inline
script adds `.js` to the root element. Without JavaScript the page renders
complete. Without `IntersectionObserver`, or with `prefers-reduced-motion:
reduce`, every element is shown at once, the parallax offset is cleared, and
smooth anchor scrolling is off.

Measured with Playwright at 1440, 820 and 390: no console errors, no horizontal
overflow, 60 fps average with the orbit running, boxes still clickable, tab order
unchanged, reduced motion static, no-JS complete. Word delays measured 60, 110,
160, 210, 260 and 310 ms. The readout tilt read 1.75° yaw and 1.2° pitch at the
tested pointer position, the detection label shifted 5.68 px against a 3.16°
photo tilt, and the email magnet moved 2.19 px. Press, rule draw and hover rule
read back as `scaleX(1)` and `scaleY(1)` after their transitions.

## Brand notes

The six marks are used as a factual "tools I use" list, subordinate to the page,
with no endorsement claim. Findings from the vendors' own pages:

- **OpenCode** permits badges and partner lockups, no recolor, no gradient, no
  stretch, no shadow. Keep the mark small and clearly labelled.
- **ChatGPT / OpenAI** permits the mark when it directly relates to OpenAI
  services, unmodified and subordinate. The white blossom is placed on a solid
  ink tile; the checkerboard background in the source JPEG was a transparency
  artefact, not part of the mark.
- **Claude / Anthropic** requires prior approval for mark use. The tile is a
  draft; text-only "claude" is the fallback if approval is not obtained.
- **DeepSeek** terms forbid logo use without permission. The tile is a draft;
  text-only "deepseek" is the fallback.
- **Hermes Agent** and **omp** publish no logo rule. Their marks are used at
  small size with a text label; text-only is the fallback.
- The footer says that names and marks belong to their owners and that the
  listing does not imply endorsement.

## Review notes

- 1440: the portrait is 224 × 618. The hero reads in one screen, with the
  evidence heading just below it. The readout is anchored to the bottom of the
  left column, level with the portrait's lower half.
- 1280 and 820: same bottom-anchored readout. The left column keeps the headline
  at the top and the live panel at the bottom, so the panel never floats in the
  middle of the sheet.
- 390: the readout moves below the portrait, directly after a tap. The first
  screen shows the headline and the portrait; the evidence is one scroll away.
- The two-item ai/ml and cyber security groups leave deliberate white space in
  the ledger. That is the shape of the evidence, not a missing card.
- No horizontal overflow at 390, 820, 1024, 1280, or 1440. No console errors.
  Font loaded. Contrast: ink 15.84:1, muted 5.38:1, accent 5.08:1 against paper.
- Keyboard order: skip link, name, four role boxes, email, GitHub, LinkedIn. The
  duplicate right-hand box is pointer-only and hidden from assistive tech.
