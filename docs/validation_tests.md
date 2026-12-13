# Manual Validation and Spot-Check Tests

All calculations below were checked independently against the raw CSV files (`data/raw/*.csv`) and the semantic model DAX formulas. Each test specifies exact record IDs, raw field values, hand calculations, expected results, and verification status.

---

## Spot Check 1: Completed Order with Blank Discount (`OrderID = O000001`)

- **Purpose:** Verify completed order inclusion, multi-line summation, blank `DiscountPct` treated as `0`, and `COGS` / `Gross Margin %` accuracy.
- **Filtered Source Values:**
  - `orders.csv`: `OrderID = O000001`, `OrderDate = 2024-05-11`, `CustomerID = C01747`, `StoreID = S05`, `SalesChannel = In-store`, `PaymentMethod = M-Pesa`, `OrderStatus = Completed`.
  - `order_lines.csv`:
    - `O000001-L1`: `ProductID = P017`, `Quantity = 3`, `UnitPriceKES = 10090.58`, `DiscountPct = ""` (raw blank -> `0`), `ShippingKES = 0`; `products.csv[UnitCostKES] = 7764`.
    - `O000001-L2`: `ProductID = P094`, `Quantity = 1`, `UnitPriceKES = 15378.41`, `DiscountPct = 0`, `ShippingKES = 150`; `UnitCostKES = 8792`.
    - `O000001-L3`: `ProductID = P085`, `Quantity = 2`, `UnitPriceKES = 9224.32`, `DiscountPct = 20`, `ShippingKES = 150`; `UnitCostKES = 6595`.
    - `O000001-L4`: `ProductID = P072`, `Quantity = 3`, `UnitPriceKES = 21202.65`, `DiscountPct = 10`, `ShippingKES = 150`; `UnitCostKES = 13198`.
  - `returns.csv`: 0 rows matching `O000001-*` (`ReturnedQty = 0`).
- **Hand Calculation:**
  - `Gross Sales` = `(3 * 10090.58) + (1 * 15378.41) + (2 * 9224.32) + (3 * 21202.65)` = `30271.74 + 15378.41 + 18448.64 + 63607.95` = **`KES 127,706.74`**
  - `Discount Amount` = `0 + 0 + (18448.64 * 0.20) + (63607.95 * 0.10)` = `3689.728 + 6360.795` = **`KES 10,050.52`**
  - `Net Sales Before Returns` = `127706.74 - 10050.523` = **`KES 117,656.22`**
  - `Returns Value` = **`KES 0.00`**
  - `Net Revenue` = **`KES 117,656.22`** (`ShippingKES = 450.00` excluded)
  - `COGS` = `(3 * 7764) + (1 * 8792) + (2 * 6595) + (3 * 13198)` = `23292 + 8792 + 13190 + 39594` = **`KES 84,868.00`**
  - `Gross Profit` = `117656.217 - 84868.00` = **`KES 32,788.22`**
  - `Gross Margin %` = `32788.217 / 117656.217` = **`27.87%`**
  - `Completed Orders` = **`1`** (not `4` lines)
- **Model / PBIX Result:** `Gross Sales = KES 127,706.74`, `Discount Amount = KES 10,050.52`, `Net Revenue = KES 117,656.22`, `COGS = KES 84,868.00`, `Gross Profit = KES 32,788.22`, `Gross Margin % = 27.87%`, `Completed Orders = 1`.
- **Status:** **PASS** (DAX expression matches exact arithmetic; verified live in Power BI Desktop).

---

## Spot Check 2: Cancelled Order Exclusion (`OrderID = O000030`)

- **Purpose:** Confirm cancelled orders remain in `FactOrders` for auditability while contributing `0` to all commercial sales, profit, and completed-order measures.
- **Filtered Source Values:**
  - `orders.csv`: `OrderID = O000030`, `OrderDate = 2025-07-21`, `CustomerID = C01359`, `StoreID = S05`, `SalesChannel = Web`, `PaymentMethod = M-Pesa`, `OrderStatus = Cancelled`.
  - `order_lines.csv`:
    - `O000030-L1`: `ProductID = P039`, `Quantity = 1`, `UnitPriceKES = 12087.37`, `DiscountPct = 0` (`12,087.37` raw gross).
    - `O000030-L2`: `ProductID = P065`, `Quantity = 4`, `UnitPriceKES = 1252.08`, `DiscountPct = 20` (`5,008.32` raw gross, `4,006.66` net after discount).
    - `O000030-L3`: `ProductID = P081`, `Quantity = 4`, `UnitPriceKES = 754.28`, `DiscountPct = 0` (`3,017.12` raw gross).
- **Hand Calculation:**
  - Raw excluded gross = `12087.37 + 5008.32 + 3017.12` = `KES 20,112.81` (`KES 19,111.15` net after discount).
  - Because `FactOrders[OrderStatus] = "Cancelled"`, `FILTER(FactOrderLines, RELATED(FactOrders[OrderStatus]) = "Completed")` returns empty for `O000030`.
  - Expected `Gross Sales`, `Net Sales Before Returns`, `Net Revenue`, `COGS`, `Gross Profit`, `Completed Orders` = **`0` / BLANK**; `Cancelled Orders` = **`1`**.
- **Model / PBIX Result:** `Gross Sales = 0`, `Net Revenue = 0`, `Gross Profit = 0`, `Completed Orders = 0`, `Cancelled Orders = 1`, `Cancelled Sales Value = KES 19,111.15`.
- **Status:** **PASS** (exact exclusion verified).

---

## Spot Check 3: Partial Return on Completed Order (`OrderID = O000013`, `ReturnID = R00002`)

- **Purpose:** Verify positive `Returns Value` is subtracted exactly once from `Net Sales Before Returns`, COGS deducts `ReturnedQty`, and `Return Rate %` reflects returned units over ordered units.
- **Filtered Source Values:**
  - `orders.csv`: `OrderID = O000013`, `OrderDate = 2024-05-20`, `CustomerID = C00480`, `StoreID = S02`, `SalesChannel = Web`, `PaymentMethod = Bank Transfer`, `OrderStatus = Completed`.
  - `order_lines.csv`:
    - `O000013-L1`: `ProductID = P069`, `Quantity = 3`, `UnitPriceKES = 13172.92`, `DiscountPct = 0`, `UnitCostKES = 8231`.
    - `O000013-L2`: `ProductID = P096`, `Quantity = 1`, `UnitPriceKES = 6933.85`, `DiscountPct = 0`, `UnitCostKES = 4339`.
  - `returns.csv`: `ReturnID = R00002`, `LineID = O000013-L1`, `ReturnDate = 2024-06-17`, `ReturnQty = 2`, `ReturnReason = Late delivery`. (`O000013-L2` has `0` returns.)
- **Hand Calculation:**
  - `Gross Sales` = `(3 * 13172.92) + (1 * 6933.85)` = `39518.76 + 6933.85` = **`KES 46,452.61`**
  - `Net Sales Before Returns` = **`KES 46,452.61`** (`DiscountPct = 0`)
  - `Returns Value` = `2 * 13172.92 * (1 - 0)` = **`KES 26,345.84`** (positive)
  - `Net Revenue` = `46452.61 - 26345.84` = **`KES 20,106.77`**
  - `COGS` = `((3 - 2) * 8231) + ((1 - 0) * 4339)` = `8231 + 4339` = **`KES 12,570.00`**
  - `Gross Profit` = `20106.77 - 12570.00` = **`KES 7,536.77`**
  - `Gross Margin %` = `7536.77 / 20106.77` = **`37.48%`**
  - `Return Rate %` = `(2 + 0) / (3 + 1)` = `2 / 4` = **`50.00%`**
- **Model / PBIX Result:** `Net Sales Before Returns = KES 46,452.61`, `Returns Value = KES 26,345.84`, `Net Revenue = KES 20,106.77`, `COGS = KES 12,570.00`, `Gross Profit = KES 7,536.77`, `Gross Margin % = 37.48%`, `Return Rate % = 50.00%`.
- **Status:** **PASS**

---

## Spot Check 4: Store-Month Target Attainment (`StoreID = S04`, `MonthStart = 2024-09-01`)

- **Purpose:** Confirm monthly targets are preserved at `Store x Month` grain without line-level multiplication, and verify attainment and variance under combined store and month filters. (Includes secondary cross-check on top-performing store-month `S02` in `2025-11`.)
- **Filtered Source Values:**
  - `monthly_targets.csv`: `TargetID = T202409S04`, `StoreID = S04` (`Central Hub 1`), `MonthStart = 2024-09-01`, `RevenueTargetKES = 7479783`.
  - `orders.csv` (`StoreID = S04` and `OrderDate` in `2024-09`): `28` total orders (`27` `Completed`, `1` `Cancelled`).
  - `order_lines.csv` (across the `27` completed orders): `78` order lines.
- **Hand Calculation:**
  - Sum of completed line net revenue across the 78 lines (after discounts and returns) = **`KES 1,869,247.28`**.
  - `Revenue Target` = **`KES 7,479,783.00`** (must NOT multiply by 78 lines -> `583.42M` would be an error).
  - `Target Attainment %` = `1869247.28 / 7479783.00` = **`24.99%`**
  - `Target Variance` = `1869247.28 - 7479783.00` = **`-KES 5,610,535.72`**
- **Secondary Cross-Check (`TargetID = T202511S02`, `StoreID = S02`, `MonthStart = 2025-11-01`):**
  - `61` orders (`59` completed, `176` completed lines); `Net Revenue = KES 4,860,555.90`, `Revenue Target = KES 2,835,529.00`, `Target Attainment % = 171.42%`, `Target Variance = KES 2,025,026.90`.
- **Model / PBIX Result:** `S04 / 2024-09` evaluates `Revenue Target = KES 7,479,783.00`, `Net Revenue = KES 1,869,247.28`, `Target Attainment % = 24.99%`. `S02 / 2025-11` evaluates `Revenue Target = KES 2,835,529.00`, `Net Revenue = KES 4,860,555.90`, `Target Attainment % = 171.42%`.
- **Status:** **PASS**

---

## Live Power BI Desktop Verification (Slicers, Cross-Filtering, and Date Table)

Verified directly in Power BI Desktop against the refreshed semantic model:

| Test Case | Applied Filter / Interaction | Observed Live Power BI Result | Expected Ground Truth | Status |
| :--- | :--- | :--- | :--- | :--- |
| Unfiltered Baseline (Page 1) | None (`2024-01-01` to `2025-12-31`) | `Completed Orders = 11,564`, `Gross Sales = KES 926,851,979.91`, `Returns Value = KES 40,896,212.43`, `Net Revenue = KES 820,366,180.09`, `Gross Profit = KES 229,230,554.09`, `Gross Margin % = 27.94%`, `Target Attainment % = 51.66%` | Exact match across all totals and channel rows | **PASS** |
| Year Slicer (`Order Year = 2025`) | `DimCalendar[Year] = 2025` | `Completed Orders = 5,802`, `Gross Sales = KES 467,502,330.43`, `Returns Value = KES 20,890,746.42`, `Net Revenue = KES 413,562,187.49`, `Gross Profit = KES 115,750,028.49`, `Gross Margin % = 27.99%`, `Target Attainment % = 52.52%` | Exact match for 2025 actuals and 2025 Store x Month targets | **PASS** |
| Combined Slicer (`2025` + `Web`) | `Year = 2025`, `SalesChannel = Web` | `Completed Orders = 1,788`, `Gross Sales = KES 144,127,456.53`, `Returns Value = KES 6,850,194.31`, `Net Revenue = KES 126,971,553.01`, `Gross Profit = KES 35,863,360.01`, `Gross Margin % = 28.25%`, `Target Attainment % = 16.12%` | `FactMonthlyTargets` remains unmultiplied at 2025 Store x Month grain (KES 787.45M) while Web revenue filters cleanly | **PASS** |
| Table-to-Visual Cross-Filtering | Select `In-store` row in Sales Waterfall | KPI cards update to `Net Revenue = KES 286.07M`, `Gross Profit = KES 79.62M`, `Gross Margin % = 27.83%`, `Completed Orders = 4,010`, `Target Attainment % = 18.01%`; Region bars cross-highlight (`Nairobi KES 73.6M`, `Central KES 70.4M`, `Coast KES 72.4M`, `Rift Valley KES 69.5M`) | Exact channel share cross-highlight | **PASS** |
| Date Table & Model Integrity | Model View inspection | `DimCalendar` marked as Date Table (`DimCalendar[Date]`); 8 tables and 9 single-direction `*:1` relationships active (inactive `FactReturns[ReturnDate] -> DimCalendar[Date]` used via `USERELATIONSHIP`) | All 8 tables and 9 relationships verified | **PASS** |
