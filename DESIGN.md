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
  **Revision:** one interaction only. The page loads still; boxes and panel
  change state. No scroll reveals.

## Removed after review

The red square before the availability line. It was the only pure decoration in
the hero. Without it the line reads as a quiet status note instead of a badge.
The confidence scores stay because they are part of the detection language.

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
