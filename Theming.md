# Theming

Every DesignFoundation component reads one value from the SwiftUI environment: a `DFTheme`. Set it once near the root of your app and every button, field, card and popup underneath picks it up. Change a token and the whole UI follows.

This page documents the theme API exactly as it exists in `Sources/DesignFoundation/Core/`. For the five built-in presets see [[Theme-Presets]]; for swapping a component's whole appearance see [[Style-System]].

---

## How Theming Works

`DFTheme` is a `Sendable` struct with eight token namespaces, all `var`, so you can copy a theme and change one value:

| Property | Type | What it controls |
|---|---|---|
| `colors` | `DFColorTokens` | 18 color roles plus `respectsColorScheme` |
| `typography` | `DFTypographyTokens` | 8 semantic text styles |
| `spacing` | `DFSpacingTokens` | `xs` `sm` `md` `lg` `xl` `xxl` |
| `radius` | `DFRadiusTokens` | `none` `sm` `md` `lg` `full` |
| `shadows` | `DFShadowTokens` | `none` `sm` `md` `lg` |
| `animation` | `DFAnimationTokens` | `fast` `default` `slow` `spring` |
| `components` | `DFComponentTokens` | 26 per-component override structs |
| `materials` | `DFMaterialTokens` | Materials and the Liquid Glass opt-out |

The initializer takes all eight, each defaulted to its `.default`:

```swift
DFTheme(
    colors: .default, typography: .default, spacing: .default, radius: .default,
    shadows: .default, animation: .default, components: .default, materials: .default
)
```

`DFTheme.default` is `DFTheme()`. The theme lives in the environment as `\.dfTheme` (type `DFTheme`, default `.default`).

---

## Applying a Theme

### Using a preset (recommended)

`DFThemePreset` is a light/dark pair. `.dfThemePreset(_:)` reads `\.colorScheme` and injects the matching `DFTheme`:

```swift
struct RootView: View {
    var body: some View {
        Text("Hello")
            .dfThemePreset(.slate)
    }
}
```

The presets are `.slate`, `.aurora`, `.copper`, `.sage` and `.garnet`. See [[Theme-Presets]].

### Using a specific DFTheme directly

`.dfTheme(_:)` injects one theme and does not look at the color scheme:

```swift
struct RootView: View {
    var body: some View {
        Text("Hello")
            .dfTheme(.auroraDark)
    }
}
```

Each preset exposes its two variants as static properties on `DFTheme`: `slateLight`, `slateDark`, `auroraLight`, `auroraDark`, `copperLight`, `copperDark`, `sageLight`, `sageDark`, `garnetLight`, `garnetDark`.

### Overriding a theme for a sub-tree

Both modifiers cascade, so a nested call replaces the theme for that sub-tree only:

```swift
struct Screen: View {
    var body: some View {
        VStack {
            DFButton("Uses the app theme") { }
            DFButton("Uses Garnet") { }
                .dfTheme(.garnetLight)
        }
    }
}
```

### What `.dfTheme` also injects

Besides `\.dfTheme`, the modifier resolves and injects a `DFPlatformContext` (`\.dfPlatformContext`). See [[Cross-Platform]]. `.dfThemePreset` calls `.dfTheme` internally, so it does the same.

### Reading the theme in your own views

```swift
struct Badge: View {
    @Environment(\.dfTheme) private var theme

    var body: some View {
        Text("New")
            .font(theme.typography.caption.font)
            .foregroundStyle(theme.colors.textPrimary)
            .padding(theme.spacing.sm)
            .background(theme.colors.surface, in: RoundedRectangle(cornerRadius: theme.radius.md))
    }
}
```

---

## Color Tokens

`DFColorTokens` has 18 `Color` properties and one `Bool`:

| Group | Properties |
|---|---|
| Brand | `primary`, `secondary`, `accent` |
| Surfaces | `background`, `surface`, `surfaceElevated` |
| Content | `textPrimary`, `textSecondary`, `textDisabled`, `border` |
| Interactive | `interactiveFill`, `interactiveHover`, `interactivePressed`, `interactiveDisabled` |
| Feedback | `destructive`, `success`, `warning`, `info` |
| Behaviour | `respectsColorScheme: Bool` (default `true`) |

`DFColorTokens.default` is platform-adaptive. On iOS/tvOS: `background` is `systemBackground`, `surface` is `secondarySystemBackground`, `surfaceElevated` is `tertiarySystemBackground`, text uses `label`/`secondaryLabel`/`tertiaryLabel`, `border` is `separator`. On macOS: `background` is `textBackgroundColor`, `surface` is `controlBackgroundColor`, `surfaceElevated` is `windowBackgroundColor`. On both, `primary`, `accent` and `interactiveFill` are RGB (0, 0.478, 1.0); `interactiveHover` and `interactivePressed` are that color at 85% and 70% opacity; `secondary` is `Color(white: 0.55)`; `destructive`, `success`, `warning`, `info` are the system red, green, orange, blue.

All five presets set `respectsColorScheme: false` and ship separate light and dark color sets, so switching happens through the preset, not through adaptive system colors. The header comment in `DFColorTokens.swift` describes the flag as "when true, components automatically adapt to the system `\.colorScheme`".

---

## Spacing Tokens

`DFSpacingTokens` (`CGFloat`): `xs` 4, `sm` 8, `md` 12, `lg` 16, `xl` 24, `xxl` 32.

## Radius Tokens

`DFRadiusTokens` (`CGFloat`): `none` 0, `sm` 4, `md` 8, `lg` 12, `full` 9999. Presets change `sm`/`md`/`lg`; see [[Theme-Presets]].

## Typography Tokens

`DFTypographyTokens` has eight `DFTextStyle` values. A `DFTextStyle` is `font: Font`, `lineSpacing: CGFloat` (default 0), `tracking: CGFloat` (default 0). The defaults are backed by SwiftUI text styles, so sizes adapt per platform and Dynamic Type:

| Token | Font | lineSpacing | tracking |
|---|---|---|---|
| `display` | `.largeTitle`, bold | 4 | -0.5 |
| `title` | `.title2`, semibold | 2 | 0 |
| `headline` | `.headline`, semibold | 0 | 0 |
| `labelLarge` | `.callout`, semibold | 0 | 0 |
| `body` | `.body` | 2 | 0 |
| `bodySmall` | `.callout` | 2 | 0 |
| `caption` | `.caption` | 1 | 0 |
| `label` | `.subheadline`, medium | 0 | 0 |

`DFText(_:scale:)` takes a `DFTextScale` with the same eight cases (`display`, `title`, `headline`, `labelLarge`, `body`, `bodySmall`, `label`, `caption`). See [[Text-and-Typography]].

```swift
struct TitleView: View {
    @Environment(\.dfTheme) private var theme

    var body: some View {
        Text("Overview")
            .font(theme.typography.title.font)
            .lineSpacing(theme.typography.title.lineSpacing)
            .tracking(theme.typography.title.tracking)
    }
}
```

## Shadow Tokens

`DFShadowTokens` has four `DFShadow` values: `none`, `sm`, `md`, `lg`. A `DFShadow` is `color`, `radius`, `x`, `y`. Defaults:

| Level | Color | radius | x | y |
|---|---|---|---|---|
| `none` | black 15% | 0 | 0 | 0 |
| `sm` | black 8% | 4 | 0 | 2 |
| `md` | black 12% | 8 | 0 | 4 |
| `lg` | black 18% | 16 | 0 | 8 |

```swift
struct ElevatedBox: View {
    @Environment(\.dfTheme) private var theme

    var body: some View {
        let shadow = theme.shadows.md
        Color.clear
            .frame(width: 80, height: 80)
            .background(theme.colors.surfaceElevated)
            .shadow(color: shadow.color, radius: shadow.radius, x: shadow.x, y: shadow.y)
    }
}
```

## Animation Tokens

`DFAnimationTokens` (`Animation`): `fast` = `.easeInOut(duration: 0.15)`, `default` = `.easeInOut(duration: 0.25)`, `slow` = `.easeInOut(duration: 0.4)`, `spring` = `.spring(response: 0.42, dampingFraction: 0.82)`. The `spring` token is the popup entrance animation. Note that `default` is a keyword, so write `theme.animation.default` (property access works) but backtick it in a declaration.

## Material Tokens

`DFMaterialTokens` holds `surfaceMaterial` (default `.regularMaterial`), `elevatedMaterial` (default `.thickMaterial`) and `preferLiquidGlass` (default `true`). The type is not availability-gated. It is read by the `.glass` styles; see [[Liquid-Glass]].

```swift
struct NoGlassRoot: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.materials.preferLiquidGlass = false
        return Text("No glass").dfTheme(theme)
    }
}
```

---

## Component Tokens

`DFComponentTokens` (`theme.components`) has 26 properties, each a struct in which every field is optional. A `nil` field inherits from the theme's regular spacing, radius or typography tokens (or from a documented built-in value), so you override only what you need.

| Property | Struct | Fields (nil default) |
|---|---|---|
| `button` | `DFButtonTokens` | `cornerRadius` (radius.md), `horizontalPadding` (spacing.lg), `verticalPadding` (spacing.md), `labelStyle` (typography.label) |
| `textField` | `DFTextFieldTokens` | `cornerRadius` (radius.md), `horizontalPadding` (spacing.md), `verticalPadding` (spacing.sm), `inputStyle` (typography.body), `labelStyle` (typography.caption) |
| `card` | `DFCardTokens` | `cornerRadius` (radius.lg), `padding` (spacing.lg) |
| `avatar` | `DFAvatarTokens` | `defaultSize` (40), `borderWidth` (0) |
| `badge` | `DFBadgeTokens` | `cornerRadius` (radius.full), `horizontalPadding`, `verticalPadding` |
| `chip` | `DFChipTokens` | `cornerRadius` (radius.full), `horizontalPadding`, `verticalPadding`, `iconSpacing` |
| `rating` | `DFRatingTokens` | `starSize` (16), `spacing` (spacing.xs) |
| `price` | `DFPriceTokens` | `spacing` (spacing.xs) |
| `priceSummary` | `DFPriceSummaryTokens` | `rowSpacing` (spacing.xs) |
| `entityRow` | `DFEntityRowTokens` | `mediaSize` (40) |
| `entityCard` | `DFEntityCardTokens` | `mediaHeight` (120) |
| `grid` | `DFGridTokens` | `spacing` (spacing.sm) |
| `carousel` | `DFCarouselTokens` | `spacing` (spacing.sm) |
| `quantityStepper` | `DFQuantityStepperTokens` | `buttonSize` (28 bordered / 24 compact), `cornerRadius` (radius.full) |
| `banner` | `DFBannerTokens` | `cornerRadius` (radius.md), `padding` (spacing.md) |
| `icon` | `DFIconTokens` | `defaultSize` (24) |
| `divider` | `DFDividerTokens` | `lineWidth` (1) |
| `progressBar` | `DFProgressBarTokens` | `trackHeight` (6) |
| `skeleton` | `DFSkeletonTokens` | `defaultCornerRadius` (8), `shimmerBaseOpacity` (0.25), `shimmerHighlightOpacity` (0.55), `shimmerDuration` (1.4 s) |
| `toggle` | `DFToggleTokens` | `checkboxSize` (20) |
| `datePicker` | `DFDatePickerTokens` | `horizontalPadding` (spacing.md), `verticalPadding` (spacing.sm) |
| `sidebar` | `DFSidebarTokens` | `itemCornerRadius` (radius.md), `iconSize` (16) |
| `tabBar` | `DFTabBarTokens` | `iconSize` (22 standard / 24 minimal) |
| `articleRow` | `DFArticleRowTokens` | `titleLines` (2) |
| `bottomContainer` | `DFBottomContainerTokens` | `padding` (spacing.md), `cornerRadius` (radius.lg) |
| `popup` | `DFPopupTokens` | `cornerRadius` (radius.lg), `padding` (spacing.lg), `maxWidth` (420), `backdropOpacity` (0.35) |

Each struct has a memberwise-style `init` with every parameter defaulted to `nil`, and a `static let default`.

```swift
struct SharpButtons: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.button = DFButtonTokens(cornerRadius: 4)
        theme.components.card = DFCardTokens(padding: 20)
        theme.components.popup.maxWidth = 360
        return DFButton("Save") { }.dfTheme(theme)
    }
}
```

---

## Custom Themes

Start from a preset theme and mutate, or build a `DFTheme` from token structs. Every token type has a defaulted `init`, so pass only what you change:

```swift
struct BrandRoot: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.colors.primary = .teal
        theme.colors.interactiveFill = .teal
        theme.radius = DFRadiusTokens(md: 14)
        return DFButton("Continue") { }.dfTheme(theme)
    }
}
```

```swift
struct FromScratch: View {
    var body: some View {
        Text("Custom")
            .dfTheme(DFTheme(
                colors: DFColorTokens(primary: .indigo, accent: .indigo, interactiveFill: .indigo),
                spacing: DFSpacingTokens(md: 20),
                radius: DFRadiusTokens(md: 14)
            ))
    }
}
```

Build your own light/dark pair with `DFThemePreset(light:dark:)`; it exposes `light`, `dark` and `resolve(for:)`:

```swift
extension DFThemePreset {
    static let brand: DFThemePreset = {
        var light = DFTheme.slateLight
        light.colors.primary = .teal
        var dark = DFTheme.slateDark
        dark.colors.primary = .mint
        return DFThemePreset(light: light, dark: dark)
    }()
}

struct BrandApp: View {
    var body: some View {
        Text("Brand").dfThemePreset(.brand)
    }
}
```

Only the `default` theme's colors adapt to the system automatically (through system colors). The presets are fixed light/dark palettes chosen by `dfThemePreset`. If you use `.dfTheme(.slateLight)` you get the light palette regardless of the system appearance.

---

## Pro

The paid [DesignFoundationPro](https://nerdsnipe-inc.github.io/design-foundation/pro/) package (private, licensed) builds its blocks, screens and shells on this same `DFTheme`, so one theme change restyles them too.
