# SWYNEX — Build Management KPI Dashboard

Simulated **Retail Profitability** project (Task 03) for the SWYNEX Data Analyst Internship.  
> **Note:** All datasets and metrics in this repository use **synthetic practice data** (USD convention) for educational/portfolio purposes only. No real customer, student, or confidential records are included.

---

## Project Overview
This repository delivers an executive-ready **Management KPI Dashboard** with interactive **Region** and **Month** filters, dynamic KPI cards, visual trend/profitability comparisons, and full reconciliation against validated totals.

### Repository Contents
| File | Description |
| :--- | :--- |
| `retail-sales-raw.csv` | Original supplied practice input (525 records, 8 fields) |
| `data-dictionary.csv` | Supplied field definitions and units |
| `kpi-dashboard.xlsx` | Interactive Excel dashboard (`Dashboard`, `Summary_Tables`, `Clean_Data`) |
| `dashboard-validation.xlsx` | Reconciliation of `All` and `North` Net Sales (`$0.00` variance) |
| `validation-template.csv` | Test log for Normal, Missing/Empty, and Constraint Violation cases (`T01`–`T03`) |
| `README.md` | Documentation of workflow, assumptions, validation, and limitations |

---

## Original-to-Output Workflow

### 1. Data Cleaning (`retail-sales-raw.csv` → `Clean_Data`)
- **Starting records:** `525` rows, `8` columns (`order_id`, `date`, `region`, `category`, `quantity`, `unit_price`, `unit_cost`, `returned`).
- **Exact duplicates removed:** `25` rows → `500` unique rows.
- **Text standardization:** Trimmed whitespace and title-cased `region` and `category` (e.g., `home ` → `Home`, `electronics ` → `Electronics`).
- **Invalid/missing rows excluded:** `10` rows with `invalid-date` and `7` additional rows with missing `unit_price` (`ORD-0086` had both) → **`483` clean records** remaining.
- **Date range:** `2026-01-01` to `2026-05-30`.

### 2. Financial Calculations
- `gross_sales = quantity × unit_price`
- `net_sales = 0` if `returned = 1`, else `gross_sales`
- `total_cost = 0` if `returned = 1`, else `quantity × unit_cost`
- `gross_profit = net_sales - total_cost`
- `gross_margin_% = gross_profit / net_sales`
- `return_rate_% = returned_orders / total_orders`

### 3. Dashboard Features (`kpi-dashboard.xlsx`)
- **Interactive Filters:** Dropdown lists for **Region** (`All`, `East`, `North`, `South`, `West`) and **Month** (`All`, `2026-01` to `2026-05`) on the `Dashboard` tab.
- **KPI Cards (Formula-Driven):** Net Sales, Gross Profit, Gross Margin %, Return Rate %, Filtered Orders, and a `No Data` / `OK` status indicator.
- **Visuals:**
  - Monthly Net Sales & Gross Profit (line chart)
  - Category Net Sales & Gross Profit (column chart)
  - Regional Net Sales & Gross Profit (column chart)

---

## Key KPI Results (Clean Dataset, n = 483)
- **Net Sales:** `$699,180.00`
- **Total Cost:** `$454,517.12`
- **Gross Profit:** `$244,662.88`
- **Gross Margin %:** `34.99%`
- **Return Rate:** `8.07%` (`39` / `483` orders)

### Breakdown by Region
| Region | Orders | Returned | Net Sales | Gross Profit | Margin % | Return Rate |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| East | 137 | 10 | $183,530.00 | $65,032.88 | 35.43% | 7.30% |
| North | 126 | 11 | $177,930.00 | $64,348.53 | 36.17% | 8.73% |
| South | 113 | 11 | $142,400.00 | $47,809.49 | 33.57% | 9.73% |
| West | 107 | 7 | $195,320.00 | $67,471.98 | 34.54% | 6.54% |

---

## Validation & Reconciliation

### 1. KPI Reconciliation (`dashboard-validation.xlsx`)
| Filter | Expected Net Sales | Actual Net Sales | Difference | Status |
| :--- | ---: | ---: | ---: | :--- |
| All | $699,180.00 | $699,180.00 | $0.00 | PASS |
| North | $177,930.00 | $177,930.00 | $0.00 | PASS |

### 2. Test Cases (`validation-template.csv`)
| Test ID | Case | Expected | Observed | Result |
| :--- | :--- | :--- | :--- | :--- |
| T01 | Normal input | Unfiltered Net Sales = `$699,180.00`; North = `$177,930.00`; Margin = `34.99%`; Return Rate = `8.07%` | Matches expected values exactly (`483` clean rows) | PASS |
| T02 | Missing or empty input | Exclude `10` invalid dates & `7` remaining missing `unit_price` rows; empty filter shows `0` / `No Data` | Excluded rows removed from `Clean_Data`; dashboard status handles `0` rows safely | PASS |
| T03 | Constraint violation | Remove `25` duplicates and normalize casing (`home` vs `Home`) to prevent double-counting | Deduplicated `525` → `500` unique rows; `4` unified regions & `4` unified categories | PASS |

---

## Assumptions & Limitations
- **Returned orders:** Treated as full reversals (`Net Sales = 0`, `Total Cost = 0`, `Gross Profit = 0`).
- **Missing/invalid values:** Rows with missing `unit_price` or `invalid-date` are excluded rather than imputed to avoid distorting totals.
- **Currency & scope:** Figures are synthetic practice units displayed in USD convention.
- **Charts vs. Filters:** The KPI cards dynamically update via `SUMIFS`/`COUNTIFS` when changing the **Region** and **Month** dropdowns. The three charts are backed by the static `Summary_Tables` tab for clean cross-platform compatibility in Excel and spreadsheet viewers.
