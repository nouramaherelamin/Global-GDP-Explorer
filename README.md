<div align="center">

# Global GDP Explorer

**Interactive Economic Intelligence Dashboard for World Bank GDP Data (1960–2022)**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![pandas](https://img.shields.io/badge/pandas-Data%20Pipeline-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Analytics-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Visualizations-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com/)

</div>

---

![Global GDP Explorer — Executive Overview](docs/screenshots/overview.png)
*Main dashboard overview displaying global KPI cards, World GDP trajectory, top economies, and interactive sidebar controls.*

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [Application Screenshots](#application-screenshots)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Data Pipeline & Analytical Methodology](#data-pipeline--analytical-methodology)
- [Core Technical Implementation](#core-technical-implementation)
- [My Role & Contributions](#my-role--contributions)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage Instructions](#usage-instructions)
- [Testing & Verification](#testing--verification)
- [Limitations & Future Improvements](#limitations--future-improvements)
- [Author & Contact](#author--contact)
- [Data Source & License](#data-source--license)

---

## Project Overview

**Global GDP Explorer** is an interactive data analytics dashboard built with Python, Streamlit, pandas, NumPy, and Plotly to examine **63 years of World Bank GDP data (1960–2022)** across **217 individual countries and territories** (`NY.GDP.MKTP.CD`, current US$).

Raw World Bank exports are distributed as wide spreadsheets that interleave individual countries with 49 regional, income-group, and lending aggregates (such as *World*, *European Union*, *High income*, and *IDA total*). Analyzing those exports without strict separation causes aggregates to dominate rankings and double-count global output. Global GDP Explorer reshapes the raw export into a tidy analytical dataset, isolates individual economies from aggregates, recomputes year-over-year growth strictly across consecutive observed years, and surfaces the results across **14 synchronized analytical views** with **9 filter-aware CSV exports**.

---

## Problem Statement & Objectives

### Problem Statement

1. **Structural Contamination:** Raw World Bank tables mix 217 sovereign/territorial economies with 49 aggregate groupings in the same column, corrupting rankings, maps, and global totals if not separated programmatically.
2. **Misleading Growth Across Missing Years:** Fifteen country series contain internal reporting gaps (for example, multi-year breaks). Standard `pct_change()` after dropping `NaN` rows silently turns multi-year or multi-decade jumps into fabricated single-year growth rates.
3. **Opaque Data Coverage:** Global reporting coverage expands from 96 countries in 1960 to 195 in 2022, making raw trend interpretation misleading unless coverage is presented alongside aggregate output.

### Objectives

- Reshape raw World Bank GDP exports into a reproducible, validated analytical pipeline without external country-lookup dependencies.
- Separate individual economies from World Bank aggregates while keeping both populations inspectable and exportable.
- Compute accurate, transparent economic indicators: YoY growth, CAGR, average annual growth, volatility, GDP share, cumulative concentration, Herfindahl–Hirschman Index (HHI), and Gini coefficient.
- Deliver an interactive, responsive dashboard where changing the analysis period, focus year, or comparison group updates every KPI, chart, map, table, and export consistently.

---

## Key Features

The dashboard is organized into **14 dedicated sections** backed by synchronized sidebar controls:

| Section | Capabilities |
|---|---|
| **Overview** | KPI band (World GDP, Largest Economy, World CAGR, Median Economy), World GDP area trend with focus-year marker, Top-5 horizontal bar chart, ranked economy cards, dynamically generated executive insights, and snapshot/metrics CSV exports. |
| **Global Economy** | World GDP trend (linear/logarithmic toggle), YoY global growth bars, reporting coverage step chart, log-scale GDP distribution histogram and box plot, concentration analytics (Top 5/10/20 shares, countries needed for 50%, cumulative curve, donut chart, HHI, Gini), and top-economy share trajectories. |
| **Growth Analysis** | Adjustable minimum-observations filter, fastest CAGR and most volatile growth leaderboards, Growth vs. Volatility bubble scatter with median quadrant lines, a 25-year country-by-year YoY growth heatmap, and a sortable growth table. |
| **World Map** | Natural Earth choropleth across four metrics (`GDP`, `YoY Growth %`, `GDP Share %`, `CAGR %`) with pre-formatted multi-metric tooltips, aggregate exclusion, and explicit reporting of territories lacking standard map geometry. |
| **Rankings** | Six selectable ranking metrics (GDP, GDP share, YoY growth, CAGR, average annual growth, volatility) with ascending/descending order, leaderboard bar chart, GDP treemap, and full ranked table. |
| **Country Profiles** | Deep-dive single-economy view with eight KPI cards, metadata facts grid (ISO-3 code, reporting span, observations, missing years), GDP history with peak callout, annual growth vs. period average, global share history, and automated insights. |
| **Country Comparison** | Multi-country comparison (up to 10 economies) across three modes (`Absolute GDP`, `Indexed to period start`, `Share of world GDP`), annual growth overlay, comparative metrics table, and normalized radar chart. |
| **Head to Head** | Direct two-economy comparison across 10 metrics with per-row winner scoring, GDP gap KPI, dual GDP trajectory chart, and GDP ratio chart with parity line. |
| **Custom Analysis** | Exact endpoint-to-endpoint comparison between any two years with per-metric eligibility rules (CAGR and total growth require both endpoints; average growth requires >= 1 annual change; volatility requires >= 2) and explicit per-country status labels. |
| **Data Explorer** | Search by country name or ISO-3 code, filter by entity scope (`Countries only`, `Aggregates only`, `Everything`), completeness toggle, year-range slider, and exact filtered-row CSV export. |
| **Data Quality** | Separate integrity audits for countries vs. aggregates: row counts, missing values, duplicate keys, complete series, internal gaps, negative/zero checks, coverage-by-year chart, and per-entity coverage table. |
| **Download Center** | Nine UTF-8 CSV exports covering core datasets (full, countries, aggregates), current-view outputs (snapshot, ranking, growth analysis), and reference tables (country summary, coverage report, period explorer data). |
| **Methodology** | Built-in documentation of all formulas, entity classification rules, data pipeline behavior, and analytical limitations. |
| **About** | Project summary, technology overview, data source attribution, and author links. |

Additional global capabilities include **Presentation Mode** (hides the sidebar, moves navigation to a horizontal top bar, and enlarges figure dimensions for screen sharing) and a one-click **Reset all filters** control.

---

## Application Screenshots

All screenshots below are captured directly from the live running Streamlit application (`1960–2022`, focus year `2022`).

### Interactive World Map
![World Map — GDP Choropleth](docs/screenshots/world-map.png)
*Natural Earth choropleth mapping log-scaled GDP across individual economies in 2022, with metric switching and explicit exclusion of World Bank aggregates.*

### Global Economy & Concentration Analysis
![Global Economy — Concentration](docs/screenshots/global-economy.png)
*Global output concentration in 2022 showing Top 5 (55.10%), Top 10 (67.38%), Top 20 (80.71%), the 4 economies accounting for half of world GDP, HHI (1,072), and Gini coefficient (0.871).*

### Growth Analysis & Volatility
![Growth Analysis — CAGR and Volatility](docs/screenshots/growth-analysis.png)
*Long-run CAGR and growth-volatility leaderboards filtered by minimum observed years, paired with the Growth vs. Volatility scatter plot.*

### Multi-Country Comparison
![Country Comparison — GDP Over Time](docs/screenshots/country-comparison.png)
*Side-by-side GDP trajectories for United States, China, Germany, Japan, and India with switchable Absolute, Indexed, and World Share views.*

### Data Quality & Integrity Audit
![Data Quality — Coverage and Integrity Checks](docs/screenshots/data-quality.png)
*Dedicated data quality audit separating the 217 countries/territories from the 49 World Bank aggregates, surfacing missing values, complete series (86), internal gaps (15), and zero duplicate/negative/zero anomalies.*

---

## Technology Stack

| Layer | Technology | Role in Project |
|---|---|---|
| **Language** | Python 3.10+ | Core application runtime and data processing |
| **Web Framework** | Streamlit (`streamlit`) | Multi-section interactive dashboard, state management, caching (`@st.cache_data`), and CSV downloads |
| **Data Processing** | pandas (`pandas`) | CSV ingestion, wide-to-long reshaping (`melt`), grouping, period aggregation, and filtering |
| **Numerical Computing** | NumPy (`numpy`) | Vectorized consecutive-year growth, CAGR, concentration metrics (HHI, Gini), and log transformations |
| **Visualization** | Plotly (`plotly`) | Interactive charts (`graph_objects` and `express`): line/area, bar, scatter, heatmap, treemap, donut, radar, and choropleth map |
| **Exploratory Analysis** | Jupyter Notebook + Matplotlib | Standalone exploratory data analysis workflow in `notebooks/Global_GDP_Explorer_Analysis.ipynb` (not required to run the dashboard) |

The dashboard runtime intentionally uses **only four Python dependencies** listed in [requirements.txt](requirements.txt).

---

## System Architecture

Global GDP Explorer follows a layered single-entry-point architecture designed for fast interactive recalculation and zero-configuration deployment on Streamlit Community Cloud.

```mermaid
flowchart TD
    A["Raw Data Sources<br/>data/gdp_data.csv (primary)<br/>data/gdp_data_long.csv (fallback)"] --> B["File Discovery & Fingerprinting<br/>find_file() · signature()"]
    B --> C["Cached ETL Pipeline<br/>@st.cache_data load_data()"]
    C --> D["Entity Classification<br/>ISO-3 AGGREGATE_CODES + Regex Backstop"]
    D --> E["217 Countries & Territories<br/>(Analytical Scope)"]
    D --> F["49 World Bank Aggregates<br/>(Explorer & Quality Scope)"]
    E --> G["Cached Analytical Engine<br/>year_snapshot() · period_metrics()<br/>endpoint_metrics() · yearly_totals()<br/>concentration() · quality_report()"]
    F --> G
    H["Sidebar Controls & Session State<br/>Period · Focus Year · Countries · Top N · Presentation Mode"] --> G
    G --> I["Shared Layout<br/>Custom CSS Theme · Hero Banner · 4-Card KPI Band"]
    G --> J["14 Interactive Dashboard Views<br/>Plotly Charts · Tables · Insights"]
    G --> K["9 Filter-Aware UTF-8 CSV Exports"]
```

### Architectural Highlights

- **Single Source of Truth with Fallback:** `find_file()` resolves `gdp_data.csv` (wide format with country names) across the script root, `./data`, `../data`, and the current working directory, falling back to `gdp_data_long.csv` only if the wide export is absent.
- **Automatic Cache Invalidation:** `signature()` hashes each source file's path, byte size, and nanosecond modification timestamp into `@st.cache_data`, so updating a CSV refreshes cached frames automatically without manual cache clearing.
- **Synchronized Derived State:** On every user interaction, `period_frame`, `snapshot`, `metrics`, `totals`, and `conc` are derived consistently from the active sidebar filters, keeping all 14 pages and exports aligned.

---

## Data Pipeline & Analytical Methodology

### Dataset Profile

| Attribute | Verified Value |
|---|---|
| Source | World Bank — World Development Indicators |
| Indicator | GDP (current US$), code `NY.GDP.MKTP.CD` |
| Primary File | `data/gdp_data.csv` (wide format) |
| Fallback File | `data/gdp_data_long.csv` (long format) |
| Year Coverage | 1960–2022 (63 years) |
| Total Entities | 266 (217 countries & territories + 49 World Bank aggregates) |
| Total Records | 16,758 (13,200 observed; 3,558 missing — 21.23%) |
| Country-Only Records | 13,671 (10,471 observed; 3,200 missing — 23.41%) |
| Data Integrity | 0 duplicate keys · 0 negative values · 0 zero values · 15 country series with internal gaps |

### Core Calculations

- **Year-over-Year Growth (%):** Recomputed from scratch inside `load_data()` strictly when `(Year - previous_year) == 1` and `previous_gdp > 0`. Multi-year gaps are left as `NaN` rather than bridged.
- **CAGR (%):** `((last_gdp / first_gdp) ** (1 / span) - 1) * 100`. Standard growth views use first and last observed years inside the selected period; Custom Analysis enforces exact reporting at both chosen endpoint years.
- **World GDP & Share:** World GDP is the sum of reporting individual countries in a given year (aggregates excluded). Country share is `country_gdp / world_gdp * 100`.
- **Average Growth & Volatility:** Mean and sample standard deviation (in percentage points) of consecutive annual changes within the period (requiring >= 1 observation for mean and >= 2 for volatility).
- **Concentration:** Cumulative top-N shares, economies required to reach 50% of world output, Herfindahl–Hirschman Index (HHI on percentage shares), and Gini coefficient across reporting economies.

### Verified Analytical Findings (Bundled 1960–2022 Dataset)

- **Reporting Coverage Expansion:** Reporting economies increased from **96 in 1960** to **195 in 2022**.
- **2022 Global Output:** Sum of reporting countries reached **$100.07T** (compared to the World Bank's `WLD` aggregate of **$101.33T**, which incorporates World Bank estimates for non-reporting territories). The median reporting economy stood at **$40.93B**.
- **Output Concentration (2022):** The United States accounted for **25.42%** (**$25.44T**) of reporting world GDP. The top 5 economies held **55.10%**, the top 10 held **67.38%**, and the top 20 held **80.71%**, with **4 countries** reaching 50% of global output (`HHI = 1,072`, `Gini = 0.871`).

---

## Core Technical Implementation

Key engineering decisions visible in [streamlit_app.py](streamlit_app.py):

1. **Zero-Dependency Entity Classification (`classify`):** Combines a curated `frozenset` of 49 World Bank aggregate ISO-3 codes (`AGGREGATE_CODES`) with a whole-word regex backstop (`AGGREGATE_NAME_PATTERN`), avoiding external libraries such as `pycountry` and preventing false-positive substring matches (e.g., *Trinidad and Tobago* vs. *IDA*).
2. **Gap-Safe Growth Computation (`load_data`):** Checks consecutive year deltas (`(observed["Year"] - previous_year) == 1`) after grouping by `Country Code`, preventing the 15 gapped series in the dataset from producing fabricated single-year growth spikes.
3. **Per-Metric Eligibility Engine (`endpoint_metrics`):** Evaluates each metric independently in Custom Analysis instead of dropping entire countries under a blanket filter, surfacing an explicit `Status` string explaining why any cell is blank.
4. **Defensive Map Handling (`World Map`):** Explicitly tracks territories lacking standard ISO-3 choropleth geometry (`NO_MAP_GEOMETRY = {"CHI", "XKX", "MAF", "SXM", "CUW"}`), pre-formats hover tooltip strings so missing values display `N/A` instead of `NaN`, and reports unmapped economies transparently.
5. **Custom Dark Theme & Presentation Mode (`inject_theme`, `inject_presentation_css`):** Applies a cohesive dark analytical aesthetic (`Inter` + `Sora` typography, tabular numerals, responsive CSS media queries, reduced-motion support, and a full-width Presentation Mode toggle).

---

## My Role & Contributions

**Noura Maher Elamin** is the sole author and creator of **Global GDP Explorer** (verified in [streamlit_app.py](streamlit_app.py) and project documentation). Demonstrable end-to-end engineering and analytical contributions include:

- **Exploratory Data Analysis & Validation:** Authored the 72-cell exploratory notebook ([notebooks/Global_GDP_Explorer_Analysis.ipynb](notebooks/Global_GDP_Explorer_Analysis.ipynb)) covering data profiling, quality checks, wide-to-long transformation, correlation analysis, and analytical exports.
- **Data Pipeline & Caching Architecture:** Implemented automatic file discovery (`find_file`), file-mtime/size cache invalidation (`signature`), wide-to-long ETL with fallback support (`load_data`), and zero-dependency ISO-3/regex entity classification (`classify`).
- **Statistical & Economic Engine:** Built vectorized, cached analytical modules (`period_metrics`, `endpoint_metrics`, `year_snapshot`, `yearly_totals`, `concentration`, `quality_report`) enforcing consecutive-year growth integrity and per-metric eligibility rules.
- **Interactive Visualization & UI Engineering:** Designed and implemented all 14 dashboard views, custom Plotly theming (`style_fig`), glassmorphic dark-mode CSS (`inject_theme`), Presentation Mode (`inject_presentation_css`), dynamically generated executive insights, and 9 filter-synchronized CSV downloads.

---

## Project Structure

```text
Global-GDP-Explorer-main/
├── streamlit_app.py                         # Main Streamlit dashboard application (14 views + data engine)
├── requirements.txt                         # Minimal runtime dependencies (4 packages)
├── README.md                                # Project documentation
├── data/
│   ├── gdp_data.csv                         # World Bank wide-format GDP export (primary source)
│   └── gdp_data_long.csv                    # Long-format GDP dataset (fallback source)
├── notebooks/
│   └── Global_GDP_Explorer_Analysis.ipynb   # Exploratory data analysis notebook (72 cells)
└── docs/
    └── screenshots/                         # Genuine live screenshots of the running dashboard
        ├── overview.png
        ├── world-map.png
        ├── global-economy.png
        ├── growth-analysis.png
        ├── country-comparison.png
        └── data-quality.png
```

---

## Installation & Setup

### Prerequisites

- Python 3.10 or higher
- `pip` package manager

### Local Setup

1. Clone or download the repository and navigate into the project directory:

   ```bash
   cd Global-GDP-Explorer-main
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # macOS / Linux
   source .venv/bin/activate
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch the dashboard:

   ```bash
   streamlit run streamlit_app.py
   ```

The application will open locally at `http://localhost:8501`.

### Configuration & Environment Variables

No `.env` file, API keys, external database, or environment variables are required. All data is bundled locally under `data/` and resolved automatically relative to `streamlit_app.py`.

### Deployment (Streamlit Community Cloud)

The repository is ready for Streamlit Community Cloud without modification:
1. Push the repository (including `streamlit_app.py`, `requirements.txt`, and `data/`) to GitHub.
2. Create a new app at [share.streamlit.io](https://share.streamlit.io) pointing to the repository.
3. Set the main file path to `streamlit_app.py` and deploy.

---

## Usage Instructions

### Global Sidebar Controls

| Control | Behavior |
|---|---|
| **Sections** | Switches between the 14 analytical views. |
| **Analysis period** | Sets the `[start, end]` year window used for CAGR, average growth, volatility, trends, heatmaps, and coverage. |
| **Focus year** | Selects the single snapshot year (constrained to the analysis period) driving the KPI band, rankings, map, distribution, concentration, and insights. |
| **Countries to compare** | Selects up to 10 economies for Country Comparison, Head to Head defaults, the growth heatmap, and Custom Analysis. |
| **Leaderboard size** | Adjusts Top-N size (`5–30`) across rankings, ranked cards, top-economy charts, and ranking exports. |
| **Presentation mode** | Hides the sidebar, moves navigation to the top bar, and enlarges charts for screen sharing. |
| **Reset all filters** | Restores all controls to their default state (`1960–2022`, focus year `2022`, Top 10). |

### Running the Exploratory Notebook (Optional)

The exploratory analysis notebook in `notebooks/Global_GDP_Explorer_Analysis.ipynb` resolves `../data/gdp_data.csv` automatically and additionally uses `matplotlib`:

```bash
pip install jupyter matplotlib
jupyter notebook notebooks/Global_GDP_Explorer_Analysis.ipynb
```

---

## Testing & Verification

No automated unit test suite (e.g., `pytest`) is currently included in the repository. Verification performed against the current codebase includes:

- Python syntax compilation check (`py_compile`) on `streamlit_app.py`.
- Automated path-resolution verification confirming both `streamlit_app.py` and `notebooks/Global_GDP_Explorer_Analysis.ipynb` resolve `data/gdp_data.csv` and `data/gdp_data_long.csv`.
- Dataset integrity validation confirming entity counts, coverage percentages, zero duplicate/negative/zero anomalies, and 2022 headline metrics.
- Live Streamlit server startup (`http://localhost:8501`) and headless Chromium rendering across primary views with **0 browser console errors**.

---

## Limitations & Future Improvements

### Analytical Limitations

- **Nominal USD Figures:** GDP is reported in current US dollars, unadjusted for inflation or purchasing power parity (PPP), so growth reflects both real output and price/exchange-rate movements.
- **Widening Coverage:** 21.23% of total country-year cells are missing; early-decade global totals reflect expanding country reporting in addition to economic expansion.
- **Scope of GDP:** GDP does not measure income distribution, non-market activity, or resident welfare, and descriptive trends do not establish causation.
- **Historical Geopolitical Changes:** Economies that formed or dissolved mid-series have broken histories across different political boundaries.
- **Reporting Totals vs. World Bank `WLD`:** World totals sum reporting countries only (`$100.07T` in 2022) and do not estimate non-reporting territories.
- **Map Geometry:** Five territories (`CHI`, `XKX`, `MAF`, `SXM`, `CUW`) lack standard Plotly ISO-3 map geometry and are omitted from map shading while remaining in all tables and rankings.

### Future Improvements

The following items are planned ideas, not currently implemented:

- Add **GDP per capita** and **constant-price (real) GDP** series to separate real output growth from population and price effects.
- Introduce optional regional and income-group comparison layers kept cleanly separated from sovereign rankings.
- Support uploading custom World Bank indicator CSV exports directly in the UI.
- Add an automated `pytest` suite covering data ingestion, entity classification, consecutive-year growth, and concentration calculations.

---

## Author & Contact

<div align="center">

  **Noura Maher Elamin**

  <a href="https://www.linkedin.com/in/nouramaherelamin/">
    <img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/nouramaherelamin">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>

</div>

## Data Source & License

**Data Source:** World Bank — World Development Indicators, *GDP (current US$)*, indicator code `NY.GDP.MKTP.CD`.

**License:** © 2026 Noura Maher Elamin · Global GDP Explorer. All rights reserved.
