# DFAvatar

`DFAvatar` shows a person or entity as initials or an image, with an optional presence dot.

```swift
import DesignFoundation
```

## Initializers

`Sources/DesignFoundation/Primitives/Avatar/DFAvatar.swift`:

```text
DFAvatar(_ initials: String, size: CGFloat = 40, presence: DFAvatarPresence = .none, accessibilityName: String? = nil)
DFAvatar(image: Image, size: CGFloat = 40, presence: DFAvatarPresence = .none, accessibilityName: String? = nil)
```

There is no `name:` label and no URL-loading initializer — load remote images yourself (for example with `AsyncImage`) and pass the resulting `Image`. Initials are trimmed to their first two characters and uppercased. Images are drawn `resizable().scaledToFill()` and clipped to the avatar shape.

```swift
import SwiftUI
import DesignFoundation

struct AvatarBasics: View {
    var body: some View {
        HStack {
            DFAvatar("JL")
            DFAvatar("Jordan Lee", size: 56)          // shows "JO"
            DFAvatar(image: Image(systemName: "person.fill"), size: 48, accessibilityName: "Jordan Lee")
        }
    }
}
```

## Presence

`DFAvatarPresence` (`String` raw values, `CaseIterable`): `.none`, `.online`, `.away`, `.busy`. The dot is 25% of the avatar size, offset at the bottom trailing corner, and colored `success`, `warning` and `destructive` respectively, with a `colors.background` outline. The dot is drawn by the circle and rounded styles; the ring style does not draw presence.

```swift
import SwiftUI
import DesignFoundation

struct PresenceDemo: View {
    var body: some View {
        HStack {
            DFAvatar("AL", presence: .online)
            DFAvatar("BK", presence: .away)
            DFAvatar("CM", presence: .busy)
        }
    }
}
```

## Styles

Apply with `.dfAvatarStyle(_:)` (environment key `\.dfAvatarStyle`).

| Style | Static member | Type | Availability | Look |
|---|---|---|---|---|
| Circle (default) | `.circle` | `DFCircleAvatarStyle` | all | circular clip, presence dot |
| Rounded | `.rounded` | `DFRoundedAvatarStyle` | all | `radius.md` rounded-rectangle clip, presence dot |
| Ring | `.ring` | `DFRingAvatarStyle` | all | circular clip with a `primary` outline (width `components.avatar.borderWidth ?? 2`), no presence dot |
| Glass | `.glass` | `DFGlassAvatarStyle` | `@available(iOS 26, macOS 26, *)` | content inset 4 pt inside a material (or flat `surface` when `preferLiquidGlass` is `false`) disc; no presence dot |

Initials placeholders use a 15% `primary` fill with a `primary` label sized at 35% of the avatar size.

```swift
import SwiftUI
import DesignFoundation

struct AvatarStyles: View {
    var body: some View {
        HStack {
            DFAvatar("JL").dfAvatarStyle(.circle)
            DFAvatar("JL").dfAvatarStyle(.rounded)
            DFAvatar("JL").dfAvatarStyle(.ring)
            if #available(iOS 26, macOS 26, *) {
                DFAvatar("JL").dfAvatarStyle(.glass)
            }
        }
    }
}
```

## Token override

`DFAvatarTokens` has `defaultSize: CGFloat?` and `borderWidth: CGFloat?`. Note that when `defaultSize` is set, every built-in style uses it instead of the `size:` argument, so set it only for a uniform theme-wide size.

```swift
import SwiftUI
import DesignFoundation

struct ThickRing: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.avatar = DFAvatarTokens(borderWidth: 3)
        return DFAvatar("JL").dfAvatarStyle(.ring).dfTheme(theme)
    }
}
```

## Avatar stacks

There is no built-in stack; compose one with negative spacing:

```swift
import SwiftUI
import DesignFoundation

struct AvatarStack: View {
    let people = ["AL", "BK", "CM"]

    var body: some View {
        HStack(spacing: -10) {
            ForEach(people, id: \.self) { initials in
                DFAvatar(initials, size: 36).dfAvatarStyle(.ring)
            }
        }
    }
}
```

For avatar plus name, see `DFAuthorView` in [[Content-and-Articles]].

## Accessibility

The avatar is one image-trait element. Its label is `accessibilityName` when given, otherwise "Avatar" — pass `accessibilityName:` so VoiceOver announces who it is.

## Custom styles

Conform to `DFAvatarStyle & Sendable`; the configuration has `source: DFAvatarSource` (`.image(Image)` / `.initials(String)`), `size`, `presence` and `theme`.

```swift
import SwiftUI
import DesignFoundation

struct DFSquareAvatarStyle: DFAvatarStyle, Sendable {
    func makeBody(configuration: DFAvatarStyleConfiguration) -> some View {
        let size = configuration.size
        return Group {
            switch configuration.source {
            case .image(let image):
                image.resizable().scaledToFill()
            case .initials(let text):
                Text(text.prefix(2).uppercased())
                    .font(.system(size: size * 0.35, weight: .semibold))
                    .foregroundStyle(configuration.theme.colors.primary)
            }
        }
        .frame(width: size, height: size)
        .background(configuration.theme.colors.surface)
        .clipShape(RoundedRectangle(cornerRadius: 4))
    }
}

extension DFAvatarStyle where Self == DFSquareAvatarStyle {
    static var square: DFSquareAvatarStyle { DFSquareAvatarStyle() }
}

struct SquareAvatarDemo: View {
    var body: some View { DFAvatar("JL").dfAvatarStyle(.square) }
}
```

## Related Pages

- [[Primitives]] · [[Content-and-Articles]] · [[Lists-Tables-and-Data]] · [[Theming]] · [[Style-System]]
