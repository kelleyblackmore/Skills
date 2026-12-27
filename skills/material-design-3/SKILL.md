---
name: material-design-3
description: How to build UI with Material Design 3 (M3, "Material You", m3.material.io) so it actually follows the system instead of approximating it. Use whenever a project uses or asks for Material Design, Material 3, Material You, dynamic color, Jetpack Compose Material3, Flutter Material widgets, Angular Material, Material Web components, or Material tokens (md-sys-color, type scale, shape, elevation, motion); and whenever designing or reviewing Android, Flutter, or web screens that should look like Material even if the user only says "make it look like a Google app". Covers choosing the right library per platform, generating a theme from a seed color, color roles, the type scale, shape and elevation, motion tokens, window size classes and adaptive navigation, component selection, and accessibility checks.
---

# Material Design 3

Material Design 3 is a token-based design system: colour, type, shape,
elevation and motion are named roles that components reference, so a screen
built from tokens re-themes itself for light/dark mode, dynamic colour and
brand changes. Hard-coding a hex, a 14px or a 6dp radius breaks that contract
and is the most common way Material UIs go wrong.

The specification lives at <https://m3.material.io>. The token values in
`references/tokens.md` were taken from Google's generated token source and
are the ones to use; when a question isn't answered there, look it up on the
site rather than guessing.

## Hard rules

1. **Use the platform's official M3 library.** Don't hand-build a button,
   text field or nav bar that the library already ships; a custom one loses
   states, accessibility and theming for free. The right library per platform
   is in `references/platforms.md`.
2. **Colour by role, never by value.** Write `primary`, `on-primary`,
   `surface-container-high`; never `#6750A4`. Draw content in the matching
   `on-` role: `on-primary-container` on `primary-container`, and `on-surface`
   or `on-surface-variant` on every surface tier (there are no
   `on-surface-container-*` tokens).
3. **Type from the type scale.** Fifteen styles (display/headline/title/body/
   label × large/medium/small). Pick one; don't invent a 15sp or a weight.
4. **Shape from the corner scale.** `extra-small` 4 · `small` 8 · `medium` 12 ·
   `large` 16 · `extra-large` 28 · `full`, plus the Expressive sizes in the
   reference. No arbitrary radii.
5. **Hierarchy with surface tiers, not shadows.** Use the
   `surface-container-lowest … highest` roles to separate regions. Elevation
   levels 0–5 exist for components that float (FAB, menus, dialogs); don't
   stack drop shadows to make a card stand out.
6. **Motion from the tokens.** Easing and duration come from the motion
   tokens; Expressive adds spring-based motion schemes. No `ease-in-out 0.3s`.
7. **Adapt to the window size class.** Compact `< 600dp` → navigation bar;
   Medium `600–839` → navigation rail; Expanded `≥ 840` → rail or drawer and
   two panes. Never a phone layout stretched across a tablet.
8. **Accessible by construction.** 48×48dp minimum touch targets, 4.5:1
   contrast for text and 3:1 for large text and UI elements, a label on every
   icon-only control, meaning never carried by colour alone, reduced-motion
   respected. Tokens get you most of this; custom colours must be checked.
9. **Don't mix generations or mislabel libraries.** No M2 components,
   `colorPrimaryVariant`, 4dp-radius-everywhere M2 shapes, or the old tonal
   elevation overlay in an M3 app. MUI (Material UI for React) implements M2, not M3;
   say so if the user assumes otherwise.
10. **Support light and dark.** Both schemes from the same seed, both tested.
    On Android 12+ offer dynamic colour from the wallpaper.

## Steps

### 1. Identify the platform and library

| Platform | Library | Check version |
|---|---|---|
| Android (Compose) | `androidx.compose.material3:material3` | `curl -s https://dl.google.com/dl/android/maven2/androidx/compose/material3/material3/maven-metadata.xml` |
| Flutter | `package:flutter/material.dart` (`useMaterial3` defaults to `true`) | `flutter --version` |
| Web, Angular | `@angular/material` (`mat.theme` mixin, `--mat-sys-*` vars) | `npm view @angular/material version` |
| Web, framework-agnostic | `@material/web` (web components, `--md-sys-*` vars) | `npm view @material/web version` |
| Web, other framework | M3 tokens as CSS custom properties + your components | n/a |

`@material/web` is in maintenance mode (its README says so); prefer Angular
Material for Angular apps and tell the user the status if they pick it.

Details, install commands and theme wiring per platform:
`references/platforms.md`.

### 2. Generate the theme from a seed colour

Pick one source colour (usually the brand primary). Generate the full scheme
rather than picking tones by eye:

- **Material Theme Builder** (<https://material-foundation.github.io/material-theme-builder/>
  or the Figma plugin): exports Compose, Flutter, CSS and JSON themes.
- **`material-color-utilities`** (TypeScript, Dart, Java, Kotlin, Swift, C++)
  for runtime generation, e.g. dynamic colour on the web.
- **Platform built-ins**: Flutter `ColorScheme.fromSeed(seedColor:)`;
  Compose `dynamicLightColorScheme(context)` on Android 12+.

Need brand colours beyond primary/secondary/tertiary? Add them as *extended
colors* harmonised to the seed, with their own `color`/`on-color`/
`container`/`on-container` set. Don't repurpose `tertiary` as "the green one".

### 3. Wire tokens into the theme object

One place defines the theme (`MaterialTheme(colorScheme, typography, shapes)`,
`ThemeData(colorScheme: …)`, `mat.theme((…))`, or a `:root { --md-sys-color-… }`
block). Components read from it. Grep the codebase for literal colours,
font sizes and radii after wiring and replace them with token references.

### 4. Build screens from components

Choose by job, not by looks:

| Need | Use |
|---|---|
| The one main action on a screen | Filled button, or a FAB if it's a constant create/compose action |
| Secondary action beside it | Filled tonal or outlined button |
| Low-emphasis / inline action | Text button |
| Primary destinations (3–5) | Navigation bar (compact) · navigation rail (medium+) · drawer when labels need room |
| Sections within a screen | Tabs (primary or secondary) |
| Single-line input | Filled or outlined text field; pick one style per app |
| Choose one of few | Segmented buttons (2–5) or radio buttons |
| Choose many / filter | Filter chips; input chips for entered values; assist chips for suggested actions |
| Group related content | Card: elevated, filled or outlined (one per context); lists for homogeneous rows |
| Interrupt for a decision | Basic dialog; full-screen dialog for multi-field tasks on compact |
| Supplementary content from the edge | Bottom sheet (compact) · side sheet (expanded) |
| Brief feedback | Snackbar, one action max; never for errors that need reading |
| Progress | Linear or circular indicator; determinate when you know the total |

Top app bar variants: center-aligned (single-destination apps), small,
medium and large (scroll-collapsing headers). Put page context there, not
in a second toolbar.

Expressive (2025+) adds button groups, split buttons, FAB menu, toolbar,
loading indicator, button and FAB size variants and extra shapes. Use them
when the platform library marks them stable; check `references/platforms.md`.

### 5. Verify

- Light and dark both render; nothing is invisible or unreadable in either.
- Font scaling at 200% and the largest system font: nothing clips or overlaps.
- Contrast: run a checker on every custom or extended colour pair.
- Touch targets: 48×48dp (Compose `minimumInteractiveComponentSize`, Flutter
  `MaterialTapTargetSize.padded`, CSS min 48px) and 8dp between them.
- Keyboard and screen reader: focus order, every control labelled, states
  announced.
- Each window size class, by resizing or using a tablet/foldable emulator.
- RTL mirrored (Android `android:supportsRtl`, Flutter `Directionality`,
  CSS logical properties).

## Checklist

- [ ] Official M3 library for the platform, latest stable, M2 not mixed in
- [ ] Theme generated from a seed colour; light and dark schemes; dynamic colour where supported
- [ ] No literal hex colours, font sizes or corner radii outside the theme definition
- [ ] Every surface pairs with its `on-` colour; hierarchy via surface-container tiers
- [ ] Type scale styles only; shape scale only; motion tokens only
- [ ] Navigation and layout adapt to compact / medium / expanded
- [ ] Components chosen by job; one text-field style and one card style per context
- [ ] 48dp targets, contrast checked, labels on icon buttons, reduced motion respected
- [ ] Tested in dark mode, at large font sizes, in RTL, and on a tablet-sized window
