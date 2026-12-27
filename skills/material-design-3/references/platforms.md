# Material Design 3 by platform

Which library to use, how to install it, and where the theme lives. Versions
move quickly: run the "latest" command rather than copying a number from here
or from memory.

## Contents

1. [Android, Jetpack Compose](#1-android-jetpack-compose)
2. [Android, Views (XML)](#2-android-views-xml)
3. [Flutter](#3-flutter)
4. [Web, Angular Material](#4-web-angular-material)
5. [Web, Material Web components](#5-web-material-web-components)
6. [Web, tokens only (React, Vue, Svelte, plain HTML)](#6-web-tokens-only)
7. [Design tooling](#7-design-tooling)
8. [What is not Material 3](#8-what-is-not-material-3)

## 1. Android, Jetpack Compose

The reference implementation; new M3 features (Expressive) land here first.

```kotlin
// libs.versions.toml / build.gradle.kts
implementation(platform("androidx.compose:compose-bom:<latest>"))
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.material3:material3-window-size-class")
implementation("androidx.compose.material3.adaptive:adaptive")            // canonical layouts
implementation("androidx.compose.material3:material3-adaptive-navigation-suite")
```

Latest versions:

```bash
curl -s https://dl.google.com/dl/android/maven2/androidx/compose/material3/material3/maven-metadata.xml | grep -E '<(latest|release)>'
curl -s https://dl.google.com/dl/android/maven2/androidx/compose/compose-bom/maven-metadata.xml | grep -E '<(latest|release)>'
```

Theme wiring:

```kotlin
@Composable
fun AppTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val context = LocalContext.current
    val colorScheme = when {
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.S ->
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        darkTheme -> DarkColorScheme   // exported from Theme Builder
        else -> LightColorScheme
    }
    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,   // Theme Builder export, or Typography() for defaults
        shapes = Shapes(),
        content = content,
    )
}
```

- Read tokens via `MaterialTheme.colorScheme.primary`, `MaterialTheme.typography.bodyLarge`,
  `MaterialTheme.shapes.medium`; never `Color(0xFF6750A4)` in a composable.
- Window size class: `calculateWindowSizeClass(activity)` or
  `currentWindowAdaptiveInfo().windowSizeClass`; drive `NavigationSuiteScaffold`
  from it so bar/rail/drawer switch automatically.
- Expressive: `MaterialExpressiveTheme(...)` and `MotionScheme.expressive()`.
  Check the release notes for which Expressive components are stable in the
  version you depend on; experimental ones need `@OptIn(ExperimentalMaterial3ExpressiveApi::class)`.
- `androidx.compose.material` (M2) is deprecated in favour of material3; don't
  import both.
- Touch targets: `LocalMinimumInteractiveComponentSize` defaults to 48dp; don't
  disable it.

## 2. Android, Views (XML)

Material Components for Android (`com.google.android.material:material`).
Inherit from `Theme.Material3.DayNight.NoActionBar`; use `?attr/colorPrimary`,
`?attr/colorSurfaceContainerHigh`, `?attr/textAppearanceBodyLarge`,
`?attr/shapeAppearanceCornerMedium`. Dynamic colour:
`DynamicColors.applyToActivitiesIfAvailable(application)`. Prefer Compose for
new screens.

## 3. Flutter

`package:flutter/material.dart`; `ThemeData.useMaterial3` defaults to `true`
since Flutter 3.16, so M3 is on unless someone turned it off.

```dart
final seed = Color(0xFF6750A4);
MaterialApp(
  theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: seed)),
  darkTheme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: seed, brightness: Brightness.dark),
  ),
  themeMode: ThemeMode.system,
);
```

- Read tokens via `Theme.of(context).colorScheme.primary`,
  `Theme.of(context).textTheme.bodyLarge`. The text theme names match the M3
  type scale (`displayLarge` … `labelSmall`).
- Dynamic colour on Android: the `dynamic_color` package
  (`DynamicColorBuilder`), falling back to `fromSeed`.
- Adaptive layout: `MediaQuery.sizeOf(context).width` against 600 / 840, or
  `NavigationBar` / `NavigationRail` / `NavigationDrawer` chosen in a
  `LayoutBuilder`. `flutter_adaptive_scaffold` covers the canonical layouts.
- Extended colours: a `ThemeExtension<T>` subclass registered in
  `ThemeData.extensions`.
- `flutter --version` for the SDK; `flutter pub outdated` for packages.

## 4. Web, Angular Material

`@angular/material` v19+ implements M3 through the `mat.theme` Sass mixin,
which emits `--mat-sys-*` CSS variables (the M3 roles with a `mat` prefix).

```bash
ng add @angular/material
npm view @angular/material version
```

```scss
@use '@angular/material' as mat;

html {
  color-scheme: light dark;      // light-dark() picks the scheme
  @include mat.theme((
    color: (primary: mat.$violet-palette, tertiary: mat.$orange-palette),
    typography: Roboto,
    density: 0,
  ));
}
body {
  background: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);
}
```

- Custom palettes from a brand colour: `ng generate @angular/material:theme-color`.
- Use `var(--mat-sys-primary)`, `var(--mat-sys-body-large)` (a `font` shorthand),
  `var(--mat-sys-corner-medium)` in component styles.
- `mat.define-theme` (v17–v18) is also M3, through the older Sass config
  API; it still works but new code should use `mat.theme`. Only
  `mat.define-light-theme` / `mat.define-dark-theme` are the M2-era system;
  migrate those rather than extend them.

## 5. Web, Material Web components

`@material/web`: framework-agnostic web components (`<md-filled-button>`,
`<md-outlined-text-field>`, …) themed by `--md-sys-*` custom properties.

**Status: maintenance mode.** The README states "MWC is in maintenance mode
pending new maintainers" and recommends Angular Material for Angular apps.
Tell the user before adopting it; it is still fine for prototypes and for
apps that only need the shipped components, but expect no new Expressive
components.

```bash
npm install @material/web
npm view @material/web version
```

```js
import '@material/web/button/filled-button.js';
import '@material/web/textfield/outlined-text-field.js';
import {styles as typescaleStyles} from '@material/web/typography/md-typescale-styles.js';
document.adoptedStyleSheets.push(typescaleStyles.styleSheet);
```

```css
:root {
  --md-sys-color-primary: #6750a4;
  --md-sys-color-on-primary: #ffffff;
  /* …the full scheme, exported from Theme Builder as CSS */
}
@media (prefers-color-scheme: dark) { :root { /* dark scheme */ } }
```

Import one element definition per component used (`all.js` only for demos).
Typography classes: `md-typescale-body-large` etc.

## 6. Web, tokens only

For React, Vue, Svelte or plain HTML with your own components, implement the
tokens as CSS custom properties and build components on them. Export the
colour block from Material Theme Builder (CSS export) or generate at runtime:

```bash
npm install @material/material-color-utilities
```

```ts
import {argbFromHex, hexFromArgb, Hct, MaterialDynamicColors, SchemeTonalSpot} from '@material/material-color-utilities';

function applyScheme(seedHex: string, isDark: boolean, contrastLevel = 0) {
  const scheme = new SchemeTonalSpot(Hct.fromInt(argbFromHex(seedHex)), isDark, contrastLevel);
  const root = document.documentElement.style;
  for (const color of new MaterialDynamicColors().allColors) {
    root.setProperty(`--md-sys-color-${color.name.replace(/_/g, '-')}`, hexFromArgb(color.getArgb(scheme)));
  }
}
applyScheme('#6750A4', matchMedia('(prefers-color-scheme: dark)').matches);
```

Use a `DynamicScheme` (`SchemeTonalSpot`, `SchemeVibrant`, …) as above: it
yields every current role, including `surface-container-*` and the `*-fixed`
accents. The older `themeFromSourceColor` + `applyTheme` helpers emit only the
legacy `Scheme` roles, so the surface tiers this skill relies on would be
undefined.

Define the rest of the system once:

```css
:root {
  /* type scale: font-size / line-height weight, from references/tokens.md */
  --md-sys-typescale-body-large: 400 16px/24px Roboto, system-ui, sans-serif;
  --md-sys-typescale-label-large: 500 14px/20px Roboto, system-ui, sans-serif;
  /* shape */
  --md-sys-shape-corner-extra-small: 4px;
  --md-sys-shape-corner-small: 8px;
  --md-sys-shape-corner-medium: 12px;
  --md-sys-shape-corner-large: 16px;
  --md-sys-shape-corner-extra-large: 28px;
  --md-sys-shape-corner-full: 9999px;
  /* motion */
  --md-sys-motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
  --md-sys-motion-easing-emphasized-decelerate: cubic-bezier(0.05, 0.7, 0.1, 1);
  --md-sys-motion-easing-emphasized-accelerate: cubic-bezier(0.3, 0, 0.8, 0.15);
  --md-sys-motion-duration-short4: 200ms;
  --md-sys-motion-duration-medium2: 300ms;
  --md-sys-motion-duration-long2: 500ms;
}
```

Components then read only variables: `background: var(--md-sys-color-primary-container); color: var(--md-sys-color-on-primary-container); border-radius: var(--md-sys-shape-corner-large)`.
State layers are a pseudo-element with `background: currentColor; opacity: 0.08` on hover, `0.1` on focus/press.
Breakpoints: `@media (min-width: 600px)` and `(min-width: 840px)` for medium and expanded.

## 7. Design tooling

- **Material Theme Builder**: web app at
  <https://material-foundation.github.io/material-theme-builder/> and a Figma
  plugin. Input a seed colour or image, add extended colours, pick fonts;
  export Compose (Kotlin), Flutter (Dart), CSS, JSON and DSP. Use its export
  as the single source for the theme rather than hand-transcribing hex codes.
- **Material 3 Design Kit** (Figma community file): every component with
  variants bound to the theme styles the plugin creates; designers swap themes
  with the plugin's Swap action.
- **`material-color-utilities`** (<https://github.com/material-foundation/material-color-utilities>):
  the colour science (HCT, tonal palettes, scheme variants, contrast) in
  TypeScript, Dart, Java, Kotlin, Swift and C++. Use it to generate or verify
  schemes programmatically.
- **Material Symbols**: <https://fonts.google.com/icons>.

## 8. What is not Material 3

- **MUI (Material UI for React)**: implements Material Design 2 with its own
  theme shape (`palette.primary.main`). If a React project wants real M3, use
  section 6 (tokens + own components) or a web-components layer; don't label
  an MUI app "Material 3".
- **Material Components for Web (`@material/*` Sass packages, MDC Web)**: M2,
  archived. `@material/web` (section 5) is the M3 successor.
- **Angular Material themes built with `mat.define-light-theme` /
  `mat.define-dark-theme`**, Vuetify, Bootstrap "material" themes: M2-era
  colour systems (primary/accent/warn, no surface tiers). Angular's
  `mat.define-theme` (v17–v18) and `mat.theme` (v19+) are M3. Vuetify 3's
  Material 3 blueprint approximates M3 colours but not components.
- **Compose `androidx.compose.material`** and Android `Theme.MaterialComponents.*`:
  M2. Migrate to `material3` / `Theme.Material3.*`.
