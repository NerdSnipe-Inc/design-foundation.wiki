# Empty States and Banners

Two supplementary components for communicating state inline: `DFEmptyState` (nothing to show yet) and `DFBanner` (a full-width, persistent message). Neither is an overlay. For floating toasts and alerts see [[Alerts-and-Toasts]]; for loading placeholders see [[Loading-States]].

```swift
import DesignFoundation
```

---

## DFEmptyState

```text
DFEmptyState(
    icon: String,                       // SF Symbol name
    title: String,
    message: String? = nil,
    actionTitle: String? = nil,
    onAction: (@MainActor @Sendable () -> Void)? = nil,
    secondaryActionTitle: String? = nil,
    onSecondaryAction: (@MainActor @Sendable () -> Void)? = nil
)
```

`icon` and `title` are required; everything else is optional. The standard style draws the icon at twice the theme's default icon size (secondary tint), a headline title, and a secondary-styled message, centred with `theme.spacing.xxl` padding. The primary button appears only when both `actionTitle` and `onAction` are set; the ghost-styled secondary button appears only below a primary button, when both secondary parameters are set. That second action is what covers permission-prompt-shaped two-choice screens; there is no separate permission-prompt component.

```swift
struct EmptyStateExamples: View {
    var body: some View {
        VStack {
            DFEmptyState(icon: "tray", title: "No results")

            DFEmptyState(
                icon: "person.crop.circle.badge.questionmark",
                title: "No contacts found",
                message: "Try a different search or filter.",
                actionTitle: "Clear filters",
                onAction: { }
            )

            DFEmptyState(
                icon: "bell.badge",
                title: "Enable notifications",
                message: "Get notified about new messages.",
                actionTitle: "Allow",
                onAction: { },
                secondaryActionTitle: "Not Now",
                onSecondaryAction: { }
            )
        }
    }
}
```

One built-in style ships, `DFStandardEmptyStateStyle` (`.standard`, default), set with `.dfEmptyStateStyle(_:)`. A custom `DFEmptyStateStyle` is `@MainActor` and receives a `DFEmptyStateStyleConfiguration` (`icon`, `title`, `message`, `actionTitle`, `onAction`, `secondaryActionTitle`, `onSecondaryAction`, `theme`). There is no component-token struct.

`DFDataTable` and `DFDataGrid` accept an `emptyContent` closure; `DFEmptyState` fits there ([[Data-Tables]]).

---

## DFBanner

A plain value-driven view. Place it directly in your hierarchy, for example `if showBanner { DFBanner(...) }` at the top of a `VStack`. It is not built on `DFToastQueue`.

```text
DFBanner(
    icon: String? = nil,
    message: String,
    severity: DFToastSeverity = .info,    // .info, .success, .warning, .error
    actionTitle: String? = nil,
    onAction: (@MainActor @Sendable () -> Void)? = nil,
    isDismissible: Bool = false,
    onDismiss: (@MainActor @Sendable () -> Void)? = nil
)
```

The standard style fills a rounded rectangle with the severity colour at 12% opacity (`info`, `success`, `warning`, and `destructive` for `.error`), tints the icon, shows the message, an optional ghost action button, and, when `isDismissible` is true, an "xmark" dismiss button that calls `onDismiss`. The banner does not hide itself: clear your own state in `onDismiss`.

```swift
struct BannerDemo: View {
    @State private var showUpdate = true

    var body: some View {
        VStack {
            DFBanner(icon: "info.circle.fill", message: "New version available.", severity: .info)

            if showUpdate {
                DFBanner(
                    icon: "arrow.down.circle.fill",
                    message: "A new update is ready to install.",
                    severity: .success,
                    actionTitle: "Update Now",
                    onAction: { },
                    isDismissible: true,
                    onDismiss: { showUpdate = false }
                )
            }
        }
    }
}
```

One built-in style, `DFStandardBannerStyle` (`.standard`), set with `.dfBannerStyle(_:)`; `DFBannerStyleConfiguration` mirrors the initializer plus `theme`. `DFBannerTokens` (`theme.components.banner`) has `cornerRadius` (default `theme.radius.md`) and `padding` (default `theme.spacing.md`).

```swift
struct RoundedBanners: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.banner = DFBannerTokens(cornerRadius: 16, padding: 16)
        return DFBanner(message: "Saved", severity: .success).dfTheme(theme)
    }
}
```
