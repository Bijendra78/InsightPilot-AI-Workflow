# InsightPilot — Historical Stock & Equity Market Intelligence

An upload-first, zero-backend historical equity analytics engine built specifically for **NSE, BSE, and global stock price exports**. Powered by **Chart.js**, **SheetJS**, **PDF.js**, and optional **Gemini 2.5 Flash** (BYOK via header AI Key popover).

## Live Demo
- **Interactive Dashboard:** `https://bijendra78.github.io/InsightPilot-AI-Workflow/`

## Supported Stock & Equity Input Formats
- **CSV (`.csv`):** Exchange historical price downloads (NSE/BSE/global equity history).
- **Excel (`.xls` / `.xlsx` & HTML-Table `.xls`):** Native binary Excel workbooks (with multi-sheet switching) and HTML-table `.xls` stock exports from financial portals (e.g., Equitypandit, Screener, Moneycontrol).
- **PDF (`.pdf`):** Coordinate-based table and numeric extraction via **PDF.js** across multi-page equity statements.
- **JSON (`.json`):** Structured equity time-series record arrays.

> **Strict Equity Schema Gate:** Uploaded files must contain a recognizable **Date/Time** column and at least one numeric stock price column (`Close`, `Adj Close`, `Price`, `LTP`, `Last`, `Open`, `High`, `Low`, or `NAV`). Non-equity datasets (such as retail orders, HR logs, or general sales tables with columns like `OrderID`, `CustomerName`, `Discount`, `ShippingCost`, `Salesperson`, or `Product`) are automatically blocked with a clear **Unsupported Dataset** explanation.

## Analytical Pipeline (`ai_workflow.json` v2.4)
1. **Upload-First Ingestion & Strict Equity Schema Gate:** Parses `.csv`, `.xls`, `.xlsx`, `.pdf`, or `.json`, normalizes currency strings, sorts reverse-chronological exports ascending, prioritizes `Adj Close` / `Close` / `Price` / `LTP` (never ratios or percentages like `Change(%)`), and rejects non-equity datasets cleanly.
2. **Interactive Timeframe Slicing & Metric Switching:** Dynamic `[1Y] [3Y] [5Y] [ALL]` pills and a single-row top bar **Metric** selector recalculate every KPI, chart, anomaly, and forecast on the fly.
3. **6-Card Equity KPI Grid & Drawdown Analytics:** Computes Latest Price, true calendar-span CAGR, Peak-to-Trough Max Drawdown, 6-Period Base Target, **Annualized Volatility (σ) & Return-to-Risk Ratio**, and **Cycle High / Low Range Position** with an interactive PoP % Change / **Cumulative Drawdown Underwater Curve (%)** toggle.
4. **Z-Score Anomaly & Volatility Monitor:** Flags statistically abnormal period-over-period shifts (`|Z| >= 1.8σ`) ranked by severity.
5. **3-Scenario 6-Period Quantitative Forecasting:** Projects **Bull Case (+1σ)**, **Base Trend (0.85× OLS slope)**, and **Bear Case (−1σ)** trajectories inside a shaded **95% prediction interval** (`±1.96×SE_pred`) with an inline methodology note.
6. **Structured 3-Part Equity Brief & Optional Gemini 2.5 Flash BYOK:** Surfaces **Equity Verdict**, **Primary Price Driver**, and **Key Downside Risk**, with optional `gemini-2.5-flash` (`responseMimeType: "application/json"`) enrichment via the header **AI Key** popover.
7. **Print-Ready PDF Brief & 1-Click Exports:** Includes **Print / Save PDF Brief** (`@media print` crisp white/slate equity report with print-themed charts), **Export .MD**, and **Export .JSON** — 100% self-contained in `index.html` with zero build steps for GitHub Pages.
