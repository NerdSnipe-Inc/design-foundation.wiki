# Lists, Tables, and Data

This page documents `DFList`, `DFListRow`, and `DFTable`. For selectable and editable tables see [[Data-Tables]] (`DFDataTable`, `DFDataGrid`). For loading placeholders and empty states see [[Loading-States]]. For themed summary rows see `DFEntityRow` in [[Layout]].

**Related pages:** [[Getting-Started]] · [[Theming]] · [[Layout]] · [[Primitives]]

```swift
import DesignFoundation
```

---

## DFList

`DFList` wraps SwiftUI's `List` with a hidden scroll background, the theme `background` colour, and the `.plain` list style. It adds optional selection, delete, and move hooks.

```text
DFList(
    _ data: Data,                                   // RandomAccessCollection of Identifiable elements (ID: Hashable)
    selection: Binding<Set<Data.Element.ID>?>? = nil,
    onDelete: ((IndexSet) -> Void)? = nil,
    onMove: ((IndexSet, Int) -> Void)? = nil,
    @ViewBuilder rowContent: @escaping (Data.Element) -> RowContent
)
```

Row content is up to you; `DFListRow` is the themed row that fits. There is no built-in swipe-action, section, or style API on `DFList`; it always uses the plain style.

```swift
struct TodoItem: Identifiable {
    let id = UUID()
    var title: String
    var detail: String
}

struct TaskList: View {
    @State private var tasks = [TodoItem(title: "Write docs", detail: "Wiki pages")]

    var body: some View {
        DFList(
            tasks,
            onDelete: { offsets in tasks.remove(atOffsets: offsets) },
            onMove: { source, destination in tasks.move(fromOffsets: source, toOffset: destination) }
        ) { task in
            DFListRow(title: task.title, subtitle: task.detail)
        }
    }
}
```

Selection binding, for a multi-select list (on iOS a `List` shows selection in edit mode):

```swift
struct SelectableList: View {
    struct Fruit: Identifiable { let id: String; var name: String }
    let fruit = [Fruit(id: "a", name: "Apple"), Fruit(id: "b", name: "Banana")]
    @State private var picked: Set<String>? = []

    var body: some View {
        DFList(fruit, selection: $picked) { item in
            DFListRow(title: item.name)
        }
    }
}
```

---

## DFListRow

A plain structural row: title, optional subtitle, optional leading and trailing views, and an optional disclosure chevron. The whole row is one accessibility element (`.combine`).

`title:` is always required and always labelled. There are four initializers, all with `subtitle: String? = nil` and `showDisclosure: Bool = false`:

| Initializer | Extra parameters |
|---|---|
| `init(title:subtitle:showDisclosure:)` | none |
| `init(title:subtitle:showDisclosure:leading:)` | `@ViewBuilder leading: () -> Leading` |
| `init(title:subtitle:showDisclosure:trailing:)` | `@ViewBuilder trailing: () -> Trailing` |
| `init(title:subtitle:showDisclosure:leading:trailing:)` | both closures |

The `leading:` and `trailing:` labels are required when you pass a closure (an unlabeled trailing closure is ambiguous between the overloads). There is no `accessory:` or `icon:` parameter: use `showDisclosure: true` for a chevron, and put icons or checkmarks in the `leading`/`trailing` closures.

```swift
struct RowExamples: View {
    var body: some View {
        VStack(alignment: .leading) {
            DFListRow(title: "Title")
            DFListRow(title: "Title", subtitle: "Detail text")
            DFListRow(title: "Documents", subtitle: "12 files", showDisclosure: true, leading: {
                Image(systemName: "folder.fill")
            })
            DFListRow(title: "Notifications", trailing: {
                DFBadge(text: "3")
            })
            DFListRow(
                title: "Jordan Lee",
                subtitle: "Online",
                leading: { DFAvatar("JL") },
                trailing: { Image(systemName: "checkmark") }
            )
        }
    }
}
```

Fonts and colours come from `theme.typography.body` / `.caption` and `theme.colors.textPrimary` / `.textSecondary`; vertical padding is `theme.spacing.sm`. There is no style protocol for lists or rows.

---

## DFTable

A read-only columnar table with tap-to-sort headers, wrapped in a bordered, rounded `surface` container. Cell values are strings.

```text
DFTable(data: [Row], columns: [DFTableColumn<Row>], onSort: ((String, Bool) -> Void)? = nil)

DFTableColumn(id: String, title: String, sortable: Bool = true, value: @escaping @Sendable (Row) -> String)
```

`Row` must be `Identifiable & Sendable`. The parameter is `data:` (not `rows:`), and there is no bare `columns`/`rows` shortcut. Column values are closures.

Sorting happens inside the table: tapping a header selects that column ascending, tapping again toggles direction, using a plain string comparison of the column's `value`. `onSort` is a notification callback that receives `(columnID, ascending)`; the table has already re-sorted its own data. Non-sortable columns (`sortable: false`) have a disabled header.

```swift
struct Contact: Identifiable, Sendable {
    let id: Int
    let name: String
    let company: String
}

struct ContactTable: View {
    let contacts = [
        Contact(id: 1, name: "Jordan Lee", company: "Acme"),
        Contact(id: 2, name: "Sam Rivera", company: "Globex"),
    ]

    var body: some View {
        let columns: [DFTableColumn<Contact>] = [
            DFTableColumn(id: "name", title: "Name") { $0.name },
            DFTableColumn(id: "company", title: "Company", sortable: false) { $0.company },
        ]
        DFTable(data: contacts, columns: columns) { columnID, ascending in
            print("sorted by \(columnID), ascending: \(ascending)")
        }
    }
}
```

Annotate the columns array's element type (`[DFTableColumn<Contact>]`); without it Swift cannot infer the closure parameter type.

---

## Choosing a component

| Need | Use |
|---|---|
| Scrolling list with delete / reorder / selection | `DFList` + `DFListRow` |
| Themed contact/order/search-result row with fixed media and trailing vocabulary | `DFEntityRow` ([[Layout]]) |
| Read-only, sortable columns | `DFTable` |
| Row selection, filtering, row activation, empty state | `DFDataTable` ([[Data-Tables]]) |
| Inline cell editing, column visibility, paging, bulk toolbar | `DFDataGrid` ([[Data-Tables]]) |
| Placeholder while data loads | `DFSkeleton` ([[Loading-States]]) |

DesignFoundation Pro adds ready-made list and feed blocks. See [nerdsnipe-inc.github.io/design-foundation/pro](https://nerdsnipe-inc.github.io/design-foundation/pro/).
