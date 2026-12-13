# Source Data Inventory and Profiling Report

**Scenario:** Kijiji Commerce (synthetic Kenyan omnichannel retail dataset)
**Reporting Window:** 2024-01-01 to 2025-12-31 (order dates); return dates extend to 2026-01-29
**Currency:** Kenyan Shillings (KES)

All seven CSV source files in `data/raw/` remain untouched. Column counts, row counts, key integrity, and quality anomalies below were verified directly against the raw files prior to Power Query transformation.

---

## 1. Source Inventory Table

| File Name | Rows | Cols | Grain (1 row per...) | Primary Key | Foreign Keys | Raw Date / Numeric Fields |
|---|---:|---:|---|---|---|---|
| `stores.csv` | 12 | 4 | Store outlet | `StoreID` | None | None |
| `products.csv` | 120 | 7 | Product SKU | `ProductID` | None | `UnitCostKES` (int), `ListPriceKES` (decimal) |
| `customers.csv` | 2,200 | 5 | Registered customer | `CustomerID` | None | `JoinDate` (date: `YYYY-MM-DD`) |
| `orders.csv` | 12,000 | 7 | Customer order | `OrderID` | `CustomerID`, `StoreID` | `OrderDate` (mixed text/date: `YYYY-MM-DD` and `DD/MM/YYYY`) |
| `order_lines.csv` | 36,073 | 7 | Order line item | `LineID` | `OrderID`, `ProductID` | `Quantity` (int), `UnitPriceKES` (decimal), `DiscountPct` (int with blanks), `ShippingKES` (decimal) |
| `returns.csv` | 2,353 | 5 | Return event | `ReturnID` | `LineID` | `ReturnDate` (date: `YYYY-MM-DD`), `ReturnQty` (int) |
| `monthly_targets.csv` | 288 | 4 | Store and calendar month | `TargetID` | `StoreID` | `MonthStart` (date: `YYYY-MM-DD`), `RevenueTargetKES` (int/currency) |

---

## 2. Schema and Field-Level Profile

### `stores.csv` (12 rows, 4 columns)
- `StoreID` (Text, PK): 12 distinct values (`S01` to `S12`), 0 nulls, 0 duplicates.
- `StoreName` (Text): 12 distinct names (`Nairobi Hub 1` through `Rift Valley Hub 3`).
- `Region` (Text): 4 distinct regions (`Central`, `Coast`, `Nairobi`, `Rift Valley`), 3 stores each.
- `StoreType` (Text): `Retail` (9 stores) and `Online Fulfilment` (3 stores: `S04`, `S08`, `S12`).

### `products.csv` (120 rows, 7 columns)
- `ProductID` (Text, PK): 120 distinct values (`P001` to `P120`), 0 nulls, 0 duplicates.
- `ProductName` (Text): 120 distinct labels.
- `Category` (Text): 7 raw distinct values caused by padding/case errors (`Electronics`: 30, `Home`: 29, `' home '`: 1, `Lifestyle`: 29, `' lifestyle '`: 1, `Office`: 29, `' office '`: 1). Should be 4 categories of 30 SKUs each.
- `Subcategory` (Text): 11 distinct labels (`Furniture` appears 20 times: 10 under `Home`, 10 under `Office`; the other 10 subcategories have 10 SKUs each).
- `Brand` (Text): 4 brands (`Astra`, `Kifaru`, `Nova`, `Urban`), 30 SKUs each.
- `UnitCostKES` (Whole Number): min `353`, max `13,805`, 0 nulls, 0 negatives.
- `ListPriceKES` (Decimal Number): min `418.79`, max `23,675.14`, 0 nulls, 0 negatives. All list prices exceed unit cost.

### `customers.csv` (2,200 rows, 5 columns)
- `CustomerID` (Text, PK): 2,200 distinct values (`C00001` to `C02200`), 0 nulls, 0 duplicates.
- `CustomerSegment` (Text): `Consumer` (1,543), `SME` (524), `Corporate` (133).
- `County` (Text): 7 counties (`Mombasa` 337, `Machakos` 324, `Kiambu` 318, `Nakuru` 318, `Nairobi` 313, `Uasin Gishu` 303, `Kisumu` 287).
- `JoinDate` (Date): 100% `YYYY-MM-DD`, spanning `2022-01-01` to `2024-11-14`, 0 nulls.
- `AcquisitionChannel` (Text): `Organic` (583), `Social` (567), `Referral` (528), `Paid Search` (522).

### `orders.csv` (12,000 rows, 7 columns)
- `OrderID` (Text, PK): 12,000 distinct values (`O000001` to `O012000`), 0 nulls, 0 duplicates.
- `OrderDate` (Text -> Date): Mixed formats. 11,708 rows use ISO `YYYY-MM-DD`; 292 rows (2.43%, every 41st order starting at `O000041`) use `DD/MM/YYYY` (174 have day > 12, 118 have both day and month <= 12, 0 have month > 12 in the second position). Parsed span: `2024-01-01` to `2025-12-31`.
- `CustomerID` (Text, FK): 0 missing keys against `customers.csv`.
- `StoreID` (Text, FK): 0 missing keys against `stores.csv`.
- `SalesChannel` (Text): 8 raw distinct values due to leading/trailing spaces and lowercase (`In-store`: 4,081, `' in-store '`: 92, `Web`: 3,640, `' web '`: 61, `Mobile App`: 2,845, `' mobile app '`: 50, `Marketplace`: 1,208, `' marketplace '`: 23). Total dirty rows: 226 (1.88%).
- `PaymentMethod` (Text): `M-Pesa` (6,594), `Card` (2,411), `Bank Transfer` (1,750), `Cash` (1,245).
- `OrderStatus` (Text): `Completed` (11,564, 96.37%) and `Cancelled` (436, 3.63%).

### `order_lines.csv` (36,073 rows, 7 columns)
- `LineID` (Text, PK): 36,073 distinct values, 0 nulls, 0 duplicates. Average 3.01 lines per order; 0 orders lack lines.
- `OrderID` (Text, FK): 0 missing keys against `orders.csv`.
- `ProductID` (Text, FK): 0 missing keys against `products.csv`.
- `Quantity` (Whole Number): integers `1` to `4`, 0 nulls, 0 negatives/zeros.
- `UnitPriceKES` (Decimal Number): min `418.79`, max `23,675.14`. Matches `products.csv[ListPriceKES]` on all 36,073 lines.
- `DiscountPct` (Whole/Decimal Number): discrete values `0` (15,172), `5` (5,029), `10` (5,130), `15` (5,065), `20` (5,138), and blank `""` (539 rows, 1.49%). Raw CSV blanks prevent clean numeric typing and risk null propagation in arithmetic if untreated.
- `ShippingKES` (Decimal Number): min `0`, max `400`, 0 nulls, 8,879 zero-shipping lines.

### `returns.csv` (2,353 rows, 5 columns)
- `ReturnID` (Text, PK): 2,353 distinct values (`R00001` to `R02353`), 0 nulls, 0 duplicates.
- `LineID` (Text, FK): 2,353 distinct `LineID` values (max 1 return row per `LineID` in this snapshot), 0 missing keys against `order_lines.csv`, 0 returns linked to `Cancelled` orders.
- `ReturnDate` (Date): 100% `YYYY-MM-DD`, spanning `2024-01-05` to `2026-01-29` (66 return events occur in January 2026 for December 2025 orders). All return dates occur 2 to 30 days after `OrderDate` (mean 16.37 days).
- `ReturnQty` (Whole Number): integers `1` to `4`, 0 nulls, 0 cases where `ReturnQty > Quantity`.
- `ReturnReason` (Text): `Wrong item` (624), `Damaged` (596), `Late delivery` (577), `Not as expected` (556).

### `monthly_targets.csv` (288 rows, 4 columns)
- `TargetID` (Text, PK): 288 distinct values (`T202401S01` to `T202512S12`), 0 nulls, 0 duplicates.
- `StoreID` (Text, FK): 12 stores x 24 months = 288 rows, 0 missing stores, 0 duplicate `(StoreID, MonthStart)` pairs.
- `MonthStart` (Date): `2024-01-01` to `2025-12-01`, 100% `YYYY-MM-DD`.
- `RevenueTargetKES` (Currency/Decimal): min `2,524,876`, max `8,488,715`, total `1,588,090,278`.

---

## 3. Summary of Conditions Verified Present vs Absent

| Condition Investigated | Status in Raw Data | Evidence / Count |
|---|---|---|
| Mixed `OrderDate` formats | Present | 292 rows in `DD/MM/YYYY` alongside 11,708 rows in `YYYY-MM-DD` |
| Blank `DiscountPct` values | Present | 539 order lines have empty string `""` (must become `0` per Rule 9) |
| Irregular categorical whitespace/case | Present | 226 `orders.SalesChannel` rows; 3 `products.Category` rows (`P031`, `P062`, `P093`) |
| Cancelled orders in sales table | Present | 436 orders (`KES 34,758,809.11` raw gross; must be excluded in DAX, not deleted) |
| Orders dated before `Customer.JoinDate` | Present (unresolved) | 740 orders have `OrderDate < JoinDate` (flagged, not deleted) |
| Net unit price below `UnitCostKES` | Present (unresolved) | 612 lines fall below `UnitCostKES` after discount (flagged, not deleted) |
| Channel vs StoreType / Shipping mismatch | Present (domain note) | 1,028 `In-store` orders on `Online Fulfilment` stores; 9,560 `In-store` lines with `ShippingKES > 0` |
| Duplicate primary keys / orphan FKs | Absent | 0 duplicate PKs and 0 orphan FKs across all 7 tables |
| `ReturnQty > Quantity` or returns on cancelled orders | Absent | 0 violations across all 2,353 returns |
| Multiple return rows per `LineID` | Absent in snapshot | Max 1 row per `LineID`; GroupBy safeguard still implemented in Power Query |
