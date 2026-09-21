# Text and Typography

`DFText` renders a string with one of the theme's eight typography scales and a `DFTextViewStyle` that picks the text color. It replaces `Text` + `.font()` + `.foregroundStyle()` chains with a single call.

```swift
import DesignFoundation
```

**See also:** [[Primitives]] for the component overview · [[Theming]] for the token reference.

---

## Initializer

`Sources/DesignFoundation/Primitives/Text/DFText.swift` declares one initializer:

```text
DFText(_ content: String, scale: DFTextScale = .body)
```

The parameter is `scale:` — there is no `style:`, `color:`, `weight:` or `alignment:` parameter. `DFText` also sets its accessibility label to the string content.

```swift
import SwiftUI
import DesignFoundation

struct Article: View {
    var body: some View {
        VStack(alignment: .leading) {
            DFText("Headline", scale: .headline)
            DFText("Body copy uses the default scale.")
            DFText("Published today", scale: .caption)
        }
    }
}
```

---

## The Eight Scales

`DFTextScale` (`String` raw values, `CaseIterable`, `Sendable`) has these cases, each resolving to the same-named `DFTextStyle` in `theme.typography` (`DFTypographyTokens`). Defaults are SwiftUI semantic text styles, so sizes adapt per platform and to Dynamic Type.

| Scale | Default font | Use |
|---|---|---|
| `.display` | `.largeTitle`, bold (line spacing 4, tracking -0.5) | full-screen heroes, onboarding headlines |
| `.title` | `.title2`, semibold (line spacing 2) | screen-level focal metrics, modal headers |
| `.headline` | `.headline`, semibold | section headers, emphasized KPIs |
| `.labelLarge` | `.callout`, semibold | card section headers, list group titles |
| `.body` (default) | `.body` (line spacing 2) | primary reading text |
| `.bodySmall` | `.callout` (line spacing 2) | supporting copy |
| `.label` | `.subheadline`, medium | dense row text, toolbar labels |
| `.caption` | `.caption` (line spacing 1) | metadata, timestamps |

`DFTextStyle` holds `font: Font`, `lineSpacing: CGFloat` and `tracking: CGFloat`. `DFTextScale.style(from:)` returns the style for a theme.

Override a scale in a custom theme:

```swift
import SwiftUI
import DesignFoundation

struct BrandedTypography: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.typography.headline = DFTextStyle(font: .title3.weight(.heavy), lineSpacing: 2, tracking: 0.2)
        return DFText("Custom headline", scale: .headline)
            .dfTheme(theme)
    }
}
```

---

## Built-in Text Styles

A `DFTextViewStyle` decides the color; the font, tracking and line spacing always come from the scale. Apply one with `.dfTextViewStyle(_:)` (environment key `\.dfTextViewStyle`).

| Style | Static member | Type | Color |
|---|---|---|---|
| Standard (default) | `.standard` | `DFStandardTextViewStyle` | `colors.textPrimary` |
| Secondary | `.secondary` | `DFSecondaryTextViewStyle` | `colors.textSecondary` |
| Muted | `.muted` | `DFMutedTextViewStyle` | `colors.textDisabled` |

When the environment is disabled (`.disabled(true)`), standard and secondary switch to `textDisabled`; muted stays `textDisabled` at 50% opacity.

```swift
import SwiftUI
import DesignFoundation

struct StyledText: View {
    var body: some View {
        VStack(alignment: .leading) {
            DFText("Primary", scale: .body)
            DFText("Supporting line", scale: .bodySmall)
                .dfTextViewStyle(.secondary)
            DFText("Tertiary hint", scale: .caption)
                .dfTextViewStyle(.muted)
        }
    }
}
```

`.dfTextViewStyle` applies to a whole subtree, so wrap a section in it to restyle every `DFText` inside.

---

## Custom Text Styles

Conform to `DFTextViewStyle` (which requires `Sendable`) and implement `makeBody(configuration:)`. `DFTextViewStyleConfiguration` has `content`, `scale`, `isDisabled` and `theme`.

```swift
import SwiftUI
import DesignFoundation

struct DFAccentTextViewStyle: DFTextViewStyle {
    func makeBody(configuration: DFTextViewStyleConfiguration) -> some View {
        let style = configuration.scale.style(from: configuration.theme)
        return Text(configuration.content)
            .font(style.font)
            .foregroundStyle(configuration.theme.colors.accent)
    }
}

extension DFTextViewStyle where Self == DFAccentTextViewStyle {
    static var accent: DFAccentTextViewStyle { DFAccentTextViewStyle() }
}

struct AccentDemo: View {
    var body: some View {
        DFText("Accent", scale: .title)
            .dfTextViewStyle(.accent)
    }
}
```

`AnyDFTextViewStyle` is the erased wrapper stored in the environment. See [[Style-System]].

---

## Accessibility

- `DFText` uses `Font` values backed by SwiftUI text styles, so text scales with Dynamic Type.
- The accessibility label is the string content.

---

## Related Pages

- [[Primitives]] · [[Theming]] · [[Style-System]] · [[Content-and-Articles]]
