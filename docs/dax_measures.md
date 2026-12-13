# DAX Measures Catalogue and Filter-Context Notes

All calculations below are implemented as explicit DAX measures on `FactOrderLines` (never auto-sums or row-level ratios). Currency measures format as `"KES "#,##0.00`, counts as `#,##0`, and percentages use `DIVIDE(..., ..., 0)` formatted as `0.00%`.

---

## 1. Compulsory Core Measures (Parts C1 to C4)

| Group | Measure | Unit / Format | Purpose & Special Rules | Verified Full-Period Value |
|---|---|---|---|---:|
| C1 | `Gross Sales` | `"KES "#,##0.00` | Line-level `Quantity * UnitPriceKES` on completed orders only. | KES 926,851,979.91 |
| C1 | `Discount Amount` | `"KES "#,##0.00` | Total promotional discount (`Quantity * UnitPriceKES * DiscountPct / 100`) on completed orders; blank `DiscountPct` cleaned to `0`. | KES 65,589,587.40 |
| C1 | `Net Sales Before Returns` | `"KES "#,##0.00` | `[Gross Sales] - [Discount Amount]`. | KES 861,262,392.51 |
| C2 | `Returns Value` | `"KES "#,##0.00` | Positive return value (`ReturnedQty * UnitPriceKES * (1 - DiscountPct / 100)`) on completed orders using pre-aggregated `ReturnedQty`. | KES 40,896,212.43 |
| C2 | `Net Revenue` | `"KES "#,##0.00` | `[Net Sales Before Returns] - [Returns Value]`. Subtracts positive `Returns Value` once; excludes `ShippingKES`. | KES 820,366,180.09 |
| C2 | `COGS` | `"KES "#,##0.00` | `(Quantity - ReturnedQty) * RELATED(DimProduct[UnitCostKES])` on completed orders only. | KES 591,135,626.00 |
| C2 | `Gross Profit` | `"KES "#,##0.00` | `[Net Revenue] - [COGS]`. | KES 229,230,554.09 |
| C2 | `Gross Margin %` | `0.00%` | `DIVIDE([Gross Profit], [Net Revenue], 0)`. | 27.94% |
| C3 | `Completed Orders` | `#,##0` | Distinct `OrderID` count on `FactOrderLines` where `FactOrders[OrderStatus] = "Completed"`. Avoids counting multi-line orders once per line. | 11,564 |
| C3 | `Average Order Value` | `"KES "#,##0.00` | `DIVIDE([Net Revenue], [Completed Orders], 0)`. | KES 70,941.39 |
| C3 | `Return Rate %` | `0.00%` | `DIVIDE([Units Returned], [Units Ordered], 0)` on completed orders (unit-based rate; see Section 3). | 4.71% |
| C4 | `Revenue Target` | `"KES "#,##0.00` | `SUM(FactMonthlyTargets[RevenueTargetKES])` at store-month grain (`DimStore` + `DimCalendar`). | KES 1,588,090,278.00 |
| C4 | `Target Attainment %` | `0.00%` | `DIVIDE([Net Revenue], [Revenue Target], 0)`. | 51.66% |
| C4 | `Target Variance` | `"KES "#,##0.00` | `[Net Revenue] - [Revenue Target]`. | -KES 767,724,097.91 |

---

## 2. Exact DAX Expressions

### C1. Sales Waterfall

```dax
Gross Sales =
SUMX(
    FILTER(
        FactOrderLines,
        RELATED(FactOrders[OrderStatus]) = "Completed"
    ),
    FactOrderLines[Quantity] * FactOrderLines[UnitPriceKES]
)
```

```dax
Discount Amount =
SUMX(
    FILTER(
        FactOrderLines,
        RELATED(FactOrders[OrderStatus]) = "Completed"
    ),
    FactOrderLines[Quantity] * FactOrderLines[UnitPriceKES] * (FactOrderLines[DiscountPct] / 100)
)
```

```dax
Net Sales Before Returns =
[Gross Sales] - [Discount Amount]
```

### C2. Returns and Profitability

```dax
Returns Value =
SUMX(
    FILTER(
        FactOrderLines,
        RELATED(FactOrders[OrderStatus]) = "Completed"
    ),
    FactOrderLines[ReturnedQty] * FactOrderLines[UnitPriceKES] * (1 - FactOrderLines[DiscountPct] / 100)
)
```

```dax
Net Revenue =
[Net Sales Before Returns] - [Returns Value]
```

```dax
COGS =
SUMX(
    FILTER(
        FactOrderLines,
        RELATED(FactOrders[OrderStatus]) = "Completed"
    ),
    (FactOrderLines[Quantity] - FactOrderLines[ReturnedQty]) * RELATED(DimProduct[UnitCostKES])
)
```

```dax
Gross Profit =
[Net Revenue] - [COGS]
```

```dax
Gross Margin % =
DIVIDE([Gross Profit], [Net Revenue], 0)
```

### C3. Order and Return Efficiency

```dax
Completed Orders =
CALCULATE(
    DISTINCTCOUNT(FactOrderLines[OrderID]),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Average Order Value =
DIVIDE([Net Revenue], [Completed Orders], 0)
```

```dax
Units Ordered =
CALCULATE(
    SUM(FactOrderLines[Quantity]),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Units Returned =
CALCULATE(
    SUM(FactOrderLines[ReturnedQty]),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Return Rate % =
DIVIDE([Units Returned], [Units Ordered], 0)
```

### C4. Targets and Supporting Audit Measures

```dax
Revenue Target =
SUM(FactMonthlyTargets[RevenueTargetKES])
```

```dax
Target Attainment % =
DIVIDE([Net Revenue], [Revenue Target], 0)
```

```dax
Target Variance =
[Net Revenue] - [Revenue Target]
```

```dax
Shipping Cost (Completed) =
CALCULATE(
    SUM(FactOrderLines[ShippingKES]),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Cancelled Orders =
CALCULATE(
    DISTINCTCOUNT(FactOrders[OrderID]),
    FactOrders[OrderStatus] = "Cancelled"
)
```

```dax
Cancelled Sales Value =
SUMX(
    FILTER(
        FactOrderLines,
        RELATED(FactOrders[OrderStatus]) = "Cancelled"
    ),
    FactOrderLines[Quantity] * FactOrderLines[UnitPriceKES] * (1 - FactOrderLines[DiscountPct] / 100)
)
```

```dax
Distinct Customers =
CALCULATE(
    DISTINCTCOUNT(FactOrders[CustomerID]),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Returns Value (By Reason) =
SUMX(
    FILTER(
        FactReturns,
        RELATED(FactOrders[OrderStatus]) = "Completed"
    ),
    FactReturns[ReturnQty] * RELATED(FactOrderLines[UnitPriceKES]) * (1 - RELATED(FactOrderLines[DiscountPct]) / 100)
)
```

```dax
Returns Value (Return Date) =
CALCULATE(
    [Returns Value (By Reason)],
    USERELATIONSHIP(DimCalendar[Date], FactReturns[ReturnDate])
)
```

```dax
Return Events =
CALCULATE(
    COUNTROWS(FactReturns),
    FactOrders[OrderStatus] = "Completed"
)
```

```dax
Target Status =
IF(
    ISBLANK([Revenue Target]),
    BLANK(),
    IF(
        [Target Attainment %] >= 1,
        "Met Target",
        IF([Target Attainment %] >= 0.52, "Near Benchmark", "Underperforming")
    )
)
```

---

## 3. Return Rate % Definition and Justification

`Return Rate %` is defined on a **unit basis**: `DIVIDE([Units Returned], [Units Ordered], 0)` across completed order lines (`4,067 / 86,383 = 4.71%`).
- **Why unit-based rather than line-based (`2,353 / 34,780 = 6.77%`)?** An order line contains 1 to 4 units, and partial returns occur (for example, `O000013-L1` returned 2 of 3 units). A line-based rate treats a 1-of-4 return identically to a 4-of-4 return, overstating physical return volume. Unit-based return rate aligns directly with COGS (`Quantity - ReturnedQty`) and inventory recovery, while `Returns Value` (`KES 40,896,212.43`, or `4.75%` of `Net Sales Before Returns`) captures the financial impact without mixing monetary and unit denominators.

---

## 4. Three Key Filter-Context Choices

1. **Line-level `OrderStatus` gating via `RELATED(FactOrders[OrderStatus]) = "Completed"` inside `SUMX(FILTER(FactOrderLines, ...))`:**
   Because `FactOrders` (`1`) filters `FactOrderLines` (`*`) in a single direction, putting `RELATED(FactOrders[OrderStatus]) = "Completed"` inside `FILTER(FactOrderLines, ...)` ensures that cancelled orders (436 orders, `KES 32,343,872.46` net after discount) are excluded in every visual and filter context, even if a report user drops `OrderStatus` onto a slicer or table.
2. **Counting `DISTINCTCOUNT(FactOrderLines[OrderID])` for `Completed Orders` rather than `DISTINCTCOUNT(FactOrders[OrderID])`:**
   With single-direction filtering (`FactOrders -> FactOrderLines`), filtering by `DimProduct[Category]` or `DimProduct[Brand]` filters `FactOrderLines` only and does not propagate upstream to `FactOrders`. Counting distinct `OrderID` on `FactOrderLines` (verified to have 0 orders without lines) preserves exact order counts (`11,564` overall) while also reacting accurately to product-category and brand slicers without enabling bidirectional filtering.
3. **Keeping `FactMonthlyTargets` isolated from `FactOrders` and `FactOrderLines` and using `USERELATIONSHIP` for `ReturnDate`:**
   `FactMonthlyTargets` connects only to `DimStore` and `DimCalendar`. Filters on `SalesChannel` or `Category` never multiply or zero out monthly targets (`KES 1,588,090,278.00`), while `Year` and `Store` slicers filter the exact store-month rows. Meanwhile, `Returns Value (Return Date)` activates the inactive `DimCalendar[Date] -> FactReturns[ReturnDate]` relationship via `USERELATIONSHIP` so order-date commercial trends and return-date event timing (`66` Jan 2026 returns) never mix unintentionally.
