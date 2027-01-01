# Design language of the family

Everything under `symcrys` is recognisable as one family; each app may have what its subject needs.

The colours, type and rules on this page are binding. They do not fix the layout of an app in detail;
each app describes its own in its `DESIGN.md`.

## Layout

| Kind | Such as | Layout |
|---|---|---|
| Learning apps | Plane groups, Stereographic projection | uniform: layout and basic structure are alike, as far as the subjects allow |
| Scientific tools | Birss app | made for the task of each app; may differ clearly from the learning apps and from each other |

The pattern for the learning apps is at present the Plane groups app, whose design is the basis of
`@symcrys/app-kit`.

## In every app

- The colours and typefaces of this page, and one style of controls. `@symcrys/app-kit` holds shared
  styles and fonts; where its values differ from this page, this page holds.
- A link back to the portal: the sign of symcrys at the right end of the header, away from the icon of
  the app. It opens symcrys.org in the language of the page and is hidden while the device says it is
  offline. On the smallest phones the header of the app view may leave it out.
- A switch between English and German, and one between light and dark.
- Help inside the app.
- A layout for laptop and iPad. A phone gets at least the basic functions, as far as possible.

## App icons

| File | For | Motif |
|---|---|---|
| `design/icons/symcrys.svg` | family and library | hexagon |
| `design/icons/stereographic-projection.svg` | Stereographic projection | stereogram with a twofold axis |
| `design/icons/plane-groups.svg` | Plane groups | lattice with flags, continuing past the edge |
| `design/icons/birss.svg` | Birss app | polar diagram with four lobes |
| `design/icons/birss-tables.svg` | Birss Tables | dot diagram of a tensor, two components joined |

- Shared: a dark blue tile (corner radius 108 of 480), drawing in blue and sky, one white accent.
- The motif shows what the app does.
- The hexagon belongs to the icon of symcrys only.

## Brand colours

| Name | Value | Use |
|---|---|---|
| Dark blue | `#12304d` | tiles; controls and links in light mode |
| Blue | `#4a94e0` | lines of the icons |
| Sky | `#8cc4ff` | points of the icons; links in dark mode |
| White | `#ffffff` | accent of the icons |

## Surfaces and text

| Role | Light | Dark |
|---|---|---|
| Background | `#f3f5f7` | `#0e1318` |
| Card | `#ffffff` | `#151c23` |
| Set-off surface | `#eef1f4` | `#1d262f` |
| Text | `#15202b` | `#e5ebf1` |
| Secondary text | `#586472` | `#98a6b4` |
| Line | `#d2d9e0` | `#2a3541` |
| Selected control | `#12304d` with `#ffffff` text | `#e5ebf1` with `#0e1318` text |
| Link | `#12304d` | `#8cc4ff` |

## Type

| Typeface | Use |
|---|---|
| IBM Plex Sans | titles, interface and body text |
| Source Serif 4 | mathematical signs, formulas, group symbols and the like, also inside titles and text |
| IBM Plex Mono | numbers next to sliders |

Serifs mark mathematics: no other text is set in a serif face.

Scientific tools set formulas, group symbols included, with LaTeX (KaTeX). What is set this way keeps
the fonts of KaTeX instead of Source Serif 4.

The wordmark "symcrys" is set as in the banner of the symcrys documentation: IBM Plex Sans 700, with
"sym" in white and "crys" in sky on dark blue.

Fonts are shipped with each app, with their licences; nothing is loaded from elsewhere.

## Rules

- Strong colours carry meaning of the subject only (viewing directions, handedness, rotation axes,
  forms).
- In dark mode controls are light grey, not sky: sky is too close to the blue that marks equal
  handedness.
- No light-mode subject colours on dark blue: most reach only 1.7 to 2.8 : 1.
- Each app shows its own icon and name at the top. The wordmark "symcrys" belongs to the portal.
- Every page has a light and a dark mode. Contrast: text at least 4.5 : 1, graphics 3 : 1.
