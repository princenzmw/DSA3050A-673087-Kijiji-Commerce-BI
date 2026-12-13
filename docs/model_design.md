# Dimensional Data Model and Calendar Design

## 1. Star-Constellation Schema Overview

The semantic model uses a star-constellation architecture with four conformed dimensions (`DimCalendar`, `DimStore`, `DimProduct`, `DimCustomer`) serving four fact tables at distinct business grains (`FactOrders`, `FactOrderLines`, `FactReturns`, `FactMonthlyTargets`). No single flattened table is used, and there are zero circular paths or bidirectional relationships.

```text
                       +----------------+
                       |  DimCalendar   | (Marked as Date Table: 2024-01-01 to 2026-01-31)
                       +----------------+
                      /        |         \  (inactive: ReturnDate)
             1:*     /         | 1:*      \ 1:*
                    v          v           v
+----------+ 1:*  +------------+       +-------------------+
| DimStore |----->| FactOrders |       | FactMonthlyTargets| (Store x Month grain: 288 rows)
+----------+      +------------+       +-------------------+
     |                 ^   |                 ^
     +-----------------+   | 1:*             | 1:*
            (1:*)          v                 |
+-------------+ 1:* +---------------+        |
| DimCustomer |---->| FactOrderLines|--------+ (DimStore -> FactMonthlyTargets)
+-------------+     +---------------+
                           ^     | 1:*
                      1:*  |     v
+------------+             |  +-------------+
| DimProduct |-------------+  | FactReturns | (Return event grain: 2,353 rows)
+------------+                +-------------+
```

---

## 2. Table Roles and Grains

| Table | Role | Grain (1 row per...) | Row Count | Key(s) |
|---|---|---|---:|---|
| `DimStore` | Conformed Dimension | Store outlet | 12 | PK: `StoreID` |
| `DimProduct` | Conformed Dimension | Product SKU | 120 | PK: `ProductID` |
| `DimCustomer` | Conformed Dimension | Registered customer | 2,200 | PK: `CustomerID` |
| `DimCalendar` | Date Dimension (Calculated) | Calendar day (`2024-01-01` to `2026-01-31`) | 762 | PK: `Date` |
| `FactOrders` | Fact (Header) | Customer order | 12,000 | PK: `OrderID`; FKs: `OrderDate`, `StoreID`, `CustomerID` |
| `FactOrderLines` | Fact (Line Detail) | Order line item | 36,073 | PK: `LineID`; FKs: `OrderID`, `ProductID` |
| `FactReturns` | Fact (Return Events) | Return event | 2,353 | PK: `ReturnID`; FKs: `LineID`, `ReturnDate` |
| `FactMonthlyTargets` | Fact (Store-Month Budget) | Store and calendar month | 288 | PK: `TargetID`; FKs: `StoreID`, `MonthStart` |

---

## 3. Relationship Inventory and Design Rationale

| # | From Table (Many) | To Table (One) | Cardinality | Filter Direction | Status | Purpose |
|---:|---|---|---|---|---|---|
| 1 | `FactOrders[OrderDate]` | `DimCalendar[Date]` | `*:1` | Single (`DimCalendar -> FactOrders`) | Active | Primary commercial-performance timeline driving revenue, orders, COGS, and profit. |
| 2 | `FactOrders[StoreID]` | `DimStore[StoreID]` | `*:1` | Single (`DimStore -> FactOrders`) | Active | Slices orders and downstream order lines by store, region, and store type. |
| 3 | `FactOrders[CustomerID]` | `DimCustomer[CustomerID]` | `*:1` | Single (`DimCustomer -> FactOrders`) | Active | Slices orders and downstream order lines by segment, county, and acquisition channel. |
| 4 | `FactOrderLines[OrderID]` | `FactOrders[OrderID]` | `*:1` | Single (`FactOrders -> FactOrderLines`) | Active | Propagates `OrderDate`, `StoreID`, `CustomerID`, `SalesChannel`, `PaymentMethod`, and `OrderStatus` to order lines without flattening tables. |
| 5 | `FactOrderLines[ProductID]` | `DimProduct[ProductID]` | `*:1` | Single (`DimProduct -> FactOrderLines`) | Active | Slices line-level revenue, COGS, margin, and returns by category, subcategory, brand, and SKU. |
| 6 | `FactReturns[LineID]` | `FactOrderLines[LineID]` | `*:1` | Single (`FactOrderLines -> FactReturns`) | Active | Propagates product, store, customer, order date, and order status filters down to return reasons and return events. |
| 7 | `FactReturns[ReturnDate]` | `DimCalendar[Date]` | `*:1` | Single (`DimCalendar -> FactReturns`) | **Inactive** | Preserved for optional return-event timing analysis via `USERELATIONSHIP(DimCalendar[Date], FactReturns[ReturnDate])` without creating filter ambiguity with `OrderDate`. |
| 8 | `FactMonthlyTargets[StoreID]` | `DimStore[StoreID]` | `*:1` | Single (`DimStore -> FactMonthlyTargets`) | Active | Slices monthly store targets by `StoreID`, `StoreName`, `Region`, and `StoreType`. |
| 9 | `FactMonthlyTargets[MonthStart]` | `DimCalendar[Date]` | `*:1` | Single (`DimCalendar -> FactMonthlyTargets`) | Active | Slices monthly store targets by `Year`, `Quarter`, `Month Name`, and `Year-Month`. |

---

## 4. Calendar Dimension (`DimCalendar`)

- **Date Span:** `CALENDAR(DATE(2024, 1, 1), DATE(2026, 1, 31))` (762 days), marked as the model Date Table on `DimCalendar[Date]`.
- **Why extend through January 2026?** Commercial `OrderDate` spans `2024-01-01` to `2025-12-31`, while 66 legitimate return events for December 2025 orders occur between `2026-01-01` and `2026-01-29`. Covering through `2026-01-31` prevents orphan dates when activating `ReturnDate` via `USERELATIONSHIP`, while commercial Year slicers filter to `2024` and `2025` (`ReportingPeriod = "2024-2025 Commercial Period"`).
- **Columns & Sorting:** `Date`, `Year`, `Quarter`, `Month Name` (sorted by `Month Number`), `Month Short` (sorted by `Month Number`), `Month Number`, `Year-Month` (sorted by numeric `YearMonthSort = YYYYMM`), `MonthStart`, and `ReportingPeriod`.
- **Primary Revenue Timeline:** The active `DimCalendar[Date] -> FactOrders[OrderDate] -> FactOrderLines` path drives `Gross Sales`, `Net Revenue`, `COGS`, `Gross Profit`, and `Completed Orders` per the accounting rules.

---

## 5. Granularity Safety Guarantees (Part B3)

1. **Preventing multiple returns per `LineID` from multiplying order-line revenue:**
   In Power Query, `ReturnsByLine` groups `FactReturns` by `LineID` using `List.Sum([ReturnQty])` before left-merging `ReturnedQty` onto `FactOrderLines`. Because `FactOrderLines` stays strictly at 1 row per `LineID` (`36,073` rows) and `FactOrderLines -> FactReturns` flows strictly downward (`1:*`), multiple return rows for a single `LineID` cannot duplicate `Quantity`, `UnitPriceKES`, `Net Revenue`, or `COGS`.
2. **Preventing order double-counting across lines:**
   `FactOrderLines` averages 3.01 lines per order (`36,073` lines vs `12,000` orders; `34,780` completed lines vs `11,564` completed orders). The `Completed Orders` measure uses `CALCULATE(DISTINCTCOUNT(FactOrderLines[OrderID]), FactOrders[OrderStatus] = "Completed")` rather than `COUNTROWS(FactOrderLines)`, counting each completed `OrderID` exactly once while still responding to product, store, customer, and calendar filters.
3. **Preserving monthly targets at store-month grain:**
   `FactMonthlyTargets` is never joined to `FactOrders` or `FactOrderLines`. It connects exclusively to `DimStore` and `DimCalendar` at `StoreID x MonthStart` grain (`288` rows summing to `KES 1,588,090,278.00`). Filtering by `DimProduct[Category]` or `FactOrders[SalesChannel]` does not multiply or alter `Revenue Target`, and `Store` or `Year-Month` slicers filter the exact store-month rows once.

---

## 6. Model View and Power Query Evidence

- Power Query profiling and before/after applied steps: `screenshots/PowerQuery_before_after.png`
- Star-constellation Model View diagram: `screenshots/model_view.png`
