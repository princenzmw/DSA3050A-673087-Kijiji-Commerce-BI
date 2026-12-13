# Kijiji Commerce BI Solution (DSA 3050A Practical Examination)

**Student:** Prince NZAMUWE  
**Registration Number:** 673087  
**Course:** DSA 3050A - Business Intelligence & Data Visualization  
**Repository:** `DSA3050A-673087-Kijiji-Commerce-BI`  
**Currency:** Kenyan Shillings (KES)  
**Period:** 2024-01-01 to 2025-12-31 (Order Dates); return events extend to 2026-01-29  
**Live Published Report:** <a href="https://app.powerbi.com/view?r=eyJrIjoiMWQwYjkwMmMtMDc5YS00NzE3LTk0NjItZTlhN2U5NWY1OWJkIiwidCI6IjE2ZDgzZWU2LTI1NGEtNDY5ZC1hNmNjLTU0ZTJjYTIzMTNlNyIsImMiOjh9&pageName=Page1_Executive" target="_blank" rel="noopener noreferrer">Open Interactive Power BI Service Dashboard</a>  

> **Synthetic Data Notice:** All records in `data/raw/` represent fictional Kijiji Commerce operations created for academic assessment and do not reflect actual customer or company transactions.

---

## 1. Business Case and Project Aims

Kijiji Commerce operates 12 outlets across four Kenyan regions (9 physical Retail stores and 3 Online Fulfilment centres) selling 120 SKUs across In-store, Web, Mobile App, and Marketplace channels. Prior management reporting overstated commercial results because cancelled orders (`436` orders) and product returns (`2,353` return events) were not handled consistently, leaving store attainment and gross margin unclear.

This project delivers an end-to-end Power BI system that profiles raw CSVs without modifying source inputs, cleans data in Power Query M, organizes facts and dimensions in a star-constellation schema, computes explicit DAX measures validated against manual spot checks, and presents findings across a four-page interactive dashboard and executive summary.

---

## 2. Tools and Environment

- **BI Authoring:** Power BI Desktop (PBIP / TMDL / PBIR + `.pbix` deliverable)
- **Data Profiling & Validation:** Python 3.12 (`csv`, `datetime`, `collections`)
- **Version Control:** Git + GitHub (`princenzmw/DSA3050A-673087-Kijiji-Commerce-BI`)
- **PDF Export:** Chromium headless print-to-PDF (`docs/executive_summary.pdf`)

---

## 3. Repository Structure and Dataset Inventory

```text
DSA3050A-673087-Kijiji-Commerce-BI/
├── README.md
├── .gitignore
├── data/
│   └── raw/
│       ├── DATA_DICTIONARY_AND_RULES.txt
│       ├── customers.csv              (2,200 rows, 5 cols - CustomerID)
│       ├── monthly_targets.csv        (288 rows, 4 cols - TargetID, StoreID x MonthStart)
│       ├── order_lines.csv            (36,073 rows, 7 cols - LineID)
│       ├── orders.csv                 (12,000 rows, 7 cols - OrderID)
│       ├── products.csv               (120 rows, 7 cols - ProductID)
│       ├── returns.csv                (2,353 rows, 5 cols - ReturnID)
│       └── stores.csv                 (12 rows, 4 cols - StoreID)
├── powerbi/
│   └── Kijiji_Commerce_Management_Report.pbix
├── docs/
│   ├── data_profile.md
│   ├── data_quality_log.md
│   ├── model_design.md
│   ├── dax_measures.md
│   ├── validation_tests.md
│   └── executive_summary.pdf
└── screenshots/
    ├── PowerQuery_before_after.png
    ├── model_view.png
    ├── page_01_executive.png
    ├── page_02_sales_customers.png
    ├── page_03_returns_profit.png
    └── page_04_targets.png
```

---

## 4. Setup and Refresh Instructions

1. Clone this repository locally:
   ```bash
   git clone https://github.com/princenzmw/DSA3050A-673087-Kijiji-Commerce-BI.git
   ```
2. Open `powerbi/Kijiji_Commerce_Management_Report.pbix` in **Power BI Desktop**.
3. If your local clone path differs from the author's machine, update the single Power Query folder parameter:
   - Click **Transform data** -> **Edit parameters**.
   - Set `pDataFolder` to the absolute path of your local `data\raw` directory (no trailing backslash, e.g. `C:\Users\<user>\DSA3050A-673087-Kijiji-Commerce-BI\data\raw`).
   - Click **OK**, then **Close & Apply** -> **Refresh**.
4. Confirm all 8 model tables refresh with zero errors and check `IsLineRateValid` / `IsReturnQtyValid` audit flags (`true` across all 36,073 lines).

---

## 5. Dimensional Model and Relationships

The semantic model uses a **star-constellation schema** (single-direction `1:*` filtering, no circular paths, no bidirectional filters):

```text
                       +----------------+
                       |  DimCalendar   | (Marked as Date Table: 2024-01-01 to 2026-01-31)
                       +----------------+
                      /        |         \  (inactive: ReturnDate)
             1:*     /         | 1:*      \ 1:*
                    v          v           v
+----------+ 1:*  +------------+       +-------------------+
| DimStore |----->| FactOrders |       | FactMonthlyTargets| (Store x Month: 288 rows)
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
| DimProduct |-------------+  | FactReturns | (Return events: 2,353 rows)
+------------+                +-------------+
```

- **Order-line return safety:** `ReturnsByLine` aggregates `ReturnQty` by `LineID` in Power Query (`Table.Group`) before left-merging onto `FactOrderLines`, preventing multiple returns per line from multiplying order-line revenue or COGS.
- **Target grain safety:** `FactMonthlyTargets` joins only to `DimStore` and `DimCalendar`, so `SalesChannel` or `Category` slicers never duplicate or distort targets.
- **Date handling:** Active `DimCalendar[Date] -> FactOrders[OrderDate]` drives commercial performance; inactive `DimCalendar[Date] -> FactReturns[ReturnDate]` supports return-event timing via `USERELATIONSHIP`. See [docs/model_design.md](docs/model_design.md).

---

## 6. Core Metric Definitions

All metrics enforce `OrderStatus = "Completed"` and format currency in `KES`:

| Metric | Definition | Full-Period Result |
|---|---|---:|
| `Gross Sales` | `SUMX` of `Quantity * UnitPriceKES` (completed orders) | KES 926,851,979.91 |
| `Discount Amount` | `SUMX` of `Quantity * UnitPriceKES * DiscountPct / 100` (blanks = `0`) | KES 65,589,587.40 |
| `Net Sales Before Returns` | `[Gross Sales] - [Discount Amount]` | KES 861,262,392.51 |
| `Returns Value` | `SUMX` of `ReturnedQty * UnitPriceKES * (1 - DiscountPct / 100)` | KES 40,896,212.43 |
| `Net Revenue` | `[Net Sales Before Returns] - [Returns Value]` (excludes `ShippingKES`) | KES 820,366,180.09 |
| `COGS` | `SUMX` of `(Quantity - ReturnedQty) * UnitCostKES` | KES 591,135,626.00 |
| `Gross Profit` | `[Net Revenue] - [COGS]` | KES 229,230,554.09 |
| `Gross Margin %` | `DIVIDE([Gross Profit], [Net Revenue], 0)` | 27.94% |
| `Completed Orders` | `DISTINCTCOUNT(FactOrderLines[OrderID])` for completed orders | 11,564 |
| `Average Order Value` | `DIVIDE([Net Revenue], [Completed Orders], 0)` | KES 70,941.39 |
| `Return Rate %` | `DIVIDE([Units Returned], [Units Ordered], 0)` (unit-based: `4,067 / 86,383`) | 4.71% |
| `Revenue Target` | `SUM(FactMonthlyTargets[RevenueTargetKES])` | KES 1,588,090,278.00 |
| `Target Attainment %` | `DIVIDE([Net Revenue], [Revenue Target], 0)` | 51.66% |

Full DAX definitions and filter-context explanations are in [docs/dax_measures.md](docs/dax_measures.md). Worked spot checks (`O000001`, `O000030`, `O000013`, `S04 / 2024-09`, `S02 / 2025-11`) are in [docs/validation_tests.md](docs/validation_tests.md).

---

## 7. Report-Page Guide

1. **Page 1 - Executive Overview:** Five headline KPI cards (`Net Revenue`, `Gross Profit`, `Gross Margin %`, `Completed Orders`, `Target Attainment %`), monthly revenue vs target trend (`2024-01` to `2025-12`), channel and regional breakdowns, sales waterfall table, and `Year`, `Date`, `Region`, `SalesChannel` slicers.
2. **Page 2 - Sales & Customers:** Category and brand comparisons, `Consumer` / `SME` / `Corporate` donut chart, 12-store comparative bar chart, county demand breakdown, product ranking table, and `Year`, `AcquisitionChannel`, `CustomerSegment`, `Category` slicers.
3. **Page 3 - Returns & Profitability:** Pre-return vs post-return KPIs, return losses by reason (`Wrong item`, `Late delivery`, `Damaged`, `Not as expected`), `OrderDate` vs `ReturnDate` timing comparison, subcategory gross margin ranking, high-return SKU watchlist (`P108`, `P111`, `P116`), and category/brand/store-type slicers.
4. **Page 4 - Target Monitoring & Decisions:** Store-month target vs actual trend, store attainment ranking (`48.42%` to `55.05%`), store scorecard, management decision panel, and supported target-grain slicers (`Year`, `Region`, `StoreType`, `StoreName`).
5. **Hidden Report-Page Tooltip (`Commercial Tooltip`):** Hover summary displaying `Net Revenue`, `Gross Profit`, `Gross Margin %`, `Return Rate %`, `Completed Orders`, and `Target Attainment %`.

---

## 8. Dashboard & Semantic Model Previews

> Interactive web version: <a href="https://app.powerbi.com/view?r=eyJrIjoiMWQwYjkwMmMtMDc5YS00NzE3LTk0NjItZTlhN2U5NWY1OWJkIiwidCI6IjE2ZDgzZWU2LTI1NGEtNDY5ZC1hNmNjLTU0ZTJjYTIzMTNlNyIsImMiOjh9&pageName=Page1_Executive" target="_blank" rel="noopener noreferrer">View Published Power BI Report (opens in new tab where supported)</a>

### Page 1: Executive Overview
![Executive Overview](screenshots/page_01_executive.png)

### Page 2: Sales & Customers
![Sales & Customers](screenshots/page_02_sales_customers.png)

### Page 3: Returns & Profitability
![Returns & Profitability](screenshots/page_03_returns_profit.png)

### Page 4: Target Monitoring & Management Decisions
![Target Monitoring](screenshots/page_04_targets.png)

### Semantic Model & Power Query Profiling
| Semantic Model (Star-Constellation Schema) | Power Query Cleaning & Profiling |
| :---: | :---: |
| ![Model View](screenshots/model_view.png) | ![Power Query Profiling](screenshots/PowerQuery_before_after.png) |

---

## 9. Key Findings and Known Limitations

- **Eliminated revenue overstatement:** Filtering out `436` cancelled orders (`KES 32.34M` net after discount) and deducting `KES 40.90M` in returns removes `KES 73.24M` (`+8.93%`) of overstated revenue, leaving `KES 820.37M` `Net Revenue` (`+1.66%` YoY from `KES 406.80M` in 2024 to `KES 413.56M` in 2025).
- **Margin dispersion & discount leakage:** `Office` (`30.53%` GM) outperforms `Electronics` (`24.03%` GM) and `Lifestyle - Sports` (`20.22%` GM). Promotional discounts (`15%` to `20%`) pushed `612` order lines below `UnitCostKES`.
- **Returns drivers:** `Wrong item` (`KES 11.13M`) and `Late delivery` (`KES 10.46M`) generate `52.80%` of return losses; `S04 Central Hub 1` posts the highest store return rate (`5.10%`) and lowest target attainment (`48.42%`).
- **Target calibration gap:** Only `20` of `288` store-months (`6.94%`) met `100%` of target (`51.66%` overall attainment) because monthly targets average `KES 66.17M` against `KES 34.18M` actual monthly revenue.
- **Preserved data anomalies:** `740` orders have `OrderDate < Customer.JoinDate`, `1,028` `In-store` orders map to `Online Fulfilment` stores, and `9,560` `In-store` lines carry `ShippingKES > 0`. All were preserved and logged in [docs/data_quality_log.md](docs/data_quality_log.md).

---

## 10. Authorship and AI-Assistance Disclosure

- **Author:** Prince NZAMUWE (Student ID: 673087).
- **AI-Assistance Disclosure:** Google Antigravity (Gemini) assisted with Python data profiling, PBIP/TMDL/PBIR file scaffolding, documentation structuring, and HTML-to-PDF rendering. All business rules, Power Query transformations, DAX formulas, validation spot checks, and analytical interpretations were independently verified against the raw datasets.
