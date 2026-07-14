# Agentic Financial Research Analyst

An AI agent that turns a plain-language empirical-finance question into a **reproducible,
self-checking descriptive study** — and ships each one as a stand-alone **executive briefing**.

This repository shares those briefings: **11 executive reports**, one per study, each a
single self-contained HTML file with the key charts, tables, and findings embedded.

> ### ⚠️ Work in progress
> Right now this repo contains **only the executive reports and this README**. The system
> that produces them — the agent skill definitions, the deterministic study engines, the
> per-study methodology and verification documentation — will be published here **in stages
> (TBD)**. Treat what's here as a portfolio of outputs; the code and full docs are coming.

---

## What this is

The **Agentic Financial Research Analyst** is a research-automation system built on
[Claude Code](https://www.anthropic.com/claude-code). You hand it a research idea in plain
English — *"do sell-side analysts predict earnings or react to them?"* — and it:

1. **discovers** which datasets the question needs,
2. **confirms** which of those you actually have access to,
3. **generates** a deterministic Python pipeline to build the panels, statistics, and figures,
4. **produces** the tables and charts, and
5. **self-checks** every number — against the underlying data *and* against the published
   record — before writing it into a report.

The deliverable is descriptive: it shows you **what the data look like** for an idea, quickly
and defensibly. It is *not* a full causal/econometric paper, and it is *not* a feasibility memo —
it is the evidence, laid out and verified.

Each study ends in a self-contained **executive briefing** (the HTML files in [`reports/`](reports/)):
a print/PDF-ready summary with KPI cards, the key charts (embedded as images), the key tables,
and an explicit list of caveats.

---

## How it works

The design goal is **trustworthy automation**: the language model does the *thinking* (framing,
dataset discovery, code generation, verification), but the study itself runs as ordinary,
auditable Python. Four principles hold the whole thing together.

**1 · The design layer and the compute layer are separate — on purpose.**
Claude designs the study and writes the code. The study then runs as **deterministic Python with
no model in the loop**: `extract → build panels → descriptive statistics → figures → provenance
manifest → validation gates`. Same inputs, same outputs — it reproduces identically on a laptop
or on an unattended server, with no LLM variability in the numbers.

**2 · Every number traces to a data cell.**
Each figure quoted in a report resolves to a specific cell in a shipped `.csv`. The report
build is mechanically audited — a dangling "Figure 3" or a KPI that doesn't tie back to a
table fails the build. Nothing is hand-typed into a briefing.

**3 · Claims are checked twice — internally and against the outside world.**
- *Internal* validation is deterministic: structural checks, data-sufficiency thresholds
  (enough observations per cell, missingness, sample attrition, concentration), and cross-file
  consistency.
- *External* validation is done by the agent: each externally-checkable claim is verified
  against a **real, retrievable source**, and the report stores a **verbatim excerpt** plus a
  **verdict label** — `CONFIRMED` / `PARTIAL` / `MISMATCH` / `UNVERIFIED` / `data-only`. Bespoke
  magnitudes with no external referent are labelled `data-only` rather than dressed up as
  externally confirmed.

**4 · Changes are governed, and history is preserved.**
Revisions to an existing study go through a controlled path — justify the change and get sign-off
*before* writing code, **archive (never silently delete)** superseded outputs, re-run both
validation layers, and record a structured audit-log entry of what changed and why. Every run
also writes a provenance manifest (per-source row counts, pull dates, package versions).

### The pipeline, end to end

```
plain-language idea
        │
        ▼
 dataset discovery ──► access confirmation ──► deterministic engine (Python, no LLM)
                                                       │
                     extract → panels → descriptives → figures → provenance manifest
                                                       │
                                                       ▼
                       internal gates (structural + data-sufficiency + consistency)
                                                       │
                                                       ▼
                     external verification (agent: excerpt + verdict per claim)
                                                       │
                                                       ▼
                          self-contained executive report  ◄── you are here
```

### Data sources

The studies draw on a mix of licensed and free/public data, depending on the question:

- **WRDS** — CRSP, Compustat (US and Global), I/B/E/S, Thomson/SEC 13F institutional holdings,
  RavenPack news analytics.
- **Public / free** — the Federal Reserve's Z.1 Financial Accounts (via DBnomics), Robert
  Shiller's long-run valuation data, GDELT (global news tone), the IEA and Our World in Data
  (electric-vehicle sales), the EPA/DOE `fueleconomy.gov` database, the Federal Reserve Bank of
  San Francisco's monetary-policy event-study data, and `yfinance` for cross-checks.

Raw licensed data is **never** redistributed — the reports contain only aggregated statistics,
charts, and small summary tables derived from those sources.

---

## The studies

Eleven studies span analysts and earnings, Fed communication, valuations and capital flows,
ETFs and market liquidity, sector performance, news sentiment, and automotive innovation.
Each links to its full executive report.

### Analysts & the earnings cycle

**[Do analysts predict earnings, or react to them?](reports/analyst_predict_vs_react_executive_report.html)**
*I/B/E/S, U.S., 2015–2025 · ~11.1M analyst actions*
Sell-side analysts predominantly **react**. Price-target revisions are ~**14× more frequent** in
the week *after* a company reports than in the week before (rating changes ~4.9×). The one
forward-looking output — the EPS forecast — is systematically walked *down* to a level firms can
clear, and ~**61%** do. The three outputs (forecasts, targets, ratings) move together, behaving
as one underlying signal rather than three independent reads.

**[Does the prior price run-up change how the market reacts to earnings?](reports/runup_earnings_reaction_executive_report.html)**
*U.S. common stocks, 170,103 quarterly announcements (6,373 firms), 2010–2024*
The reaction to the *same* earnings news depends on the stock's path since its last report. A
beat pays **+2.4%** (3-day) after a big intra-quarter *decline* but only **+2.0%** after a big
*run-up*; merely meeting consensus costs more after a run-up (−1.2% vs −0.9%); misses are
punished hardest at *both* extremes. The prior path tilts the reaction, but the surprise itself
still dominates — moving from the worst-miss to the biggest-beat decile is worth ~**8.6%**.

### Central-bank communication

**[Which Fed channel moves markets — the statement or the press conference?](reports/fomc_communication_channels_executive_report.html)**
*U.S. FOMC · 277 statements (1994–2026), 93 press conferences (2011–2026) · FRBSF event-study data*
The post-meeting **press conference has overtaken the statement**, rising from **27% to 69%** of
policy-surprise variance over a decade. The two channels are nearly independent (correlation
**−0.08**) and move different parts of the market: the *statement* sets the current policy rate,
while the *press conference* drives medium- and long-maturity Treasury yields (**83%** of the
10-year's FOMC-day move) and risk assets.

### Valuations & where corporate cash comes from

**[Did "more money invested" drive up U.S. stock valuations?](reports/money_invested_vs_pe_executive_report.html)**
*U.S., 1970–2025 · Compustat/CRSP + Fed Z.1 (DBnomics) + Shiller*
Not from *new* money. The Shiller CAPE rose from ~**12** (1970s) to ~**33** (2020s), but the only
"money invested" measure that rose with it is aggregate market capitalization — which is the
re-priced value of *existing* shares (price sits on both sides of the comparison). Genuinely new
money (net corporate issuance, household flows) did **not** rise with P/E; net issuance moved the
*opposite* way as buybacks overtook issuance. The dominant correlate of valuations is the secular
fall in the 10-year Treasury yield (correlation **−0.71**).

**[When you buy a stock, does any of that money reach the company?](reports/equity_capital_uses_executive_report.html)**
*U.S. nonfinancial common stocks, FY2000–2024 · 76,571 firm-years*
Cash reaches a firm only at *primary* issuance (IPOs, secondary offerings, option exercise).
Across the sample, new equity supplied **$3.4T** — about **10%** of the $34.2T firms generated
from operations — while buybacks returned **$10.9T**. On net the public equity market was a
**cash exit in 23 of 25 years** (−$7.5T, matched by the Fed's independent Z.1 series). When
firms *do* raise equity they bank it and draw it down into R&D and capex over several years;
after a −40% crash, **74%** cut capex.

### ETFs, co-movement & global liquidity

**[How big is the U.S. ETF market, and who controls it?](reports/etf_growth_and_ownership_executive_report.html)**
*U.S. ETFs, 1993–2025 (ownership to 2024) · CRSP + 13F · 4,779 funds*
A ~**$13.4tn** market that is **78% equity**, **owned ~60% by institutions**, and highly
concentrated: the top three sponsors (iShares, Vanguard, State Street) hold **72%** of all assets.
The structure has been stable for a decade; the main change underway is a gradual broadening of
competition beneath the big three.

**[Are U.S. stocks moving in lockstep because of ETFs?](reports/etf_comovement_executive_report.html)**
*CRSP daily, top 1,500 stocks, 1996–2024*
Stocks *did* become somewhat more synchronized (average pairwise correlation ~0.10 → 0.20 in calm
years; within-sector co-movement roughly doubled) — but it is **not an ETF story**. The big jumps
are **crises** (peak 0.51 in 2011); the stocks most held by ETFs (the largest names and index
members) did *not* pull away from the rest; and the apparent co-movement–ETF link is a shared
upward trend that **vanishes once you look at year-over-year changes** (+0.29 in levels → −0.24 in
changes).

**[Does market liquidity move together across countries?](reports/imported_liquidity_transparency_executive_report.html)**
*38 markets, 2003–2023 · 41,644 country-weeks · Compustat Global + North America*
Weekly liquidity co-moves across markets and **spikes in crises** — peaking at **0.48** in the
March-2020 "dash for cash," about **8.6×** the calm-market level (0.06). Integrated developed-
European markets are most exposed (Netherlands 0.41); the U.S. is *least* exposed (0.07), acting
as a *source* of global liquidity shocks rather than an importer. After the EU's 2005 IFRS
mandate, EU markets' cross-border co-movement rose more than controls (descriptive
difference-in-differences +0.14). *A country-level descriptive probe.*

### Sectors, sentiment & the real economy

**[How different are U.S. equity-sector outcomes over 25 years?](reports/sector_performance_quarterly_executive_report.html)**
*U.S. equity, 11 GICS sectors, 1999Q2–2024Q4 · CRSP, value-weighted, total return*
Sector selection is a primary driver of outcomes. Annualized returns span ~**1.0% to ~9.9%**
(Information Technology best — turning $1 into ~$11.3); the typical quarter separates the best and
worst sectors by ~**20.8%**; leadership rotates materially by decade; and defensive sectors
(Consumer Staples, 12.8% volatility) are far steadier than technology and energy.

**[Is the news really getting more negative?](reports/news_sentiment_trends_executive_report.html)**
*GDELT (301M event records, 1979–2026) + RavenPack · 20-outlet panel · 1.9M president-related items*
Modern news reads negative on average (~**59%** negative, 2016–2026), but the "ever more negative"
story only shows up in specific places. The all-source stream has been **flat** since 2016; within
major mainstream outlets the negative share rose **71% → 78%** (2016–2023), across the political
spectrum; presidential tone is presidency-specific (Trump's in-term coverage is by far the most
negative, turning negative at his 2017 inauguration). A methodological headline frames it all:
GDELT's 48-year archive is **three measurement regimes, not one series** (pre-2013 records carry no
negative-tone values), so any naive long-run tone chart is an artifact.

**[How has automotive innovation changed — and where are EVs going?](reports/automotive_innovation_executive_report.html)**
*U.S. vehicle offerings MY1984–2025 (fueleconomy.gov); global EV sales 2010–2025 (IEA/OWID); automaker equity 2010–2024 (CRSP)*
The U.S. new-car menu grew far more complex — turbocharging **6% → 51%** of models, mean
transmission gears **3.9 → 8.2** — and electrified powertrains reached **48%** of the 2025 menu;
battery-EV models went from **8 (2012) to 326** across 30 brands. The global inflection is
centered on China: ~**53%** EV share of new cars there in 2025 (vs ~10% in the U.S.) and ~**63%**
of world EV sales. Equity markets re-rated the shift sharply — $1 invested in Tesla at its 2010
listing grew to ~**$254**. *Vehicle-feature measures are offerings-based (share of models offered),
not sales-weighted.*

---

## Viewing the reports

Each report is a **single self-contained HTML file** (all charts and styles embedded), so the
simplest way to read one is to **download it and open it in any browser** — nothing else needed.

GitHub displays HTML as source rather than rendering it, so clicking a link in this repo shows the
markup. To read them as intended, either:

- **Download** the file (from a report's page, use the download / "Raw" button) and open it locally, or
- **Enable [GitHub Pages](https://docs.github.com/en/pages)** for this repo (Settings → Pages →
  deploy from `main`, root). The included [`index.html`](index.html) then becomes a browsable
  landing page linking to all eleven reports.

---

## Validation & scope

All eleven reports passed a suite-wide validation review (2026-07-13): **every headline number
traces to a shipped data cell** (internal), and **every externally-checkable claim is corroborated
against a real, retrievable source** with a verbatim excerpt and a matching value within tolerance
(external). No fabricated sources; magnitudes with no external referent are honestly labelled
`data-only`.

Two things to keep in mind when reading:

- These are **descriptive probes**, not causal studies. They characterize what the data show;
  they do not, on their own, establish cause and effect. Each report states its own caveats.
- A "reactive" or "co-moving" pattern is a statement about *timing and association*, not about
  informational value or mechanism — the reports are careful to say what they do and don't claim.

---

## Roadmap (TBD)

This repo is a first, outputs-only slice. Planned additions, in no fixed order:

- the **agent skill definitions** (the reusable playbooks that create and revise studies);
- the **deterministic study engines** (per-study Python pipelines);
- **methodology & verification docs** (how each number is produced and checked);
- reproducibility notes and a data-access guide.

Structure and contents are subject to change as the project matures.

---

## About

Built by **Michael Senteney** (Yale University) as part of a suite of research-automation tools
for empirical finance and accounting. The studies here were generated and verified with Claude
Code.

*This is a personal research project. The reports are descriptive and provided for information
only; nothing here is investment advice.*
