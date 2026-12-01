# Elevator Operations & Investment Readiness

**Portfolio project #002 — Oleksandr Umanets**  
Excel | Operational Analytics | Data Quality | Investment Readiness

[Українська версія](README_UK.md)

> This is a public demonstration model inspired by practical grain-storage business questions. All transaction records, clients, dates, quantities, quality measurements and storage capacities are synthetic. No actual company results, financial returns or proven savings are claimed.

## Business problem
Management and prospective investors need to understand grain inventory movements, the reconciliation of stock records, storage capacity, client concentration, grain quality, and the information required for an investment assessment. Accounting records alone do not establish physical inventory, ownership or business profitability.

## Analysis and results

| Metric | Demonstration result | Business interpretation |
|---|---:|---|
| Net receipts | 11,200.000 t | External inbound grain |
| External dispatch | 2,000.000 t | External outbound grain; transfers excluded |
| Calculated net inventory | 12,107.787 t | Reconciled book estimate, not physical inventory |
| Largest client concentration | 75.0% | Share of positive client/crop balances |
| Unknown storage capacity | 6,728.027 t | 51.2% of positive location movement balances |
| Negative client/crop balances | 120.035 t | Requires reconciliation; not evidence of physical shortage |
| Negative location balances after deductions | 122.944 t | Requires review of movement and allocation records |
| Corn weighted-average intake moisture | 24.61% | Above the illustrative 14% baseline |
| Receipts lacking a quality measurement | 152.777 t | Incomplete calculation basis |

The scenario demonstrates why inventory and operational data should be reconciled before estimating profitability or enterprise value. An interactive service-volume scenario uses five user-supplied tariffs. Actual revenue, EBITDA and valuation remain unavailable without supporting financial records.

## Financial analysis — tariff scenario

| Service | Potential volume | Rate (UAH/unit) | Scenario revenue (UAH) |
|---|---:|---:|---:|
| Intake | 11,200 t | 120 | 1,344,000.00 |
| Drying | 70,334.33089 tonne-percentage points | 200 | 14,066,866.18 |
| Cleaning | 11,200 t | 70 | 784,000.00 |
| Storage | 488,910.442 tonne-days | 5 | 2,444,552.21 |
| Dispatch | 2,000 t | 120 | 240,000.00 |
| **Total** | | | **18,879,418.39** |

Drying contributes 74.5% and storage 12.9% of modeled revenue; revenue per intake tonne is UAH 1,685.66. The user supplied the rates; VAT status is unconfirmed. Storage equals incoming mass multiplied by calendar days to departure or March 31, 2025. All demonstration lot departure dates are missing; partial departures and opening stock are excluded. This is a rough scenario, not billed storage. Drying and cleaning volumes likewise represent potential need, not confirmed services. Actual service records, daily inventory and costs are necessary to establish revenue and profitability.

## Workbook structure

1. `00 Кейс` — business problem, purpose, scope and analysis approach.
2. `01 Огляд` — executive overview, monthly flow, crop inventory and mass balance.
3. `02 Операції` — capacity, grain quality and calculated deductions.
4. `03 Ризики` — data-quality exceptions, concentration and reconciliation.
5. `04 Фінанси` — scenario revenue, service mix and financial readiness.
6. `05 Методологія` — methods, eight reconciliation checks, limitations and recommended actions.

Five technical worksheets are hidden to keep the workbook presentation-friendly. Unhide them to inspect the demonstration inputs, journal calculations and aggregation model. The workbook contains 1,986 formulas, 106 operation records and five Excel charts. The scope is January–March 2025, with a calculation date of March 31. It is a fixed illustrative dataset rather than a production inventory system.

## Methods and verification

- Mass balance: opening stock + receipts − dispatch − calculated deductions − separately weighed waste.
- Moisture and impurity deductions use sequential Duval-style calculations; natural loss uses an illustrative up-to-90-day rule. Rules require contractual and regulatory validation for actual operations.
- Quality indicators use mass-weighted means with missing observations excluded from each denominator.
- Shared transfer deductions and waste are allocated to positive client/crop balances after direct deductions. This is a scenario requiring accounting approval.
- Eight mathematical reconciliation checks pass at a tolerance of 0.001 t. Row-level calculations and selected aggregate metrics were independently checked; zero, missing and complete tariff scenarios were tested in the preceding version; the complete scenario was checked in the current version. Reconciliation is not physical verification.

## Recommended next actions
Confirm physical inventory and legal ownership; reconcile negative balances; validate capacity and actual bulk density; collect missing laboratory and shipment records; request actual service agreements, invoices, costs, assets, debt and cash-flow statements before financial valuation.

## Dashboard previews

![Executive overview](01_overview.png)

![Operations and quality](02_operations.png)

![Risks and data quality](03_risks.png)

![Financial analysis](04_finance.png)

**Open the workbook:** [Elevator_Operations_Investment_Portfolio_v2.xlsx](Elevator_Operations_Investment_Portfolio_v2.xlsx). Start with `00 Кейс`; navigate using the links at the top of each visible sheet. Use Microsoft Excel for the interactive tariff scenario and native charts.
