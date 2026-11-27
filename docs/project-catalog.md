# Portfolio project catalog

Status is based on repository README files and the existing public portfolio pages inspected on 2026-11-28. Historical counts and test results below are attributed to those records; they were not rerun for this review.

## Quant Adaptive / Quant Regime Lab
- **Purpose:** extend initial SPY exploration toward multi-asset ETF data quality checks and later market-regime research.
- **Data:** notebook documentation identifies SPY, QQQ, IWM, EFA, EEM, TLT, IEF, GLD, BIL, plus VIX and a risk-free rate.
- **Methods recorded:** adjusted-price retrieval, daily and log returns, market data alignment, missing/duplicate/non-finite/invalid-price checks, CSV persistence.
- **Status:** data collection and checks are recorded; EDA is in progress. Feature engineering, regime estimation, portfolio allocation, and backtesting are planned, not completed.
- **Historical execution record:** 4,250 trading dates × 9 ETFs (2010-01-04 to 2026-11-24), drawn from stored notebook output. The public copy was not rerun during this review.
- **Public access:** curated project notes and notebook copies in [data-science-portfolio](https://github.com/vustjdgus00-cpu/data-science-portfolio).

## FOODSAFE
- **Purpose:** explore public HACCP, inspection, recall, and enforcement records together through official identifiers.
- **Technology:** Python, pandas, Streamlit, preprocessing and automated checks.
- **Evidence in the private repository README:** QA snapshot dated 2026-09-28 reports 52,793 certifications, 40 direct inspection-to-recall event links, 14 analysis menus, and 17 passing automated tests. Not rerun in this portfolio review.
- **Limitations:** no full inspection denominator, so no inspection failure rate or predictive risk score; static data snapshot; linked records are not evidence of causation or current legal status.
- **Public access:** [published project summary](https://github.com/vustjdgus00-cpu/data-science-portfolio/blob/main/projects/foodsafe.md) and [deployed dashboard](https://foodsafe-haccp-dashboard-yvyajtdpxdwrdjzhy5at9b.streamlit.app/). The source repository is private.

## EXITFLOW / FlowAI
- **Purpose:** prototype crowd-exit dispersion and route exploration for a large event context.
- **Technology recorded:** JavaScript, GIS, route data, queue approximation, simulation interface.
- **Evidence:** project archive README records 10 screens, 732 raw routes and 729 routes with positive distance and nonempty segments. These are artifact-level checks, not field evaluation.
- **Limitations:** simulation assumptions; no measured reduction in real event congestion. Archived README notes mobile touch behavior and real vector map behavior were not independently verified at that time.
- **Public-safe summary:** [portfolio note](https://github.com/vustjdgus00-cpu/data-science-portfolio/blob/main/projects/exitflow-next.md). Project source repository is private.

## R.HOPE
- **Purpose:** NLP concept for checking user utterances and supporting pre-consultation preparation.
- **Technology recorded:** Python, Streamlit, scikit-learn, TF-IDF and classifiers.
- **Status:** public source package states real analysis requires an authorized model artifact; models, private records, and unapproved metrics are excluded.
- **Limitations:** not a diagnostic or personal risk assessment tool; no clinical accuracy or treatment-effect claim.
- **Public-safe summary:** [portfolio note](https://github.com/vustjdgus00-cpu/data-science-portfolio/blob/main/projects/rhope-ai.md). Team repository is private.

## Statistical coursework and research
- **Chungnam rice-yield study:** university symposium presentation is documented; underlying analysis code, source dataset, and model performance still need re-checking before quantitative claims.
- **Youth mental-health prediction:** described as a machine-learning course project in the public activity index. No performance claims included here.
- **Other competition and class work:** see [activities](https://github.com/vustjdgus00-cpu/data-science-portfolio/blob/main/activities.md); planning activity is not equivalent to a completed implementation.

## Publication and rights note
Some team and competition repositories remain private. No source, participant data, company material, or unreviewed contest package is copied here. Public descriptions link to already published, public-safe summaries. Confirm team ownership, competition rules, and dataset terms before releasing additional source or artifacts.
