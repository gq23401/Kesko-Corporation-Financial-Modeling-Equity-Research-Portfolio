# Kesko Corporation — Financial Modeling & Equity Research Portfolio

A complete investment banking and equity research toolkit for Kesko Corporation (OMX Helsinki: KESKOB), Finland's largest retail conglomerate. Six integrated deliverables covering financial statement modeling, DCF valuation, M&A analysis, trading comps, precedent transactions, and a published equity research report — all built from scratch following CFI Financial Modeling Best Practices.

**GBENGA QUADRI CFA CANDIDATE**

---

## Investment Thesis

**Rating: BUY | Target Price: EUR 24.00 | Current: EUR 20.12 | Upside: +19.3%**

Kesko is a EUR 12.5B revenue, EUR 8.0B market cap Nordic retail conglomerate operating across grocery (#2 Finland), building & technical trade (#1 Finland/Nordic), and car trade (VW/Audi/Porsche importer). The stock offers a compelling combination of defensive grocery earnings (53% of revenue), cyclical recovery optionality in building trade (36%), and a 4.5% dividend yield — all at reasonable multiples relative to Nordic peers.

---

## Valuation Summary

Every model in this portfolio uses the same base financial data (FY2025 actuals, EUR 20.12 share price, 398M shares outstanding), enabling direct cross-methodology comparison:

| Methodology | Model | Implied Value | vs. Current |
|------------|-------|--------------|-------------|
| DCF (Gordon Growth) | DCF Model | EUR 27.29 | +35.6% |
| DCF (Exit Multiple) | DCF Model | EUR 19.92 | -1.0% |
| **DCF Blended (50/50)** | **DCF Model** | **EUR 23.61** | **+17.3%** |
| Trading Comps (Tier 1 Nordic median) | Comps | EUR 17.99 | -10.6% |
| Trading Comps (Full peer median) | Comps | EUR 11.58 | -42.5% |
| Precedent Transactions (median) | Precedents | EUR 14.77 | -26.6% |
| Precedent Transactions (adjusted +15%) | Precedents | EUR 17.94 | -10.8% |
| **Blended Target (60% DCF / 40% Comps)** | **Research Report** | **EUR 24.00** | **+19.3%** |

The valuation football field reveals a wide range (EUR 11.58–27.29), which is expected — DCF captures growth and terminal value that multiples-based approaches miss, while comps and precedents are anchored to where the market prices similar assets today. The 60/40 DCF/Comps blend at EUR 24.00 balances intrinsic value with market reality.

### M&A Context

The M&A model tests a hypothetical Kesko acquisition of Tokmanni Group (EUR 662M equity consideration, 30% premium):

| Scenario | EPS Impact |
|----------|-----------|
| Without Synergies | (4.6%) Dilutive |
| With EUR 85M Synergies | +3.5% Accretive |
| Break-Even Synergies | EUR 25.7M (3.3x cushion) |

---

## Repository Structure

```
kesko-financial-modeling/
│
├── README.md                                    ← You are here
│
├── models/
│   ├── Kesko_Three_Statement_Model.xlsx         ← 8 sheets, 741 formulas, 0 errors
│   ├── Kesko_DCF_Valuation_Model.xlsx           ← 10 sheets, 212 formulas, 0 errors
│   ├── Kesko_Tokmanni_MA_Model.xlsx             ← 8 sheets, 122 formulas, 0 errors
│   ├── Kesko_Comps_Analysis.xlsx                ← 6 sheets, 54 formulas, 0 errors
│   └── Kesko_Precedent_Transactions.xlsx        ← 7 sheets, 36 formulas, 0 errors
│
├── reports/
│   └── Kesko_Equity_Research_Report.pdf         ← 12-page BUY report, EUR 22.50 target
│
└── docs/
    ├── three-statement-model.md                 ← Model documentation
    ├── dcf-valuation.md                         ← DCF methodology & assumptions
    ├── ma-accretion-dilution.md                 ← M&A deal analysis
    ├── comparable-companies.md                  ← Trading comps methodology
    └── precedent-transactions.md                ← Transaction comps methodology
```

---

## Model Details

### 1. Three-Statement Financial Model

**File:** `models/Kesko_Three_Statement_Model.xlsx`
**Complexity:** 8 sheets, 741 formulas, 0 errors

Fully integrated Income Statement, Balance Sheet, and Cash Flow Statement with historical data (2022A–2024A) and five-year projections (2025E–2029E).

| Feature | Implementation |
|---------|---------------|
| Revenue build | Segment-level (Grocery / B&T / Car Trade) with individual growth drivers |
| Operating profit | Dual treatment — reported and comparable (excl. one-offs per IFRS) |
| Working capital | Separate schedule with days-based assumptions (DSO, DIO, DPO) |
| Debt schedule | Corkscrew with beginning/ending balances, interest on averages (no circularity) |
| IFRS 16 | Lease liabilities separated from financial debt throughout |
| Validation | 4 balance sheet checks — all pass across 8 years |

### 2. DCF Valuation Model

**File:** `models/Kesko_DCF_Valuation_Model.xlsx`
**Complexity:** 10 sheets, 212 formulas, 0 errors

Full unlevered DCF with WACC build, dual terminal value methods, sensitivity analysis, comparable company benchmarking, scenario analysis, and football field summary.

| Component | Value |
|-----------|-------|
| WACC | 7.55% (Ke 8.21%, Kd(1-t) 3.60%, We 85.6%) |
| Terminal Growth | 2.0% |
| Exit EV/EBITDA | 7.5x |
| DCF (Gordon Growth) | EUR 27.29/share |
| DCF (Exit Multiple) | EUR 19.92/share |
| DCF Blended | EUR 23.61/share |
| Target Price | EUR 24.00 (60% DCF / 40% Comps) |

### 3. M&A Accretion/Dilution Model

**File:** `models/Kesko_Tokmanni_MA_Model.xlsx`
**Complexity:** 8 sheets, 122 formulas, 0 errors

Hypothetical acquisition of Tokmanni Group Oyj (TOKMAN.HE) — Finland's largest discount retailer. Tests deal feasibility with full Sources & Uses, pro forma income statement, synergy analysis, credit impact, and sensitivity tables.

| Deal Term | Value |
|-----------|-------|
| Offer Price | EUR 11.31/share (30% premium) |
| Consideration | EUR 662M (70% cash / 30% stock) |
| New Debt | EUR 718M |
| Sources & Uses | Balanced at EUR 967M |
| EPS Impact (no synergies) | (4.6%) Dilutive |
| EPS Impact (EUR 85M synergies) | +3.5% Accretive |
| Break-Even Synergies | EUR 25.7M pre-tax |
| Credit Impact | Net Debt/EBITDA: 0.8x → 1.4x |

### 4. Comparable Company Analysis

**File:** `models/Kesko_Comps_Analysis.xlsx`
**Complexity:** 6 sheets, 54 formulas, 0 errors

12 European public peers across Nordic grocery (Axfood, ICA, Tokmanni), large-cap grocery (Ahold Delhaize, Tesco, Carrefour, Jeronimo Martins, Sainsbury), and diversified retail/building (Colruyt, B&M, Hornbach, Kingfisher). Three-tier quality screen ranks peers by comparability.

| Statistic | EV/EBITDA | P/E |
|-----------|-----------|-----|
| Peer Median | 7.2x | 14.7x |
| Kesko | 10.1x | 18.5x |
| Premium | +41% | +26% |

Kesko's premium is justified by 6 factors (superior margins, growth, low leverage, dividend, market leadership, diversification) against 3 discount factors (geographic concentration, B&T cyclicality, liquidity).

### 5. Precedent Transaction Analysis

**File:** `models/Kesko_Precedent_Transactions.xlsx`
**Complexity:** 7 sheets, 36 formulas, 0 errors

16 European retail/grocery/building M&A transactions from 2021-2025, including Kesko's own deals (Davidsen, Elektroskandia, Roslev). Analysis covers buyer type splits, control premium analysis, year-over-year market conditions, and subsector breakdowns.

| Statistic | EV/EBITDA |
|-----------|-----------|
| Median (all deals) | 7.4x |
| Strategic buyers | 7.1x |
| Financial buyers | 8.8x |
| Adjusted (+15% premium) | 8.5x → EUR 17.94/share |

### 6. Equity Research Report

**File:** `reports/Kesko_Equity_Research_Report.pdf`
**Format:** 12-page ReportLab PDF

Publication-quality equity research report with executive summary, financial analysis (IS/BS/CFS tables), full valuation section (WACC, DCF, comps, sensitivity matrices), scenario analysis (bear/base/bull), risk factors, and model methodology disclosure.

---

## How the Models Connect

```
┌──────────────────────────┐
│  THREE-STATEMENT MODEL   │ ← Foundation: historicals + projections
│  (Revenue → NI → BS → CF)│
└──────────┬───────────────┘
           │ Feeds EBITDA, CapEx, NWC, D&A
           ▼
┌──────────────────────────┐     ┌──────────────────────┐
│     DCF VALUATION        │     │   COMPS ANALYSIS     │
│  UFCF → PV → EV → Eq    │     │  12 peers × 8 mult.  │
│  Target: EUR 24.00       │     │  Median EV/EBITDA:    │
│  (60% weight)            │     │  7.2x (40% weight)   │
└──────────┬───────────────┘     └──────────┬───────────┘
           │                                │
           └──────────┬─────────────────────┘
                      ▼
           ┌──────────────────────┐
           │  EQUITY RESEARCH     │
           │  REPORT (PDF)        │
           │  Blended: EUR 24.00  │
           └──────────────────────┘

┌──────────────────────────┐     ┌──────────────────────┐
│   M&A MODEL              │     │  PRECEDENT TXNS      │
│  Kesko + Tokmanni        │     │  16 deals, 2021-2025 │
│  Dilutive w/o synergies  │     │  Median: 7.4x        │
│  Accretive w/ EUR 85M    │     │  Implied: EUR 17.94  │
└──────────────────────────┘     └──────────────────────┘
```

---

## Technical Specifications

### Data Consistency

All five models use identical base financial data to ensure cross-model comparability:

| Data Point | Value | Source |
|-----------|-------|--------|
| Revenue (FY2025) | EUR 12,474.7M | Kesko Financial Statements Release, 5 Feb 2026 |
| EBITDA (FY2025) | EUR 1,135M | Comparable operating profit + D&A |
| Comparable EBIT (FY2025) | EUR 654.9M | Kesko FSR |
| Net Income (FY2025 est.) | EUR 432M | Derived from reported PBT and 20% tax |
| Share Price | EUR 20.12 | OMX Helsinki, March 2026 |
| Shares Outstanding | 398M | Kesko IR |
| Net Debt (excl. leases) | EUR 857M | Cash EUR 488M, Financial debt EUR 1,345M |
| Lease Liabilities (IFRS 16) | EUR 2,151M | Kesko BS |
| Market Cap | EUR 8.0B | Price × shares |

### CFI Compliance (All Models)

| Guideline | Implementation |
|-----------|----------------|
| Blue font (RGB 0,0,255) | All hardcoded inputs and assumptions |
| Black font (RGB 0,0,0) | All formulas and calculations |
| Green font (RGB 0,128,0) | All cross-sheet references |
| Yellow fill | Key assumptions requiring attention |
| No currency symbols | Global marker: "All figures in EUR M unless stated" |
| Brackets for negatives | Format: #,##0;(#,##0);"-" |
| Dashes for zeroes | Custom format renders zero as "-" |
| Freeze panes | Header rows frozen on all data sheets |
| No circular references | Interest on average balances throughout |
| Zero formula errors | 1,165 total formulas across 5 models, 0 errors |

### Formula Error Verification

Every model was recalculated via LibreOffice Calc headless engine and verified programmatically:

| Model | Formulas | Errors |
|-------|----------|--------|
| Three-Statement | 741 | 0 |
| DCF Valuation | 212 | 0 |
| M&A Accretion/Dilution | 122 | 0 |
| Comparable Companies | 54 | 0 |
| Precedent Transactions | 36 | 0 |
| **Total** | **1,165** | **0** |

### Build Tools

| Tool | Usage |
|------|-------|
| Python 3 + openpyxl | Excel model generation (all 5 models) |
| ReportLab | PDF equity research report |
| LibreOffice Calc (headless) | Formula recalculation and error verification |
| Web research | Financial data sourcing (company filings, Yahoo Finance, Investing.com) |

---

## Key Data Sources

| Source | Usage |
|--------|-------|
| Kesko FY2025 Financial Statements Release (5 Feb 2026) | Primary financial data across all models |
| Kesko FY2025 Annual Report (27 Feb 2026) | Detailed segment data, balance sheet |
| Tokmanni FY2025 Financial Statement Bulletin (6 Mar 2026) | M&A model target financials |
| Yahoo Finance (KESKOB.HE, TOKMAN.HE) | Share prices, beta, market cap |
| Investing.com, MarketScreener | Analyst consensus, peer multiples |
| Damodaran Online | Equity risk premium, industry betas |
| Company press releases | M&A transaction terms (precedent deals) |
| CNBC, Bloomberg, Reuters | Deal announcements, market conditions |
| CFI Best Practices (2018 Case Championships) | Model structure methodology |
| CFI × Macabacus Financial Modeling Guidelines | Formatting, number formats, layout |

---

## About

This portfolio demonstrates a complete investment banking and equity research skillset applied to a single company — from foundational financial modeling through multi-methodology valuation to a published research deliverable. The models are integrated: the three-statement model feeds the DCF, the DCF and comps feed the research report, and the M&A and precedent transaction models provide strategic context.

I am a CFA candidate with a B.Eng. in Software Engineering from Metropolia University of Applied Sciences (Helsinki, Finland). My work sits at the intersection of quantitative finance, machine learning, and full-stack software development.

*Model structures developed with AI assistance; all assumptions, data sourcing, methodology choices, peer selection, validation, and analytical conclusions are my own work.*

**GBENGA QUADRI CFA CANDIDATE**

**GitHub:** [@gq23401](https://github.com/gq23401) | **Location:** Helsinki, Finland

---

## License

This project is available for educational and portfolio demonstration purposes. Financial data sourced from publicly available company reports, financial data platforms, and news sources. This is not investment advice.
