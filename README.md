# Agentic Financial Research Analyst

An AI agent that turns a user empirical-finance question into a **reproducible,
self-checking descriptive study** — and ships each one as a stand-alone **executive briefing**.

This repository shares those briefings: **9 executive reports**, one per study, each a
single self-contained HTML file with the key charts, tables, and findings embedded.

> ### ⚠️ Work in progress
> Currently this repo contains **only the executive reports and this README**. The system
> that produces them — the agent skill definitions, the deterministic study engines, the
> per-study methodology and verification documentation — will be published here **in stages
> (TBD)**. Treat what's here as a portfolio of outputs; the code and full docs are coming.

---

## What this is

The **Agentic Financial Research Analyst** is a research-automation system built on
an agentic framework. You hand it a research idea in plain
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

## The studies

Nine studies span analysts and earnings announcements, valuations and capital flows, ETFs and
market liquidity, and sector performance. Each links to its full executive report.

### Analysts & the earnings cycle

**[Do analysts predict earnings, or react to them?](reports/analyst_predict_vs_react_executive_report.html)**
*I/B/E/S, U.S., 2015–2025 · ~11.1M analyst actions*
Sell-side analysts predominantly **react**. Price-target revisions are ~**14× more frequent** in
the week *after* a company reports than in the week before (rating changes ~4.9×). The one
forward-looking output — the EPS forecast — is systematically walked *down* to a level firms can
clear, and ~**61%** do. The three outputs (forecasts, targets, ratings) move together, behaving
as one underlying signal rather than three independent reads.

**[What moves stock prices when companies report?](reports/statement_component_reactions_executive_report.html)**
*U.S. common stocks, 378,788 quarterly announcements (11,599 firms), 2000–2024 · CRSP + Compustat + I/B/E/S*
Earnings first, revenue second, capex nowhere. Moving from the worst to the best surprise bucket
is worth **+7.5pp** of 3-day return for the EPS-vs-consensus surprise — roughly **2.4×** the same
move in revenue (+3.1pp). On one uniform year-over-year yardstick the order runs earnings
(+4.3pp) > gross profit (+4.0pp) > revenue (+3.1pp) > operating cash flow (+2.8pp), while
operating expenses (+0.8pp) and capital expenditure (−0.4pp) barely register; a revenue beat
paired with an earnings miss still loses **−1.3%**. The hierarchy holds for 25 years — what
varies is *who* reacts: the signals matter ~**2.3×** more for small caps than large, loss-making
firms shift attention toward revenue, utilities barely react, and real estate is the one sector
that prices cash flow above earnings.

**[Does the prior price run-up change how the market reacts to earnings?](reports/runup_earnings_reaction_executive_report.html)**
*U.S. common stocks, 170,103 quarterly announcements (6,373 firms), 2010–2024*
The reaction to the *same* earnings news depends on the stock's path since its last report. A
beat pays **+2.4%** (3-day) after a big intra-quarter *decline* but only **+2.0%** after a big
*run-up*; merely meeting consensus costs more after a run-up (−1.2% vs −0.9%); misses are
punished hardest at *both* extremes. That sets a **break-even bar**: it takes a beat of about
**+1.1¢** per share for the average reaction to turn positive — **+0.9¢** after a big decline
versus **+1.4¢** after a big run-up (**+1.9¢** in the top run-up decile) — and merely meeting
consensus leaves a stock more likely to fall than rise in *every* run-up group. The prior path
tilts the reaction, but the surprise itself still dominates — moving from the worst-miss to the
biggest-beat decile is worth ~**8.6%**.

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
*U.S. ETFs, 1993–2025 (ownership to 2024) · CRSP + 13F + ICI/WFE · 4,779 funds*
A ~**$13.4tn** market that is **78% equity**, **owned ~60% by institutions**, and highly
concentrated: the top three sponsors (iShares, Vanguard, State Street) hold **72%** of all assets.
The structure has been stable for a decade; the main change underway is a gradual broadening of
competition beneath the big three. For scale, ETF assets equal ~**18%** of the value of all
U.S.-listed common stocks (~$57tn at end-2024) — ~**11%** counting only U.S.-focused equity ETFs —
and the U.S. hosts ~**70%** of the **$19.2tn** invested in ETFs worldwide, a share stable since 2019.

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

### Sector performance

**[How different are U.S. equity-sector outcomes over 25 years?](reports/sector_performance_quarterly_executive_report.html)**
*U.S. equity, 11 GICS sectors, 1999Q2–2024Q4 · CRSP, value-weighted, total return*
Sector selection is a primary driver of outcomes. Annualized returns span ~**1.0% to ~9.9%**
(Information Technology best — turning $1 into ~$11.3); the typical quarter separates the best and
worst sectors by ~**20.8%**; leadership rotates materially by decade; and defensive sectors
(Consumer Staples, 12.8% volatility) are far steadier than technology and energy.

---

## Viewing the reports

The reports are published as a static site via **GitHub Pages** — open the landing page and click
any report; nothing to download:

**→ https://mhsenteney.github.io/agentic-financial-research-analyst/**

Each report is also a **single self-contained HTML file** (all charts and styles embedded), so you
can alternatively grab one from [`reports/`](reports/) and open it in any browser offline. Note
that viewing a report through GitHub's *file view* shows the raw HTML source rather than the
rendered page — use the live site (or download) to read it as intended.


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

Built by **Michael Senteney** as part of a suite of research-automation tools
for empirical finance and accounting. 

*This is a personal research project. The reports are descriptive and provided for information only; nothing here is investment advice.*
