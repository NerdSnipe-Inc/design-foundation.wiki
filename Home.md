# DesignFoundation

A token-based SwiftUI design system: 44 components, twelve presentation modifiers and a theme engine that every component reads. Set the theme once at the app root and every button, input, card and popup underneath inherits it. Works on iOS 18+, macOS 15+ and visionOS 2+, builds with Swift 6 tools (`swift-tools-version: 6.0`, strict concurrency enabled) and ships Liquid Glass styles for iOS/macOS 26+.

The project exists because rebuilding the same primitives on every SwiftUI project, and watching the design drift as teams use ad-hoc values, is a solved problem that should not have to be solved again.

---

## Why DesignFoundation?

### One theme, read everywhere

Every component reads a single `DFTheme` value from the SwiftUI environment (`\.dfTheme`). The theme has eight token namespaces (see below). Change a token at any level of the view tree (the app root, a screen, a section) and everything downstream reacts.

Five presets ship (`.slate`, `.aurora`, `.copper`, `.sage`, `.garnet`), each pairing a light and a dark theme (10 themes in total) that switch automatically with the color scheme. See [[Theme-Presets]] for the palettes and [[Theming]] for building your own theme from tokens.

```swift
struct RootView: View {
    var body: some View {
        ContentView()
            .dfThemePreset(.aurora)
    }
}

struct SectionOverride: View {
    var body: some View {
        // Override a single token for one sub-tree
        var theme = DFTheme.auroraLight
        theme.colors.primary = .purple
        return VStack {
            DFButton("Purple primary") { }
        }
        .dfTheme(theme)
    }
}
```

### Platform differences handled inside

Components handle their own platform differences internally (for example `DFDataTable` uses a native `Table` on macOS and `DFTooltip` uses `.help` there), so you do not need `#if os()` guards at the call site. `.dfTheme(_:)` and `.dfThemePreset(_:)` also inject a `DFPlatformContext` (`idiom`, `horizontalSizeClass`, `isLiquidGlassAvailable`) into the environment. You only need guards in your own app-level code for APIs DesignFoundation does not wrap. See [[Cross-Platform]] for the exact per-component branches.

### Swift 6 strict concurrency

The package target enables `StrictConcurrency`, style protocols are `Sendable`, and the observable pieces (`DFFormState`, `DFToastQueue`) are `@MainActor`. See [[Swift-6-Concurrency]].

### Liquid Glass styles

19 components have a `.glass` style. Every one of them is annotated `@available(iOS 26, macOS 26, *)`, so you must gate glass styles behind `#available` yourself; there is no automatic fallback to a non-glass style. See [[Liquid-Glass]].

```swift
struct GlassShell: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            ContentView()
                .dfButtonStyle(.glass)
                .dfCardStyle(.glass)
        } else {
            ContentView()
        }
    }
}
```

---

## Quick Install

**Xcode:** File > Add Package Dependencies, paste the URL below, and choose **Up to Next Major Version** from `1.7.1`.

```
https://github.com/NerdSnipe-Inc/design-foundation
```

**Package.swift:**

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "YourApp",
    platforms: [
        .iOS(.v18),
        .macOS(.v15),
        .visionOS(.v2)
    ],
    dependencies: [
        .package(
            url: "https://github.com/NerdSnipe-Inc/design-foundation",
            from: "1.7.1"
        )
    ],
    targets: [
        .target(
            name: "YourApp",
            dependencies: [
                .product(name: "DesignFoundation", package: "design-foundation")
            ]
        )
    ]
)
```

Then apply a preset at your app root:

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .dfThemePreset(.slate)
        }
    }
}
```

See [[Getting-Started]] for a walkthrough.

---

## Component Map

The 44 components, grouped by the source folder they live in. Presentation modifiers (`.dfModal`, `.dfSheet`, `.dfPopover`, `.dfTooltip`, `.dfAlert`, `.dfToast`, `.dfPopup`, `.dfCommandPalette`, `.dfImageGallery`, `.dfFullscreenModal`, `.dfNavigationBar`, `.dfBottomBar`) are View modifiers, not constructible views.

| Group | Components | Page |
|---|---|---|
| Primitives | `DFButton`, `DFText`, `DFIcon`, `DFBadge`, `DFAvatar`, `DFDivider`, `DFChip`, `DFRatingView`, `DFPriceView` | [[Primitives]], [[Buttons]], [[Text-and-Typography]], [[Icons]], [[Badges]], [[Avatars]], [[Dividers]], [[Chips-Ratings-and-Prices]] |
| Content | `DFAuthorView`, `DFRelativeTimeTag`, `DFInlineTagView`, `DFMetadataRow`, `DFArticleRow` | [[Content-and-Articles]] |
| Inputs | `DFTextField`, `DFSecureField`, `DFTextArea` | [[Text-Fields-and-Inputs]] |
| Controls | `DFToggle`, `DFSlider`, `DFPicker`, `DFDatePicker`, `DFQuantityStepper`, `DFRadioPickerView`, `DFCheckbox`, `DFCalendarView` | [[Controls]] |
| Forms | `DFValidatedTextField` (plus `DFFormState` and the five validators) | [[Forms-and-Validation]] |
| Layout | `DFCard`, `DFEntityRow`, `DFEntityCard`, `DFGrid`, `DFCarousel`, `DFPriceSummaryView`, `.dfBottomBar` | [[Layout]], [[Chips-Ratings-and-Prices]] |
| Lists and data | `DFList`, `DFListRow`, `DFTable`, `DFDataTable`, `DFDataGrid` | [[Lists-Tables-and-Data]], [[Data-Tables]] |
| Navigation | `DFSidebar`, `DFTabBar`, `.dfNavigationBar` | [[Navigation]] |
| Loading and empty | `DFSkeleton`, `DFProgressBar`, `DFEmptyState`, `DFBanner` | [[Loading-States]], [[Empty-States-and-Banners]] |
| Overlays | `.dfModal`, `.dfFullscreenModal`, `.dfSheet`, `.dfPopover`, `.dfTooltip`, `.dfCommandPalette`, `.dfImageGallery` | [[Overlays-and-Feedback]] |
| Feedback | `.dfAlert`, `.dfToast` with `DFToastQueue` | [[Alerts-and-Toasts]] |
| Popups | `.dfPopup`, `DFPopupCard` | [[Popups]] |

The four popup building blocks (`DFPopupHost`, `DFPopupHeader`, `DFPopupActions`, `DFPopupIconBadge`) are public views but are counted as supporting pieces, not components. See [[Popups]].

---

## Theme System Summary

`DFTheme` is a value type in the environment under `\.dfTheme`. It has eight token namespaces:

| Namespace | What it controls |
|---|---|
| `colors` | 18 color tokens (primary, surface, textPrimary, border, success, warning, destructive, and so on) |
| `typography` | 8 type scales |
| `spacing` | 6 steps: `xs` 4, `sm` 8, `md` 12, `lg` 16, `xl` 24, `xxl` 32 (pt) |
| `radius` | 5 corner-radius tokens |
| `shadows` | 4 shadow levels |
| `animation` | 4 animation tokens |
| `components` | 26 per-component token structs (for example `theme.components.button`), every field optional |
| `materials` | Material tokens, including `preferLiquidGlass` |

```swift
struct Themed: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.colors.primary = .teal
        return ContentView().dfTheme(theme)
    }
}
```

See [[Theming]] for every token and [[Theme-Presets]] for the five presets.

---

## Style System Summary

There are 33 style protocols with 97 built-in styles between them, and each style is applied with a `.df<Component>Style(_:)` modifier that propagates through the environment. Set a style on a container and every eligible descendant inherits it.

```swift
struct StyledSection: View {
    var body: some View {
        VStack {
            DFButton("Cancel") { }
            DFButton("Save") { }
        }
        .dfButtonStyle(.outlined)
    }
}
```

See [[Style-System]] for the protocols, environment keys and custom styles.

---

## DesignFoundation Pro

DesignFoundation Pro is a separate, private, commercial package built on this one: 30 blocks (plus 2 AI Chat components), 55 screens across 12 verticals, 18 navigation shells, 12 composition roots and 11 rich popups and toasts. It requires a license and DesignFoundation 1.7.1 or later; version 2.3.0 installs with `from: "2.3.0"`. See [[Advanced-Popups]] for the Pro popup APIs and the [Pro page](https://nerdsnipe-inc.github.io/design-foundation/pro/) for the full inventory and licensing.

---

## Platforms

| Platform | Minimum |
|---|---|
| iOS | 18.0 |
| macOS | 15.0 |
| visionOS | 2.0 |

`.glass` styles need iOS 26 / macOS 26 (see [[Liquid-Glass]]). See [[Cross-Platform]] for `DFPlatformContext` and the per-component platform branches.

---

## All pages

| Wiki Page | What it covers |
|---|---|
| [[Getting-Started]] | Installation and first app |
| [[Theming]] | `DFTheme` and its token namespaces |
| [[Theme-Presets]] | The five presets: Slate, Aurora, Copper, Sage, Garnet |
| [[Style-System]] | Style protocols, environment propagation, custom styles |
| [[Liquid-Glass]] | `.glass` styles and their availability |
| [[Cross-Platform]] | `DFPlatformContext`, `DFPlatformVariant` |
| [[Swift-6-Concurrency]] | `Sendable` and `@MainActor` in the package |
| [[Primitives]] | Overview of the primitive components |
| [[Buttons]] | `DFButton` |
| [[Text-and-Typography]] | `DFText` and the type scales |
| [[Icons]] | `DFIcon` |
| [[Badges]] | `DFBadge` |
| [[Avatars]] | `DFAvatar` |
| [[Dividers]] | `DFDivider` |
| [[Chips-Ratings-and-Prices]] | `DFChip`, `DFRatingView`, `DFPriceView`, `DFPriceSummaryView` |
| [[Content-and-Articles]] | Author, time tag, inline tag, metadata row, article row |
| [[Text-Fields-and-Inputs]] | `DFTextField`, `DFSecureField`, `DFTextArea` |
| [[Controls]] | Toggle, slider, picker, date picker, stepper, radio picker, checkbox, calendar |
| [[Forms-and-Validation]] | `DFFormState`, validators, `DFValidatedTextField` |
| [[Layout]] | `DFCard`, entity row/card, grid, carousel, bottom bar |
| [[Lists-Tables-and-Data]] | `DFList`, `DFListRow`, `DFTable` |
| [[Data-Tables]] | `DFDataTable`, `DFDataGrid` |
| [[Navigation]] | `DFSidebar`, `DFTabBar`, `.dfNavigationBar` |
| [[Loading-States]] | `DFSkeleton`, `DFProgressBar` |
| [[Empty-States-and-Banners]] | `DFEmptyState`, `DFBanner` |
| [[Overlays-and-Feedback]] | Modal, sheet, popover, tooltip, command palette, image gallery |
| [[Alerts-and-Toasts]] | `DFAlertConfiguration`, `DFToastQueue`, toast styles |
| [[Popups]] | `.dfPopup`, kinds, positions, styles, `DFPopupCard` |
| [[Advanced-Popups]] | Pro popup, scroll popup and queue APIs |
| [[Changelog]] | Release history |

The pages [[Cards]], [[Overlays]], [[Lists-and-Tables]] and [[Text-Fields]] are short redirects to the pages above.

---

## License

MIT (c) 2026 NerdSnipe Inc.
