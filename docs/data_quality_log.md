# Power Query Transformation and Data Quality Log

**Dataset:** Kijiji Commerce (7 CSV files in `data/raw/`)
**Parameter:** `pDataFolder` (points to `data/raw` for single-step portable refresh)
**Policy:** Raw CSV inputs remain untouched. All transformations are implemented in Power Query M with explicit step names. Unresolved business anomalies are preserved and documented rather than deleted arbitrarily.

---

## 1. Transformation Log (Issue -> Method -> Result)

| # | Table | Field(s) | Issue Detected (Evidence) | Power Query M Step & Method | Record Impact & Post-Cleaning Validation |
|---|---|---|---|---|---|
| 1 | `FactOrders` | `OrderDate` | Mixed date formats: 11,708 ISO (`YYYY-MM-DD`) and 292 slash (`DD/MM/YYYY`, e.g., `26/09/2025` on `O000041`, `09/02/2025` on ambiguous rows; 174 have day > 12, 0 have month > 12). Standard `en-US` locale parsing fails 174 rows and swaps 118 dates. | `ParsedMixedOrderDates`: `if Text.Contains(raw, "/") then Date.FromText(raw, [Format="dd/MM/yyyy", Culture="en-GB"]) else Date.FromText(raw, [Format="yyyy-MM-dd", Culture="en-US"])` | 292 slash dates converted cleanly; 12,000 of 12,000 non-null `date` values spanning `2024-01-01` to `2025-12-31`. 0 errors. |
| 2 | `FactOrders` | `SalesChannel` | 226 rows (1.88%) carry leading/trailing spaces and lowercase text: `' in-store '` (92), `' web '` (61), `' mobile app '` (50), `' marketplace '` (23). Naive `Text.Proper` converts `' in-store '` to `'In-Store'`, splitting it from `'In-store'`. | `TrimmedCleanText` (`Text.Trim` + `Text.Clean`) followed by `NormalizedSalesChannel` canonical mapping (`in-store -> In-store`, `web -> Web`, `mobile app -> Mobile App`, `marketplace -> Marketplace`). | 226 rows standardized; distinct `SalesChannel` values reduced from 8 to 4 (`In-store` 4,173, `Web` 3,701, `Mobile App` 2,895, `Marketplace` 1,231). |
| 3 | `DimProduct` | `Category` | 3 of 120 SKUs (`P031`, `P062`, `P093`) contain padded lowercase labels: `' home '`, `' lifestyle '`, `' office '`. | `TrimmedTextColumns` (`Text.Trim`) followed by `NormalizedCategoryCase` (`Text.Proper`). | 3 rows standardized; distinct `Category` values reduced from 7 to 4 (`Electronics`, `Home`, `Lifestyle`, `Office`, 30 SKUs each). |
| 4 | `DimProduct` | `Category`, `Subcategory` | `Subcategory = "Furniture"` appears under both `Home` (10 SKUs) and `Office` (10 SKUs), creating ambiguity when slicing by `Subcategory` alone. | `AddedCategorySubcategory`: `Table.AddColumn(..., "CategorySubcategory", each [Category] & " - " & [Subcategory], type text)`. | 120 rows enriched into 12 unambiguous category-subcategory pairs (`Home - Furniture`, `Office - Furniture`, etc.). |
| 5 | `FactOrderLines` | `DiscountPct` | 539 of 36,073 lines (1.49%) contain blank string `""`, blocking numeric typing and causing null propagation in `(1 - DiscountPct/100)`. | `ReplacedBlankDiscountWithZero`: replaces `null` or `""` with `"0"` prior to `TypedColumns` (`type number`). | 539 blank discounts converted to `0` per Business Rule 9. All 36,073 rows parse as numeric `0` to `20` with 0 nulls. |
| 6 | `FactOrderLines` | `Quantity`, `UnitPriceKES`, `DiscountPct`, `ShippingKES` | All numeric fields arrive from CSV as text; negative quantities or out-of-range discounts (`< 0` or `> 100`) would corrupt revenue and COGS. | `TypedColumns` (`Int64.Type` for `Quantity`, `type number` for currency/rates) followed by `ValidatedQtyAndDiscount` boolean audit column `IsLineRateValid`. | All 36,073 lines typed cleanly with 0 conversion errors; `IsLineRateValid = true` for 36,073 of 36,073 rows. |
| 7 | `FactOrderLines` | `LineGrossSales`, `LineNetSalesBeforeReturns` | Line-level gross and discounted net sales must be transparent and auditable before return adjustments. | `AddedLineGrossSales` (`[Quantity] * [UnitPriceKES]`) and `AddedLineNetSalesBeforeReturns` (`[Quantity] * [UnitPriceKES] * (1 - [DiscountPct] / 100)`). | Computed across 36,073 lines (`LineNetSalesBeforeReturns` is filtered by `OrderStatus = "Completed"` in DAX). |
| 8 | `ReturnsByLine` & `FactOrderLines` | `LineID`, `ReturnQty`, `ReturnedQty` | Joining `FactOrderLines` (`1`) directly to `FactReturns` (`*`) at row level would multiply order-line revenue and COGS if multiple partial returns share one `LineID`. | Staging query `ReturnsByLine` runs `Table.Group` on `FactReturns` by `LineID` (`List.Sum([ReturnQty])`, `Table.RowCount`), merged left-outer into `FactOrderLines` (`MergedReturnsByLine` -> `ReplacedNullReturnedQtyWithZero` -> `CheckedReturnWithinQty`). | 2,353 returned lines matched with `0` row expansion (`36,073` lines preserved); 33,720 unreturned lines set to `0`; `IsReturnQtyValid = true` (`ReturnedQty <= Quantity`) for 36,073 of 36,073 lines. |
| 9 | `FactReturns` | `ReturnDate`, `ReturnQty` | Need type safety and validation that no return event has zero or negative `ReturnQty`. | `TypedColumns` (`ReturnDate` -> `date`, `ReturnQty` -> `Int64.Type`) and `CheckedPositiveReturnQty` (`[ReturnQty] > 0`). | 2,353 rows pass `ReturnQtyValid = true`; 0 null dates (`2024-01-05` to `2026-01-29`). |
| 10 | `DimStore`, `DimCustomer`, `FactMonthlyTargets` | Keys, text, dates, targets | Leading/trailing text whitespace risk and CSV text-typed dates/numbers (`JoinDate`, `MonthStart`, `RevenueTargetKES`). | `TrimmedTextColumns` + `TypedColumns` on all three tables. | 12 stores, 2,200 customers, 288 monthly targets typed cleanly with 0 nulls and 0 duplicate keys. |

---

## 2. Unresolved Anomalies Preserved (Not Arbitrarily Deleted)

Per data-integrity standards, the following domain/temporal anomalies were investigated, verified as valid synthetic records, and retained without deletion:

1. **Cancelled orders in `orders.csv` (436 of 12,000 orders = 3.63%, KES 34,758,809.11 raw gross):** Retained in `FactOrders` and `FactOrderLines` so cancelled order counts and excluded sales value remain auditable. Excluded strictly in DAX sales/profit/return measures via `OrderStatus = "Completed"`.
2. **Orders dated before customer `JoinDate` (740 of 12,000 orders = 6.17%):** For example, `O000003` (`OrderDate = 2024-04-12`) links to `C01616` (`JoinDate = 2024-05-10`). Retained because guest checkouts or delayed CRM account linking can produce pre-join order dates; flagged in documentation as a known synthetic-data limitation.
3. **Discounted net unit price below `UnitCostKES` (612 of 36,073 order lines = 1.70%):** All list prices exceed unit cost before discount, but promotional discounts of 15% to 20% push 612 lines below `UnitCostKES`, generating negative unit gross margin. Retained to accurately measure promotional margin erosion.
4. **In-store orders on Online Fulfilment stores / with shipping charges:** 1,028 `In-store` orders map to `Online Fulfilment` stores (`S04`, `S08`, `S12`), and 9,560 `In-store` lines carry `ShippingKES > 0` (for example, click-and-collect or home delivery arranged in store). Retained; `ShippingKES` is excluded from `Net Revenue` per Business Rule 8.

---

## 3. Post-Cleaning Validation Checks

| Validation Test | Query / Table | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| Zero null `OrderDate` after mixed-format parse | `FactOrders` | 0 nulls across 12,000 rows | 0 nulls (`2024-01-01` to `2025-12-31`) | PASS |
| One cleaned record per master key | `DimStore`, `DimProduct`, `DimCustomer` | 12, 120, 2,200 distinct PKs | 12, 120, 2,200 (0 duplicates) | PASS |
| Blank `DiscountPct` coerced to `0` | `FactOrderLines` | 0 nulls; 15,711 zero-discount lines (`15,172 + 539`) | 0 nulls; 15,711 lines at `0` | PASS |
| Categorical normalization completeness | `DimProduct[Category]`, `FactOrders[SalesChannel]` | 4 categories; 4 channels | 4 categories; 4 channels | PASS |
| Return aggregation preserves line grain | `FactOrderLines` | Exactly 36,073 rows (`ReturnedQty <= Quantity`) | 36,073 rows; `IsReturnQtyValid = true` for 100% | PASS |
