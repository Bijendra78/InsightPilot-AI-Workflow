# InsightPilot — AI Business & Historical Equity Intelligence Workflow

An end-to-end automated data analytics, anomaly detection, and executive forecasting engine originally architected as an 8-stage AI workflow blueprint and upgraded into a standalone, zero-backend interactive web application powered by **Chart.js**, client-side statistical modeling, and **Gemini 2.5 Flash**.

## Live Demo
- **Interactive Dashboard:** `https://bijendra78.github.io/InsightPilot-AI-Workflow/`

## Why I Built This
Manually reviewing 10 years of historical equity data (such as multi-year Tata Steel OHLCV records) or multi-quarter business exports across spreadsheets makes it easy to miss regime shifts, drawdown risks, and statistical outliers. **InsightPilot** automates the entire pipeline from raw CSV/JSON ingestion to executive decision-ready visuals.

## 8-Stage Analytical Pipeline (`ai_workflow.json`)
1. **Data Ingestion & Schema Validation Gate:** Inspects uploaded `.csv` or `.json` datasets, verifies non-empty structure, infers date and primary numeric metrics, and scores data completeness (`0–100`).
2. **Automated Data Cleaning:** Standardizes date sequences, parses numeric fields, and isolates metadata context columns without silently altering business-critical records.
3. **Exploratory & Financial Metrics:** Computes cumulative growth, **CAGR**, **4-period moving averages**, and **peak-to-trough maximum drawdown**.
4. **Z-Score Anomaly & Risk Detection:** Flags statistically abnormal period-over-period shifts (`|Z| >= 1.55σ`) and maps them to underlying operational or market events.
5. **6-Period Quantitative Forecasting:** Projects forward trajectories with 95% upper/lower confidence intervals.
6. **Optional Gemini 2.5 Flash Synthesis:** Supports optional Bring-Your-Own-Key (BYOK) integration with `gemini-2.5-flash` (`responseMimeType: "application/json"`) for live LLM narrative insights.
7. **Interactive Chart.js Command Center (`index.html`):** Renders actual-vs-forecast line/area charts, period-over-period anomaly bar charts, KPI cards, and a searchable data explorer.
8. **1-Click Executive Exports:** Exports a formatted `.md` executive brief and a structured `.json` payload for downstream BI tools.

## Repository Structure
- `index.html` — Self-contained interactive web application (Tailwind CSS + Chart.js + client-side analytics engine)
- `ai_workflow.json` — Upgraded v2.0 structured workflow specification (`gemini-2.5-flash`, validation gate, structured JSON schema, forecasting, and idempotent dashboard rendering)
- `sample_tata_steel_10yr.csv` — 10-year historical Tata Steel benchmark dataset (2017–2026)

## Quick Start
1. Open `index.html` in any modern browser (or visit the GitHub Pages deployment).
2. Click **Tata Steel 10-Yr History** or upload your own `.csv` / `.json` dataset.
3. Click **Export .MD** or **Export .JSON** in the top bar to download executive reports.
