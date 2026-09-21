# Data Tables

DesignFoundation has three table components at different points on the capability spectrum. `DFTable` is documented in [[Lists-Tables-and-Data]]; this page covers `DFDataTable` and `DFDataGrid`.

| Component | Selection | Editing | Sorting | Paging | Use when |
|---|---|---|---|---|---|
| `DFTable` | No | No | Yes (in-table) | No | Read-only display of fixed data |
| `DFDataTable` | Yes (`.none` / `.single` / `.multiple`) | No | Yes (in-table) | No | Browse, filter, select, and act on records |
| `DFDataGrid` | Yes | Inline cell edit | Yes (in-table) | Optional (`.paged`) | Spreadsheet-style editing, column visibility, bulk actions |

**See also:** [[Lists-Tables-and-Data]] · [[Loading-States]] (skeletons and empty states while data loads)

```swift
import DesignFoundation
```

---

## Shared column type

`DFDataTableColumn<Row>` is a typealias for `DFTableColumn<Row>`, so one column array works for `DFTable` and `DFDataTable`.

```text
DFTableColumn(id: String, title: String, sortable: Bool = true, value: @escaping @Sendable (Row) -> String)
```

`Row` must be `Identifiable & Sendable`. Cell values are strings.

---

## DFDataTable

```text
DFDataTable(
    data: [Row],
    columns: [DFDataTableColumn<Row>],
    selection: Binding<Set<Row.ID>>? = nil,
    selectionMode: DFDataTableSelectionMode = .multiple,   // .none, .single, .multiple
    filterQuery: String = "",
    onSort: (@Sendable (String, Bool) -> Void)? = nil,
    onRowActivate: (@MainActor (Row) -> Void)? = nil,
    @ViewBuilder emptyContent: @escaping () -> EmptyContent = { EmptyView() }
)
```

Behaviour, from `DFDataTable.swift`:

- **Sorting.** Header taps sort the rows inside the table (string comparison of the column `value`); `onSort` is a notification with `(columnID, ascending)`.
- **Filtering.** A non-empty `filterQuery` keeps rows where any column value contains the string, case-insensitively. Bind a search field to it.
- **Selection.** Requires a `selection` binding and a `selectionMode` other than `.none` (in the scrollable layout rows are disabled otherwise). `.single` replaces the selection; `.multiple` toggles.
- **Empty state.** When no rows remain after filtering, `emptyContent` is shown instead of the table.
- **Row activation.** `onRowActivate` fires on double-click and on Return for the selected row on macOS, and on a row tap on iOS and visionOS (the tap also updates the selection).
- **Platform rendering.** On macOS with 1 to 6 columns the table uses a native SwiftUI `Table`; with more than 6 columns (and always on iOS and visionOS) it uses a themed scrollable row layout. Arrow-key navigation is macOS only.

```swift
struct Order: Identifiable, Sendable {
    let id: Int
    let customer: String
    let status: String
}

struct OrdersTable: View {
    let orders = [
        Order(id: 1, customer: "Acme", status: "Shipped"),
        Order(id: 2, customer: "Globex", status: "Pending"),
    ]
    @State private var selection: Set<Int> = []
    @State private var query = ""

    var body: some View {
        let columns: [DFDataTableColumn<Order>] = [
            DFDataTableColumn(id: "customer", title: "Customer") { $0.customer },
            DFDataTableColumn(id: "status", title: "Status") { $0.status },
        ]
        VStack {
            DFTextField("Search", text: $query)
            DFDataTable(
                data: orders,
                columns: columns,
                selection: $selection,
                selectionMode: .multiple,
                filterQuery: query,
                onRowActivate: { order in print("open \(order.id)") }
            ) {
                DFEmptyState(icon: "tray", title: "No orders match")
            }
        }
    }
}
```

---

## DFDataGrid

A grid built for editing and large collections. It adds inline cell editing, a column-visibility menu, a bulk-action toolbar, and optional paging.

### DFDataGridColumn

```text
DFDataGridColumn(
    id: String,
    title: String,
    sortable: Bool = true,
    editable: Bool = false,
    defaultVisible: Bool = true,
    validators: [any DFFieldValidator] = [],
    value: @escaping @Sendable (Row) -> String
)
```

`tableColumn()` converts a grid column to a `DFDataTableColumn`.

### Initializers

Two initializers exist. The first omits the two view slots; the second adds `emptyContent` and `bulkToolbar`.

```text
DFDataGrid(
    data: [Row],
    columns: [DFDataGridColumn<Row>],
    selection: Binding<Set<Row.ID>>? = nil,
    selectionMode: DFDataTableSelectionMode = .multiple,
    filterQuery: String = "",
    largeDatasetStrategy: DFDataGridLargeDatasetStrategy = .renderAll,
    showsColumnConfiguration: Bool = true,
    onSort: (@Sendable (String, Bool) -> Void)? = nil,
    onRowActivate: (@MainActor (Row) -> Void)? = nil,
    macOSActivatesOnSingleClick: Bool = false,
    onCellCommit: (@MainActor (Row.ID, String, String) -> Void)? = nil,   // (rowID, columnID, newValue)
    onPageChange: (@Sendable (Int) -> Void)? = nil
    // second initializer also takes:
    // @ViewBuilder emptyContent: () -> EmptyContent,
    // @ViewBuilder bulkToolbar: (Set<Row.ID>) -> BulkToolbarContent
)
```

### Large dataset strategy

```text
public enum DFDataGridLargeDatasetStrategy: Sendable, Equatable {
    case renderAll               // LazyVStack in a ScrollView; fine up to a few hundred rows
    case paged(pageSize: Int = 50)   // one page in memory, previous/next footer
}
```

With `.paged`, `onPageChange` receives the new page index. Use a small `pageSize` and fetch the slice there for server-driven data.

### Editing

Editing is opt-in per column (`editable: true`) and requires `onCellCommit`. On macOS a double-click on a row starts editing the first editable column (or activates the row if there is none); a single click selects. On iOS a tap selects and calls `onRowActivate`. The edit field is validated with the column's `validators` (any `DFFieldValidator`, see [[Forms-and-Validation]]) through a private `DFFormState`; the commit is only delivered when validation passes, on submit.

### Bulk toolbar

When `selection` is non-empty a bar shows "N selected" followed by your `bulkToolbar` content, which receives the selected IDs.

```swift
struct Product: Identifiable, Sendable {
    let id: Int
    var name: String
    var price: String
}

struct ProductGrid: View {
    @State private var products = [
        Product(id: 1, name: "Laptop Stand", price: "49.99"),
        Product(id: 2, name: "Desk Mat", price: "24.00"),
    ]
    @State private var selection: Set<Int> = []

    var body: some View {
        let columns: [DFDataGridColumn<Product>] = [
            DFDataGridColumn(id: "name", title: "Name", editable: true,
                             validators: [DFRequiredValidator()]) { $0.name },
            DFDataGridColumn(id: "price", title: "Price", editable: true) { $0.price },
        ]
        DFDataGrid(
            data: products,
            columns: columns,
            selection: $selection,
            largeDatasetStrategy: .paged(pageSize: 25),
            onCellCommit: { rowID, columnID, newValue in
                guard let index = products.firstIndex(where: { $0.id == rowID }) else { return }
                if columnID == "name" { products[index].name = newValue }
                if columnID == "price" { products[index].price = newValue }
            },
            emptyContent: { DFEmptyState(icon: "shippingbox", title: "No products") },
            bulkToolbar: { ids in
                DFButton("Delete \(ids.count)", style: .ghost, role: .destructive) {
                    products.removeAll { ids.contains($0.id) }
                    selection = []
                }
            }
        )
    }
}
```

`DFDataTable` and `DFDataGrid` have no style protocol and no component-token struct; they read `theme.colors`, `theme.spacing`, `theme.radius`, and `theme.typography` directly.

DesignFoundation Pro ships data blocks and full CRM and analytics screens built on the same primitives: [nerdsnipe-inc.github.io/design-foundation/pro](https://nerdsnipe-inc.github.io/design-foundation/pro/).
