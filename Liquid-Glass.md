# Liquid Glass

DesignFoundation ships **19 `DFGlass*Style` structs**, one per glass-capable component. Each is a normal style: you opt in with the component's style modifier (`.dfCardStyle(.glass)`, `.dfButtonStyle(.glass)`, ...), and nothing turns glass on by itself.

> **You must gate glass styles yourself.** Every one of the 19 structs is annotated `@available(iOS 26, macOS 26, *)`. There is no automatic fallback to a non-glass style on older systems: referencing `.glass` from code that deploys to iOS 18 / macOS 15 does not compile unless it is inside an `if #available(iOS 26, macOS 26, *)` check (or a function carrying the same attribute). The package's deployment floor is iOS 18, macOS 15, visionOS 2.

**Related pages:** [[Theming]] · [[Style-System]] · [[Cross-Platform]] · [[Popups]] · [[Alerts-and-Toasts]]

---

## Availability

Each glass style carries exactly this attribute (`grep -rn "@available" Sources` shows no other form):

```text
@available(iOS 26, macOS 26, *)
```

The `*` leaves visionOS unconstrained, so the styles compile on visionOS 2. What they draw there is the same material fill as below; the package does not call the Liquid Glass API on visionOS 2.

Gate the call site:

```swift
struct GlassOrStandardCard: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            DFCard { Text("Glass card") }
                .dfCardStyle(.glass)
        } else {
            DFCard { Text("Standard card") }
        }
    }
}
```

A whole subtree can be glass-styled once at its root, as long as the root is gated:

```swift
struct AppContent: View { var body: some View { Text("App") } }

struct GlassShell: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            AppContent()
                .dfButtonStyle(.glass)
                .dfCardStyle(.glass)
                .dfSidebarStyle(.glass)
                .dfTabBarStyle(.glass)
        } else {
            AppContent()
        }
    }
}
```

---

## The 19 glass styles

Eighteen have a `.glass` shorthand (`static var glass` in a `where Self == ...` extension). `DFGlassModalStyle` has no shorthand; construct it directly.

| Component | Style struct | Modifier | Surface when `preferLiquidGlass` is true |
|---|---|---|---|
| `DFButton` | `DFGlassButtonStyle` | `.dfButtonStyle(.glass)` | `theme.materials.elevatedMaterial` + 0.5 pt white 20 % stroke |
| `DFBadge` | `DFGlassBadgeStyle` | `.dfBadgeStyle(.glass)` | `theme.materials.surfaceMaterial` |
| `DFAvatar` | `DFGlassAvatarStyle` | `.dfAvatarStyle(.glass)` | `theme.materials.surfaceMaterial` |
| `DFCard` | `DFGlassCardStyle` | `.dfCardStyle(.glass)` | `theme.materials.surfaceMaterial` + white 20 % stroke |
| `DFTextField` | `DFGlassTextFieldStyle` | `.dfTextFieldStyle(.glass)` | `surfaceMaterial` |
| `DFSecureField` | `DFGlassSecureFieldStyle` | `.dfSecureFieldStyle(.glass)` | `surfaceMaterial` |
| `DFPicker` | `DFGlassPickerStyle` | `.dfPickerStyle(.glass)` | `surfaceMaterial` |
| `DFDatePicker` | `DFGlassDatePickerStyle` | `.dfDatePickerStyle(.glass)` | `surfaceMaterial` |
| `DFSlider` | `DFGlassSliderStyle` | `.dfSliderStyle(.glass)` | `surfaceMaterial` |
| `DFToggle` | `DFGlassToggleStyle` | `.dfToggleStyle(.glass)` | `surfaceMaterial` |
| `DFSidebar` | `DFGlassSidebarStyle` | `.dfSidebarStyle(.glass)` | clear sidebar background; selected row filled with `elevatedMaterial` |
| `DFTabBar` | `DFGlassTabBarStyle` | `.dfTabBarStyle(.glass)` | `elevatedMaterial` (this style is also `@MainActor`) |
| `.dfNavigationBar` | `DFGlassNavigationBarStyle` | `.dfNavigationBarStyle(.glass)` | `elevatedMaterial` |
| `.dfSheet` | `DFGlassSheetStyle` | `.dfSheetStyle(.glass)` | `surfaceMaterial` |
| `.dfPopover` | `DFGlassPopoverStyle` | `.dfPopoverStyle(.glass)` | `elevatedMaterial` + white 20 % stroke |
| `.dfTooltip` | `DFGlassTooltipStyle` | `.dfTooltipStyle(.glass)` | `elevatedMaterial` + white 20 % stroke |
| `.dfModal` | `DFGlassModalStyle` | none | hard-coded `.regularMaterial` (does not read the tokens) |
| `.dfPopup` | `DFGlassPopupStyle` | `.dfPopupStyle(.glass)` | real `glassEffect` (see below) |
| `.dfToast` | `DFGlassToastStyle` | `.dfToastStyle(.glass)` | real `glassEffect` (see below) |

Sources: each `DF*Style.swift` under `Sources/DesignFoundation/{Primitives,Inputs,Layouts,Navigation,Overlays,Supplementary}`.

Most of these are material-backed, not `glassEffect`-backed: they fill a shape with the token's `Material` (`.regularMaterial` / `.thickMaterial` by default). Only the popup and toast styles call the iOS 26 `glassEffect` API.

### Popups and toasts: real glass, gated by SDK

`DFGlassPopupStyle` and `DFGlassToastStyle` compile their `glassEffect` path only under `#if compiler(>=6.2)`, i.e. with the Xcode 26 SDK (`DFPopupStyle.swift`, `DFToastStyle.swift`, `DFPopupSupport.swift`, `DFToastBody.swift`). With an older toolchain (Xcode 16 / Swift 6.0, which this package supports) these two styles draw the **frosted** look instead. This was the 1.7.1 fix; see [[Changelog]]. On an Xcode 26 build, the glass path runs when the OS is 26+ and `preferLiquidGlass` is true; the popup glass is tinted with `theme.colors.primary.opacity(0.06)`, the toast glass with the severity color.

```swift
struct GlassPopupExample: View {
    @State private var show = false

    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            Button("Show") { show = true }
                .dfPopup(isPresented: $show) { Text("Hello") }
                .dfPopupStyle(.glass)
        } else {
            Button("Show") { show = true }
                .dfPopup(isPresented: $show) { Text("Hello") }
        }
    }
}
```

---

## `DFMaterialTokens` and opting out

`theme.materials` is a `DFMaterialTokens` (`Core/Theme/DFMaterialTokens.swift`). The type itself is **not** availability-gated, so `DFTheme` can hold it on iOS 18.

| Field | Default | Read by |
|---|---|---|
| `surfaceMaterial: Material` | `.regularMaterial` | Card, Sheet, Badge, Avatar, text/secure fields, Picker, DatePicker, Slider, Toggle glass styles |
| `elevatedMaterial: Material` | `.thickMaterial` | Button, TabBar, NavigationBar, Popover, Tooltip, Sidebar (selected row) glass styles |
| `preferLiquidGlass: Bool` | `true` | every glass style except `DFGlassModalStyle` |

No preset overrides `materials`, so every preset starts from these defaults. Set `preferLiquidGlass = false` and each glass style stays applied but swaps its material for non-glass color tokens (the sidebar, for instance, uses `theme.colors.surface`); the popup and toast glass styles fall back to the frosted look:

```swift
struct NoGlassTheme: View {
    struct AppContent: View { var body: some View { Text("App") } }
    var body: some View {
        var theme = DFTheme.slateLight
        theme.materials.preferLiquidGlass = false

        return AppContent().dfTheme(theme)
    }
}
```

Choose different materials:

```swift
struct ThinGlassTheme: View {
    struct AppContent: View { var body: some View { Text("App") } }
    var body: some View {
        var theme = DFTheme.auroraLight
        theme.materials = DFMaterialTokens(
            surfaceMaterial: .thinMaterial,
            elevatedMaterial: .regularMaterial,
            preferLiquidGlass: true
        )
        return AppContent().dfTheme(theme)
    }
}
```

---

## `DFPlatformContext.isLiquidGlassAvailable`

`DFPlatformContext` (see [[Cross-Platform]]) has a `Bool` field `isLiquidGlassAvailable`. It is set to `true` when `#available(iOS 26, macOS 26, *)` holds and injected by `.dfTheme()` / `.dfThemePreset()`. It is informational: no component in the package reads it to choose a style, so it does not implement a fallback. Read it from the environment if you want to branch on it yourself:

```swift
struct GlassStatus: View {
    @Environment(\.dfPlatformContext) private var platform

    var body: some View {
        Text(platform.isLiquidGlassAvailable ? "OS supports glass" : "No glass on this OS")
    }
}
```

---

## Writing your own glass style

Follow the built-ins: a `Sendable` struct conforming to the component's style protocol, gated with the same attribute, reading `configuration.theme`:

```swift
@available(iOS 26, macOS 26, *)
struct SoftGlassCardStyle: DFCardStyle, Sendable {
    func makeBody(configuration: DFCardStyleConfiguration) -> some View {
        let theme = configuration.theme
        let radius = theme.components.card.cornerRadius ?? theme.radius.lg

        return configuration.content
            .padding(theme.components.card.padding ?? theme.spacing.lg)
            .background(
                RoundedRectangle(cornerRadius: radius)
                    .fill(theme.materials.elevatedMaterial)
            )
            .overlay(
                RoundedRectangle(cornerRadius: radius)
                    .stroke(theme.colors.border, lineWidth: 0.5)
            )
    }
}

@available(iOS 26, macOS 26, *)
struct SoftGlassCardDemo: View {
    var body: some View {
        DFCard { Text("Custom glass") }
            .dfCardStyle(SoftGlassCardStyle())
    }
}
```

`.dfCardStyle(_:)` takes any `DFCardStyle & Sendable`. See [[Style-System]] for the protocol pattern.
