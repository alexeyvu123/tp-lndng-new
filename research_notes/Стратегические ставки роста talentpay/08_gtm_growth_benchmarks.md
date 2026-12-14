# GTM and growth-velocity benchmarks for testing a 3–5x GP plan (talentpay.io)

Notes prepared 2026-12-14. Labels: [Ф] fact with a direct source (URL); [К] indirect fact or analog, with the logic for applying it here; [Р] calculation (formula shown); [Г] hypothesis.

**How these notes were made:** the network in this session blocked growthunhinged.com, saas-capital.com and hibob.com (which hosts the Benchmarkit 2025 PDF). Because of that, several primary reports (SaaS Capital 2026 band tables, the full Benchmarkit 2025 report, High Alpha 2025, KeyBanc/Sapphire 2025) could only be read through search snippets and secondary summaries. Those cases are marked "(secondary)". Before any figure goes into a client deliverable, check it against the primary PDF.

**Baseline client inputs (given by the client):** GP about 1.0M EUR/yr; 50 clients; 400 contractors; about 20k EUR GP per client per year; about 8 contractors per client.

---

## 1. Growth-rate benchmarks by ARR stage, and how often 3–5x in 18–24 months happens

### Takeaway
At the $1–5M stage, the median B2B SaaS company grows about 40%/yr. The overall private-SaaS median is about 22–26%. Tripling GP in 24 months needs about 73%/yr, which is upper-quartile performance. 5x in 18 months needs about 190%/yr, which is top-decile, VC-funded growth, and the benchmark sets are drawn from software companies with near-zero marginal cost, not from payouts businesses.

### Cited Findings
- [Ф] Benchmarkit and Emergence Capital, 2025 B2B SaaS Performance Metrics Benchmarks (563 companies): the median private-company growth rate is 26%, against 13% for public companies. Growth falls as ARR rises. Median NRR fell from 105% (2021) to 101% (2024). The blended CAC ratio fell from $1.61 (2023) to $1.40 (2024). (Secondary: search summary of the report; the PDF was blocked.) — [Benchmarkit 2025 PDF (hibob mirror)](https://www.hibob.com/wp-content/uploads/2025-SaaS-Performance-Metrics-Benchmarks.pdf)
- [Ф] SaaS Capital surveyed more than 1,000 private B2B SaaS companies. Median growth was 25% in 2024 data (2025 report) and 22% in 2025 data (2026 report). The 2026 report also gives growth by ARR band, including a 90th-percentile "top performer" rate for each band, but I could not read the band values because the site was blocked. — [SaaS Capital research](https://www.saas-capital.com/research/); [2026 growth report PDF](https://www.saas-capital.com/wp-content/uploads/2026/07/RB34WS1-2026-B2B-Benchmarking-Private-SaaS-Company-Growth-Rates.pdf)
- [Ф] High Alpha 2025 SaaS Benchmarks, as summarized by Kyle Poyar: median growth in the $1–5M ARR band is 40% for B2B SaaS and 110% for AI-native companies. A 36kr summary gives top-quartile growth for companies under $1M ARR of about 300%. Most respondents are in the $5–20M band. (Secondary.) — [Growth Unhinged / Kyle Poyar 2025 report](https://www.growthunhinged.com/p/2025-saas-benchmarks-report); [36kr summary](https://36kr.com/p/3579252091419528); [High Alpha webinar recap](https://www.highalpha.com/blog/webinar-recap-unpacking-the-saas-benchmarks-report-2025)
- [Ф] High Alpha 2026 (renamed the "Startup Benchmarks Report"): upper-quartile growth at $5–20M ARR is 342%, and AI-era companies grow about 2x faster than pre-AI peers below $1M ARR. (Secondary.) — [saasbenchmarks.highalpha.com](https://saasbenchmarks.highalpha.com/)
- [Ф] In the same Poyar survey, the 13% of respondents with high NRR and low CAC payback averaged 71% growth. (Secondary.) — [Growth Unhinged](https://www.growthunhinged.com/p/2025-saas-benchmarks-report)
- [Ф] Bessemer's "Scaling to $100M" puts average growth at about 200% for companies at $1–10M ARR, falling to about 115% at $10–25M and about 60% above $100M. This is Bessemer's own VC-backed portfolio, so it is survivor-biased. — [BVP Scaling to $100M (2024 update)](https://www.bvp.com/assets/uploads/2021/09/Scaling-to-100-Million-by-Mary-DOnofrio_updated2024.pdf)
- [Ф] Bessemer State of the Cloud 2023 growth tiers (not split by ARR band): good is 75%+, better 100%+, best 125%+. The 2019 timeline version: good companies reach $10M ARR in about 4 years, better in 3, best in 2. — [State of the Cloud 2023](https://www.bvp.com/atlas/state-of-the-cloud-2023); [State of the Cloud 2019](https://www.bvp.com/atlas/state-of-the-cloud-2019)
- [Ф] KeyBanc/Sapphire 2025 private SaaS survey: projected ARR growth of about 20% for 2025, up from 15% in 2024. (Secondary; not checked against the PDF.) — [digitalapplied summary](https://www.digitalapplied.com/blog/saas-marketing-statistics-2026-data-points-trends?es_p=4880540); [Sapphire report page](https://info.sapphireventures.com/2025-keybanc-capital-markets-sapphire-ventures-saas-survey)
- [К] T2D3 (Neeraj Agrawal, Battery Ventures, 2015): from about $2M ARR, the venture "best-in-class" path is to triple, triple, double, double, double. This means 3x a year in the first two years, or 9x in 24 months. It is a venture aspiration, not a median. Source: [TechCrunch, "The SaaS Travel Adventure"](https://techcrunch.com/2015/02/01/the-saas-travel-adventure/). I did not re-fetch this URL here; it comes from a well-known reference.

### Inferences
- [Р] Annual growth needed for the target: CAGR = multiple^(12/months) − 1.
  - 3x in 24 months: 3^0.5 − 1 = **73%/yr**.
  - 5x in 24 months: 5^0.5 − 1 = **124%/yr**.
  - 3x in 18 months: 3^(0.667) − 1 = **108%/yr**.
  - 5x in 18 months: 5^(0.667) − 1 = **192%/yr**.
- [К] Comparison:
  - 73%/yr is about 1.8x the $1–5M median (40%) and close to the average for the best "high-NRR, low-payback" cohort (71%). This is upper quartile but achievable.
  - 124–192%/yr matches Bessemer's portfolio average for $1–10M (about 200%) and top-quartile very-early-stage companies. These samples are VC-funded, heavy-burn and mostly AI-native.
  - For a profitable, roughly 1M-EUR-GP payouts company with no large external funding, 5x in 18 months would be a top-decile outcome.
- [Р] Size of the gap: the client's own figure is 5M EUR GP = 250 clients at 20k EUR. Assume GRR of about 86% (the KeyBanc figure below) and NRR of about 105–110% on the existing base:
  - Existing base after 24 months: 1.0M × 1.1^2 ≈ 1.21M EUR GP.
  - New GP needed: 5.0 − 1.21 ≈ 3.8M EUR, or about 190 new 20k-EUR clients.
  - That is about 8 new clients per month at full run-rate.
  - Because new clients ramp, actual sign-ups probably need to be about 10 per month, against an implied history of about 50 clients in total.
- [К] Growth multiples in these reports are for ARR. talentpay's GP is transactional (commission plus FX spread), so it depends on contractor payout volume and FX margin. This adds upside (more contractors per client, new FX products) and downside (spread compression, corridor shocks such as Russian sanctions, as with Mellow's NSPK notice in section 3).

### Gaps
- I could not read the exact top-quartile and 90th-percentile growth for the $1–5M band from SaaS Capital 2026 or Benchmarkit 2025, because the hosts were blocked in this session. The ICONIQ Growth and OpenView 2023 final-report figures were not retrieved.
- I found no benchmark for how often a company at $1–5M achieves 3–5x in 24 months (for example, the share of companies above 100%/yr). Only medians, quartiles and averages were found.
- I found no payments- or HR-tech-specific growth benchmark set at the $1–5M scale. All curves are generic B2B SaaS.

---

## 2. CAC payback, sales cycle, win rates, NRR/churn: SMB vs mid-market

### Takeaway
The working ranges are:
- **CAC payback:** under 12 months for SMB and under 18 months for mid-market (targets). The median fully loaded payback in private SaaS is about 24 months.
- **GRR:** about 86%.
- **NRR:** about 101% (median, 2024).
- **Payments companies:** they can tolerate longer paybacks because of higher NRR. Bill shows NRR of about 111% and CAC payback of about 5 quarters.

Using these numbers, about 190 new clients at a 12–24-month payback implies 3.8–7.6M EUR of acquisition spend. That will not happen without cheap channels.

### Cited Findings
- [Ф] Bessemer CAC payback targets by segment: SMB under 12 months, mid-market under 18 months, enterprise under 24 months. (Quoted via SaaSHero.) — [SaaSHero, CAC payback benchmarks by ARR stage](https://saashero.net/strategy/cac-payback-benchmarks-arr-stage/)
- [Ф] SaaSHero (2025): sales-assisted mid-market ($15K–$100K ACV) payback is 12–18 months. With NRR between 100% and 120%, a 12–18-month payback is defensible; below 100% NRR, it should be under 12 months. (Secondary aggregator; cites a 2025 report with 660 companies.) — [SaaSHero](https://saashero.net/strategy/cac-payback-benchmarks-arr-stage/)
- [Ф] KeyBanc/Sapphire 2025 survey: fully loaded CAC payback is about 24 months (flat 2022–2024). Payback on new customers only is 37 months in 2024, up from 31 months in 2022. GRR is about 86%, so gross churn is about 14%. (Third-party analysis; it flags a formula error in the report's payback calculation, so verify these.) — [successcoaching scorecard](https://cfo.successcoaching.co/docs/scorecard); [metric explorer](https://cfo.successcoaching.co/docs/metric-explorer); [metrics](https://cfo.successcoaching.co/docs/metrics)
- [Ф] KeyBanc 2026 AI x Software survey: churn by contract length is 9% for 12-month contracts, 7% for 24-month and 4% for 36+ months. Median growth is 24%, and only 6% of companies meet the Rule of 40. — [SaaStr on KeyBanc 2026](https://saastr.com/keybancs-2026-ai-x-software-survey-24-growth-only-6-at-the-rule-of-40-and-43-of-vendors-watching-customers-vibe-code-their-product)
- [Ф] Benchmarkit 2025: median NRR was 101% in 2024, down from 105% in 2021. (Secondary.) — [Benchmarkit 2025 PDF](https://www.hibob.com/wp-content/uploads/2025-SaaS-Performance-Metrics-Benchmarks.pdf)
- [Ф] Bill.com (SMB B2B payments, about $1.4B ARR): NRR is about 111%. Only about 20% of revenue comes from "SaaS"; about 80% comes from transactions and float. CAC payback is about 5 quarters. (Substack summary of a company talk.) — [SaaStr / Cloud Substack on Bill](https://cloud.substack.com/p/5-interesting-learnings-from-bill); [SaaStr](https://www.saastr.com/5-interesting-learnings-from-bill-at/)
- [Ф] Stripe/Tidemark Vertical SaaS benchmark 2025: platforms where payments are mandatory show higher NRR, about 110%. — [Stripe vertical SaaS benchmark 2025](https://stripe.com/en-fr/lp/vertical-saas-benchmark-2025)
- [Ф] One aggregator, citing "KeyBanc 2025", gives median annual gross churn of 20–25% for SMB-focused SaaS and 10–15% for mid-market. Its sourcing is vague, so treat it as low confidence. — [StealthAgents](https://stealthagents.com/research/smb-customer-lifetime-value-benchmarks-2026)
- [Ф] Bridge Group 2024 SaaS AE report (via summaries). There is no 2024 median win rate or sales cycle in the snippets; the last public median sales cycle is 60 days, from the 2017 report. — [Bridge Group blog](https://blog.bridgegroupinc.com/2024-ae-metrics-compensation-benchmark); [ForEntrepreneurs 2017 AE metrics](https://www.forentrepreneurs.com/2017-saas-ae-metrics-report/)

### Inferences
- [Р] Budget stress test. The client's own "GP per client" (about 20k EUR) is already a gross-margin figure, so CAC per client ≈ payback months × 20k/12.
  - 12-month payback (SMB target): CAC ≈ 20k EUR per client. 190 clients ≈ **3.8M EUR**.
  - 18-month payback (mid-market target): CAC ≈ 30k EUR per client. 190 clients ≈ **5.7M EUR**.
  - 24-month payback (KeyBanc fully loaded median): CAC ≈ 40k EUR per client. 190 clients ≈ **7.6M EUR**.
  - Even the best case is about 3.8x current annual GP. The 3–5x goal therefore needs either outside capital or channels with structurally low CAC (partners, embedded, M&A of an existing book).
- [К] talentpay's ACV-equivalent of about 20k EUR GP per client is at the lower edge of "mid-market" (the $15K–$100K band). The fitting targets are an 18-month payback and a 30–90-day sales cycle. [Г] Compliance and KYB onboarding for a Hong Kong entity paying into Russia probably lengthens the cycle beyond SaaS norms.
- [К] Bill-like NRR of 110% or more is plausible for a payouts business. GP grows with each client's contractor headcount and payout volume, so land-and-expand works without upsell sales effort. [Г] For talentpay, the NRR lever (contractor-side financial services, FX, more contractors per client) is probably cheaper than new-logo acquisition. Each +10 pp of NRR on the 1M base adds about 0.1M EUR/yr. That is useful, but it cannot close a gap of 3.8M EUR.
- [Г] The Russia-corridor client base is exposed to sanctions events, which can create step-change churn; see Mellow's NSPK notice in section 3. Plans should model GRR below 86% for that segment.

### Gaps
- I found no published CAC, payback, win-rate or sales-cycle data specific to contractor-of-record, EOR or payouts companies. Deel, Remote, Oyster and Mellow do not disclose them.
- There was no 2024–2026 primary figure for median win rate. Bridge Group 2024 win-rate and cycle values were not visible in summaries.
- The KeyBanc 2025 payback figures come from a third party that reports a formula error in the source; they need primary verification.

---

## 3. Channel evidence in contractor payments, EOR and payouts

### Takeaway
Every major player runs a multi-type partner program:
- referral or affiliate bounties
- revenue share for accountants and advisors
- embedded or integration partnerships with HRIS and marketplaces

Revenue share is negotiated per partner, and no company publishes the share of revenue that comes from partners. The best quantified signal is Wise Platform (embedded B2B2X), which reached about 5% of Wise's cross-border volume. For a small player, embedded and marketplace partnerships are a slow, lumpy channel; referral and accountant channels are faster but smaller.

### Cited Findings
- [Ф] Deel partner program: the main models are revenue share (percentage-based commission per successful referral) and customer discounts, with terms varying by tier and performance. Other incentives listed include ongoing revenue share, referral commissions and lead flow from the Deel Marketplace. Joining is free. There is a separate accounting-partner track with training, certifications and co-marketing. — [Deel partner program](https://www.deel.com/partner/); [Deel accounting partners](https://www.deel.com/partner/accounting/)
- [Ф] Deel's affiliate program runs on PartnerStack with flat bounties. Reported amounts are about $500 per sales-qualified referral and $1,000 per new paying customer. These come from third-party directories and are not confirmed by Deel. — [Deel affiliates](https://www.deel.com/partner/affiliates/); [PartnerStack marketplace](https://market.partnerstack.com/page/deel); [Reditus directory](https://getreditus.com/affiliate-programs/deel)
- [Ф] Remote's partner program uses bespoke models (revenue sharing, referral bonuses, customer discounts), plus a marketplace and an "Embedded" product for HR-tech platforms. — [Remote partners](https://remote.com/en-ie/partners); [Remote partner marketplace](https://remote.com/partners/marketplace); [Remote Embedded](https://remote.com/fr-be/embedded)
- [Ф] Case study: BambooHR turned a waitlist of 2,000 customers into a global-employment product built on Remote Embedded. This shows HRIS-embedded distribution can deliver a ready pool of demand. — [Remote x BambooHR case study](https://remote.com/en-ie/resources/case-studies/bamboohr-remote-embedded-global-hiring)
- [Ф] Sacra on Remote: embedded distribution lets Remote earn from accounts that never adopt Remote as their core system, with modular per-worker pricing. Sacra estimates revenue at about $300M for 2026 but gives no partner split. (Third-party estimate.) — [Sacra: Remote](https://sacra.com/c/remote/)
- [Ф] The white-label EOR provider Teamed does not publish a partner revenue-share percentage; it is set per partner. — [Teamed: white-label EOR pricing and revenue share](https://www.teamed.global/insights/white-label-eor-pricing-and-revenue-share)
- [Ф] Wise Platform (embedded and B2B2X channel) was about 5% of Wise's total cross-border volume in the six months to September 2025. Named partners include Upwork, MBSB Bank and Lunar, with UniCredit, Raiffeisen and Capitec added in FY26. — [Wise H1 FY26 results](https://www.lse.co.uk/rns/fy26-half-year-results-h01va6hx15zmbr1.html); [FXC Intelligence on Wise Owners Day 2025](https://fxcintel.com/research/reports/ct-wise-2025-investor-day); [Wise FY26 results](https://www.lse.co.uk/rns/WISE/wise-fy26-results-gdoa9eiuj26cshy.html)
- [Ф] Mellow, the closest analog with CIS roots and contractor payouts:
  - It partners with Payoneer for contractor payments and lists Revolut, Unlimit and Ecompay as partners.
  - In May 2026 it launched "Contractor Management, powered by Airwallex": 150+ countries at a flat €35 per contractor per month, available only to businesses with US or EU entities. The CEO called it "the growth engine" for the year.
  - Mellow claims more than 1,500 clients and says its growth has been entirely self-funded, with the US as the main market, then Europe and the UK.
  - Its notice to Russian users says NSPK is now sanctioned, which affects Russian bank cards.
  - (Client counts and revenue figures are self-reported marketing claims.)
  - Sources: [ThePaypers: Mellow x Payoneer](https://thepaypers.com/payments/news/mellow-and-payoneer-to-offer-optimal-payment-solutions-for-contractors); [Barchart: Mellow x Airwallex launch](https://www.barchart.com/story/news/2104093/mellow-launches-contractor-management-powered-by-airwallex-to-simplify-how-companies-hire-and-pay-global-teams); [TechFundingNews profile](https://techfundingnews.com/how-this-european-founder-is-simplifying-contract-hiring-with-just-a-few-clicks-revolutionising-the-freelance-economy/); [Mellow sanctions notice](https://mellow.io/sanctions26); [Mellow freelancer guide](https://my.mellow.io/docs/Mellow_For_Freelancers_ENG_.pdf)
- [Ф] Generic SaaS spend yardsticks, from a SaaStr summary of SaaS Capital 2025: about 15% of ARR on sales and 10% on marketing, rising to about 20% and 15% for fast growers. Equity-backed companies spend about 89% more on sales and about 100% more on marketing than bootstrapped ones. — [SaaStr on SaaS Capital spend](https://www.saastr.com/b2b-startups-spend-15-of-revenue-on-sales-and-10-on-marketing-per-saas-capital); [SaaS Capital 2025 growth PDF](https://www.saas-capital.com/wp-content/uploads/2025/06/RB33EM5-2025-B2B-Benchmarking-Private-SaaS-Company-Growth-Rates.pdf)

### Inferences
- [К] What Mellow's playbook suggests for talentpay: a self-funded CIS-origin contractor platform scaled through payment-rail partnerships (Payoneer, Airwallex) and a flat per-contractor SaaS price. Its stated growth engine for 2026 is a new product for US- and EU-entity clients, not the CIS corridor. This is a direct template and also a direct competitor for talentpay's "new corridors and EOR" bets.
- [Р] Affiliate economics: a Deel-style $1,000 bounty per paying customer is about 5% of the first-year GP of a 20k-EUR client (1,000/20,000, ignoring FX). Referral and affiliate CAC is therefore an order of magnitude below the 20–40k EUR CAC implied by sales-led paybacks in section 2. [Г] Volume through such channels for a sub-scale brand will be limited. Plan it as 10–25% of new logos rather than the core engine.
- [К] It took Wise, a company with a strong brand, years to grow Platform to about 5% of volume. Embedded or white-label deals (an HRIS, a freelance marketplace, AI-workforce platforms) are high-value but have long lead times. [Г] For an 18–24-month plan, assume at most 1–2 such deals live, with revenue ramping in the second year.
- [Г] The highest-yield channels for talentpay are probably:
  - VC and accelerator portfolio perks, plus tech-community referrals in the digital/tech segment it already serves.
  - Accountants and corporate-service providers in HK, Cyprus, UAE and Serbia who serve relocated CIS tech companies.
  - Existing clients, through referral credits.
  - The evidence is analogical; no quantified results were found.

### Gaps
- No company discloses the share of revenue that comes from partners (Deel, Remote, Oyster, Payoneer, Mellow).
- I found no published revenue-share percentages for accountant or reseller partners.
- There is no quantified PLG vs outbound effectiveness data for contractor payments.

---

## 4. Case studies: time-to-revenue when entering a new segment or corridor

### Takeaway
Large players show that new segments and corridors are multi-year ramps:
- dLocal: markets outside LatAm reached about 25% of revenue after years of licensing.
- Wise: Platform reached about 5% of volume after years.
- Payoneer: B2B became the growth driver at +42% volume in 2024, but from a small base.

The outlier is Deel: about 5x ARR in one year, during a market-wide boom (remote work in 2021) and with very large VC funding.

### Cited Findings
- [Ф] dLocal FY2024: revenue grew 15% to $746M and TPV grew 45% to about $26B. Latin America was about 75% of revenue; Africa and Asia were about 25%. Management cited Egypt and "Other Africa & Asia" as growth contributors and obtained 9 new licenses in 2024. For FY2025, revenue grew about 47% to about $1.1B. — [FXC Intelligence dLocal FY2024](https://www.fxcintel.com/research/reports/ct-dlocal-fy-2024-earnings); [dLocal Q4 2024 release](https://dlocal.gcs-web.com/news-releases/news-release-details/dlocal-reports-2024-fourth-quarter-financial-results); [FXC dLocal Q4 2025](https://www.fxcintel.com/research/reports/ct-dlocal-earnings-q4-2025)
- [Ф] Payoneer FY2024:
  - Revenue was $977.7M (+18%). Revenue excluding interest income was $720.9M (+20%).
  - Total volume was about $80B (+21%). B2B volume grew 42%, and Q4 B2B volume was $3.0B (+37%).
  - Active ICPs (ideal customer profiles) grew 8%. Revenue from customers transacting over $10K grew more than 20%.
  - B2B volume guidance for 2025 was about 25% growth.
  - Sources: [Payoneer FY2024 results](https://www.payoneer.com/press/payoneer-reports-fourth-quarter-and-full-year-2024-financial-results/); [FXC Payoneer FY2024](https://www.fxcintel.com/research/reports/ct-payoneer-fy-2024-earnings)
- [Ф] Wise FY2025: cross-border volume was £145.2bn (+23%), active customers 15.6M (+21%) and underlying income £1.36bn (+16%). An Indian AD-II licence was put into operation to remove transfer caps. In FY26, direct connections to Brazil's and Japan's domestic payment systems were added. — [Wise Q4 FY25 trading update](https://www.investegate.co.uk/announcement/rns/wise-class-a--wise/q4fy25-trading-update/8830733); [Wise FY26 results](https://www.lse.co.uk/rns/WISE/wise-fy26-results-gdoa9eiuj26cshy.html)
- [Ф] Deel:
  - It reported ARR of $295M, up from $57M a year earlier, about 5.2x. This comes from a secondary, undated snippet; it is commonly placed around 2021–2022.
  - It passed a $1B revenue run rate in Q1 2025 with +75% YoY growth, has been profitable since Q3 2023, and raised no money between 2022 and 2025.
  - Sacra estimates about $1.5B annualized revenue in June 2026 (third-party estimate).
  - Sources: [Business Wire: Deel $1B run rate](https://www.businesswire.com/news/home/20250602672874/en/Deel-Surpasses-%241-Billion-Run-Rate-Signaling-a-New-Era-in-Global-HR); [Calcalist](https://www.calcalistech.com/ctechnews/article/mkl1xfyoe); [Sacra: Deel](https://sacra.com/research/deel)
- [Ф] Mellow's new Airwallex-powered contractor-management product launched in May 2026 and is called "the growth engine" for the year. Time-to-revenue is not yet disclosed. — [Barchart](https://www.barchart.com/story/news/2104093/mellow-launches-contractor-management-powered-by-airwallex-to-simplify-how-companies-hire-and-pay-global-teams)

### Inferences
- [К] For talentpay, these cases suggest a new corridor or segment should be planned as:
  - months 0–6: licensing, banking rails, compliance
  - months 6–12: first clients
  - months 12–24: meaningful revenue (more than 10–20% of GP)

  This is analogical. dLocal and Wise are large, licensed players, so their timelines are slower because of regulation, but their go-to-market resources are far larger.
- [Р] If new bets launch in months 3–9 and reach meaningful GP only in months 12–24, most of the GP growth in an 18–24-month window must come from the core business plus the first one or two bets.
  - Example: core at about 40%/yr growth (the $1–5M median) gives 1.0 × 1.4^2 ≈ 1.96M EUR at 24 months.
  - Reaching 3M (3x) then needs about 1.0M EUR of GP from new bets or M&A. Reaching 5M needs about 3.0M from new bets or M&A.
- [К] Deel's roughly 5x year was achieved with large VC funding during the remote-work boom. It is evidence that 5x is possible in this category, but under conditions (capital, a category-creation moment) that talentpay does not have.
- [Г] M&A of an existing contractor or payout book is the only lever that can add GP of 1M EUR or more within 6–12 months without the ramp curve. It should be modeled separately from organic benchmarks.

### Gaps
- I did not find a corridor-level ramp disclosure (revenue by year since launch for a new country) for dLocal, Wise or Payoneer; the 20-F/10-K country tables were not retrieved.
- I found nothing on Payoneer's Skuad acquisition (EOR) revenue contribution or time to revenue.
- Deel's early ARR path (2019–2021) could not be confirmed from primary sources.

---

## 5. Team and investment needed to open a new segment

### Takeaway
A SaaS AE takes about 5.7 months to ramp, has about 24 productive months, carries a median quota of about $800K ACV and costs about $190K OTE in the US. For talentpay's roughly 20k-EUR-GP clients, adding about 190 clients in 24 months would need about 4–5 ramped closers plus SDR, onboarding and compliance support. The direct team cost is about 1–1.5M EUR/yr even at sub-US salaries.

### Cited Findings
- [Ф] Bridge Group 2024 SaaS AE report (via summaries):
  - Average ramp is 5.7 months, up from 5.3 (2022) and 4.3 (2020).
  - Average tenure is 2.8 years, giving a median of about 24 months at productivity.
  - Median annual ACV quota is $800K, up from $740K.
  - Median OTE is $190K (from $167K), split 53:47 base to variable.
  - The quota-to-OTE ratio is about 4.2x.
  - Sources: [Bridge Group blog](https://blog.bridgegroupinc.com/2024-ae-metrics-compensation-benchmark); [summary of 2024 AE report](https://daffodil-greyhound-ashp.squarespace.com/blog/5-essential-learnings-from-the-2024-saas-ae-report-bridge-group); [eChai summary](https://echai.ventures/gtm/r/2024-saas-ae-metrics-compensation-benchmark-report--r-fnd2-37)
- [Ф] SaaS Capital and SaaStr yardstick: sales about 15% of ARR and marketing about 10%, rising to about 20% and 15% for fast growers. — [SaaStr](https://www.saastr.com/b2b-startups-spend-15-of-revenue-on-sales-and-10-on-marketing-per-saas-capital)
- [Ф] SaaS Capital 2026 spending report: total median spend is 96% of ARR for bootstrapped companies and 101% for equity-backed ones. Higher-growth companies spend more on sales and marketing. — [SaaS Capital spending report](https://www.saas-capital.com/?p=1603)

### Inferences
- [Р] AE capacity:
  - Productive months per AE in a 24-month window ≈ 24 − 5.7 ≈ 18.
  - [Г] Assume 2–3 closed clients per ramped AE per month for a 20k-EUR-GP mid-market deal (talentpay has no internal data on this; validate it). Then one AE brings in about 36–54 clients over 24 months.
  - New clients needed ≈ 190 (section 1), so about **3.5–5.3 AEs** are needed from month 0.
  - Cross-check with the quota ratio: about 4.2x OTE quota at, say, €100K OTE (non-US) gives about €420K new GP per AE per year, or about 21 clients per year. On that basis about 190/(21 × 1.5 productive years) ≈ **6 AEs** are needed.
- [Р] Team cost (indicative, with my assumptions):
  - 5 AEs × about €100–130K fully loaded ≈ €0.5–0.65M/yr
  - plus 2–3 SDR or partnership managers ≈ €0.2–0.3M
  - plus marketing at about 10% of GP
  - plus onboarding and compliance ≈ €0.2–0.3M
  - Total ≈ **€1.0–1.5M/yr**, about 100–150% of current GP. Over 24 months that is €2–3M, which is consistent with the 3.8M-EUR CAC envelope from section 2 at the 12-month-payback end.
- [К] Spend on sales and marketing at "fast-grower" levels (about 35% of revenue in sales plus marketing) would be only about €0.35M/yr on a 1M-EUR GP base. That is far below what is needed. Reaching 3–5x with organic sales-led go-to-market requires either outside capital or channel and M&A leverage. **This is the main constraint on the plan.**
- [Г] Opening a separate segment (for example, creator payouts or AI-workforce platform payouts) adds its own go-to-market: different ICP, different partners, and possibly an enterprise-style sales cycle with platform API integration. Budget a dedicated 1 BD/partnership lead plus 1 solutions engineer for 6–12 months before revenue.

### Gaps
- There is no fintech- or EOR-specific AE ramp, quota or cost data. Bridge Group is generic SaaS and US-centric.
- I found no salary benchmarks for AEs based in HK, Cyprus or Serbia, the likely talentpay hiring hubs.
- I found no data on how many closed deals per month an AE achieves in contractor payments or EOR; the 2–3 per month assumption is a hypothesis.
