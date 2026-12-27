# Design language of the family

Everything under `symcrys` is recognisable as one family; each app may have what its subject needs.

Decided: the direction "shared core" (common mark, icons, type and dark blue; strong colours belong
to the subject), the white accent in the icons, one icon per app, and the icons for plane groups and
for the Birss app. The other values on this page are the current proposal.

## App icons

| File | For | Motif |
|---|---|---|
| `design/icons/symcrys.svg` | family and library | hexagon |
| `design/icons/stereographic-projection.svg` | Stereographic projection | stereogram with a twofold axis |
| `design/icons/plane-groups.svg` | Plane groups | lattice with flags, continuing past the edge |
| `design/icons/birss.svg` | Birss app | polar diagram with four lobes |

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
| Source Serif 4, 600 | titles and large symbols |
| IBM Plex Sans | interface and body text |
| IBM Plex Mono | numbers next to sliders |

Fonts are shipped with each app, with their licences; nothing is loaded from elsewhere.

## Rules

- Strong colours carry meaning of the subject only (viewing directions, handedness, rotation axes,
  forms).
- In dark mode controls are light grey, not sky: sky is too close to the blue that marks equal
  handedness.
- No light-mode subject colours on dark blue: most reach only 1.7 to 2.8 : 1.
- Each app shows its own icon and name at the top. The wordmark "symcrys" belongs to the portal.
- Every page has a light and a dark mode. Contrast: text at least 4.5 : 1, graphics 3 : 1.
