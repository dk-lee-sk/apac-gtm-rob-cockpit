# APAC Sales Enablement Operating System — Rhythm of Business Cockpit

**Live demo:** https://dk-lee-sk.github.io/apac-gtm-rob-cockpit/

An interactive, single-page work sample showing how a regional Rhythm of Business (RoB) can link field enablement to quota attainment, product adoption and revenue forecasting across APAC.

> **Illustrative data.** All operating metrics (headcount, ramp, quota, certification, adoption) are synthetic. Public market benchmarks are used only to rank relative country opportunity. See *About & Methodology* in the app.

---

## What it answers

| Question | Where |
|---|---|
| Which markets are winning vs. bleeding, and what decision does leadership need to make? | 1. Executive Summary |
| Where do sellers drop out between certification, pitching, customer adoption and scaled spend? | 2. Enablement Impact Funnel |
| Where should scarce enablement capacity go? | 3. Market Prioritisation Matrix |
| What do ramp, certification, attrition and hiring levers do to 12-month revenue? | 4. Scenario Planner |
| What is the operating cadence, and who decides what, when? | 5. Rhythm of Business Calendar |
| Which initiatives are at risk, and what are they waiting on? | 6. Initiative Portfolio |
| Why was this built, what is the 90-day plan, and what is synthetic vs. sourced? | 7. About & Methodology |

## Features

- **Segment filter:** All, LCS, Mid-Market or Agency. Every view recalculates.
- **Live QBR narrative:** the executive verdict text updates with the active filter.
- **Funnel drill-down by market:** shows the main leakage stage, revenue at risk at 50% gap closure, and a recommended fix.
- **Weighted 2×2 prioritisation:** adjustable sliders for Opportunity, Enablement Gap and Strategic Growth re-rank markets.
- **Scenario planner:** four levers, a 12-month revenue bridge, payback and a single-lever sensitivity ranking.
- **RoB calendar:** click any ritual to open its charter, T-48h data SLAs, decision rights and escalation triggers.
- **Initiative portfolio:** filter by RAG status; sort by impact, RAG severity or effort.
- **Print / Export QBR Packet:** printable leadership pre-read.

## Model logic (Scenario Planner)

```
Effective_FTE = (Base_HC × (1 − Attr/2) + Gross_Hires) × (1 − Eff_Ramp / 24)
Yield_Mult    = 1 + (Effective_Cert_Uplift_pp × 0.0045)   // weighted 0.5x above 90% cert
Projected_Rev = Effective_FTE × Baseline_Rev_Per_FTE × Yield_Mult
```

Rules: sellers run at 50% average productivity during ramp; each +10pp of certification adds +4.5% yield (halved above 90%); ramp lengthens by 0.4 months when new hires exceed 15% of the base. Payback assumes $180K per loaded FTE and $2.4M enablement opex.

## Tech

- One self-contained `index.html`, with no build step and no backend.
- [Tailwind CSS](https://tailwindcss.com) (CDN) and [Chart.js 4.4.1](https://www.chartjs.org) (jsDelivr CDN).
- Hosted on GitHub Pages from `main` / root.

## Run locally

```bash
git clone https://github.com/dk-lee-sk/apac-gtm-rob-cockpit.git
cd apac-gtm-rob-cockpit
open index.html            # or: python3 -m http.server 8000
```

## Swap in real data

All synthetic inputs sit in clearly marked constants at the top of the `<script>` block in `index.html`. You can replace them with CRM/LMS exports without touching the UI logic.

| Constant | Contents |
|---|---|
| `ENABLEMENT_DATA` | Per-market headcount by segment, ramp, quota, certification, pitch, adoption, scaled spend, productivity, opportunity score, prescription |
| `SEGMENT_MODIFIERS` | Segment-level adjustments applied by the filter |
| `ROB_RITUALS` | Operating cadence, charters, SLAs, decision rights, escalation triggers |
| `INITIATIVES` | Initiative portfolio: scope, owner, RAG, impact, effort, dependency, next milestone |

## Author

**DK Lee** — GTM strategy & business intelligence. Currently BI & Performance Lead at the World Economic Forum; previously Senior Strategy Consultant at Accenture Strategy (global GTM PMO, 70+ markets); INSEAD MBA (Singapore).

*Built as an illustrative work sample. Not affiliated with, and contains no confidential data from, any employer or prospective employer.*
