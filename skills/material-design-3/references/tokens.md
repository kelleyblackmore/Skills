# Material Design 3 token reference

Values below come from Google's generated token source for Compose Material 3
(`androidx.compose.material3.tokens`, shape/type/motion VERSION 41.1.19, colour
VERSION v0_210, read December 2026). The same values back Flutter, Angular
Material and Material Web. The spec itself is at <https://m3.material.io>;
check it for anything not listed here.

Token names are written in the `md.sys.*` form used by the spec and on the web
(`--md-sys-color-primary`). Compose uses `MaterialTheme.colorScheme.primary`,
Flutter `Theme.of(context).colorScheme.primary`, Angular `--mat-sys-primary`.

## Contents

1. [Colour roles](#1-colour-roles)
2. [Tonal palettes and schemes](#2-tonal-palettes-and-schemes)
3. [Type scale](#3-type-scale)
4. [Shape](#4-shape)
5. [Elevation](#5-elevation)
6. [Motion](#6-motion)
7. [Layout and window size classes](#7-layout-and-window-size-classes)
8. [Component dimensions](#8-component-dimensions)
9. [Accessibility thresholds](#9-accessibility-thresholds)
10. [Icons](#10-icons)

## 1. Colour roles

What each role is for. Always draw content on a container with that
container's `on-` role.

| Role group | Use |
|---|---|
| `primary` / `on-primary` | The highest-emphasis fills: filled buttons, active states, FAB text |
| `primary-container` / `on-primary-container` | Prominent but softer fills: FAB container, selected nav indicator |
| `secondary` / `secondary-container` | Less prominent components: filled tonal buttons, filter chips, nav indicator |
| `tertiary` / `tertiary-container` | Contrasting accents to balance primary and secondary; use sparingly |
| `error` / `error-container` | Error text, error states of fields, destructive emphasis |
| `surface` | Default background of components and screens |
| `surface-dim` / `surface-bright` | Lowest and highest surface tones, for large background contrast |
| `surface-container-lowest` … `highest` | Five tiers to separate regions: lowest for cards on a surface, highest for the most prominent sheet or menu |
| `on-surface` / `on-surface-variant` | High-emphasis and medium-emphasis text and icons on any surface |
| `outline` / `outline-variant` | Borders of outlined components; dividers and decorative borders |
| `inverse-surface` / `inverse-on-surface` / `inverse-primary` | Snackbars and tooltips that contrast with the surrounding scheme |
| `surface-tint` | Equals primary; used for tonal elevation overlays where still supported |
| `scrim` | The dim layer behind modals, at 32% opacity |
| `*-fixed` / `*-fixed-dim` / `on-*-fixed` / `on-*-fixed-variant` | Accent colours that stay the same tone in light and dark, for elements that must not change between schemes |
| `background` / `on-background` | Legacy aliases of `surface` / `on-surface`; prefer surface |
| `surface-variant` | Legacy; replaced by `surface-container-highest` |

## 2. Tonal palettes and schemes

A scheme is generated from a seed colour: five key colours (primary,
secondary, tertiary, neutral, neutral-variant) plus error each become a tonal
palette of 13 tones (0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 100) in
the HCT colour space, and roles pick tones. The tone numbers are what make
contrast automatic: light `primary` is tone 40 with `on-primary` at tone 100
(a 60-tone gap, so at least 4.5:1); dark `primary` is tone 80 with
`on-primary` at tone 20.

The baseline scheme (seed `#6750A4`) with the tone each role takes:

| Role | Light tone | Light hex | Dark tone | Dark hex |
|---|---|---|---|---|
| `primary` | Primary40 | `#6750A4` | Primary80 | `#D0BCFF` |
| `on-primary` | Primary100 | `#FFFFFF` | Primary20 | `#381E72` |
| `primary-container` | Primary90 | `#EADDFF` | Primary30 | `#4F378B` |
| `on-primary-container` | Primary10 | `#21005D` | Primary90 | `#EADDFF` |
| `inverse-primary` | Primary80 | `#D0BCFF` | Primary40 | `#6750A4` |
| `primary-fixed` | Primary90 | `#EADDFF` | Primary90 | `#EADDFF` |
| `primary-fixed-dim` | Primary80 | `#D0BCFF` | Primary80 | `#D0BCFF` |
| `on-primary-fixed` | Primary10 | `#21005D` | Primary10 | `#21005D` |
| `on-primary-fixed-variant` | Primary30 | `#4F378B` | Primary30 | `#4F378B` |
| `secondary` | Secondary40 | `#625B71` | Secondary80 | `#CCC2DC` |
| `on-secondary` | Secondary100 | `#FFFFFF` | Secondary20 | `#332D41` |
| `secondary-container` | Secondary90 | `#E8DEF8` | Secondary30 | `#4A4458` |
| `on-secondary-container` | Secondary10 | `#1D192B` | Secondary90 | `#E8DEF8` |
| `secondary-fixed` | Secondary90 | `#E8DEF8` | Secondary90 | `#E8DEF8` |
| `secondary-fixed-dim` | Secondary80 | `#CCC2DC` | Secondary80 | `#CCC2DC` |
| `on-secondary-fixed` | Secondary10 | `#1D192B` | Secondary10 | `#1D192B` |
| `on-secondary-fixed-variant` | Secondary30 | `#4A4458` | Secondary30 | `#4A4458` |
| `tertiary` | Tertiary40 | `#7D5260` | Tertiary80 | `#EFB8C8` |
| `on-tertiary` | Tertiary100 | `#FFFFFF` | Tertiary20 | `#492532` |
| `tertiary-container` | Tertiary90 | `#FFD8E4` | Tertiary30 | `#633B48` |
| `on-tertiary-container` | Tertiary10 | `#31111D` | Tertiary90 | `#FFD8E4` |
| `tertiary-fixed` | Tertiary90 | `#FFD8E4` | Tertiary90 | `#FFD8E4` |
| `tertiary-fixed-dim` | Tertiary80 | `#EFB8C8` | Tertiary80 | `#EFB8C8` |
| `on-tertiary-fixed` | Tertiary10 | `#31111D` | Tertiary10 | `#31111D` |
| `on-tertiary-fixed-variant` | Tertiary30 | `#633B48` | Tertiary30 | `#633B48` |
| `error` | Error40 | `#B3261E` | Error80 | `#F2B8B5` |
| `on-error` | Error100 | `#FFFFFF` | Error20 | `#601410` |
| `error-container` | Error90 | `#F9DEDC` | Error30 | `#8C1D18` |
| `on-error-container` | Error10 | `#410E0B` | Error90 | `#F9DEDC` |
| `surface` | Neutral98 | `#FEF7FF` | Neutral6 | `#141218` |
| `surface-dim` | Neutral87 | `#DED8E1` | Neutral6 | `#141218` |
| `surface-bright` | Neutral98 | `#FEF7FF` | Neutral24 | `#3B383E` |
| `surface-container-lowest` | Neutral100 | `#FFFFFF` | Neutral4 | `#0F0D13` |
| `surface-container-low` | Neutral96 | `#F7F2FA` | Neutral10 | `#1D1B20` |
| `surface-container` | Neutral94 | `#F3EDF7` | Neutral12 | `#211F26` |
| `surface-container-high` | Neutral92 | `#ECE6F0` | Neutral17 | `#2B2930` |
| `surface-container-highest` | Neutral90 | `#E6E0E9` | Neutral22 | `#36343B` |
| `on-surface` | Neutral10 | `#1D1B20` | Neutral90 | `#E6E0E9` |
| `on-surface-variant` | NeutralVariant30 | `#49454F` | NeutralVariant80 | `#CAC4D0` |
| `surface-variant` | NeutralVariant90 | `#E7E0EC` | NeutralVariant30 | `#49454F` |
| `surface-tint` | = primary | | = primary | |
| `inverse-surface` | Neutral20 | `#322F35` | Neutral90 | `#E6E0E9` |
| `inverse-on-surface` | Neutral95 | `#F5EFF7` | Neutral20 | `#322F35` |
| `outline` | NeutralVariant50 | `#79747E` | NeutralVariant60 | `#938F99` |
| `outline-variant` | NeutralVariant80 | `#CAC4D0` | NeutralVariant30 | `#49454F` |
| `background` | Neutral98 | `#FEF7FF` | Neutral6 | `#141218` |
| `on-background` | Neutral10 | `#1D1B20` | Neutral90 | `#E6E0E9` |
| `scrim` | Neutral0 | `#000000` | Neutral0 | `#000000` |

Use the hex values only as a fallback or for a quick prototype; a real app
generates its own scheme from its seed (see SKILL.md step 2). The tone
mapping is what to preserve when you do.

**Contrast levels.** Theme Builder and `material-color-utilities` can emit
standard, medium-contrast and high-contrast variants of each scheme. Ship
them where the platform exposes a user contrast preference (Android 14+).

**State layers.** Hover, focus, press and drag are the content colour at a
fixed opacity over the container: hover 8%, focus 10%, press 10%, drag 16%.
Disabled content is `on-surface` at 38%; disabled containers `on-surface` at 12%.

## 3. Type scale

Default typeface Roboto (Android, web), with the platform's system font an
accepted substitute. Weight 400 unless noted.

| Token | Size (sp) | Line height (sp) | Weight | Tracking (sp) | Typical use |
|---|---|---|---|---|---|
| `display-large` | 57 | 64 | 400 | -0.25 | Hero numbers, splash headlines |
| `display-medium` | 45 | 52 | 400 | 0 | |
| `display-small` | 36 | 44 | 400 | 0 | |
| `headline-large` | 32 | 40 | 400 | 0 | Large app bar title, page headings |
| `headline-medium` | 28 | 36 | 400 | 0 | |
| `headline-small` | 24 | 32 | 400 | 0 | Dialog titles |
| `title-large` | 22 | 28 | 400 | 0 | Small/medium top app bar title |
| `title-medium` | 16 | 24 | 500 | 0.15 | List item headline, card title |
| `title-small` | 14 | 20 | 500 | 0.1 | |
| `body-large` | 16 | 24 | 400 | 0.5 | Primary reading text, text field input |
| `body-medium` | 14 | 20 | 400 | 0.25 | Supporting text, list item body |
| `body-small` | 12 | 16 | 400 | 0.4 | Captions, helper text |
| `label-large` | 14 | 20 | 500 | 0.1 | Button labels, tabs, nav labels |
| `label-medium` | 12 | 16 | 500 | 0.5 | Nav bar labels, chips |
| `label-small` | 11 | 16 | 500 | 0.5 | Badges, tiny captions |

Expressive adds an **emphasized** variant of every style at weight 500 (same
size and line height); use it for the headline of a hero region or a
selected state, not for whole paragraphs.

## 4. Shape

| Token | Radius (dp) | Where it appears |
|---|---|---|
| `corner-none` | 0 | Navigation bar container, full-width sheets |
| `corner-extra-small` | 4 | Text field (top corners of filled), menus, snackbar |
| `corner-small` | 8 | Chips, small buttons (Expressive square style) |
| `corner-medium` | 12 | Cards, small FAB |
| `corner-large` | 16 | FAB, navigation drawer edge, list item (selected) |
| `corner-large-increased` | 20 | Expressive: large buttons, toolbars |
| `corner-extra-large` | 28 | Large FAB, dialogs, bottom sheets (top) |
| `corner-extra-large-increased` | 32 | Expressive: extra-large buttons |
| `corner-extra-extra-large` | 48 | Expressive: hero containers |
| `corner-full` | pill / circle | Buttons, extended FAB, switch, progress, search bar |

Directional variants exist (`*-top`, `*-start`, `*-end`) for sheets, drawers
and segmented buttons. Expressive also defines a set of non-rectangular
**MaterialShapes** (cookie, clover, burst, etc.) and shape morphing for
loading indicators and FAB menus.

## 5. Elevation

| Level | dp | Components at rest |
|---|---|---|
| 0 | 0 | Filled button, filled card, nav bar, text field, most content |
| 1 | 1 | Elevated button, elevated card, modal navigation drawer, elevated chip |
| 2 | 3 | Menu, top app bar when scrolled, bottom app bar, modal expanded navigation rail |
| 3 | 6 | FAB and extended FAB, search bar, dialog, snackbar, modal bottom sheet |
| 4 | 8 | FAB hovered, card or chip being dragged |
| 5 | 12 | FAB pressed |

M3 shows hierarchy mainly through surface-container tiers; shadows mark
components that float above content (FAB, menus, dialogs, dragged items).
The tonal overlay (`surface-tint` at level-dependent opacity) is a legacy
approach that the surface-container roles replace. In Compose,
`tonalElevation` is kept for compatibility but `surfaceContainer*` colours are
preferred; Flutter follows the same path.

## 6. Motion

**Easing**

| Token | cubic-bezier | Use |
|---|---|---|
| `emphasized` | spec path; use `emphasized-decelerate` + `emphasized-accelerate` segments, or `0.2, 0, 0, 1` as a single curve | Large, expressive transitions (shared element, container transform) |
| `emphasized-decelerate` | `0.05, 0.7, 0.1, 1.0` | Elements entering the screen |
| `emphasized-accelerate` | `0.3, 0.0, 0.8, 0.15` | Elements leaving the screen |
| `standard` | `0.2, 0.0, 0, 1.0` | Small utility transitions (switch, checkbox, selection) |
| `standard-decelerate` | `0.0, 0.0, 0, 1.0` | Entering, utility |
| `standard-accelerate` | `0.3, 0.0, 1, 1.0` | Exiting, utility |
| `linear` | `0, 0, 1, 1` | Colour fades, progress |
| `legacy` / `legacy-decelerate` / `legacy-accelerate` | `0.4,0,0.2,1` / `0,0,0.2,1` / `0.4,0,1,1` | M2 compatibility only |

**Duration (ms)**

| Family | 1 | 2 | 3 | 4 | Use |
|---|---|---|---|---|---|
| `short` | 50 | 100 | 150 | 200 | Selection controls, small fades |
| `medium` | 250 | 300 | 350 | 400 | Expanding a card, dialogs, sheets |
| `long` | 450 | 500 | 550 | 600 | Full-screen transitions, container transform |
| `extra-long` | 700 | 800 | 900 | 1000 | Large shared-axis or morph animations |

Pair `emphasized` with `long`/`extra-long`, `standard` with `short`/`medium`.

**Expressive motion schemes.** M3 Expressive replaces fixed curves with
physics: a `MotionScheme` with `default`, `fast` and `slow` variants of
`spatial` (position, size: springs that may overshoot) and `effects` (colour,
opacity: no overshoot). Compose exposes `MaterialTheme.motionScheme` and
`MotionScheme.expressive()` / `standard()`; pick `expressive` for consumer
apps and `standard` for dense productivity UIs. Honour the OS reduce-motion
setting by switching to `standard` and shortening durations.

## 7. Layout and window size classes

Width classes, in dp (the Compose `WindowWidthSizeClass` boundaries are 600
and 840; the spec subdivides expanded further):

| Class | Width | Panes | Navigation | Margins |
|---|---|---|---|---|
| Compact | < 600 | 1 | Navigation bar (3–5 destinations), modal drawer | 16 |
| Medium | 600–839 | 1–2 | Navigation rail, modal drawer | 24 |
| Expanded | 840–1199 | 2 | Navigation rail or standard drawer | 24 |
| Large | 1200–1599 | 2 | Rail or standard drawer | 24 |
| Extra-large | ≥ 1600 | 2–3 | Standard drawer | 24 |

Height classes: compact < 480, medium 480–899, expanded ≥ 900.

Everything sits on a 4dp grid; 8dp is the common spacing unit, 16dp between
unrelated groups, 24dp pane spacing. Content max width in a pane is 840dp for
reading comfort; centre or add a second pane beyond that.

**Canonical layouts**

- *List-detail*: list in one pane, selected item in the other; collapses to
  a stack on compact.
- *Supporting pane*: primary content plus a secondary pane (filters,
  comments); the supporting pane becomes a bottom sheet on compact.
- *Feed*: grid of cards, column count grows with width.

Compose ships these in `androidx.compose.material3.adaptive` (`ListDetailPaneScaffold`,
`SupportingPaneScaffold`, `NavigationSuiteScaffold`).

## 8. Component dimensions

Common heights and sizes, from the component token files. Everything is
already in the libraries; these are for custom layouts and reviews.

| Component | Size |
|---|---|
| Buttons (default size) | 40dp high, pill shape, 24dp horizontal padding (16 with icon) |
| Icon button | 40dp container, 48dp touch target, 24dp icon |
| FAB small / regular / large | 40 / 56 / 96dp; corner medium / large / extra-large; icon 24 / 24 / 36dp |
| Extended FAB | 56dp high, corner large, 16dp padding |
| Navigation bar | 80dp (64dp short variant), 24dp icons, active indicator 64×32dp (w×h) pill |
| Navigation rail | 96dp wide (80dp narrow variant); expanded rail opens to a drawer-like list |
| Navigation drawer | 360dp wide; active indicator 56dp high, corner full |
| Top app bar small / medium / large | 64 / 112 / 152dp |
| Bottom app bar | 80dp |
| Text field | 56dp; filled has 4dp top corners and a 1dp active indicator (2dp focused); outlined has corner extra-small and a 1dp outline (3dp focused) |
| List item one / two / three lines | 56 / 72 / 88dp, 16dp horizontal padding |
| Chip | 32dp, corner small, 18dp icon |
| Search bar | 56dp high, corner full |
| Switch | 52×32dp track, 2dp outline when unselected |
| Checkbox / radio | 18 / 20dp glyph, 40dp state layer, 48dp target |
| Snackbar | 48dp single line, 68dp two lines, corner extra-small |
| Dialog | min 280 / max 560dp wide, 24dp padding, corner extra-large |
| Divider | 1dp `outline-variant` |

## 9. Accessibility thresholds

- Touch and pointer targets at least 48×48dp, 8dp apart; the visual can be smaller.
- Contrast 4.5:1 for body text, 3:1 for large text (≥ 18sp regular or 14sp bold) and for UI component boundaries and state indicators. Generated schemes meet this for every `x` / `on-x` pair; check any custom pairing.
- Labels: every icon-only control has a content description / `aria-label`; form fields have visible labels, not placeholder-only.
- Don't convey state by colour alone: add an icon, text or shape change.
- Text scales with system font size up to 200% without clipping; use `sp`, `rem`, `MediaQuery.textScaler`.
- Respect reduce-motion: drop springs and long transitions, keep opacity fades.
- Focus is visible (focus state layer plus the platform's focus ring) and ordered logically.

## 10. Icons

Use **Material Symbols**, a variable font with four axes: `FILL` (0–1),
`wght` (100–700), `GRAD` (-50–200; use -25 on dark backgrounds), `opsz` (20–48). Three styles: Outlined
(default), Rounded, Sharp; pick one per app. Standard sizes 20, 24 (default),
40, 48dp; match `opsz` to the rendered size. Fill 1 for the selected state of
a navigation destination, 0 otherwise.

Web: `<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" rel="stylesheet">`.
Compose: `androidx.compose.material:material-icons-extended` (static) or the
Material Symbols font. Flutter: `Icons.*` (Material Icons) or the
`material_symbols_icons` package.
