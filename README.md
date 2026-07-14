# Supplier Risk & Tariff-Impact Scorecard

![SQL](https://img.shields.io/badge/SQL-SQLite-4479A1?logo=sqlite&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Live%20Formulas-217346?logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20Measures-F2C811?logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Automation-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2E7D32)

A supplier evaluation and procurement scorecard for a fictional datacenter hardware
buyer (GPU servers, network switches, PDU/MEP equipment) sourcing from three
suppliers across three geographies — built to answer the question every sourcing
manager is asking in 2026: **which supplier actually costs the least once tariffs,
reliability, and quality are accounted for?**

![Scorecard preview](https://github.com/dinesh-puppala/supplier-risk-tariff-scorecard/blob/main/Supplier%20Risk%20%26%20Tariff-Impact%20Scorecard/scorecard_preview.svg)

## The problem this solves

Tariff volatility is now the top-cited trade risk in the industry, and companies are
switching suppliers faster than their evaluation processes can keep up — most are
still comparing suppliers on quoted unit price alone, which hides the real cost and
risk of an offshore sourcing decision. This project builds the tool that closes that
gap: a scorecard that ranks suppliers on **landed cost** (unit cost + tariffs, not
quoted price), **delivery reliability**, **lead-time predictability**, and **quality**
— with a live tariff scenario toggle so a sourcing decision can be pressure-tested in
seconds instead of days.

## Key findings

| | TitanForge (US) | Bajio (Mexico) | Zhongxin (China) |
|---|---|---|---|
| Region | Domestic | Nearshore (USMCA) | Offshore |
| On-time delivery | 84.2% | **86.8%** | 73.0% |
| Avg lead time | 12.5d (±5.8) | 18.1d (±6.5) | 39.0d (±15.4) |
| Tariff exposure | 0.0% | 0.0% | 35.0% |
| Total landed spend | $15.41M | $17.24M | $15.80M |
| **Composite risk score** | **11.9 🟢** | **11.7 🟢** | **33.5 🔴** |

- China's quoted unit price is the cheapest by a wide margin, but a 35% effective
  tariff pushes landed cost up — it's *still* the lowest landed cost of the three,
  but the gap to Mexico is far smaller than quoted prices suggest, and it carries
  policy risk the other two don't.
- Quality isn't the differentiator here — defect rates cluster tightly at 4.7–5.3%
  across all three suppliers. Reliability and landed cost are what actually separate
  them.
- The Section 122 tariff surcharge baked into China's rate is statutorily capped and
  sunsets around July 24, 2026 unless renewed. The Excel `Tariff_Scenario_Toggle`
  shows China's landed spend dropping by roughly $1.2M if it lapses — a live,
  current-events example of why a static scorecard isn't enough.

## What's built

| Deliverable | Location | Tools demonstrated |
|---|---|---|
| Simulated Coupa-style dataset | `/data` | 340 PO/shipment records, 3 suppliers, tariff reference table, quality log |
| SQL diagnostic layer | `/sql` | Data quality audit, deduplication view, on-time/lead-time/landed-cost/defect/tariff queries |
| Excel scorecard workbook | `/excel` | Power Query-style joins, INDEX/MATCH, SUMIFS/COUNTIFS/AVERAGEIFS, SUMPRODUCT-based StDev, RAG conditional formatting, data-validation tariff scenario dropdown |
| Power BI-ready export + DAX guide | `/powerbi` | Flattened, deduplicated CSV + full DAX measure walkthrough (on-time rate, composite risk score, tariff scenario slicer) |
| PO lifecycle diagram | `/diagrams` | Documented Coupa P2P workflow (Requisition → PO → Ack → Shipment → Receipt → Invoice → Payment) |
| Airtable tracker design | `/airtable` | Documented base schema, views, and automation design (no live base required) |
| Python monthly refresh automation | `/automation` | Recomputes all KPIs from a fresh export, diffs against the prior month, flags any RAG-tier change |
| Build scripts | `/scripts` | Dataset, workbook, and diagrams are all generated programmatically — the whole project is reproducible from scratch |

All four computational layers (SQL, Excel, Power BI, Python) are built to produce
**identical numbers** — they share the same deduplication rule, the same risk-scoring
formula, and the same tariff logic. That consistency is deliberate: a scorecard whose
tools disagree with each other isn't trustworthy in front of a sourcing committee.

## Coupa purchase-to-pay lifecycle (documented process flow)

![PO lifecycle](https://github.com/dinesh-puppala/supplier-risk-tariff-scorecard/blob/main/Supplier%20Risk%20%26%20Tariff-Impact%20Scorecard/po_lifecycle_coupa.svg)

## Assumptions & data notes

- All supplier and PO data is simulated, not real company data — built to mirror the
  structure and realistic messiness (duplicate entries, missing costs, inconsistent
  casing) of an actual Coupa supplier-portal export.
- Tariff rates are grounded in real, published July 2026 conditions: China's ~35%
  effective rate (10% Section 122 + 25% Section 301) and Mexico's USMCA-qualifying
  ~0% effective rate. These are snapshot assumptions, documented on the Excel
  workbook's README tab, and would need to be refreshed against current CBP/USTR
  guidance before any real sourcing decision.
- The four duplicate PO entries and six missing unit costs in the raw dataset are
  intentional — they're there so the data-quality-audit step is real work, not a
  formality.

## How to explore this project

1. Start with `excel/Supplier_Risk_Tariff_Scorecard.xlsx` — the `Scorecard` tab is the
   main deliverable; try the dropdown on `Tariff_Scenario_Toggle`.
2. Run the queries in `sql/diagnostics.sql` against `sql/supplier_scorecard.db`
   (SQLite) to see the diagnostic layer the scorecard is built on.
3. Import `powerbi/powerbi_ready_export.csv` into Power BI and follow
   `powerbi/DAX_walkthrough.md` to rebuild the dashboard.
4. Run `automation/monthly_scorecard_refresh.py --data-dir ./data` to see the
   automated refresh (and re-run it with an edited CSV to see the RAG-change diff
   logic fire).

## Resume bullet (draft — only describes work actually performed here)

*"Built a supplier risk and tariff-impact scorecard for a datacenter hardware
procurement scenario (GPU servers, network switches) across 3 suppliers and
geographies, using SQL diagnostics on a 340-PO simulated dataset, an Excel scorecard
with RAG-formatted risk scoring and a live tariff scenario toggle, a Power BI data
model with DAX measures, and a Python automation script for monthly refresh —
quantifying $4.1M in tariff exposure and a 3x risk-score gap between the highest- and
lowest-risk supplier."*
