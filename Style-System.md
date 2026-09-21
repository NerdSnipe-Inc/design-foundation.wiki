# Style System

Every styleable component in DesignFoundation delegates its appearance to a **style protocol**, in the spirit of SwiftUI's own `ButtonStyle`. There are **33 style protocols** and **97 built-in style structs**. You choose a style with a modifier (`.dfButtonStyle(.outlined)`), it flows down the view tree through the environment, and you can write your own by conforming to the protocol.

Related pages: [[Theming]] (tokens the styles read), [[Liquid-Glass]] (the `.glass` styles), [[Swift-6-Concurrency]] (why styles are `Sendable`).

---

## Overview

For a component `DFThing` with style protocol `DFThingStyle`, the package provides:

1. `DFThingStyleConfiguration`: the data a style needs (label/content, state flags, `theme`).
2. `protocol DFThingStyle`: one requirement, `makeBody(configuration:)`.
3. `AnyDFThingStyle`: a type-erased wrapper, created with `init<S: DFThingStyle & Sendable>(_ style: S)`.
4. `EnvironmentValues.dfThingStyle`, holding an `AnyDFThingStyle`.
5. `View.dfThingStyle(_:)`, generic over `S: DFThingStyle & Sendable`.
6. Static shorthands such as `.outlined` on `DFThingStyle where Self == DFOutlinedThingStyle`.

Real example, `DFButtonStyle` (`Sources/DesignFoundation/Primitives/Button/DFButtonStyle.swift`):

```swift
public protocol DFButtonStyle {
    associatedtype Body: View
    @ViewBuilder func makeBody(configuration: DFButtonStyleConfiguration) -> Body
}
```

`DFButtonStyleConfiguration` has `label: AnyView`, `isPressed: Bool`, `isDisabled: Bool`, `role: DFButtonRole?` and `theme: DFTheme`. Configurations that hold `AnyView` are **not** `Sendable`; those that hold only plain values (for example `DFBadgeStyleConfiguration`, `DFToastStyleConfiguration`, `DFTextViewStyleConfiguration`) are.

---

## Choosing a Style

```swift
struct Choosing: View {
    var body: some View {
        VStack {
            DFButton("Save") { }
            DFButton("Cancel") { }
                .dfButtonStyle(.outlined)      // one button
        }
        .dfCardStyle(.filled)                  // all cards below
    }
}
```

`DFButton` also accepts a style at init (`DFButton("Open", style: .outlined) { }`), and a native `Button` can be branded with `.buttonStyle(.df(_:role:))`, which keeps icons and custom labels. See [[Buttons]].

### Style cascade

Styles live in the environment, so the nearest ancestor wins and a modifier on a container applies to every matching descendant:

```swift
struct Cascade: View {
    var body: some View {
        VStack {
            DFButton("Outlined (from container)") { }
            DFButton("Ghost (override)") { }
                .dfButtonStyle(.ghost)
        }
        .dfButtonStyle(.outlined)
    }
}
```

---

## Style Protocols and Built-in Styles

Shorthand names are static properties on the protocol (`.filled`, `.outlined`, ...). Defaults are what you get when no modifier is applied. Styles marked *glass* are `@available(iOS 26, macOS 26, *)`; see [[Liquid-Glass]].

| Protocol | Modifier | Built-in styles (shorthand) | Default |
|---|---|---|---|
| `DFAvatarStyle` | `.dfAvatarStyle` | `.circle` `.rounded` `.ring` `.glass` | `DFCircleAvatarStyle` |
| `DFBadgeStyle` | `.dfBadgeStyle` | `.filled` `.tinted` `.outlined` `.glass` | `DFFilledBadgeStyle` |
| `DFBannerStyle` | `.dfBannerStyle` | `.standard` | `DFStandardBannerStyle` |
| `DFButtonStyle` | `.dfButtonStyle` | `.filled` `.outlined` `.ghost` `.tinted` `.glass` | `DFFilledButtonStyle` |
| `DFCalendarViewStyle` | `.dfCalendarViewStyle` | `.standard` | `DFStandardCalendarViewStyle` |
| `DFCardStyle` | `.dfCardStyle` | `.elevated` `.outlined` `.filled` `.glass` | `DFElevatedCardStyle` |
| `DFCheckboxStyle` | `.dfCheckboxStyle` | `.default` | `DFDefaultCheckboxStyle` |
| `DFChipStyle` | `.dfChipStyle` | `.filled` `.tinted` `.outlined` | `DFFilledChipStyle` |
| `DFCommandPaletteStyle` | `.dfCommandPaletteStyle` | `.standard` | `DFStandardCommandPaletteStyle` |
| `DFDatePickerStyle` | `.dfDatePickerStyle` | `.compact` `.graphical` `.wheel` `.glass` | `DFCompactDatePickerStyle` |
| `DFDividerStyle` | `.dfDividerStyle` | `.standard` `.thick` `.subtle` | `DFStandardDividerStyle` |
| `DFEmptyStateStyle` | `.dfEmptyStateStyle` | `.standard` | `DFStandardEmptyStateStyle` |
| `DFIconStyle` | `.dfIconStyle` | `.standard` `.tinted` `.secondary` | `DFStandardIconStyle` |
| `DFModalStyle` | `.dfModalStyle` | `.standard`; `DFGlassModalStyle()` (no shorthand) | `DFStandardModalStyle` |
| `DFNavigationBarStyle` | `.dfNavigationBarStyle` | `.standard` `.transparent` `.glass` | `DFStandardNavigationBarStyle` |
| `DFPickerStyle` | `.dfPickerStyle` | `.segmented` `.menu` `.wheel` `.glass` | `DFMenuPickerStyle` |
| `DFPopoverStyle` | `.dfPopoverStyle` | `.arrow` `.compact` `.glass` | `DFArrowPopoverStyle` |
| `DFPopupStyle` | `.dfPopupStyle` | `.standard` `.frosted` `.accent` `.gradient` `.inverse` `.outlined` `.tinted` `.glass` | `DFStandardPopupStyle` |
| `DFPriceViewStyle` | `.dfPriceViewStyle` | `.standard` `.compact` | `DFStandardPriceViewStyle` |
| `DFProgressBarStyle` | `.dfProgressBarStyle` | `.default` | `DFDefaultProgressBarStyle` |
| `DFQuantityStepperStyle` | `.dfQuantityStepperStyle` | `.bordered` `.compact` | `DFBorderedQuantityStepperStyle` |
| `DFRatingViewStyle` | `.dfRatingViewStyle` | `.stars` `.numeric` | `DFStarsRatingStyle` |
| `DFSecureFieldStyle` | `.dfSecureFieldStyle` | `.outlined` `.filled` `.glass` | `DFOutlinedSecureFieldStyle` |
| `DFSheetStyle` | `.dfSheetStyle` | `.standard` `.compact` `.glass` | `DFStandardSheetStyle` |
| `DFSidebarStyle` | `.dfSidebarStyle` | `.standard` `.plain` `.glass` | `DFStandardSidebarStyle` |
| `DFSkeletonStyle` | `.dfSkeletonStyle` | `.default` | `DFDefaultSkeletonStyle` |
| `DFSliderStyle` | `.dfSliderStyle` | `.standard` `.labeled` `.glass` | `DFStandardSliderStyle` |
| `DFTabBarStyle` | `.dfTabBarStyle` | `.standard` `.minimal` `.glass` | `DFStandardTabBarStyle` |
| `DFTextFieldStyle` | `.dfTextFieldStyle` | `.outlined` `.filled` `.glass` | `DFOutlinedTextFieldStyle` |
| `DFTextViewStyle` | `.dfTextViewStyle` | `.standard` `.secondary` `.muted` | `DFStandardTextViewStyle` |
| `DFToastStyle` | `.dfToastStyle` | `.default` `.tinted` `.filled` `.inverse` `.frosted` `.banner` `.compact` `.glass` | `DFDefaultToastStyle` |
| `DFToggleStyle` | `.dfToggleStyle` | `.switch` `.checkbox` `.glass` | `DFSwitchToggleStyle` |
| `DFTooltipStyle` | `.dfTooltipStyle` | `.bubble` `.glass` | `DFBubbleTooltipStyle` |

That is 33 protocols, 97 built-in style structs, 96 shorthands (`DFGlassModalStyle` has none). The 35 public environment keys are the 33 `df…Style` keys above plus `\.dfTheme` and `\.dfPlatformContext`. The `dfPopupStyle` and `dfToastStyle` styles are covered in [[Popups]] and [[Alerts-and-Toasts]].

Two protocols are constrained differently: `DFTextViewStyle` itself refines `Sendable` (its configuration is `Sendable` too), and twelve protocols (`DFSidebarStyle`, `DFCalendarViewStyle`, `DFProgressBarStyle`, `DFEmptyStateStyle`, `DFBannerStyle`, `DFRatingViewStyle`, `DFChipStyle`, `DFDatePickerStyle`, `DFSliderStyle`, `DFQuantityStepperStyle`, `DFToggleStyle`, `DFSecureFieldStyle`) mark their `makeBody` requirement `@MainActor`; `DFTabBarStyle` is `@MainActor` as a whole. In practice your view code is already on the main actor.

---

## Writing Custom Styles

A custom style is a `Sendable` struct that implements `makeBody(configuration:)`. Read colors, radii and spacing from `configuration.theme`, so the style follows the active theme and preset.

### Custom card

`DFCardStyleConfiguration`: `content: AnyView`, `isPressed`, `isDisabled`, `isInteractive`, `theme`.

```swift
struct DashedCardStyle: DFCardStyle, Sendable {
    func makeBody(configuration: DFCardStyleConfiguration) -> some View {
        let theme = configuration.theme
        let radius = theme.components.card.cornerRadius ?? theme.radius.lg
        let padding = theme.components.card.padding ?? theme.spacing.lg

        return configuration.content
            .padding(padding)
            .background(theme.colors.surface, in: RoundedRectangle(cornerRadius: radius))
            .overlay(
                RoundedRectangle(cornerRadius: radius)
                    .strokeBorder(theme.colors.primary, style: StrokeStyle(lineWidth: 1.5, dash: [6, 4]))
            )
            .opacity(configuration.isDisabled ? 0.5 : 1)
    }
}

struct DashedCardDemo: View {
    var body: some View {
        DFCard { Text("Dashed") }
            .dfCardStyle(DashedCardStyle())
    }
}
```

### Custom button

```swift
struct GlowButtonStyle: DFButtonStyle, Sendable {
    func makeBody(configuration: DFButtonStyleConfiguration) -> some View {
        let theme = configuration.theme
        let color = configuration.role == .destructive ? theme.colors.destructive : theme.colors.primary

        return configuration.label
            .font(theme.typography.label.font)
            .foregroundStyle(.white)
            .padding(.horizontal, theme.spacing.lg)
            .padding(.vertical, theme.spacing.md)
            .background(color, in: RoundedRectangle(cornerRadius: theme.radius.md))
            .shadow(color: color.opacity(0.6), radius: configuration.isPressed ? 4 : 10)
            .scaleEffect(configuration.isPressed ? 0.97 : 1)
            .opacity(configuration.isDisabled ? 0.5 : 1)
    }
}

struct GlowButtonDemo: View {
    var body: some View {
        VStack {
            DFButton("Glow", style: GlowButtonStyle()) { }
            DFButton("Everywhere") { }
        }
        .dfButtonStyle(GlowButtonStyle())
    }
}
```

### Custom text field

`DFTextFieldStyleConfiguration`: `label`, `placeholder`, `fieldContent: AnyView` (the real, already-bound field), `leadingContent`, `trailingContent` (both `AnyView?`), `isFocused`, `isDisabled`, `validationState: DFValidationState`, `theme`.

```swift
struct UnderlineFieldStyle: DFTextFieldStyle, Sendable {
    func makeBody(configuration: DFTextFieldStyleConfiguration) -> some View {
        let theme = configuration.theme

        return VStack(alignment: .leading, spacing: theme.spacing.xs) {
            Text(configuration.label)
                .font(theme.typography.caption.font)
                .foregroundStyle(theme.colors.textSecondary)
            HStack {
                configuration.leadingContent
                configuration.fieldContent
                configuration.trailingContent
            }
            Rectangle()
                .fill(configuration.isFocused ? theme.colors.primary : theme.colors.border)
                .frame(height: configuration.isFocused ? 2 : 1)
        }
        .opacity(configuration.isDisabled ? 0.5 : 1)
    }
}

struct UnderlineFieldDemo: View {
    @State private var email = ""

    var body: some View {
        DFTextField("Email", text: $email)
            .dfTextFieldStyle(UnderlineFieldStyle())
    }
}
```

### Custom toast

`DFToastStyleConfiguration` is `Sendable` and holds `message: DFToastMessage`, `theme` and `dismiss`, plus `performAction()`. `DFToastStyle` adds a `layout` property (`.floating` by default, or `.flush`).

```swift
struct PlainToastStyle: DFToastStyle, Sendable {
    func makeBody(configuration: DFToastStyleConfiguration) -> some View {
        let theme = configuration.theme

        return Text(configuration.message.text)
            .font(theme.typography.label.font)
            .foregroundStyle(theme.colors.textPrimary)
            .padding(theme.spacing.md)
            .background(theme.colors.surfaceElevated, in: RoundedRectangle(cornerRadius: theme.radius.md))
    }
}

struct PlainToastDemo: View {
    var body: some View {
        Text("Root")
            .dfToast()
            .dfToastStyle(PlainToastStyle())
    }
}
```

### Wrapping a built-in style

Because built-ins are public structs, a custom style can delegate to one and decorate the result:

```swift
struct FilledWithBorder: DFButtonStyle, Sendable {
    func makeBody(configuration: DFButtonStyleConfiguration) -> some View {
        DFFilledButtonStyle()
            .makeBody(configuration: configuration)
            .overlay(
                RoundedRectangle(cornerRadius: configuration.theme.radius.md)
                    .stroke(configuration.theme.colors.border, lineWidth: 1)
            )
    }
}
```

### Sendable requirement

The modifiers and `AnyDF…Style` initializers are generic over `S: DF…Style & Sendable`. A style with only value-type stored properties is implicitly `Sendable` if you declare it (`struct X: DFButtonStyle, Sendable`). A style that stores a non-`Sendable` reference will not compile at the modifier call. The `AnyDF…Style` wrappers themselves are `@unchecked Sendable` (they capture a `Sendable` style and never mutate it).

---

## Static Shorthands for Your Own Styles

To get `.glow` next to `.filled`, add a constrained extension:

```swift
struct GlowButtonStyle: DFButtonStyle, Sendable {
    func makeBody(configuration: DFButtonStyleConfiguration) -> some View {
        DFFilledButtonStyle().makeBody(configuration: configuration)
            .shadow(color: configuration.theme.colors.primary.opacity(0.6), radius: 10)
    }
}

extension DFButtonStyle where Self == GlowButtonStyle {
    static var glow: GlowButtonStyle { GlowButtonStyle() }
}

struct GlowShorthandDemo: View {
    var body: some View {
        DFButton("Glow") { }
            .dfButtonStyle(.glow)
    }
}
```

For a parameterized style use a static function instead of a var.

---

## Reading a Style from the Environment

The environment holds the type-erased wrapper, for example `\.dfButtonStyle` is an `AnyDFButtonStyle`. Reading it is only needed when you build your own component that should honor the same style:

```swift
struct MyPill: View {
    @Environment(\.dfButtonStyle) private var style
    @Environment(\.dfTheme) private var theme

    var body: some View {
        style.makeBody(configuration: DFButtonStyleConfiguration(
            label: AnyView(Text("Pill")),
            isPressed: false,
            isDisabled: false,
            role: nil,
            theme: theme
        ))
    }
}
```

The configuration types have public initializers for exactly this purpose.
