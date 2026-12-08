# Designing a KPI tree / driver tree / value driver tree: structure and decomposition methodology

> Method note: this session could not fetch pages directly. The proxy blocked mckinsey.com, holistics.io, count.co, docs.mixpanel.com and maxhalford.github.io. All findings below come from web-search result extracts of the cited URLs. Several primary sources are paywalled (HBR, the *Valuation* book), and for those the extracts rely on abstracts or secondary summaries. These cases are flagged inline. Before quoting exact wording in the final report, check it against the original.

## 1. Methods for decomposing a top metric: mathematical (DuPont-style) vs causal/hypothesis-based

### Takeaway
There are two kinds of edges, and mature practice uses both in one tree. The first kind is **mathematical ("component") edges**: identities where children multiply or add to the parent (DuPont ROE, ROIC = margin × turnover, Revenue = Users × ARPU). They are exact and MECE by construction, and they support variance attribution. The second kind is **causal/hypothesis ("influence") edges**: the operational levers believed to move a component, such as speed-to-lead driving win rate. They are probabilistic and must be validated with data. The upper levels are usually mathematical, down to the level where formulas stop being controllable. Below that, influence edges link the formula leaves to operational levers.

### Cited Findings
- Levers Labs (Abhi Sivasailam, creator of the open-source SOMA "Standard Operating Metrics & Analytics" framework) builds metric trees "backward," starting with the ultimate output (the North Star) and working down to the most distant input. The firm notes they are more accurately *graphs* than trees, because one input can feed several outputs. — [Levers Labs, "Introducing Metric Trees"](https://www.leverslabs.com/article/introducing-metric-trees); see also [Levers Labs, "Designing Metric Trees"](https://www.leverslabs.com/article/designing-metric-trees)
- Sivasailam's definition, as quoted in secondary sources: a metric tree is "an analytical model that takes metrics and their weighted relationships to represent the flow of inputs into a business and how they are transformed into outputs" (Fox & Sivasailam, Levers Labs, 2024). — [Levers Labs](https://www.leverslabs.com/article/introducing-metric-trees) (quoted via [Mixpanel blog](https://mixpanel.com/blog/metric-tree/))
- **Component relationships** are "constant": they are exact "by construction, as a formula, and by definition", for example leads × win rate = new customers. **Influence relationships** are how metric trees "account for the dynamism and uncertainty of a living business". Levers Labs attaches a *confidence* measure to them, meaning how sure one is that changing an input will change the output. — [Count.co, "An Introduction to Metric Trees"](https://count.co/blog/intro-to-metric-trees); [Levers Labs](https://www.leverslabs.com/article/introducing-metric-trees)
- Sivasailam's metric-tree idea was inspired by the **DuPont tree**, which breaks ROE into its component parts. — [Count.co](https://count.co/blog/intro-to-metric-trees)
- Mixpanel's productised metric tree uses the same two edge types. **Component (formula)** edges, where the parent is computed from its children (Revenue = Users × ARPU; leads × win rate = new customers). **Influence** edges link metrics that are positively correlated "but don't have the same quantifiable connection" (e.g. speed-to-lead → win rate). Mixpanel displays the Pearson correlation coefficient on each edge and warns that correlation does not imply causation. — [Mixpanel docs: Metric Tree](https://docs.mixpanel.com/docs/metric_tree); [Mixpanel blog: KPI trees 101](https://mixpanel.com/blog/kpi-trees/)
- Mixpanel describes its AI-generated trees as a "starting hypothesis, not a data-validated model". — [Mixpanel blog: AI-generated metric trees](https://mixpanel.com/blog/ai-generated-metric-trees-beta/)
- In KPI-tree practice, MECE is usually tested arithmetically: "every child node sums or multiplies to exactly equal its parent, and no metric is counted twice." In a driver tree, "if you account for every term in the equation, you've covered everything without overlap." — [KPI Tree guide: Metric decomposition](https://kpitree.co/guides/core-concepts/metric-decomposition) (vendor guide)
- Classic financial decomposition from Koller/Goedhart/Wessels (*Valuation*, McKinsey):
  - Value = NOPLAT(t+1) × (1 − g/ROIC) / (WACC − g). This is the "key value driver formula": value depends on growth and ROIC relative to WACC.
  - Pretax ROIC = operating margin × capital turnover (revenues / invested capital).
  - Higher-ROIC companies usually gain more from growth. Lower-ROIC companies gain more from improving ROIC.
  - Sources: [Valuation (Koller et al.) PDF extract, academia.edu](https://www.academia.edu/42955951/VALUATION_Koller); [Varsity Tutors: Value Drivers](https://www.varsitytutors.com/learner/subjects/corporate-finance/lessons/value-drivers) (secondary)
- Classic causal decomposition: the Kaplan & Norton strategy map shows cause-and-effect links across the four BSC perspectives, from learning & growth to internal process to customer to financial. — [HBR, Kaplan & Norton, "Having Trouble with Your Strategy? Then Map It" (Sep–Oct 2000)](https://hbr.org/2000/09/having-trouble-with-your-strategy-then-map-it) (abstract/secondary)
- Deloitte's Enterprise Value Map can be traversed both ways. Top-down: start at shareholder value and ask how each driver could improve. Bottom-up: start at an action and ask "why" until it reaches value. — [mgmt-os glossary: Enterprise Value Map](https://mgmt-os.ai/glossary/enterprise-value-map) (secondary)

### Inferences
- A practical rule follows from these sources. Use **mathematical decomposition for the financial spine**: EBITDA/net profit → revenue − costs; revenue → volume × price, or customers × frequency × basket; costs → unit cost × volume plus fixed costs. This makes the tree reconcilable with the P&L and allows exact variance attribution. Switch to **causal/influence edges** once the formula nodes are no longer directly actionable, for example "conversion rate ← page speed, stock availability, reply time". Influence edges should carry an explicit confidence or correlation and be re-validated.
- Multiplicative edges (price × volume, margin × turnover) need care in variance attribution, because interaction or mix effects appear. Additive edges (sum of segments, cost lines) are easiest to own and roll up.

### Gaps
- I could not access the full text of the *Valuation* book's ROIC-tree exhibits or the McKinsey article "Selecting P&L-linked KPIs for industrial transformations" (the domain was blocked). The search extract says that article argues for anchoring KPIs in an ROIC driver tree to avoid KPI proliferation with weak P&L linkage, and that building the tree "remains a human-led task". Verify before quoting. — [McKinsey](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/selecting-p-and-l-linked-kpis-for-industrial-transformations)
- I found no primary BCG, Bain, PwC or KPMG methodology on value driver trees. Only Deloitte's EVM (secondary summaries) and McKinsey material surfaced.

## 2. Consulting value-driver-tree methodologies (McKinsey, Deloitte, others)

### Takeaway
McKinsey's value-based management (VBM) is the canonical source. Its main points:
- Value drivers sit at three levels: generic (margin and invested capital), business-unit, and grass-roots operational.
- Drivers must be decomposed down to the decision variables that line managers directly control. In one case that took about five levels.
- Drivers must be reviewed regularly.
- They should be complemented with "health" metrics on short-, medium- and long-term horizons.

Deloitte's Enterprise Value Map is a one-page version of the same idea. It has four top drivers (revenue growth, operating margin, asset efficiency, expectations) with levers under each.

### Cited Findings
- McKinsey VBM (Koller, McKinsey Quarterly 1994): VBM is "an approach to management that aligns a company's overall aspirations, analytical techniques, and management processes to focus management decision making on the key drivers of value." — [McKinsey, "What is value-based management?" (PDF)](https://www.mckinsey.com/~/media/McKinsey/Business%20Functions/Strategy%20and%20Corporate%20Finance/Our%20Insights/What%20is%20value%20based%20management/What%20is%20value%20based%20management.pdf)
- The same article says value drivers are useful at three levels, the first being "generic", where operating margins and invested capital are combined into ROIC. The extract cuts off, but secondary summaries name the other two as business-unit and grass-roots/operational. The article also says value drivers "must be defined at a level of detail consistent with the decision variables that are directly under the control of line management". In one example it took **five levels of detail** to reach useful operational value drivers. And "key value drivers are not static; they must be regularly reviewed." — [McKinsey 1994 PDF](https://www.mckinsey.com/~/media/McKinsey/Business%20Functions/Strategy%20and%20Corporate%20Finance/Our%20Insights/What%20is%20value%20based%20management/What%20is%20value%20based%20management.pdf); [Umbrex summary of McKinsey VBM](https://umbrex.com/resources/frameworks/organization-frameworks/mckinsey-value-based-management-framework/)
- McKinsey (Dobbs & Koller, "Measuring long-term performance", 2005) argues that performance metrics should be complemented with **health metrics**:
  - Short-term performance metrics show how recent results were achieved, which indicates likely performance over the next one to three years (longer for long-cycle industries such as pharma).
  - Medium-term health metrics look forward one to five years: can the company maintain and improve growth and ROIC? These "vary widely by industry".
  - Long-term strategic health is the ability to sustain current operations and find new areas of growth.
  - Source: [McKinsey, "Measuring long-term performance"](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/measuring-long-term-performance)
- McKinsey's operations practice ties the operational levers of an ROIC tree to external spend (materials and other inputs), labor and assets. The firm says ROIC is too high-level to guide day-to-day decisions, but the ROIC tree translates it into actionable operational levers. — [McKinsey, "Productivity at the core: How COOs deliver strategy"](https://mckinsey.com/capabilities/operations/our-insights/productivity-at-the-core-how-coos-deliver-strategy) (search extract)
- Deloitte Enterprise Value Map (early 2000s) has four value drivers: revenue growth, operating margin, asset efficiency (PP&E, inventory, receivables/payables) and expectations (market perception of future performance). Each driver breaks into improvement levers on a one-page map. Deloitte later extended it into a Sustainable Value Map, which treats stakeholder dependencies such as water, climate and license to operate as inputs. — [mgmt-os glossary](https://mgmt-os.ai/glossary/enterprise-value-map); [Deloitte EVM copy, studylib](https://studylib.net/doc/26081182/enterprise-value-map-2-0) (secondary copies, not Deloitte's site)

### Inferences
- The consulting canon gives a reusable skeleton for a P&L/EBITDA tree. Value or economic profit (EVA = (ROIC − WACC) × IC) sits at the top. Below it are growth and ROIC. Below ROIC are margin (revenue and cost lines) and capital turnover (working capital, fixed assets). Below those are operational drivers per function. EBITDA-focused businesses can simply drop the capital branch, or keep it as a separate "cash" branch.
- The "five levels" example together with the "under the control of line management" stopping rule are the most authoritative answers on depth (see section 3).

### Gaps
- No primary BCG, Bain, PwC or KPMG documents on driver-tree construction were found within the tool budget. Do not attribute specific methods to them without further research.
- The ROIC-tree exhibits from the *Valuation* book (7th/8th ed.) were not directly accessible.

## 3. Structure rules: levels, metrics per level, MECE, where to stop

### Takeaway
There is no formal standard. Practitioner convention and the McKinsey VBM guidance converge on these points:
- About **3–5 levels** (McKinsey cites up to 5 to reach operational drivers).
- **2–5 children per node**, with roughly 3–5 inputs under a North Star (Amplitude).
- **Arithmetic MECE** on the formula layer.
- **Stop when a leaf is controllable by a single owner** within a short horizon, such as a quarter. Line-management control is McKinsey's criterion.

### Cited Findings
- McKinsey VBM: drivers must reach "the decision variables that are directly under the control of line management". It took five levels in their example. — [McKinsey 1994 PDF](https://www.mckinsey.com/~/media/McKinsey/Business%20Functions/Strategy%20and%20Corporate%20Finance/Our%20Insights/What%20is%20value%20based%20management/What%20is%20value%20based%20management.pdf)
- Practitioner guides: "most effective KPI trees have three to five levels". Stop decomposing "when each leaf metric can be owned and influenced by one person or team within a quarter". Going too deep produces "dozens of leaf nodes that no one monitors and no one owns". — [KPI Tree: How to build a metric tree](https://kpitree.co/guides/getting-started/how-to-build-a-metric-tree); [KPI Tree: Metric decomposition](https://kpitree.co/guides/core-concepts/metric-decomposition) (vendor)
- One owner per node, "not a team, not a department. A person". "If you cannot assign an owner, the metric is either too broad or irrelevant." A decomposition ending in metrics the organisation cannot influence is "academically interesting but operationally useless." — [KPI Tree guides](https://kpitree.co/guides/getting-started/how-to-build-a-metric-tree) (vendor; consistent with McKinsey's controllability criterion)
- Manufacturing quality KPI trees in IATF 16949/AS9100 environments typically run to four levels, from boardroom metrics to shop-floor parameters. — [IAEC: Building Quality KPI Trees](https://iaec.online/quality-kpi-tree-metrics-shop-floor/)
- Amplitude North Star Playbook: choose **3–5 input metrics** that together drive the North Star and that teams can influence. — [Amplitude, The North Star Playbook (PDF)](https://info.amplitude.com/rs/138-CDN-550/images/Amplitude-The-North-Star-Playbook.pdf?trk=public_post_comment-text); [Amplitude North Star how-to guide 2024 (PDF)](https://info.amplitude.com/rs/138-CDN-550/images/North-Star_how-to-Guide_2024.pdf)
- Driver-based planning guides recommend 2–3 drivers per plan line that "genuinely explain most of the movement". Several guides cite 15–25 key drivers explaining 80%+ of outcomes, or fewer than 30 drivers in total for a "world-class" model, and warn that "if you create 200 drivers, nobody will maintain them". These numbers are vendor/practitioner rules of thumb, and one source admits the proper number "is not widely accepted". — [CFO Shortlist: Driver-based planning](https://www.cfoshortlist.com/reports/driver-based-planning); [Planful: What is driver-based planning](https://planful.com/blog/what-is-driver-based-planning/); [Aurora Training Advantage: best practices](https://auroratrainingadvantage.com/finance/fp-and-a/driver-based-planning-operational-metrics/driver-based-planning-best-practices/)
- The Kaplan & Norton scorecard has four perspectives. Practitioner guidance is 1–2 measures per strategic objective. — [Umbrex: Balanced Scorecard](https://umbrex.com/resources/frameworks/organization-frameworks/balanced-scorecard-kaplan-norton/) (secondary; not a Kaplan-Norton figure)

### Inferences
- A defensible design rule for the report:
  - L0: one top metric (EBITDA, net profit or economic profit).
  - L1–L2: financial identity layer (revenue / variable costs / fixed costs; volume × price; channel or segment sums). This layer must reconcile to the P&L.
  - L3–L4: operational drivers with named owners, tied to formula leaves by influence edges.
  - Stop when the leaf is a metric that one owner can move within one planning period and that is measured at least monthly.
- Width matters as much as depth. 2–5 children per node keeps the tree readable. Total "managed" leaves should stay within a few dozen, in line with the FP&A rule of under 30 drivers.

### Gaps
- No academic or official standard fixes the number of levels or children per node. All counts are conventions.
- I could not verify the often-repeated claim that Kaplan & Norton recommended "20–25 measures" per scorecard.

## 4. Input vs output metrics, leading vs lagging, North Star frameworks, product metric trees

### Takeaway
Amazon's principle (Working Backwards; Bezos's 2009 letter) is to manage **controllable input metrics**, because output metrics (revenue, FCF) show results but give no guidance. Good input metrics are found by iteration: the Amazon "selection" metric evolved from count of detail pages, to page views, to in-stock views, to "Fast Track In Stock". Kaplan & Norton call the same split performance drivers (leading) vs outcome measures (lagging) and insist on both. Product frameworks put a North Star (value delivered) on top of 3–5 inputs. A recommended pattern is to build a second tree for the business KPI (value captured) and look for where the two overlap.

### Cited Findings
- *Working Backwards* (Colin Bryar & Bill Carr, 2021):
  - Controllable input metrics are activities a team directly influences, and they drive output metrics such as share price or free cash flow.
  - "Output Metrics Show Results. Input Metrics Provide Guidance."
  - A leading indicator is only worth tracking if it is also controllable.
  - Finding the right inputs requires repeated trial and error.
  - Sources: [Holistics, "Obsess over controllable input metrics"](https://holistics.io/blog/obsess-over-controllable-input-metrics); [Holistics, "How Amazon measures itself"](https://www.holistics.io/blog/how-amazon-measures); [Goodreads highlights](https://www.goodreads.com/work/quotes/81650661-working-backwards-insights-stories-and-secrets-from-inside-amazon?page=6) (secondary; verify wording in the book)
- Amazon "selection" example:
  - The input metric started as the number of product detail pages.
  - It became detail page *views*, because pages nobody sees aren't valuable.
  - Then views of *in-stock* products.
  - Finally, the % of detail page views where the product was in stock and ready for fast (2-day) shipping, called "Fast Track In Stock", with a 95% target.
  - Sources: [Yevgeniy Brikman review](https://www.ybrikman.com/blog/2023/03/15/working-backwards/); [Evan's Notes](https://evansamek.substack.com/p/working-backwards-by-colin-bryar); [Medium summary](https://medium.com/@SoyakaAI/working-backwards-516d257c2343) (secondary)
- Amazon's Weekly Business Review (WBR) is a metrics deck reviewed weekly. It shows trailing 6-week and trailing 12-month trends side by side. — [Medium summary](https://medium.com/@SoyakaAI/working-backwards-516d257c2343); [Rollstack WBR template](https://www.rollstack.com/templates/weekly-business-review-template) (secondary)
- In his 2009 shareholder letter, Bezos says focusing on controllable inputs is the most effective way to maximise financial outputs over time. One secondary source says the letter mentions 452 detailed goals for 2010, each with an owner, deliverables and a completion date. — [Athenarium: Annual letters from Bezos](https://athenarium.com/?p=1131); [Quartr: Bezos shareholder letters](https://quartr.com/insights/business-philosophy/collection-jeff-bezos-shareholder-letters) (verify against Amazon IR)
- Kaplan & Norton:
  - "An effective balanced scorecard needs a combination of both performance drivers and outcome measures."
  - "Outcome measures without performance drivers do not communicate how the outcomes are to be achieved". Performance drivers without outcomes may lead to local operational improvement without financial results.
  - Financial measures are retained as lagging indicators and supplemented with lead indicators of future financial performance.
  - Sources: [Kaplan & Norton, "Linking the Balanced Scorecard to Strategy" (PDF)](https://www.strimgroup.com/wp-content/uploads/pdf/KaplanNorton_Linking-the-BSC-to-Strategy.pdf); [Kaplan, HBS working paper 10-074 (2010)](https://www.hbs.edu/ris/Publication%20Files/10-074_0bf3c151-f82b-4592-b885-cdde7f5d97a6.pdf)
- Amplitude North Star Playbook: the North Star measures value delivered to customers. Inputs are chosen with the **breadth / depth / frequency / efficiency** heuristic.
  - Worked example: a grocery delivery service whose North Star is total monthly items received on time.
  - Its inputs: number of customers placing orders (breadth), items per order (depth), orders per customer per month (frequency), % of orders delivered on time (efficiency).
  - Use 3–5 inputs.
  - Sources: [Amplitude North Star Playbook (PDF)](https://info.amplitude.com/rs/138-CDN-550/images/Amplitude-The-North-Star-Playbook.pdf?trk=public_post_comment-text); [Amplitude 2024 guide (PDF)](https://info.amplitude.com/rs/138-CDN-550/images/North-Star_how-to-Guide_2024.pdf)
- Lenny Rachitsky: start from the North Star (revenue, subscriptions or media consumed) and determine the levers that move it. At Airbnb, the North Star was nights booked, with inputs such as guest conversion, number of homes and site visitors. — [Lenny Rachitsky on X](https://x.com/lennysan/status/1257360086613331968?lang=en); [Lenny's Newsletter, "Choosing your North Star metric"](https://www.lennysnewsletter.com/p/choosing-your-north-star-metric/comments)
- Itamar Gilad (as summarised): build two overlapping trees, one for the North Star (value delivered) and one for the top business KPI (value captured). "The overlap between the two trees reveals the highest-leverage metrics." — [Lenny Rachitsky wiki: North Star Metric](https://lennyrachitsky.wiki/articles/north-star-metric) (secondary)
- Sivasailam's framing: the data team's raison d'être is to help the company define, understand, evolve and operationalise its **growth model**. The metric tree is the representation of that growth model. — [Data Council talk slides, "Designing and Building Metric Trees" (Austin 2023)](https://www.datacouncil.ai/hubfs/Data%20Council/slides/austin23/Analytics_5_AbhiSivasailam_Designing%20and%20Building%20Metric%20Trees%20%5BDC%5D.pdf?hsLang=en); [AI Council talk](https://aicouncil.com/talks24/designing-and-building-metric-trees)
- Root-cause analysis is a core use of metric trees: walk down the tree from a moved output to find which input changed. — [Levers Labs, "Root Cause Analysis with Metric Trees"](https://www.leverslabs.com/article/root-cause-analysis-with-metric-trees)

### Inferences
- For a P&L-responsibility tree, "output" nodes (EBITDA, margin, revenue) belong to executives and finance. Each operational owner is judged on 1–3 **controllable input** leaves. This mirrors Amazon's split and Kaplan-Norton's drivers vs outcomes.
- Expect to iterate on input-metric definitions, as Amazon's 4-step "selection" evolution shows. The tree should be versioned and reviewed, which matches McKinsey's point that value drivers are "not static".
- Terminology warning for the report: Reforge's article "Don't let your North Star deceive you" is cited secondhand with reversed input/output labels. Use Amazon's definitions (input = controllable, leading; output = result, lagging).

### Gaps
- I couldn't verify the original Reforge content. The secondary summary's terminology looked inconsistent. — [vccafe summary](https://www.vccafe.com/2022/10/23/why-revenue-shouldnt-be-your-north-star-metric/)
- From memory, Bezos's 2009 letter also says that of the 452 goals, about 360 affect customer experience, and that words like "revenue" and "free cash flow" barely appear. I could not verify this in this session, so do not cite it without checking Amazon IR.

## 5. Balanced Scorecard / strategy maps vs driver trees

### Takeaway
Strategy maps are causal driver trees, organised by four perspectives (learning & growth → internal processes → customer → financial). They capture intangible and non-financial drivers that a pure financial identity tree misses. Driver trees add the arithmetic rigour that strategy maps lack. In practice, use the financial tree as the spine and the strategy-map perspectives as the causal lower layers.

### Cited Findings
- Kaplan & Norton (HBR, Sep–Oct 2000): the strategy map adapts the balanced scorecard into a visual tool. It shows how intangible assets become tangible outcomes across the financial, customer, internal process and learning & growth perspectives. The worked example is Mobil North American Marketing & Refining. — [HBR](https://hbr.org/2000/09/having-trouble-with-your-strategy-then-map-it); [HBR store description](https://store.hbr.org/product/having-trouble-with-your-strategy-then-map-it/R00509)
- In the strategy-map model, nonfinancial indicators (e.g. employee satisfaction, R&D focus) influence financial performance through cause-and-effect relationships. — [ResearchGate entry](https://www.researchgate.net/publication/12186411_Having_Trouble_with_Your_Strategy_Then_Map_It) (secondary)
- The BSC keeps financial measures as lagging outcomes and adds lead indicators that drive future financial performance. — [Kaplan HBS WP 10-074](https://www.hbs.edu/ris/Publication%20Files/10-074_0bf3c151-f82b-4592-b885-cdde7f5d97a6.pdf)

### Inferences
- Mapping between the two:
  - BSC "financial perspective" = top of the driver tree (formula layer).
  - "Customer perspective" = revenue-side drivers (customers, retention, share of wallet, price realisation).
  - "Internal process" = cost, quality and throughput drivers (unit cost, yield, OTIF).
  - "Learning & growth" = capability or health metrics. These correspond to McKinsey's medium- and long-term health metrics.

### Gaps
- Full-text strategy-map methodology (*Strategy Maps*, 2004 book) was not accessed.

## 6. Quantifying sensitivity/elasticity of drivers; driver-based planning

### Takeaway
Rank drivers by the profit impact of a standard shock. A 1% change, or better a realistic range, is applied to each driver one at a time, and the results are shown as a tornado chart. Then cross the ranking with controllability. The canonical benchmark is McKinsey's Marn & Rosiello (HBR 1992). Across 2,463 companies, a 1% price increase at constant volume raised operating profit by 11.1%. That compares with 7.8% for a 1% cut in variable cost, 3.3% for a 1% volume increase and 2.3% for a 1% cut in fixed cost. Driver-based planning operationalises the same tree for budgets and forecasts.

### Cited Findings
- Marn & Rosiello, "Managing Price, Gaining Profit" (HBR, Sep–Oct 1992; McKinsey authors): average economics of 2,463 Compustat companies. A +1% price change with no volume loss gives +11.1% operating profit. A −1% change in variable costs gives +7.8%. A +1% change in volume gives +3.3%. A −1% change in fixed costs gives +2.3%. Caveats: the result assumes no volume loss, and the data dates from 1992. — [Marn & Rosiello PDF (UNC Charlotte copy)](https://pages.charlotte.edu/wp-content/uploads/sites/868/2014/12/ManagingPrice.pdf); [RGM Academy summary](https://rgmacademy.app/blog/why-1-percent-price-beats-5-percent-volume)
- Sensitivity method: vary one driver at a time, hold the others constant and measure the change in the output (profit or EV). Show the results as a tornado chart with bar length = sensitivity and the longest bars on top. This separates inputs that "require managerial attention" from those that "can be ignored". Ranges should be plausible and set by managerial judgment, because comparing ±5% with ±30% ranges misleads. One-way sensitivity misses interactions, so complement it with scenario analysis. — [arXiv, "A Primer on Spreadsheet Analytics"](https://arxiv.org/pdf/0809.3586); [FRAC CFO: Sensitivity analysis in Excel](https://fraccfo.org/2026/10/26/sensitivity-analysis-excel/); [Limelight: sensitivity analysis for FP&A](https://www.golimelight.com/blog/sensitivity-analysis)
- Prioritisation matrix: plot drivers on two axes, sensitivity to value vs management controllability. High/high = "priority focus". High impact, low control = "strategic watch". — [Varsity Tutors: Value Drivers](https://www.varsitytutors.com/learner/subjects/corporate-finance/lessons/value-drivers) (secondary)
- Driver-based planning practices:
  - Back-test proposed drivers against historical data before using them.
  - Operational leaders own their drivers ("Sales owns sales drivers. Ops owns ops drivers").
  - Revisit drivers quarterly.
  - Keep a central repository of driver definitions, calculation methods and data sources.
  - Sources: [CFO Shortlist](https://www.cfoshortlist.com/epm-101/driver-based-planning); [Planful](https://planful.com/blog/what-is-driver-based-planning/); [Finance Alliance: driver-based forecasting](https://www.financealliance.io/driver-based-forecasting-for-fp-a-to-align-strategy-with-reality/) (vendor/practitioner)
- Variance decomposition along a metric tree can use the total derivative, attributing the change in a parent to changes in each child via partial derivatives. — [Max Halford, "Metric tree total derivative"](https://maxhalford.github.io/blog/metric-tree-total-derivative) (blog; content not fetched, title and topic only)

### Inferences
- Elasticity of profit to a driver equals the driver's contribution relative to profit. Price elasticity of profit ≈ Revenue / Operating profit, which is about 1/0.09 ≈ 11 at a ~9% margin. That is why Marn-Rosiello's 11.1% appears; this is my inference from the arithmetic. So thin-margin businesses are much more sensitive to price and variable cost than to volume. The tree should make these leverage ratios visible at each node.
- Practical workflow:
  1. Build the formula tree and populate it with actuals.
  2. Apply ±1% (or realistic ranges) to each leaf and compute the ΔEBITDA.
  3. Rank the results on a tornado chart.
  4. Plot them against controllability and owner.
  5. Select the 10–25 managed drivers.
  6. Use the same tree for driver-based budgeting and monthly variance analysis.

### Gaps
- No Gartner or AFP primary guidance on driver-based planning was found in search results. Only vendor and practitioner sources surfaced.

## 7. Typical structural mistakes

### Takeaway
The recurring failures are:
- KPI proliferation with weak P&L linkage, and too many unmaintained drivers.
- Leaves nobody owns or controls.
- Treating correlations as formulas.
- Double counting or overlaps that break MECE.
- Vanity or proxy metrics that become targets in themselves ("surrogation", e.g. Wells Fargo).
- Freezing the tree instead of reviewing it.

### Cited Findings
- **Surrogation**. Harris & Tayler, "Don't Let Metrics Undermine Your Business" (HBR, Sep–Oct 2019) describe the tendency to focus so narrowly on a metric that the strategy it represents is lost.
  - Wells Fargo tracked cross-selling as a proxy for long-term customer relationships. Employees opened about 3.5 million accounts without customer consent.
  - The article's remedies: involve the people who execute strategy in formulating it, don't tie incentives too tightly to strategy metrics, and use multiple metrics. Wells Fargo now uses at least a dozen customer-focus metrics.
  - The term comes from Choi, Hecht & Tayler, "Lost in Translation".
  - Sources: [HBR](https://hbr.org/2019/09/dont-let-metrics-undermine-your-business); [HBR store](https://store.hbr.org/product/don-t-let-metrics-undermine-your-business/R1905C); [Wikipedia: Surrogation](https://en.wikipedia.org/wiki/Surrogation)
- **KPI proliferation**: McKinsey frames ROIC-tree anchoring as the fix for KPI proliferation with weak P&L and balance-sheet linkage. — [McKinsey, "Selecting P&L-linked KPIs for industrial transformations"](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/selecting-p-and-l-linked-kpis-for-industrial-transformations) (search extract only)
- **Too many drivers**: "if you create 200 drivers, nobody will maintain them". — [CFO Shortlist](https://www.cfoshortlist.com/reports/driver-based-planning)
- **Uncontrollable or unowned leaves**: leads to "dozens of leaf nodes that no one monitors and no one owns". Decomposition into uncontrollable metrics is "operationally useless". — [KPI Tree guide](https://kpitree.co/guides/getting-started/how-to-build-a-metric-tree)
- **Correlation mistaken for causation on influence edges**: Mixpanel explicitly warns of this. — [Mixpanel docs](https://docs.mixpanel.com/docs/metric_tree)
- **Outcome-only scorecards** don't communicate how outcomes are achieved. — [Kaplan & Norton PDF](https://www.strimgroup.com/wp-content/uploads/pdf/KaplanNorton_Linking-the-BSC-to-Strategy.pdf)
- **Static drivers**: "key value drivers are not static; they must be regularly reviewed". — [McKinsey 1994](https://www.mckinsey.com/~/media/McKinsey/Business%20Functions/Strategy%20and%20Corporate%20Finance/Our%20Insights/What%20is%20value%20based%20management/What%20is%20value%20based%20management.pdf)
- **Misusing Marn-Rosiello**: quoting "+1% price → +11% profit" without the no-volume-loss condition is a common mistake. — [RGM Academy](https://rgmacademy.app/blog/why-1-percent-price-beats-5-percent-volume)
- **Vanity inputs**: Amazon's first "selection" metric (number of detail pages) was a vanity count. Pages nobody viewed or could buy from had no value, so the metric was redefined. — [Brikman review](https://www.ybrikman.com/blog/2023/03/15/working-backwards/)

### Inferences
- Non-additive metrics (ratios, percentages, averages, unique counts) cannot be summed across branches. They must be combined through their numerator and denominator, or weighted. Mixing them additively is a frequent source of double counting. This is an inference from the arithmetic-MECE rule; I found no single authoritative citation for it.
- Shared inputs that feed several branches (e.g. traffic feeding both orders and ad revenue) make the structure a graph, as Levers Labs notes. They should be modelled once and referenced, not duplicated, to avoid double counting in attribution.

### Gaps
- I found no primary HBR or MIT SMR source quantifying "too many KPIs" (e.g. an optimal count). Commonly repeated figures could not be verified.
