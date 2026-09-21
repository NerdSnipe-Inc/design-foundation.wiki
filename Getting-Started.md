# Getting Started

DesignFoundation is a token-based SwiftUI design system. One `DFTheme` value lives in the SwiftUI environment, every component beneath it reads from that theme, and a brand update becomes a single-line change. This page covers installing the package, applying a theme, writing a first view, and (at the end) adding DesignFoundation Pro.

**Related pages:** [[Home]] · [[Theming]] · [[Theme-Presets]] · [[Style-System]] · [[Cross-Platform]]

---

## Requirements

Taken from `Package.swift`:

| Requirement | Minimum |
|---|---|
| swift-tools-version | 6.0 |
| iOS | 18.0 |
| macOS | 15.0 |
| visionOS | 2.0 |
| Xcode | 16 (the 1.7.1 release fixed building on the Xcode 16 toolchain; use 1.7.1 or later) |

The library target is built with `.enableExperimentalFeature("StrictConcurrency")`. See [[Swift-6-Concurrency]].

The `.glass` styles are annotated `@available(iOS 26, macOS 26, *)`; everything else works on the minimums above. See [[Liquid-Glass]].

---

## Installation

### Xcode

1. **File > Add Package Dependencies...**
2. Paste `https://github.com/NerdSnipe-Inc/design-foundation`.
3. Dependency rule **Up to Next Major Version**, starting from `1.7.1`.
4. Add the **DesignFoundation** product to your app target.

### Package.swift

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "MyApp",
    platforms: [
        .iOS(.v18),
        .macOS(.v15),
        .visionOS(.v2),
    ],
    dependencies: [
        .package(
            url: "https://github.com/NerdSnipe-Inc/design-foundation",
            from: "1.7.1"
        ),
    ],
    targets: [
        .target(
            name: "MyApp",
            dependencies: [
                .product(name: "DesignFoundation", package: "design-foundation")
            ]
        ),
    ]
)
```

Then `import DesignFoundation` in any file that uses it.

---

## Apply a theme at the scene root

`.dfThemePreset(_:)` picks the light or dark variant of a `DFThemePreset` from the environment color scheme and calls `.dfTheme(_:)`. Five presets ship: `.slate`, `.aurora`, `.copper`, `.sage` and `.garnet` (ten themes: each has a light and a dark variant). Palettes are in [[Theme-Presets]].

```swift
import SwiftUI
import DesignFoundation

struct RootView: View {
    var body: some View {
        Text("Hello")
    }
}

@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            RootView()
                .dfThemePreset(.slate)
        }
    }
}
```

To set one explicit theme instead of a light/dark pair, use `.dfTheme(_:)`:

```swift
struct ExplicitThemeExample: View {
    var body: some View {
        Text("Hello").dfTheme(.slateLight)
    }
}
```

To change a single token, copy a theme, mutate it, and apply it:

```swift
struct TokenTweakExample: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.colors.primary = .teal
        theme.components.button = DFButtonTokens(cornerRadius: 4)
        return Text("Hello").dfTheme(theme)
    }
}
```

`DFTheme` has eight token namespaces: `colors`, `typography`, `spacing`, `radius`, `shadows`, `animation`, `components` and `materials`. See [[Theming]].

---

## A first screen

```swift
struct SignInView: View {
    @State private var email = ""
    @State private var password = ""

    var body: some View {
        DFCard {
            VStack(alignment: .leading, spacing: 12) {
                DFText("Sign in", scale: .headline)
                DFTextField("Email", text: $email, placeholder: "you@example.com")
                DFSecureField("Password", text: $password)
                DFButton("Sign in") {
                    DFToastQueue.shared.show(text: "Welcome back", severity: .success)
                }
                DFButton("Cancel", style: .outlined) { }
            }
        }
        .padding()
        .dfToast()
    }
}
```

`DFCard`, `DFText(_:scale:)`, `DFTextField`, `DFSecureField` and `DFButton` are covered in [[Layout]], [[Text-and-Typography]], [[Text-Fields-and-Inputs]] and [[Buttons]]. Toasts are shown through `DFToastQueue.shared` and rendered by `.dfToast()`, which you normally apply once near the root ([[Alerts-and-Toasts]]).

---

## Reading tokens in your own views

```swift
struct Banner: View {
    @Environment(\.dfTheme) private var theme

    var body: some View {
        Text("Tokens in custom views")
            .foregroundStyle(theme.colors.textPrimary)
            .padding(theme.spacing.md)
            .background(theme.colors.surface, in: RoundedRectangle(cornerRadius: theme.radius.md))
    }
}
```

`theme.spacing` has `xs` 4, `sm` 8, `md` 12, `lg` 16, `xl` 24 and `xxl` 32; `theme.radius` has `sm`, `md`, `lg`, `full`. The complete list of tokens and defaults is in [[Theming]].

---

## Previewing light and dark

```swift
#Preview("Light") {
    Text("Hello").dfThemePreset(.aurora)
}

#Preview("Dark") {
    Text("Hello")
        .dfThemePreset(.aurora)
        .preferredColorScheme(.dark)
}
```

`.preferredColorScheme` is applied after `.dfThemePreset`, because the preset reads the color scheme from the environment it is placed in.

---

## Adding DesignFoundation Pro

DesignFoundationPro (blocks, screens, navigation shells and a rich popup and toast suite) is a separate, private, commercial package. DesignFoundation itself stays free (MIT). Pro requires a license: your GitHub account or organization is granted access to the repository, and SwiftPM can only resolve the package from an account with that access. See the [Pro page](https://nerdsnipe-inc.github.io/design-foundation/pro/) for licensing.

Pro 2.3.0 requires DesignFoundation 1.7.1 or later, which it pulls in as a dependency. Add it (the package identity is `DesignFoundationPro`):

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "MyApp",
    platforms: [.iOS(.v18), .macOS(.v15), .visionOS(.v2)],
    dependencies: [
        .package(url: "https://github.com/NerdSnipe-Inc/DesignFoundationPro", from: "2.3.0"),
    ],
    targets: [
        .target(
            name: "MyApp",
            dependencies: [
                .product(name: "DesignFoundationPro", package: "DesignFoundationPro"),
            ]
        ),
    ]
)
```

`import DesignFoundationPro` re-exports DesignFoundation, so one import gives you both. Pro ships 30 blocks (plus 2 AI Chat components), 55 screens across 12 verticals, 18 navigation shells and 12 composition roots:

```swift
import SwiftUI
import DesignFoundationPro

struct ProQuickStart: View {
    var body: some View {
        DFCRMRootView()
    }
}
```

Pro's popup layer is described in [[Advanced-Popups]].

---

## Next steps

- [[Theming]] and [[Theme-Presets]]: tokens, presets, custom themes
- [[Style-System]]: styling and restyling components
- [[Buttons]], [[Controls]], [[Forms-and-Validation]], [[Navigation]], [[Popups]]: component pages
