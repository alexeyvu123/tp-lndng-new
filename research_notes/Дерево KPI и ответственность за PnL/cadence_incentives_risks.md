# Operating cadence for KPI trees, linking KPIs to compensation, and the risks of metric-driven management

> Research notes (English), compiled 2026-12-08. Method note: WebFetch could not reach several hosts from this session (commoncog.com and bcg.com did not resolve), so most findings come from search-result extracts of the cited pages. Where a figure comes only from a secondary summary, that is flagged. Facts I could not verify are listed under Gaps and must not be stated as fact in the report.

## 1. Review cadence (WBR / MBR / QBR, rolling forecasts, variance analysis)

### Takeaway
The best-documented model is Amazon's Weekly Business Review (WBR). It is a fixed-format, metric-heavy deck reviewed weekly. Owners talk only about exceptions, and the deck is built around controllable input metrics (leading indicators) that drive output metrics (lagging: orders, revenue, profit). Beyond Budgeting practitioners (Equinor) add a separate rolling forecast, typically quarterly with a five-quarter horizon, kept apart from targets.

### Cited Findings
- WBR purpose: a recurring leadership meeting that reviews key input and output metrics against plan every week, so problems are caught and given an owner while still small. The deck is a large set of charts and numbers covering customer experience, sales and operations, in the same layout every week. — [Commoncog, "The Amazon Weekly Business Review"](https://commoncog.com/the-amazon-weekly-business-review/) (search extract)
- The deck repeats "the exact same metrics as the previous week, in the exact same format." — [Holistics, "This is How Amazon Measures Itself"](https://www.holistics.io/blog/how-amazon-measures) (summary of *Working Backwards*)
- Amazon's flywheel sits at the front of the leadership WBR deck and gives context for every retail metric. — [Holistics](https://www.holistics.io/blog/how-amazon-measures)
- Controllable input metrics (e.g., selection, price, convenience, in-stock %) are what operators can directly influence. Output metrics (orders, revenue, profit) are not directly controllable. Outside Amazon, inputs are usually called "leading indicators" and outputs "lagging indicators". — [Commoncog](https://commoncog.com/the-amazon-weekly-business-review/); [Holistics, "Obsess Over Controllable Input Metrics"](https://holistics.io/blog/obsess-over-controllable-input-metrics); [Vectree summary of Working Backwards](https://vectree.io/c/controllable-input-metrics-vs-output-metrics-in-amazon-wbrs)
- The WBR process assumes "the initial controllable input metrics you pick might be the wrong ones." Bryar and Carr describe "patient trial and error as you seek the input metrics that best allow you to assume control of your desired results." — [Commoncog](https://commoncog.com/the-amazon-weekly-business-review/); [Goodreads reader notes on Working Backwards](https://www.goodreads.com/notes/55297149-working-backwards/9985015-bryan/23ad55b3-ceef-45e3-92a2-5ca071349940)
- Scale and running rules (secondary, treat with caution): one account says executives review roughly 400–500 metrics in a 60-minute WBR, and owners comment only on variances, skipping anything within normal range. A secondary page describes this weekly sequence: deck generated overnight Sunday → metric owners review Monday → departmental WBRs Tuesday → company WBR Wednesday (60 min). These are blog/vendor sources, not Amazon documentation. — [Sentra, WBR template](https://www.sentra.app/articles/weekly-business-review); [Basedash WBR guide](https://www.basedash.com/blog/how-to-run-a-weekly-business-review-a-practical-operating-guide); [Commoncog interview with Colin Bryar](https://commoncog.com/colin-bryar-amazon-weekly-business-review/)
- Amazon teams reportedly use DMAIC (Define, Measure, Analyze, Improve, Control) for WBR metrics. — [Commoncog, Colin Bryar on the WBR](https://commoncog.com/colin-bryar-amazon-weekly-business-review/) (search extract)
- Primary source of the WBR description: Colin Bryar and Bill Carr, *Working Backwards* (2021), the chapter on metrics. Their executive-summit deck is here: [Bryar & Carr, TVC Executive Summit 2023 (PDF)](https://thevisioncouncil.org/sites/default/files/assets/media/Colin%20Bryar-Bill%20Carr%20-%20Working%20Backwards%20-%20TVC%20Executive%20Summit%202023.pdf)
- Rolling forecasts at Equinor: Bogsnes describes a forecast run at a fixed frequency and horizon, typically quarterly and five quarters ahead. Equinor (then Statoil) "left the calendar rhythm" in 2010. — [Rebel's Guide to PM, interview with Bjarte Bogsnes pt. 2](https://rebelsguidetopm.com/?p=6092); [Agile Alliance, Beyond Budgeting deck (PDF)](https://www.agilealliance.org/wp-content/uploads/2016/09/2263_BeyondBudgeting.pdf)
- Forecasts are separate from targets: "What we want to deliver on is our targets, and forecasts are there to help us." — [Bogsnes, Drucker Forum blog "Beyond Budgeting at Equinor"](https://www.druckerforum.org/blog/beyond-budgeting-at-equinor-how-to-become-more-adaptive-and-more-humanby-bjarte-bogsnes)

### Inferences
- A practical layered cadence inferred from the above: (1) weekly WBR on operational and controllable input metrics, exception-only commentary, fixed deck. (2) Monthly review of P&L outputs against target and forecast, with variance analysis. (3) Quarterly review that re-forecasts on a rolling horizon (Equinor: five quarters) and revisits whether the input metrics in the driver tree still predict the outputs. The weekly/monthly/quarterly split is my synthesis, not a single source's prescription.
- The WBR is the operating form of a KPI/driver tree. The flywheel at the front of the deck is the tree's root logic, and inputs are reviewed before outputs.

### Gaps
- No primary Amazon documentation was reachable. The often-cited WBR chart convention (a trailing ~6-week plus trailing 12-month view with prior-year comparison) comes from *Working Backwards* but could not be verified in this session. Commoncog's full text was not fetchable.
- No authoritative source was found for MBR/QBR attendee lists or agendas, or for price/volume/mix (PVM) variance methodology. Standard FP&A practice splits revenue variance into price, volume and mix, but cite a corporate-finance textbook or FP&A body (e.g., AFP FP&A) if it is used.

## 2. Target setting: stretch vs achievable, sandbagging, Beyond Budgeting, relative targets

### Takeaway
Fixed budget targets tied to pay create systematic incentives to lie: sandbagging the target, then gaming timing once inside or outside the bonus band. Beyond Budgeting's answer is to separate target, forecast and resource allocation, and to use relative or benchmark targets with holistic evaluation. Equinor has run this model since 2005.

### Cited Findings
- Jensen (2003), "Paying People to Lie: the Truth about the Budgeting Process", *European Financial Management* 9(3): 379–406. Budget-based pay "teaches people to lie" because "if they tell the truth they often get punished and if they lie they get rewarded." — [RePEc/IDEAS abstract](https://ideas.repec.org/a/bla/eufman/v9y2003i3p379-406.html); [full PDF](https://www.efmaefm.org/0EFMJOURNAL/pdf/Jensen_EFM2003.pdf)
- Jensen's mechanism: a typical plan pays nothing below a hurdle (commonly ~80% of budget) and caps at a maximum (often ~120%). These kinks create gaming incentives, such as manipulating timing or sandbagging. His fix is to "take all kinks, discontinuities and non-linearities out of the pay-for-performance profile", i.e., purely linear pay not tied to budget targets. — [Jensen 2003 PDF](https://www.efmaefm.org/0EFMJOURNAL/pdf/Jensen_EFM2003.pdf); [MAAW summary](https://maaw.info/ArticleSummaries/ArtSumJensen2001.htm); [HBS Working Knowledge, "Why Corporate Budgeting Needs to Be Fixed"](https://www.library.hbs.edu/working-knowledge/why-corporate-budgeting-needs-to-be-fixed)
- Jensen also argues a linear plan needs a single valued performance measure, and warns that a balanced scorecard with many measures leaves managers without a clear objective. — [Computerworld interview, "Damn the budget, full speed ahead"](https://www.computerworld.com/article/1348513/damn-the-budget-full-speed-ahead.html)
- Caveat and counterpoint: Jensen's own empirical evidence is thin (he describes it as not extensive; claimed productivity gains of 50–100% are his estimate). A University of Guelph working paper argues that linear pay may not remove misreporting, since anyone paid on reported performance can still exaggerate it. It also notes that no empirical study had compared cheating under target-based and linear piece-rate pay. — [Univ. of Guelph working paper 2008-10 (PDF)](https://www.uoguelph.ca/economics/sites/uoguelph.ca.economics/files/public/documents/2008_10_0.pdf)
- Equinor (Statoil) abolished traditional budgets in 2005 in favour of "Ambition to Action". It split the budget's three roles (target, forecast, resource allocation), which a single budget number conflates. — [Bogsnes, Drucker Forum](https://www.druckerforum.org/blog/beyond-budgeting-at-equinor-how-to-become-more-adaptive-and-more-humanby-bjarte-bogsnes); [Agile Alliance deck (PDF)](https://www.agilealliance.org/wp-content/uploads/2016/09/2263_BeyondBudgeting.pdf); [Bogsnes, Business Agility Institute (PDF)](https://api.businessagility.institute/storage/files/download-library/Beyond-Budgeting-–-business-agility-in-practice-by-Bjarte-Bogsnes.pdf)
- Equinor uses relative KPIs (peer or benchmark comparison) such as value creation, production unit cost, production regularity and safety. Bogsnes says there is no fixed corporate profitability target. — [Process Excellence Network, "Taking Reality Seriously … at Statoil"](https://www.processexcellencenetwork.com/lean-six-sigma-business-performance/articles/taking-reality-seriously-towards-more-self-regulat); [FP&A Trends, "Statoil performance framework journey continues"](https://fpa-trends.com/article/statoil-performance-framework-journey-continues)
- Beyond Budgeting principles (12 total: 6 leadership, 6 process), as reproduced by BCG:
  - Performance evaluation: "Evaluate performance holistically and with peer feedback for learning and development, not based on measurement only and not for rewards only."
  - Rewards: "Reward shared success against competition, not against fixed performance contracts."
  - Targets: "still set targets, but these are typically directional, relative, and established by the business units themselves". Stretch can come from "defining targets relative to internal or external benchmarks."
  - Example: branch performance is measured not against targets but against comparable branches, e.g., cost-to-income ratios (the Handelsbanken-style model; BCG does not name the bank in the extract).
  — [BCG, "The Future Is Beyond Budgeting" (2021)](https://bcg.com/publications/2021/the-future-is-beyond-budgeting)
- Doerr: OKRs tied to compensation lead to sandbagging. "Disconnect feedback and OKRs from compensation as much as possible. Otherwise, people will sandbag." — [Graham Mann book notes on *Measure What Matters*](https://grahammann.net/book-notes/measure-what-matters-by-john-doerr) (secondary summary of the book)

### Inferences
- In a KPI/driver tree, three numbers per node are useful: target (ambition, possibly relative), forecast (expected outcome, unbiased), and resource envelope. The more pay depends on hitting a negotiated fixed target, the more bias enters both target-setting (sandbagging) and forecasting.
- Relative targets fit businesses with good peer or benchmark sets (branches, stores, plants, comparable product lines). They fit badly for unique P&Ls.

### Gaps
- Hope & Fraser's *Beyond Budgeting* (2003, HBS Press) was not retrieved directly. The principles above come via BCG. The Beyond Budgeting Institute site (bbrt.org) was not in search results.
- No quantitative study of sandbagging prevalence was retrieved, e.g., survey % of managers padding budgets. Candidate literature: Fisher et al.; Libby & Lindsay 2010 (*Management Accounting Research*) on budget use in North America. Unverified here.

## 3. Linking KPIs to bonuses: evidence and design recommendations

### Takeaway
Practice and evidence converge on a few design rules. Keep incentive scorecards short (most companies use 1–6 measures). Weight heavily toward financial outcomes at senior levels, with threshold/target/maximum bands. Differentiate pay meaningfully, but make the process perceived as fair. Keep OKRs and stretch goals out of the bonus formula. Jensen-style linear schemes reduce kink-gaming but do not remove misreporting.

### Cited Findings
- Number of measures (WorldatWork/Deloitte survey via SHRM): 1–3 measures used by 57% of private and 56% of public companies; 4–6 measures by 34% and 36% respectively. — [SHRM, "Annual Incentive Metrics: Hit the Target"](https://shrm.org/topics-tools/news/benefits-compensation/annual-incentive-metrics-hit-target)
  - Conflicting figure: another SHRM article on the publicly traded survey says 62% rely on 4–6 measures, likely a different survey year. — [SHRM, "annual incentive metrics"](https://www.shrm.org/resourcesandtools/hr-topics/compensation/pages/annual-incentive-metrics.aspx). A 2021 WorldatWork private-company deck headlines "Four or fewer AIP measures typically used" (n=250). — [WorldatWork 2021 Incentive Pay Practices – Privately Held (PDF)](https://worldatwork.org/media/CDN/dist/CDN2/documents/pdf/resources/research/2021_Incentive%20Pay%20Practices-Privately%20Held.pdf). Latest edition: [WorldatWork Incentive Pay Practices 2025 (PDF)](https://worldatwork.org/media/CDN/dist/CDN2/documents/pdf/resources/research/Incentive%20Pay%20Practices%202025.pdf) (tables not extracted).
- Weighting: at the median in 2024, financial metrics made up 90% of the annual bonus plan for large US public companies, up from 85% in 2023 (Compensation Advisory Partners data). Compensation committees approve threshold, target and maximum goals and payouts for each metric. — [Harvard Law School Forum on Corporate Governance, "Annual Incentive Plan Design and Trends" (Oct 2025)](https://corpgov.law.harvard.edu/2025/10/14/annual-incentive-plan-design-and-trends/); [HLS Forum, "Annual Incentive Plans – Payouts and Performance Alignment" (Apr 2024)](https://corpgov.law.harvard.edu/2024/04/17/annual-incentive-plans-payouts-and-performance-alignment/)
- Threshold as a gate: WorldatWork defines the threshold trigger as the minimum performance result for pool funding. — [WorldatWork Incentive Pay 2026 Questionnaire (PDF)](https://worldatwork.org/media/CDN/dist/CDN2/documents/pdf/resources/research/Incentive%20Pay%202026%20Questionnaire.pdf)
- McKinsey (survey of 1,761 executives, 2017, published 2018):
  - 54% of respondents at companies that meaningfully differentiate compensation rate their performance-management system effective, versus 16% at companies that don't.
  - Where the system is perceived as fair, 60% report it effective, versus 7% where it isn't.
  - Where all three practices are in place (manager coaching, goals linked to business priorities, differentiated compensation), 84% report an effective system.
  — [McKinsey, "Harnessing the power of performance management"](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/harnessing-the-power-of-performance-management); [McKinsey Quarterly, "The fairness factor in performance management"](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/the-fairness-factor-in-performance-management)
- McKinsey 2024 employee survey: employees were more motivated and saw performance management as fairer when they were involved in the process and goals were updated during the year. — [McKinsey, "What employees say matters most to motivate performance"](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/what-employees-say-matters-most-to-motivate-performance)
- OKRs vs compensation (Doerr): quarterly OKRs at Google-style adopters are "not used for bonuses. They're not used for promotions. They're used … to get collective commitment around goals that really matter." Summaries of the book's chapter on OKRs and bonuses say keeping them separate encourages risk-taking and prevents sandbagging. — [ICE "Inside the ICE House" conversation with John Doerr (transcript)](https://ice.com/insights/conversations/inside-the-ice-house/measure-what-matters-a-conversation-with-john-doerr); [Graham Mann notes](https://grahammann.net/book-notes/measure-what-matters-by-john-doerr)
  - Nuance: a getAbstract review says Doerr holds that OKRs work best alongside sound rewards and feedback (CFRs), but that compensation should be discussed separately. — [getAbstract journal](https://journal.getabstract.com/?p=56513)
- Beyond Budgeting: reward "shared success against competition, not against fixed performance contracts". This favours team and company-level, relative metrics over individual fixed targets. — [BCG](https://bcg.com/publications/2021/the-future-is-beyond-budgeting)
- Kerr (1975; reprinted *Academy of Management Executive* 1995), "On the Folly of Rewarding A, While Hoping for B": reward systems often pay for behaviour other than what the organization wants. Classic example: universities reward research while hoping professors teach well. — [Kerr 1995 reprint (PDF)](https://appstate.edu/~steelekm/classes/psy5150/Documents/Kerr1975-95.pdf)
- Surrogation is amplified by incentives but does not depend on them entirely (Tayler's research). — [Roland Berger, "Making your numbers"](https://www.rolandberger.com/en/insights/publications/thinkact-magazine/making-your-numbers)

### Inferences
- Design checklist synthesized from the sources (my synthesis):
  - 3–5 bonus metrics per person.
  - Company or business-unit financial gate (threshold) before individual or team modifiers pay out.
  - Threshold/target/max bands, but wide and smooth to limit Jensen's kink effects.
  - Weight toward team or BU outcomes for managers with P&L ownership.
  - Pair every rewarded volume metric with a quality or guardrail metric.
  - Keep OKRs and aspirational stretch targets out of the formula.
  - Allow holistic or discretionary adjustment (the Beyond Budgeting principle) with transparent rationale, which feeds the perceived-fairness effect McKinsey found.
- Tension to flag in the report: Jensen favours one measure and no scorecard, while practice and Kaplan/Norton-style thinking favour a few balanced measures. Paired or guardrail metrics are a compromise.

### Gaps
- No HBR or academic meta-analysis with effect sizes on bonus–KPI linkage was retrieved, e.g., Bonner & Sprinkle 2002 on monetary incentives, or Jenkins et al. 1998 meta-analysis. Mention only as "further reading" unless verified.
- No source was found giving a standard individual/team/company weighting split for mid-level managers.

## 4. Goodhart's / Campbell's law, surrogation, Wells Fargo and other gaming cases, counter-metrics

### Takeaway
When a metric becomes a target, people optimize the number rather than the underlying goal (Goodhart, Campbell). Managers also come to treat the metric as the strategy itself (surrogation, Harris & Tayler 2019). Wells Fargo's cross-sell quotas are the canonical case. Antidotes include paired or counter-metrics (Grove), multiple yardsticks, and involving implementers in strategy formulation.

### Cited Findings
- Goodhart's law: commonly stated as "when a measure becomes a target, it ceases to be a good measure". That phrasing is Marilyn Strathern's 1997 paraphrase; Charles Goodhart's original idea dates to 1975, about monetary policy. — [Wikipedia, Goodhart's law](https://www.wikipedia.org/wiki/Goodhart%27s_law)
- Campbell's law (Donald T. Campbell, formulations from ~1969–1976): the more a quantitative social indicator is used for social decision-making, the more it is subject to corruption pressures and the more it distorts the processes it monitors. Campbell's version arguably predates Goodhart's. — [Wikipedia, Campbell's law](https://www.wikipedia.org/wiki/Campbell%27s_law); [Manheim & Garrabrant, "Categorizing Variants of Goodhart's Law" (arXiv 1803.04585)](https://arxiv.org/html/1803.04585)
- Surrogation: Michael Harris & Bill Tayler, "Don't Let Metrics Undermine Your Business", *HBR* Sept–Oct 2019 (vol. 97, no. 5, pp. 62–69).
  - Argument: performance systems are full of metrics that are flawed proxies, and managers come to treat the proxy as the strategy.
  - Case: Wells Fargo, where the cross-selling metric replaced the long-term customer-relationship strategy.
  - Remedies: involve the people who implement the strategy in formulating it; loosen the link between metrics and incentives; use multiple yardsticks. Intermountain Healthcare is cited as a positive example.
  — [HBR Store listing](https://store.hbr.org/product/don-t-let-metrics-undermine-your-business/R1905C); [Wikipedia, Surrogation](https://wikipedia.com/wiki/Surrogation); [NC State ERM summary](https://erm.ncsu.edu/resource-center/preventing-metrics-from-replacing-your-strategy/); [NZ Herald reprint](https://nzherald.co.nz/business/harvard-business-review-dont-let-metrics-undermine-your-business/CAZDM2RW7VDLEB5QTKCAM53DII)
- Counter-view: Michael Schrage (MIT IDE) defends metrics-based leadership. He argues that surrogation calls for better KPIs and stronger measurement leadership, not fewer metrics. — [MIT SMR, "Don't Let Metric Critics Undermine Your Business"](https://sloanreview.mit.edu/article/dont-let-metric-critics-undermine-your-business); [MIT IDE](https://ide.mit.edu/insights/michael-schrage-defends-metrics-based-leadership/)
- Wells Fargo, 2016:
  - Wells Fargo agreed to $185M in penalties with the CFPB ($100M, then the largest CFPB penalty), the OCC ($35M) and the Los Angeles City Attorney ($50M), plus customer refunds.
  - Per the CFPB, employees opened roughly 1.5 million deposit accounts and applied for about 565,000 credit cards that may not have been authorized, based on the bank's own estimates.
  - This let employees earn extra compensation and meet sales goals.
  — [Wells Fargo 8-K exhibit, SEC (Q3 2016)](https://www.sec.gov/Archives/edgar/data/0000072971/000007297116001300/wfc3qer10-14x2016exx991.htm); [NPR, 8 Sep 2016](https://www.npr.org/2016/09/08/493157959/wells-fargo-ordered-to-pay-185-million-fine-over-unauthorized-accounts); [Fortune, 8 Sep 2016](https://fortune.com/2016/09/08/wells-fargo-credit-card/); [Goodwin, "CFPB imposes record fine"](https://www.goodwinlaw.com/en/insights/blogs/2017/03/cfpb-imposes-record-fine-on-national-bank)
- Wells Fargo, 2020:
  - $3B to resolve DOJ criminal and civil and SEC investigations, covering conduct 2002–2016. The DOJ deferred prosecution agreement ran three years, and the total included a $500M SEC civil penalty.
  - Employees were pressured by unrealistic sales quotas.
  - The bank said it eliminated product sales goals.
  — [US DOJ press release, Feb 2020](https://www.justice.gov/archives/opa/pr/wells-fargo-agrees-pay-3-billion-resolve-criminal-and-civil-investigations-sales-practices); [PBS NewsHour](https://www.pbs.org/newshour/economy/wells-fargo-to-pay-3-billion-to-resolve-disputes-over-unauthorized-accounts); [Fortune, 21 Feb 2020](https://fortune.com/2020/02/21/wells-fargo-settlements-fraud/)
- Paired indicators (Andy Grove, *High Output Management*): pair indicators to measure "both effect and counter-effect". Grove's example is pairing the number of vouchers processed with the number of errors found by auditing or by suppliers. Doerr carries this into OKRs as paired key results (quantity plus quality). — [Graham Mann notes on *Measure What Matters*](https://grahammann.net/book-notes/measure-what-matters-by-john-doerr); [getAbstract](https://journal.getabstract.com/?p=56513)
- Kerr's "folly" provides the incentive-design framing for all of the above. — [Kerr reprint PDF](https://appstate.edu/~steelekm/classes/psy5150/Documents/Kerr1975-95.pdf)

### Inferences
- In a KPI tree, each node that feeds pay should carry a guardrail. Examples (illustrative, not from a source):
  - Revenue growth paired with gross margin or return rate.
  - New accounts paired with active or used accounts and complaints. This is exactly the pairing Wells Fargo lacked.
  - Cost reduction paired with service level or NPS.
  - Speed paired with error or defect rate.
- Surrogation can happen without bonuses, so even "information-only" KPI trees need periodic "is this still the right proxy?" reviews. This matches Amazon's practice of revising input metrics.

### Gaps
- Wells Fargo's dismissal of roughly 5,300 employees (widely reported in Sept 2016) was not confirmed by the sources retrieved here. Verify, e.g., via the CFPB consent order or 2016 news, before citing.
- Other gaming cases were not researched in this session and should be verified before use. Candidates: the VA wait-time scandal (2014), Atlanta public-schools test cheating (Campbell's law classic), Sears Auto Centers (1992), and UK NHS 4-hour A&E target gaming.

## 5. Data governance for KPIs (definitions, single source of truth, metric owners vs data owners)

### Takeaway
The searches returned little authoritative material on this point. The available evidence is indirect: KPI-alignment and strategy-alignment surveys (Section 6) and Amazon's practice of fixed metric definitions and named metric owners.

### Cited Findings
- WBR practice: each metric has an owner who explains variances, and the deck keeps identical metrics and format every week, which implies stable definitions. — [Holistics](https://www.holistics.io/blog/how-amazon-measures); [Sentra](https://www.sentra.app/articles/weekly-business-review) (secondary)
- MIT SMR/BCG (2024): companies using AI to revise their KPIs were 4.3 times more likely to report improved alignment between functions. This bears on shared and consistent KPI definitions across functions. — [MIT SMR/BCG, "The Future of Strategic Measurement: Enhancing KPIs With AI"](https://sloanreview.mit.edu/?p=111175)

### Inferences
- Recommended governance elements (practitioner consensus, not sourced here):
  - A metric dictionary with definition, formula, grain, source table, refresh cadence, owner and guardrail pair.
  - One certified source per metric (a semantic layer).
  - Separate roles: a business metric owner accountable for the number, and a data owner or steward accountable for data quality and lineage.
  - Change control for definitions, so year-over-year comparisons stay valid.

### Gaps
- No authoritative source was retrieved, e.g., DAMA-DMBOK on data owner vs steward roles, Gartner on metric stores, or dbt/semantic-layer documentation. The report writer should present this section as practitioner recommendations or source it separately.

## 6. Common failures of KPI and performance-management programs (Gartner, McKinsey, MIT SMR)

### Takeaway
Survey evidence consistently shows that most organizations judge their KPIs and performance-management systems as underperforming. KPIs are often misaligned with strategy, and performance management is often seen as ineffective or unfair. Fairness, goals linked to business priorities, and in-year goal updates are the strongest correlates of effectiveness.

### Cited Findings
- MIT SMR × Google (2018), "Leading With Next-Generation Key Performance Indicators":
  - Only 26% of senior managers strongly agree their KPIs are aligned with strategic objectives.
  - "Most organizations are KPI underachievers" in perceived effect and influence.
  - Sample size conflicts across MIT pages: "more than 3,200" vs "more than 4,700" respondents.
  — [MIT SMR project page](https://sloanreview.mit.edu/projects/leading-with-next-generation-key-performance-indicators); [MIT IDE research brief, Schrage & Kiron, Aug 2018 (PDF)](https://ide.mit.edu/wp-content/uploads/2018/08/2018-08-MITIDE-researchbrief-Schrage-Kiron.pdf); [MIT IDE, "How to Make KPIs Key Again"](https://ide.mit.edu/insights/michael-schrage-how-to-make-key-performance-indicators-key-again/)
- MIT SMR × BCG (2023–2024), "The Future of Strategic Measurement: Enhancing KPIs With AI":
  - Global survey of 3,000+ managers across 25+ industries and 100+ countries.
  - 7 in 10 respondents agree that better KPIs are critical for success.
  - Companies using AI to revise KPIs were 4.3x more likely to see improved cross-functional alignment.
  — [MIT SMR report](https://sloanreview.mit.edu/?p=111175); [MIT Sloan Ideas Made to Matter, "Build better KPIs with AI"](https://mitsloan.mit.edu/ideas-made-to-matter/build-better-kpis-artificial-intelligence); [BCG press release, 13 Feb 2024](https://www.bcg.com/press/13february2024-organizations-using-ai-to-create-kpis-report-kpi-improvement) (page not fetchable from this session)
- Gartner:
  - 2019: less than one-fifth of HR leaders believe performance management achieves its primary objective, yet 81% of HR leaders were changing their PM systems.
  - 2023: only 29% of HR leaders are confident their processes help employees achieve and sustain optimal performance.
  - Survey published April 2026: only 39% of employees say their manager gives clear developmental feedback, and 47% of managers say more is expected of them than a year ago.
  — [Gartner, 19 Nov 2019](https://www.gartner.com/en/newsroom/press-releases/2019-11-19-gartner-says-81--of-hr-leaders-are-changing-their-org); [Gartner, 23 May 2023](https://www.gartner.com/en/newsroom/press-releases/05-23-2023-gartner-hr-survey-reveals-less-than-half-of-employees-are-achieving-optimal-performance); [Gartner, 29 Apr 2026](https://gartner.com/en/newsroom/press-releases/2026-04-29-gartner-hr-survey-finds-47-percent-of-managers-say-they-are-working-harder-than-1-year-ago)
- McKinsey (2018) fairness and effectiveness figures (60% vs 7%; 54% vs 16%; 84% with all three practices): see Section 3. — [McKinsey](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/harnessing-the-power-of-performance-management)
- Unverified secondary figures (do not use without checking originals):
  - Gallup: 2% of Fortune 500 CHROs say their PM system inspires employees to improve.
  - Deloitte 2025: 61% of managers and 72% of workers do not trust their organization's PM process.
  — [SHRM vendor directory article](https://vendordirectory.shrm.org/company/774144/news/3855940/performance-management-adoption-7-barriers-and-fixes)

### Inferences
- Common failure modes, synthesized from all sections:
  1. KPIs not linked to strategy (MIT SMR: 26% strongly aligned).
  2. Too many metrics with no driver logic; scorecard sprawl (Jensen's critique).
  3. Fixed annual targets tied to pay, which leads to sandbagging and gaming (Jensen, Beyond Budgeting).
  4. Volume metrics without guardrails (Wells Fargo, Grove).
  5. Surrogation: proxy replaces strategy (Harris & Tayler).
  6. Perceived unfairness and no in-year goal updates (McKinsey).
  7. Inconsistent definitions and no metric owners (Amazon WBR as counter-model).
  8. Cadence mismatch: monthly or quarterly-only review of lagging outputs instead of weekly review of inputs (WBR).

### Gaps
- The exact title "Leading with KPIs, 2022–2024 with Google" did not match a found report. The MIT SMR–Google KPI work is dated 2018. The 2022–2024 MIT SMR KPI research found was with BCG (AI and KPIs). The report writer should not attribute 2022–2024 KPI research to a Google partnership without verification.
- No Gartner figure specific to KPI or finance-metric programs, as opposed to HR performance management, was found.
