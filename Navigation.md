# Navigation

DesignFoundation provides three navigation components: `DFSidebar` (sectioned sidebar), `DFTabBar` (custom bottom tab bar container), and the `dfNavigationBar` view modifier. All read the active `DFTheme` and each has a style protocol with built-in styles and a `.glass` variant gated to iOS 26 and macOS 26. See [[Style-System]] for the shared style pattern and [[Liquid-Glass]] for glass availability.

```swift
import DesignFoundation
```

---

## DFSidebar

A scrolling, sectioned list of selectable items. Selection is a `Binding<String?>` holding the selected item `id`.

```text
DFSidebar(selection: Binding<String?>, sections: [DFSidebarSection])

DFSidebarSection(id: String, title: String? = nil, items: [DFSidebarItem], isCollapsible: Bool = false)
DFSidebarItem(id: String, icon: String? = nil, label: String, isEnabled: Bool = true)
```

- `icon` is an SF Symbol name; `title` is rendered as an uppercase caption header.
- A titled section with `isCollapsible: true` toggles open and closed when its header is tapped (a chevron is shown). Collapse state is internal to the view.
- Disabled items ignore taps. The selected item gets the `.isSelected` accessibility trait.
- Inside a `NavigationSplitView` sidebar column, `DFSidebar` sets the column width to min 200 / ideal 240 / max 340.
- There are no badge, `header:`, or `footer:` slots on items or sections.

```swift
struct SidebarDemo: View {
    @State private var selection: String? = "inbox"

    let sections = [
        DFSidebarSection(id: "main", title: "Mailboxes", items: [
            DFSidebarItem(id: "inbox", icon: "tray", label: "Inbox"),
            DFSidebarItem(id: "sent", icon: "paperplane", label: "Sent"),
        ]),
        DFSidebarSection(id: "labels", title: "Labels", items: [
            DFSidebarItem(id: "work", icon: "briefcase", label: "Work"),
            DFSidebarItem(id: "archive", icon: "archivebox", label: "Archive", isEnabled: false),
        ], isCollapsible: true),
    ]

    var body: some View {
        NavigationSplitView {
            DFSidebar(selection: $selection, sections: sections)
        } detail: {
            Text(selection ?? "Nothing selected")
        }
    }
}
```

### Sidebar styles

| Style | Shorthand | Notes |
|---|---|---|
| `DFStandardSidebarStyle` (default) | `.standard` | |
| `DFPlainSidebarStyle` | `.plain` | no row background highlight; selection shown by colour and weight only |
| `DFGlassSidebarStyle` | `.glass` | `@available(iOS 26, macOS 26, *)`; overrides `sidebarBackground(theme:)` |

```swift
struct SidebarStyleDemo: View {
    @State private var selection: String? = nil
    let sections: [DFSidebarSection] = []

    var body: some View {
        DFSidebar(selection: $selection, sections: sections)
            .dfSidebarStyle(.plain)
    }
}
```

The `DFSidebarStyle` protocol has two `@MainActor` requirements: `makeItemBody(configuration:)` (per-row appearance; `DFSidebarItemStyleConfiguration` carries `item`, `isSelected`, `isEnabled`, `theme`) and `sidebarBackground(theme:)`, which has a default implementation returning the theme `surface` colour. Overall chrome (scroll view, section headers) is always drawn by `DFSidebar`.

Token overrides: `theme.components.sidebar` (`DFSidebarTokens.itemCornerRadius`, `.iconSize`).

---

## DFTabBar

A tab container: it shows your content for the selected tab and pins a themed tab strip to the bottom with `safeAreaInset(edge: .bottom)`. It is not a wrapper around SwiftUI's `TabView`.

```text
DFTabBar(selection: Binding<String>, items: [DFTabItem], @ViewBuilder content: @escaping (String) -> Content)

DFTabItem(id: String, icon: String, label: String, badgeCount: Int? = nil, showDot: Bool = false)
```

The `content` closure receives the selected tab `id` and returns the view for it. `badgeCount` shows a numeric badge when greater than 0; `showDot: true` shows a dot instead (it takes precedence over `badgeCount`).

```swift
struct TabsDemo: View {
    @State private var tab = "home"

    let items = [
        DFTabItem(id: "home", icon: "house.fill", label: "Home"),
        DFTabItem(id: "search", icon: "magnifyingglass", label: "Search"),
        DFTabItem(id: "inbox", icon: "tray.fill", label: "Inbox", badgeCount: 3),
        DFTabItem(id: "profile", icon: "person.fill", label: "Profile", showDot: true),
    ]

    var body: some View {
        DFTabBar(selection: $tab, items: items) { id in
            switch id {
            case "home": Text("Home")
            case "search": Text("Search")
            case "inbox": Text("Inbox")
            default: Text("Profile")
            }
        }
        .dfTabBarStyle(.minimal)
    }
}
```

### Tab bar styles

| Style | Shorthand | Notes |
|---|---|---|
| `DFStandardTabBarStyle` (default) | `.standard` | |
| `DFMinimalTabBarStyle` | `.minimal` | |
| `DFGlassTabBarStyle` | `.glass` | `@available(iOS 26, macOS 26, *)` |

`DFTabBarStyle` is `@MainActor`; its `makeBody(configuration:)` receives a `DFTabBarStyleConfiguration` (`items`, `selectedID`, `onSelect`, `theme`). Token override: `theme.components.tabBar` (`DFTabBarTokens.iconSize`).

---

## dfNavigationBar

A view modifier that sets the navigation title, display mode, and optional leading and trailing toolbar items, then applies a themed bar style. It uses `navigationTitle` and `toolbar` under the hood, so apply it to content inside a `NavigationStack` (or split view) for the bar to appear.

```text
func dfNavigationBar(title: String, displayMode: DFNavigationBarDisplayMode = .automatic) -> some View
func dfNavigationBar<Trailing: View>(title:, displayMode: = .automatic, @ViewBuilder trailing: () -> Trailing) -> some View
func dfNavigationBar<Leading: View, Trailing: View>(title:, displayMode: = .automatic,
        @ViewBuilder leading: () -> Leading, @ViewBuilder trailing: () -> Trailing) -> some View
```

`DFNavigationBarDisplayMode` has cases `.automatic`, `.large`, and `.inline`. The display mode is applied on iOS only. On iOS and visionOS the items are placed at `navigationBarLeading` and `navigationBarTrailing`; on macOS at `.navigation` and `.primaryAction`. On macOS an `EmptyView` slot still occupies a toolbar item (a SwiftUI limitation, noted in the source).

```swift
struct NavBarDemo: View {
    var body: some View {
        NavigationStack {
            List { Text("Row") }
                .dfNavigationBar(title: "Projects", displayMode: .large) {
                    Button("Add") { }
                }
        }
    }
}

struct DetailNavBar: View {
    var body: some View {
        NavigationStack {
            Text("Detail")
                .dfNavigationBar(
                    title: "Detail",
                    displayMode: .inline,
                    leading: { Button("Close") { } },
                    trailing: { Button("Save") { } }
                )
        }
    }
}
```

### Navigation bar styles

| Style | Shorthand | Behaviour | Availability |
|---|---|---|---|
| `DFStandardNavigationBarStyle` (default) | `.standard` | theme `surface` toolbar background, always visible | all |
| `DFTransparentNavigationBarStyle` | `.transparent` | hides the toolbar background so content scrolls beneath it (iOS and visionOS; leaves the macOS toolbar unchanged) | all |
| `DFGlassNavigationBarStyle` | `.glass` | toolbar background is `theme.materials.elevatedMaterial` when `preferLiquidGlass` is true, else the `surface` colour | `@available(iOS 26, macOS 26, *)` |

Set a style with `.dfNavigationBarStyle(_:)` (takes `DFNavigationBarStyle & Sendable`). There is no component-token struct for the navigation bar.

```swift
struct TransparentNavBar: View {
    var body: some View {
        NavigationStack {
            Text("Hero screen")
                .dfNavigationBar(title: "Explore")
        }
        .dfNavigationBarStyle(.transparent)
    }
}
```

---

## Adaptive layout

There is no automatic switch between sidebar and tab bar. Choose on size class yourself:

```swift
struct AdaptiveShell: View {
    @Environment(\.horizontalSizeClass) private var sizeClass
    @State private var selection: String? = "home"
    @State private var tab = "home"

    var body: some View {
        if sizeClass == .compact {
            DFTabBar(selection: $tab, items: [
                DFTabItem(id: "home", icon: "house", label: "Home"),
                DFTabItem(id: "settings", icon: "gear", label: "Settings"),
            ]) { id in Text(id) }
        } else {
            NavigationSplitView {
                DFSidebar(selection: $selection, sections: [
                    DFSidebarSection(id: "main", items: [
                        DFSidebarItem(id: "home", icon: "house", label: "Home"),
                        DFSidebarItem(id: "settings", icon: "gear", label: "Settings"),
                    ])
                ])
            } detail: {
                Text(selection ?? "")
            }
        }
    }
}
```

DesignFoundation Pro ships 18 navigation shells (sidebars with inspectors, icon rails, adaptive layouts, file trees) plus a social app shell: [nerdsnipe-inc.github.io/design-foundation/pro](https://nerdsnipe-inc.github.io/design-foundation/pro/).
