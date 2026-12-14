# 06 — New segments for talentpay: (1) AI data workforce payouts, (2) Payouts API / embedded mass payouts

Labels: [Ф] fact with a direct source; [К] indirect fact or analog (incl. third-party estimates such as Sacra/Dealroom/FXC); [Р] calculation (formula shown); [Г] hypothesis. "Low-trust" = vendor marketing or plaintiff-side law-firm pages.

Method note (for the writer): research date 2026-12-14. The session's network blocked WebFetch to several hosts (stripe.com, talent.docs.mercor.com, aitrainingjobs.it). Most findings therefore come from search-result summaries of the cited pages, not from reading the full pages. The figures and links are real, but quotes are not verbatim. Re-check the key numbers (dLocal, Payoneer, Stripe pricing) against the primary filings before a client deck.

Client baseline (given): ~400 contractors, ~50 clients, GP ~€1M/yr, so ~€2,500 GP per contractor per year. Target 3–5x GP in 18–24 months, i.e. +€2–4M GP. This note tests +€1–3M from the two new segments.

---

## Q1. AI data workforce: market size, growth, key companies, revenues, workforce and pay

### Takeaway
The AI data / human-feedback market is large and growing fast. Third-party market estimates range from $3.8B (narrow scope) to $18.6B (broad scope) in 2024, with 20–28% CAGR. A handful of vendors (Surge, Scale, Mercor) each have $1–3B in gross revenue, and 60–70% of that is paid out to contractors. The payout pool is therefore several billion USD per year, concentrated in fewer than 10 buyers. Pay has shifted from low-cost generalist microtasks ($15–25/h) to domain experts ($85–105/h average at Mercor).

### Cited Findings
**Market size (third-party estimates, scope varies)**
- [К] Grand View Research, "data labeling solution and services" (broad scope): $18.63B in 2024, rising to $57.63B by 2030, 20.3% CAGR 2025–2030. Asia-Pacific was the largest region in 2024. — [GVR press release](https://www.grandviewresearch.com/press-release/global-data-labeling-solution-services-market)
- [К] Grand View Research, "data collection and labeling" (narrow scope): $3.8B in 2024, rising to $17.1B by 2030, 28.4% CAGR. Interim point of about $6.3B in 2026. — [GVR press release](https://www.grandviewresearch.com/press-release/global-data-collection-labeling-market)
- [К] Technavio, data labeling/annotation *tools*: +$2.69B incremental 2024–2029 at 28% CAGR. — [Technavio](https://www.technavio.com/report/data-labeling-and-annotation-tools-market-industry-analysis)
- Note: these research-house numbers look understated next to vendor revenues. Surge, Scale and Mercor alone exceed the narrow-scope figure (see below). For sizing, a vendor-revenue bottom-up is more reliable than the GVR figures.

**Key companies: revenue, valuation, workforce, pay**
- [Ф] Surge AI: revenue above $1B in 2024, versus about $870M for Scale AI in the same period. Surge is bootstrapped and profitable. It sought up to $1B in its first raise (July 2025, Reuters). — [Reuters via TradingView](https://www.tradingview.com/news/reuters.com%2C2025%3Anewsml_L6N3SX0O9%3A0-scale-ai-s-bigger-rival-surge-ai-seeks-up-to-1-billion-capital-raise-sources-say/); [SiliconANGLE](https://siliconangle.com/2025/07/01/data-labeling-startup-surge-ai-seeking-1b-first-capital-raise-reports-say/)
- [К] Surge AI 2025 revenue is estimated at about $1.4B (Dealroom estimate; the company does not publish accounts). — [Dealroom](https://dealroom.co/charts/surge-ai-deep-dive)
- [Ф] Scale AI: Meta bought a 49% non-voting stake for $14.3–15B (reports vary), valuing Scale at over $29B, in June 2025. CEO Alexandr Wang moved to Meta. — [Axios](https://axios.com/2025/06/13/meta-scale-ai-deal); [Fortune](https://fortune.com/2025/06/13/meta-scale-ai-alexandr-wang-superintelligence-team/)
- [К] After the Meta deal, major labs moved sensitive work away from Scale (AI-generated Sacra summary, low-trust). — [Sacra](https://sacra.com/chat/h/a512e496-06d8-4779-a4a3-4d3ab3a17aab). A related article: [How Meta's $14B deal upended the AI data industry](https://www.aol.com/finance/meta-14-billion-deal-upended-165530501.html)
- [К] Scale AI 2025 revenue: no reliable figure found. Sacra cites "well over $1B in new business signed", which is bookings, not revenue. Sacra's 2024 estimates conflict ($950M on one page, $1.5B on another). — [Sacra Scale AI](https://sacra.com/c/scale-ai)
- [Ф] Mercor: approaching a $450M annualized run-rate in September 2025 (TechCrunch, sources). Raised a $350M Series C at a $10B valuation in October 2025. — [TechCrunch Sep 2025](https://techcrunch.com/2025/09/09/sources-ai-training-startup-mercor-eyes-10b-valuation-on-450m-run-rate/); [TechCrunch Oct 2025](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/)
- [Ф]/[К] Mercor in October 2025: more than 30,000 experts on its roster, earning over $85/h on average. The company said it pays contractors more than $1.5M per day. — [TechCrunch Oct 2025](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/); [AOL/BI: "Mercor pays over $1.5 million a day"](https://www.aol.com/articles/mercor-pays-over-1-5-065444382.html)
- [К] Mercor reached about a $2B gross revenue run-rate by June/July 2026 (Dealroom, citing The Information). Sacra estimates about $760M at end-2025 and about $3B annualized gross at end-October 2026. Contractor payouts are 60–70% of gross revenue. 2026 reports give about 30k contractors at about $105/h on average and more than $2M per day in payouts. All of these are self-reported or estimated and unaudited. — [Dealroom](https://dealroom.co/news/137121-mercor-doubles-to-2b-gross-revenue-run-rate-as-ai-labs-buy-expert-data/); [Sacra Mercor](https://sacra.com/c/mercor/)
- [К] Handshake (a career network) entered AI-training work. Newcomer (June 2025) reported this line could approach a $100M run-rate. — [Newcomer](https://www.newcomer.co/p/scale-ais-alexandr-wang-in-the-drivers)
- [Ф] Toloka (an AI-data spin-out of ex-Yandex/Nebius): a $72M strategic round led by Bezos Expeditions in May 2025, after which Nebius gave up majority voting control. — [Nebius newsroom](https://nebius.com/newsroom/nebius-welcomes-bezos-expeditions-as-lead-investor-in-ai-data-business-toloka); [The Star/Reuters](https://www.thestar.com.my/tech/tech-news/2025/05/07/amazon039s-bezos-leads-new-investment-in-ai-data-company-toloka)
- [Ф] Toloka sanctions exposure: TBIJ/FTM (March 2024) found tasks on Toloka posted for NtechLab and Tevian, both EU-sanctioned in July 2023, including after the invasion of Ukraine. Toloka denied any direct service or payment relationship. — [TBIJ](https://www.thebureauinvestigates.com/stories/2024-03-27/paid-pennies-to-train-tools-of-repression-the-humans-behind-moscows-state-surveillance)

**Pay levels**
- Generalist tier: [Ф] the Outlier (Scale) lawsuit cites a promised $25/h, with alleged effective pay of about $15/h. — [TechCrunch Jan 2025](https://techcrunch.com/2025/01/09/scale-ai-hit-by-its-second-employee-wage-lawsuit-in-less-than-a-month)
- Expert tier: [Ф]/[К] Mercor averages above $85/h (2025) and about $105/h (2026). — sources above

### Inferences
- [Р] Payout pool of the top 3 vendors. Assume 2026 gross revenue of Surge ~$1.4–2B [К], Mercor ~$2–3B [К] and Scale ~$1B+ [Г], about $4.5–6B in total. Assume a contractor share of 60–70% (the Mercor ratio, [К], applied to all three as an analog). Payouts to contractors = $4.5–6B × 0.6–0.7 ≈ **$2.7–4.2B/yr**. Adding the long tail (Turing, Invisible, Toloka, Appen, TELUS Digital, iMerit, Sama, Alignerr, micro1, Prolific, Handshake) [Г] puts the total at plausibly $4–6B/yr in contractor payouts.
- [Р] Mercor cross-check: $1.5M/day × 365 ≈ $550M/yr (October 2025) and $2M/day × 365 ≈ $730M/yr (2026). The 60–70% × $2B run-rate method gives $1.2–1.4B, which suggests the "$2M/day" figure is stale or the run-rate counts other items. Treat payout volumes as ±50%.
- [Г] The market is highly concentrated, with a few buyers each paying tens of thousands of workers. A procurement win is binary and large, and enterprise payout pricing is low (see Q4: Payoneer enterprise ~0.25%).
- [Г] Mix shift to experts (doctors, lawyers, PhDs, senior engineers in the US/EU/India/LatAm) raises the payout per worker ($50–150k/yr for a full-time expert). This favors a per-contractor CoR fee model over a per-transaction microtask model.

### Gaps
- Revenue, workforce and country data for Turing, Invisible Technologies, Appen (FY2024/25 annual report), TELUS Digital (formerly TELUS International; 2025 privatization by TELUS), iMerit, Sama, Labelbox/Alignerr, micro1, Prolific and Snorkel were not collected in this pass (tool-call budget). Appen and TELUS filings are the reliable public sources to add.
- No reliable headcount found for Outlier contributors. Commonly cited figures (e.g. "240k") were not confirmed.
- The OII Online Labour Index and the World Bank "Working Without Borders" (2023) were not fetched. They would give country distribution of online gig workers.
- Worker-country mix for the AI-data vendors is not disclosed. No source found.

---

## Q2. AI data workforce: how contributors are paid, and documented pain points

### Takeaway
The large AI-data vendors pay contributors through mainstream rails and do not use CoR intermediaries for payouts: Outlier uses PayPal, AirTM and ACH; Mercor uses Stripe Connect with Wise as a fallback. The documented pain points are country cut-offs (Remotasks exiting Kenya, Nigeria and Pakistan in 2024), frozen balances (AirTM in Kenya), KYC and bank-detail failures and holding periods (Stripe), and above all misclassification litigation in California. Misclassification is the closest hook for a CoR model, but the Scale case shows that staffing intermediaries get sued as co-defendants.

### Cited Findings
**Payout rails by company**
- [Ф] Outlier (Scale AI) pays weekly via PayPal, AirTM or ACH (ACH is effectively US-only). Its FAQ says it works with contributors in about 50 countries. Third-party reviews say about 61 countries and that Nigeria is excluded. — [Outlier FAQ](https://outlier.ai/faq); [Outlier guide](https://outlier.ai/blog/your-guide-to-working-on-outlier); [Outlier "A better way to pay"](https://outlier.ai/blog/a-better-way-to-pay); [Techpoint Africa](https://techpoint.africa/guide/outlier-ai-review/); [Raenest](https://www.raenest.com/fr/blog/4-outlier-alternatives-for-nigerians-and-how-to-get-paid)
- [К] AirTM markets itself as "the go-to payment method" for AI-training workers: USD wallet with local withdrawal (vendor marketing, low-trust). — [AirTM blog](https://www.airtm.com/en/blog/freelancers/get-paid-for-training-ai)
- [Ф] Mercor: Stripe is the primary payout processor, with Wise as a fallback in some countries. Payouts for the previous week are processed by end of Wednesday (PST); funds arrive in about 2–10 days. Stripe imposes a first-payout holding period that Mercor "cannot override". Wise transfers stall if the recipient doesn't accept the email. Bank-detail rejections take 10–15 business days to resolve. Joint, business or family-member accounts fail Stripe KYC. (Mercor's own docs, read via search snippets; direct fetch was blocked.) — [Mercor talent docs: payouts](https://talent.docs.mercor.com/time-tracking-pay/payouts); [Mercor: accept Wise payments](https://talent.docs.mercor.com/how-to/accept-wise-payments); [Mercor: supported countries](https://talent.docs.mercor.com/policies/supported-countries.md)
- [Ф] Stripe published a case study, "Stripe powers Mercor's expert marketplace", which confirms Stripe Connect as the platform rail. — [Stripe newsroom](https://stripe.com/en-cn/newsroom/news/mercor-and-stripe)

**Country restrictions and frozen funds**
- [Ф] In March 2024 Scale/Remotasks cut portal access for workers in Kenya, Nigeria and Pakistan, and blocked new sign-ups in Thailand, India, Poland and Vietnam (Rest of World, as summarized). Kenyan media reported an abrupt shutdown on about March 8–9, 2024. — [Standard Media (KE)](https://www.standardmedia.co.ke/sports/amp/business/article/2001491398/popular-online-gig-site-remotasks-ceases-kenyan-operations); [Pulse Kenya](https://www.pulselive.co.ke/articles/business/domestic/remotasks-abruptly-ends-operations-in-kenya-leaving-many-without-source-of-income-2024072916310900360); [Citizen Digital](https://citizen.digital/article/users-unable-to-access-popular-online-gig-site-remotasks-amid-reports-of-kenya-closure-n338360)
- [К] A worker-authored account says AirTM froze withdrawals of Remotasks-originated funds from December 2023, citing claims that funds were "improperly obtained". This is a single testimony and medium-trust. — [Data Workers' Inquiry](https://data-workers.org/mophat/)

**Classification litigation (2024–2026)**
- [Ф] McKinney v. Scale AI (S.F. Superior Court, CGC-24-620481, filed December 2024) alleges ABC-test misclassification and pay below the promised $25/h. Rogowicz v. Scale (January 3, 2025) alleges effective pay of about $15/h, below California minimum wage. A third suit (January 2025) concerns the psychological toll of safety work. — [TechCrunch](https://techcrunch.com/2025/01/09/scale-ai-hit-by-its-second-employee-wage-lawsuit-in-less-than-a-month); [TechCrunch 3rd suit](https://techcrunch.com/2025/01/22/scale-ai-is-facing-a-third-worker-lawsuit-in-about-a-month); [The Register](https://www.theregister.com/2025/01/24/scale_ai_outlier_sued_over/)
- [Ф] The US DoL opened an FLSA investigation into Scale (March 2025) and dropped it in May 2025. — [TechCrunch Mar 2025](https://techcrunch.com/2025/03/06/scale-ai-is-being-investigated-by-the-us-department-of-labor); [TechCrunch May 2025](https://techcrunch.com/2025/05/09/the-department-of-labor-just-dropped-its-investigation-into-scale-ai)
- [Ф]/[К] Scale agreed to a **$12.5M** class settlement in McKinney. Defendants include Scale AI, Smart Ecosystem, and **HireArt (the staffing intermediary)**. The class covers California contributors from December 2020, and HireArt-placed workers. Estimated net fund is about $7.54M, with a final approval hearing listed for October 30, 2026 (status not confirmed). — [ClaimDepot](https://www.claimdepot.com/settlements/mckinney-scaleai-settlement); [OpenClassActions](https://openclassactions.com/settlements/employment-law/scale-ai-contributor-misclassification-class-action-settlement.php); [King Siegel (plaintiff-side firm, low-trust)](https://www.kingsiegel.com/blog/scale-ai-misclassification-settlement-california-class-action/)
- [К] Bloomberg Law: at least five AI-trainer misclassification suits are pending in California and one in Texas, naming among others Handshake AI Solutions LLC and Mercor.io Corp. — [Bloomberg Law](https://news.bloomberglaw.com/daily-labor-report/ai-data-trainers-suits-open-new-misclassification-fight-frontier)
- [К] Surge AI has also been accused of misclassifying workers (headline only, details not verified). — [AOL](https://www.aol.com/news/surge-ai-latest-san-francisco-205539828.html)

### Inferences
- [Г] The pain points split into two groups:
  - (a) Payout UX and corridor issues: holds, KYC failures, unsupported countries, frozen wallets. A payout specialist can solve these, but the large vendors have already standardized on Stripe, PayPal, Wise and AirTM, and the issues mainly affect workers, not the buyer.
  - (b) Classification risk (US/California, ABC test). This is the buyer's pain and the one a CoR/EOR could monetize. But the HireArt co-defendant precedent shows that a CoR intermediary takes on, rather than removes, joint liability. A small Hong Kong CoR would have to price in or contractually exclude US-resident workers.
- [Г] Country cut-offs (Remotasks) were driven by fraud and quality concerns, not rail availability. A new payout provider cannot fix those. It can only offer faster offboarding and payout of residual balances.
- [Г] Toloka's sanctions story and the industry's US-lab customer base suggest that **Russia-resident workers are a compliance liability, not an asset**, for AI-data vendors serving OpenAI, Anthropic, Google and Meta. talentpay's main corridor (Russia) is therefore unlikely to be a selling point in this segment, and may be a blocker in vendor due diligence.

### Gaps
- Payout methods for Toloka, Appen (historically Payoneer/PayPal), TELUS AI Community, DataAnnotation, Prolific, Alignerr, micro1, Turing, Invisible and Handshake were not verified from primary pages in this pass (the aggregator page was blocked).
- Mercor's supported-country list (including whether Russia and Belarus are excluded) could not be fetched. It needs a manual check.
- No public evidence found of an AI-data vendor running an RFP for a third-party CoR or payout provider.

---

## Q3. AI data workforce: is there demand for a CoR/payout provider, and at what take rate?

### Takeaway
No direct evidence of procurement demand. The leaders run in-house contractor platforms on Stripe, PayPal, Wise and AirTM, and their scale gives them enterprise pricing (~0.25% benchmark). Demand for an outside CoR is more plausible among (i) mid-size or new AI-data vendors, and (ii) AI labs and enterprises that hire individual domain experts directly, at small volume and outside the US. A credible small-player niche is CoR for expert contractors in non-US jurisdictions, priced per contractor like today's model, not a commodity payout rail.

### Cited Findings
- [Ф] Mercor (≥$2B run-rate) built its own marketplace on Stripe Connect rather than using a CoR. — [Stripe newsroom](https://stripe.com/en-cn/newsroom/news/mercor-and-stripe)
- [Ф] Outlier, the largest generalist pool, uses PayPal, AirTM and ACH directly. — [Outlier FAQ](https://outlier.ai/faq)
- [К] Benchmark take rates for large-enterprise payouts: Payoneer "enterprise payouts" ≈ 0.25% and SMB marketplaces ≈ 0.9% (Q4 2025, FXC Intelligence analysis). — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф] A staffing/CoR-type intermediary (HireArt) was named in the $12.5M Scale settlement. — [ClaimDepot](https://www.claimdepot.com/settlements/mckinney-scaleai-settlement)

### Inferences
- [Г] Two possible wedges:
  - (a) "Expert CoR" for labs, enterprises and mid-tier vendors hiring PhDs or professionals in Eastern Europe, Central Asia, the Caucasus, LatAm and SEA. talentpay's existing per-contractor model (~€2,500 GP/contractor/yr) transfers directly. Experts earn $50–150k/yr, so a 3–5% fee is in line with current economics.
  - (b) Sub-processor payout rail for hard-to-serve countries that Stripe, PayPal or Wise don't cover. The volume is small and compliance-sensitive.
- [Г] Low-probability wedge: displacing Stripe or PayPal at Scale, Surge or Mercor. Their volumes give them 0.25%-type pricing and procurement would require SOC2, US money-transmission coverage or a partner, and OFAC screening. A Hong Kong CoR with a Russia-heavy book would likely fail vendor risk review.
- [Г] Take rates realistically available to talentpay in this segment:
  - CoR for experts: 3–6% of contractor pay, plus 0.5–1.5% FX.
  - Pure payouts for mid-tier vendors: 0.5–1.5% all-in (including FX), plus per-payout fees.
  - These are between Payoneer enterprise (0.25%) and Payoneer SMB marketplaces/B2B (0.9–1.8%).

### Gaps
- No quantitative evidence of how many mid-tier AI-data vendors exist or what they pay their payout providers. Customer discovery calls are needed (e.g. 10 vendors: Alignerr, micro1, Turing, Invisible, Toloka, Prolific, smaller RLHF shops).
- No data on whether AI labs (OpenAI, Anthropic, etc.) contract experts directly in non-US countries and through which EOR/CoR (Deel, Remote, etc.).

---

## Q4. Payouts API / embedded payouts: market, providers, pricing and public take-rate benchmarks

### Takeaway
Mass payouts are a scale business with thin and compressing take rates:
- Payoneer: overall 1.11%; marketplaces ~0.9%; enterprise payouts ~0.25%.
- dLocal: gross profit/TPV 0.88% and falling. Management says payouts are structurally lower take-rate than pay-ins.
- Stripe Connect: $2 per active account per month, plus 0.25% + $0.25 per payout, plus 0.25% cross-border, plus 1–2% FX.

A niche player can only earn above-benchmark rates in corridors where the global rails can't or won't go.

### Cited Findings
**dLocal (public emerging-markets benchmark)**
- [Ф] FY2025: TPV $40.8B (+60% from $25.6B), revenue $1,093.6M (+47%), gross profit $402.8M (+37%), adjusted EBITDA about $278M. Q4 2025 TPV $13.1B (+70%). Results published March 18, 2026. — [dLocal Q4 2025 release](https://dlocal.gcs-web.com/news-releases/news-release-details/dlocal-reports-2025-fourth-quarter-financial-results)
- [Р] dLocal revenue/TPV = 1,093.6 / 40,816 = **2.68%** (FY2025; 2.92% in FY2024, per FXC). Gross profit/TPV = 402.8 / 40,816 ≈ **0.99%** for FY2025. dLocal's own Q4 2025 metric is GP/TPV = **0.88%**, down from 1.09% in Q4 2024. — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-dlocal-earnings-q4-2025); [dLocal release](https://dlocal.gcs-web.com/news-releases/news-release-details/dlocal-reports-2025-fourth-quarter-financial-results)
- [Ф] The dLocal CFO said payouts are "structurally also lower take rate than pay-ins", one cause of margin compression alongside volume discounts to large merchants. — [Q4 2025 earnings call transcript (Insider Monkey)](https://www.insidermonkey.com/blog/dlocal-limited-nasdaqdlo-q4-2025-earnings-call-transcript-1721206/)
- [К] 2026 guidance: TPV +50–60%. Q3 2026 release mentions FX headwinds in Brazil, Mexico and Argentina. — [Morningstar/GlobeNewswire Q3 2026](https://www.morningstar.com/news/globe-newswire/9876853/dlocal-reports-third-quarter-2026-financial-results)

**Payoneer (public mass-payout and marketplace benchmark)**
- [Ф] FY2025: revenue excluding interest +14%. B2B SMB revenue $237M (+28%); B2B is 30% of revenue excluding interest (20% in 2023). Revenue from SMBs selling on marketplaces $469M (+8%). Q4 2025 overall take rate 111 bps. — [Payoneer FY2025 release](https://investor.payoneer.com/news-releases/news-release-details/payoneer-reports-fourth-quarter-and-full-year-2025-financial)
- [К] FXC's Q4 2025 segment take rates: SMB Checkout 3.89%, SMB B2B 1.81%, overall 1.11%, SMB marketplaces ~0.9%, **enterprise payouts ~0.25%**. The earnings call cites a 113 bps SMB take rate against 109 bps in the release table (unreconciled). — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings); [Motley Fool transcript](https://www.fool.com/earnings/call-transcripts/2026/02/26/payoneer-payo-q4-2025-earnings-call-transcript/)

**Stripe Connect (list prices)**
- [Ф] Stripe Connect (US):
  - $2 per active account per month
  - 0.25% + $0.25 per payout (EUR: 0.25% + €0.10; HK: 0.25% + HK$0.25)
  - Cross-border payouts: +0.25%, waived UK↔EEA and within EEA
  - Currency conversion: 1% for US accounts, 2% for non-US
  - Instant payouts: 1%
  - Stripe Global Payouts (separate product): $1.50 per payout plus a percentage
  - — [Stripe Connect pricing](https://stripe.com/connect/pricing); [Stripe cross-border payouts docs](https://docs.stripe.com/docs/connect/cross-border-payouts)
- [Р] Effective Stripe cost on a $1,000 cross-border payout to a non-US contractor: 0.25% + $0.25 + 0.25% + 1–2% FX + $2/month ≈ **1.75–2.75% (about $17.5–27.5)**, or about 3.5% if the $2 monthly fee is spread over a single $1,000 payout. This is the price umbrella a niche provider undercuts or matches with better coverage.

**Other providers (mostly vendor material, low-trust)**
- [К] Tipalti Mass Payments: custom or quote-based pricing; one page cites a platform fee from $99/month plus transaction fees. Trolley: plan-based with extra per-payment fees, no published per-payment rates. — [Tipalti vs Trolley (Tipalti, vendor)](https://tipalti.com/resources/learn/tipalti-vs-trolley/); [Tipalti mass payout](https://tipalti.com/payout-ptr)
- [К] Hyperwallet (PayPal): per a Tipalti comparison table using PayPal Payouts fees, cards 2.99% + fixed, ACH 0.80% capped at $5, and a $3/month dormant-wallet fee after 90 days. Low-trust (competitor-authored and possibly stale). — [Tipalti: Payoneer vs Hyperwallet](https://tipalti.com/resources/learn/payoneer-vs-hyperwallet/); [Wise: Hyperwallet review](https://wise.com/us/blog/hyperwallet-review)

### Inferences
- [Г] The price anchors that will frame any talentpay payouts-API pitch:
  - Large enterprise: ~0.25% (Payoneer enterprise)
  - Marketplace SMB: ~0.9–1.1% (Payoneer)
  - Emerging-market processor gross profit: ~0.9–1.0% of TPV (dLocal), with payouts below pay-ins
  - Stripe all-in for cross-border with FX: ~1.75–2.75%
  - A niche specialist could earn about **0.75–1.5% GP of volume** in hard corridors where Stripe, PayPal and Wise lack coverage. It would get far less (<0.3%) in mainstream corridors.
- [Г] Payouts are a volume business. dLocal needs $40B TPV to make about $400M GP. At talentpay's scale, the payouts-API line only matters if it attracts a few anchor platforms with $10M+ annual payouts each.

### Gaps
- Not covered in this pass: Nium, Rapyd, Thunes, Airwallex, Wise Platform, Routefusion and Payoneer Mass Payouts pricing and revenue. Nium, Rapyd and Thunes are private and disclose little; Wise Platform volumes are in Wise plc annual reports. The Tipalti and Trolley per-payment fees are not public.
- Total mass-payouts market size (TAM) was not sourced. Research-house numbers exist but were not retrieved.

---

## Q5. Payouts API: which platforms need hard-corridor payouts, pain points a niche specialist can solve, and prerequisites

### Takeaway
Hard-corridor payout demand is in platforms whose suppliers live where Stripe, PayPal and Wise are weak:
- freelance and expert marketplaces
- AI-data vendors (mid-tier)
- tutoring
- gaming, esports, UGC and creator platforms
- app and plugin marketplaces
- survey and testing panels

The pains a niche player can solve are coverage, KYC friction, holds, FX cost and stranded balances. The prerequisites are heavy: an API, licensing or a licensed partner (MSB/MTL/EMI/HK MSO), sanctions screening and per-country rails.

### Cited Findings
- [Ф] The specific frictions documented in Mercor's Stripe/Wise stack are first-payout holds, Wise acceptance stalls, KYC rejection of joint or business accounts, and 10–15-day bank-rejection loops. — [Mercor talent docs](https://talent.docs.mercor.com/time-tracking-pay/payouts)
- [Ф] Outlier's country coverage is limited (~50–61 countries) and excludes Nigeria, despite large worker supply there. — [Outlier FAQ](https://outlier.ai/faq); [Raenest](https://www.raenest.com/fr/blog/4-outlier-alternatives-for-nigerians-and-how-to-get-paid)
- [Ф] Wallet-intermediary freeze risk: AirTM froze Remotasks-originated withdrawals in Kenya (single testimony). — [Data Workers' Inquiry](https://data-workers.org/mophat/)
- [К] Payoneer's highest-growth segments are B2B (+28%) and Checkout, and its marketplace payouts grow only +8%. The incumbent is moving away from pure marketplace payouts, toward higher-margin products. — [Payoneer FY2025](https://investor.payoneer.com/news-releases/news-release-details/payoneer-reports-fourth-quarter-and-full-year-2025-financial)

### Inferences
- [Г] Platform types and fit for talentpay. High fit means a corridor the client already serves (Russia/CIS) and per-payee amounts of $500+/month:
  - B2B freelance/dev marketplaces with CIS/Caucasus/Central Asia talent: **high fit**, the closest to the current business.
  - Tutoring and language platforms with CIS tutors: medium.
  - Gaming, esports and modding/UGC platforms paying CIS creators: medium. Volume is meaningful, but chargebacks, fraud and sanctions-screening intensity are high.
  - Survey and testing panels: low. Payouts are micro-sized and fees eat the value.
  - Ride-hailing and app stores: low. They run local entities and domestic rails.
- [Г] Prerequisites for a credible payouts API (approximate order):
  1. Documented REST API, webhooks, sandbox, idempotency and reconciliation reports.
  2. KYC/KYB with sanctions/OFAC/EU/UK screening and travel-rule compliance for crypto.
  3. Licensing: Hong Kong MSO licence (Customs & Excise) for money-service operations from Hong Kong, or operating as an agent of a licensed partner (EMI or MTL in the US/EU/UK). Many platforms require the counterparty to be licensed or to use a licensed sponsor.
  4. Local payout rails per corridor, plus bank and PSP redundancy.
  5. SOC2 / ISO 27001 for enterprise buyers.
  6. Pre-funding and treasury.

  Given 50 clients and Russia exposure, items 2, 3 and 5 are the critical path. Expect 9–18 months and meaningful compliance cost.
- [Г] Strategic tension: the Russia corridor is defensible because global players avoid it. That same reason makes Western platforms' compliance teams reluctant to contract a Russia-heavy payout provider. The likely addressable buyers are platforms headquartered outside the US/EU (Hong Kong, Singapore, UAE, Turkey, Central Asia, Israel) or Western platforms paying non-sanctioned CIS countries (Kazakhstan, Uzbekistan, Armenia, Georgia, Kyrgyzstan, Serbia).

### Gaps
- No primary source in this pass on which global rails exclude Russia (e.g. PayPal's 2022 suspension in Russia, Wise's RUB restrictions, Stripe and Payoneer Russia policies). These are widely known but must be cited from provider notices before inclusion.
- No data on the number of mid-size platforms needing CIS payouts. A lead-list exercise is needed.
- Hong Kong MSO licensing requirements and timelines were not researched in this pass.

---

## Q6. [Р] Bottom-up: what volume or customers yield +€1–3M GP, and is there a credible right to win?

### Takeaway
- AI workforce: +€1M GP needs about 400 expert contractors on a CoR model (roughly doubling today's book), or about €100M/yr of payout volume on a pure-payout model. +€3M needs about 1,200 experts or about €300M/yr of volume.
- Payouts API: +€1–3M GP needs about 6–20 mid-size platforms with $10–20M/yr each in hard-corridor payouts.

The CoR-for-experts variant is the only one that reuses talentpay's current economics. Both pure-payout variants require €100–300M of new volume, about 10–30x the client's implied current flow, within 24 months.

### Cited Findings (inputs)
- Client baseline: GP €1M/yr, 400 contractors, so ~€2,500 GP per contractor (given).
- Expert pay: Mercor average $85–105/h. — [TechCrunch](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/); [Sacra](https://sacra.com/c/mercor/)
- Generalist pay: ~$15–25/h. — [TechCrunch](https://techcrunch.com/2025/01/09/scale-ai-hit-by-its-second-employee-wage-lawsuit-in-less-than-a-month)
- Take-rate benchmarks: Payoneer enterprise 0.25%, marketplaces 0.9%, overall 1.11%. — [FXC](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings). dLocal GP/TPV 0.88% (Q4 2025). — [dLocal](https://dlocal.gcs-web.com/news-releases/news-release-details/dlocal-reports-2025-fourth-quarter-financial-results)

### Inferences (calculations)

**[Р] Segment 1 — AI data workforce**

Implied current flow: [Р] if talentpay's all-in GP is about 4–6% of contractor payouts (commission plus FX; the rate itself is a [Г]), then the current payout flow = €1M / 0.04–0.06 ≈ **€17–25M/yr**, about €40–60k per contractor.

Variant 1A — CoR for domain experts (per-contractor fee model):
- Annual pay per expert = $90/h × 15 h/week × 46 weeks ≈ $62k ≈ €57k (at 1.08 USD/EUR). The 15 h/week (part-time) is a [Г].
- GP per expert = 4% fee + 0.75% FX spread = 4.75% × €57k ≈ **€2,700/yr**, close to today's €2,500.
- +€1M GP: €1M / €2,700 ≈ **370 active experts**.
- +€3M GP: ≈ **1,100 active experts**.
- With 5–10 buyers (mid-tier AI-data vendors or labs) at 50–200 experts each, that is achievable on paper in 24 months.
- Risk: expert churn is project-based (engagements of weeks to months), so the gross roster needed is 2–3x the active count. [Г]

Variant 1B — pure payout rail for a generalist pool:
- Annual pay per worker = $20/h × 10 h/week × 40 weeks = $8,000.
- GP at 1.0% all-in = $80 ≈ €74/worker/yr.
- +€1M GP: ≈ **13,500 active workers**, about €100M volume.
- +€3M GP: ≈ **40,000 workers**, about €300M volume.
- That is one top-5 vendor's entire non-US pool. Not realistic for a small Hong Kong player in 24 months without winning a Scale, Surge or Mercor-class account. [Г]

Variant 1C — sub-processor for one large vendor's hard-to-serve countries:
- Assume the vendor pays $3B/yr to contractors [Р from Q1] and 3% of that goes to countries the main rails can't serve [Г]: $90M ≈ €83M.
- At 1.0% GP: ≈ **€0.8M GP**. One such account gets close to +€1M, but at very high concentration risk.

**[Р] Segment 2 — Payouts API / embedded payouts (B2B2C)**

Volume needed:
- GP = payout volume × GP take rate.
- +€1M at 1.0%: €100M/yr; at 0.75%: €133M/yr; at 1.5%: €67M/yr.
- +€3M at 1.0%: €300M/yr; at 0.75%: €400M/yr; at 1.5%: €200M/yr.

Customers needed (assume a mid-size platform with $15M/yr ≈ €14M of hard-corridor payouts) [Г]:
- GP per customer at 1.0% ≈ €140k/yr.
- +€1M: ≈ **7 customers**; +€3M: ≈ **21 customers**.
- With smaller platforms ($3M/yr ≈ €2.8M, GP ≈ €28k): **36–107 customers**.

Volume ramp: platforms usually route a corridor gradually. Year-1 share of target volume is ~30–50% [Г], so 24-month exit run-rates must exceed these numbers.

Fixed-cost overlay [Г, not sourced]: licence or partner fees, compliance staff, SOC2, API engineering. Rough estimate €0.5–1.0M/yr, which absorbs most of the first +€1M GP.

**Cross-check against benchmarks [Р]**
- €100–300M/yr is about 0.25–0.75% of dLocal's FY2025 TPV ($40.8B ≈ €37.8B): €100M / €37.8B ≈ 0.26%; €300M / €37.8B ≈ 0.79%.
- Small in market terms, but 4–18x the client's implied current flow (€17–25M; €100M / €25M = 4x, €300M / €17M ≈ 18x).

**Right to win: assessment [Г]**

Strengths:
- Existing CoR stack (contracts, invoicing, KYC).
- Multi-rail payouts including crypto.
- Experience with a corridor that global players avoid.
- Per-contractor economics already close to what expert-AI CoR would yield.

Weaknesses:
- Hong Kong entity, no US/EU licence.
- Russia concentration likely fails US-lab and vendor risk reviews (see Toloka sanctions story).
- No API product.
- No scale pricing against Stripe, Payoneer and Wise (0.25% enterprise anchor).
- Classification liability sits with intermediaries (HireArt precedent).

Conclusion:
- The most credible path to +€1–3M GP is **Variant 1A**: expert CoR for non-US domain experts, sold to mid-tier AI-data vendors, labs and AI-native startups. It is priced like today's product and needs about 370–1,100 active experts, ideally in non-sanctioned CIS, Caucasus, Central Asia, Eastern Europe and LatAm jurisdictions.
- A **lightweight payouts API** for 5–10 non-US-HQ platforms paying CIS talent is a secondary option. It needs €70–130M of volume for +€1M.
- Pure mass payouts to the big AI-data vendors is not a credible 24-month play.

### Gaps
- talentpay's actual commission and FX split, and its average payout per contractor, were not provided. The 4–6% all-in GP rate is a hypothesis; replace it with actuals.
- No sourced cost data for Hong Kong MSO licensing, SOC2 or partner-EMI fees.
- No customer-discovery evidence of willingness to pay for expert CoR in AI data. Validate with 10–15 interviews before committing.
