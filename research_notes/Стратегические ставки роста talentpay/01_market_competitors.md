# Рынок CoR / EOR / выплат подрядчикам и конкурентный ландшафт (бейзлайн для talentpay.io)

Дата сбора: 2026-12-14. Маркировка: [Ф] факт с прямым источником; [К] косвенный факт/аналог с логикой переноса; [Р] расчёт (формула показана); [Г] гипотеза/не проверено. «Low-trust» = маркетинг вендора, SEO/аффилиат-подборки, агрегаторы оценок (Latka, Sacra-оценки и т.п.).

**Методологическое ограничение сессии:** прямое чтение ряда первоисточников было недоступно из-за сетевых ограничений среды (не резолвились: sec.gov, investor.payoneer.com, sacra.com, mellow.io, barchart.com, contractor-of-record.com). Цифры ниже взяты из поисковой выдачи (сниппеты первоисточников и вторичных источников). Ключевые цифры Payoneer/Wise совпадают в нескольких сниппетах из официальных релизов, но перед использованием в финальном отчёте клиенту их стоит сверить с PDF релизов. Чтобы перепроверить напрямую, эти хосты нужно разрешить в сетевых настройках сессии.

Контекст клиента (дано): GP ≈ 1 млн EUR/год; ~400 подрядчиков; ~50 клиентов.
- [Р] GP на подрядчика = 1 000 000 / 400 = 2 500 EUR/год ≈ **208 EUR/мес**.
- [Р] GP на клиента = 1 000 000 / 50 = 20 000 EUR/год.
- [Р] Цель 3–5 млн EUR GP при текущей юнит-экономике = 1 200–2 000 подрядчиков (3–5 млн / 2 500) или 150–250 клиентов (3–5 млн / 20 000).

---

## 1. Размер и рост рынка EOR / contractor management / CoR (2023–2026, прогнозы)

### Takeaway
Есть два несопоставимых способа считать рынок. «Fee-only» (только сервисный сбор EOR) даёт 4,4–6,8 млрд USD в 2025 г. и CAGR ~6,6–10,5%. «Spend», т.е. весь проходящий фонд оплаты труда (SIA), даёт 25–35 млрд USD (оценка 2023 г.). Софт для управления фрилансерами/подрядчиками (FMS) оценивается в 0,9–7 млрд USD с CAGR 7–15%; разброс огромный и почти целиком объясняется определением рынка. Отдельной надёжной оценки рынка «contractor-of-record» нет. Фактический рост лидеров (Deel +70–75%, Rippling +78%, Payroll у Remote +300%) намного выше рыночных CAGR: рост идёт за счёт консолидации доли, а не роста рынка.

### Cited Findings
- [Ф] Mordor Intelligence: EOR-рынок 5,74 млрд USD (2025) → 6,24 млрд (2026) → 10,33 млрд (2031), CAGR 10,55% (2026–2031) — [Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/employer-of-record-eor-market)
- [Ф] Kings Research: 5,67 млрд USD (2024), 6,03 млрд (2025) → 9,83 млрд (2032), CAGR 7,23% — [Kings Research](https://www.kingsresearch.com/report/employer-of-record-market-2645)
- [Ф] VPA Research: 5,86 млрд USD (2025) → 9,3 млрд (2032), CAGR 6,9% — [MarketResearch.com / VPA](https://www.marketresearch.com/VPA-Research-v4245/Employer-Record-Size-Share-Outlook-40861959)
- [Ф] Global Info Research (узкое определение «EOR services»): 4,604 млрд USD (2024) → 7,186 млрд (2031), CAGR 6,6% — [MarketResearch.com / GIR](https://www.marketresearch.com/GlobalInfoResearch-v4117/Global-Employer-Record-Services-Company-42333545)
- [Ф] Bosson Research: 4,47 млрд USD (2025), CAGR 6,8%; DIResearch: 5,03 млрд USD (2025), CAGR 6,66% до 2032 — [Bosson](https://www.marketresearch.com/Bosson-Research-v4252/Global-Employer-Record-Research-Status-44398744/); [DIResearch](https://www.marketresearch.com/Deep-Insights-Research-Co-DIR-v4285/Global-Employer-Record-Services-Research-41703951)
- [Ф] Custom Market Insights: 6,82 млрд USD (2025) → 15,89 млрд (2035), CAGR 9,24% — [AOL syndication](https://lite.aol.com/entertainment/story/0022/20260121/9629803.htm)
- [Ф] Staffing Industry Analysts (2023): глобальные **расходы** на EOR-услуги 25–35 млрд USD; данные дали 11 EOR-компаний; всего в мире более 100 EOR-провайдеров; точнее оценить рост SIA не смогла из-за нехватки данных — [SIA](https://www.staffingindustry.com/news/global-daily-news/global-employer-record-spend-could-be-high-35-billion); [Outsource Accelerator](https://news.outsourceaccelerator.com/eor-services-market-hits-35bn-globally/)
- [Ф] Методологическая разница: «традиционные оценки рынка EOR учитывают только management fee», отсюда разрыв с цифрами SIA — [employsome.com](https://employsome.com/?p=5815)
- [Ф, low-trust: вендор] Papaya Global: EOR-рынок 6,4 млрд USD в 2025 г., рост ~22,8%/год до 2030 — [Papaya Global report, Feb 2026](https://www.papayaglobal.com/wp-content/uploads/2026/02/The-rise-of-Employer-of-Record-EOR-Reshaping-global-workforce-strategy.pdf)
- [Ф] Freelancer/Freelance Management Software (FMS), 2025: Spherical Insights 7,06 млрд USD (CAGR 13,45% до 2035); DIResearch 6,548 млрд USD (CAGR 15,42%, 2025–2032); Wise Guy Reports 5,61 млрд (CAGR 10,4%, 2026–2035); Global Growth Insights 5,95 млрд → 20,93 млрд к 2033 (15%); Dataintelo 0,94 млрд (CAGR 11,8%); Reportprime 1,14 млрд → 1,83 млрд к 2032 (7%) — [Spherical Insights](https://www.sphericalinsights.com/blogs/top-20-companies-in-global-freelance-management-software-market-2026-2035-expert-view-by-spherical-insights); [Wise Guy Reports](https://www.wiseguyreports.com/reports/freelance-management-software-market); [Global Growth Insights](https://www.globalgrowthinsights.com/market-reports/freelance-management-software-market-117966); [Dataintelo](https://dataintelo.com/report/freelancer-management-system-market); [Reportprime](https://www.reportprime.com/freelance-management-software-r14754.md)
- [Ф] Более широкий рынок фриланс-платформ (включая маркетплейсы): 8,9 млрд USD (2026), CAGR 16,32% (2026–2031) — [Mordor Intelligence](https://mordorintelligence.com/industry-reports/freelance-platforms-market)

### Inferences
- [Р] Медиана fee-only оценок EOR на 2025 г. ≈ 5,7–5,9 млрд USD; при CAGR ~7–10% это примерно **6,2–6,5 млрд USD в 2026 г.** (5,8 × 1,07…1,10).
- [Р] Отношение «spend / fee» ≈ 25–35 / 5–6 ≈ 5–6x. Неявная ставка сервисного сбора ≈ 15–20% от пропускаемой суммы, но это грубая арифметика на данных разных лет (2023 vs 2025).
- [Р] Только у Deel (~1,3 млрд USD run-rate на конец 2025, оценка Sacra, см. п.4) выручка ≈ 20–25% всего fee-only рынка EOR. Значит, лидеры стоят на стыке нескольких категорий (EOR + contractor + payroll + HRIS + платежи), и оценки «рынка EOR» занижают адресуемый пул выручки.
- [К] Для talentpay релевантнее не рынок EOR, а пул доходов от трансграничных B2B-выплат подрядчикам (fee + FX). Здесь лучшие публичные прокси: сегмент B2B SMB у Payoneer (237 млн USD выручки, +28% в 2025) и Wise (см. п.3).
- [Г] Сегмент «contractor-of-record» (полная передача риска классификации, цена ~300+ USD/мес за подрядчика) меньше EOR по деньгам и почти не измеряется аналитиками. Оценок не найдено.

### Gaps
- Нет надёжной независимой оценки рынка CoR в узком смысле. Нет свежей (2024–2026) цифры SIA: найдена только оценка 2023 г.
- Методологии платных отчётов (Mordor, Kings и др.) недоступны. Определения «services / platform / software» смешаны.
- Не собран TAM трансграничных B2B-выплат фрилансерам/подрядчикам (FXC Intelligence, McKinsey Global Payments): поиск в этом объёме не делался.

---

## 2. Бенчмарки цен и take rate

### Takeaway
У глобальных HR-платформ contractor management стоит 29–49 USD/мес за подрядчика плюс скрытый или полускрытый FX-спред (~0,6–2% по оценкам третьих сторон). «Contractor of Record» с передачей риска стоит дороже: у Deel 325 USD/мес. CIS/RU-ориентированные платформы берут **процент с оборота**: Solar Staff 3–3,5% в USD/EUR и 5–6% в RUB; EasyStaff ~3–6%; 4dev ≤3% (low-trust). Платёжные компании берут меньше: Payoneer ~1,2% в целом и ~1,8–1,9% в B2B SMB; Wise в кросс-бордере 0,52%. GP talentpay ≈ 208 EUR/мес на подрядчика, то есть клиент монетизируется на уровне CoR-тарифа Deel, а не на уровне contractor management.

### Cited Findings
**Глобальные HR/EOR-платформы (тарифы на подрядчиков):**
- [Ф, вторичный] Deel Contractor Management: 49 USD/подрядчик/мес; отдельный продукт **Contractor of Record: 325 USD/подрядчик/мес** (проверено в начале октября 2026 г.) — [industry-lens.com](https://industry-lens.com/resources/contractor-management-software); [justpricing.com](https://justpricing.com/deel-pricing)
- [Ф, вторичный] Remote: 29 USD/подрядчик/мес (только за активных подрядчиков), Contractor Management Plus 99 USD/мес; EOR-тариф по разным источникам 599 или 699 USD/мес — [industry-lens.com](https://industry-lens.com/resources/contractor-management-software); [globalsolo.global](https://www.globalsolo.global/blog/deel-vs-oyster-vs-remote-eor-comparison-2026)
- [Ф, вторичный] Oyster: 29 USD/подрядчик/мес после 30 бесплатных дней; на публичной странице цены может не быть — [kleos.io](https://kleos.io/blog/deel-alternatives-international-contractors)
- [Ф, вторичный, противоречиво] Multiplier: 40 USD/мес при годовой оплате или 49 USD/мес — [conexo.ca](https://conexo.ca/blog/deel-vs-remote-vs-oyster-vs-multiplier-vs-pebl-eor-pricing-compared)
- [Ф, low-trust: вендор] Deel заявляет, что в FX-курсе «нет скрытой наценки», а комиссии за выплату показываются заранее — [Deel pay-contractors](https://www.deel.com/plp/pay-contractors/)
- [Г, конкурентский источник] Сторонняя оценка FX-наценки Deel 0,6–2% (не выделяется в квитанции); вывод: локальный банк 0, SWIFT 5–10 USD, стейблкоин 2% + 1 USD — [vaultleap.com](https://vaultleap.com/blog/deel-fees-for-contractors-what-youre-actually-paying-in-2026)
- [Ф] Remote: если выплата идёт в валюте подрядчика на локальный счёт, FX и транзакционные издержки покрывает работодатель; если в валюте компании с конвертацией при выводе, их покрывает подрядчик; комиссии «встроены в курс конвертации» — [Remote support](https://support.remote.com/hc/en-us/articles/4406809545613)

**Платёжные провайдеры (take rate):**
- [Ф] Payoneer FY2025: выручка 1 052,8 млн USD; объём 87,5 млрд USD; общий take rate **120 б.п.** (122 б.п. в 2024) — [Payoneer FY2025 release (SEC 8-K ex.99.1)](https://www.sec.gov/Archives/edgar/data/1845815/000110465926020081/payo-20260226xex99d1.htm); [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф, расхождение] Take rate Payoneer в B2B SMB: 1,93% (+15 б.п. г/г) по одному источнику, 1,81% за Q4 2025 по другому; в Q4 2025 объём B2B SMB 3,6 млрд USD (+21%), выручка 65 млн USD (+17%) — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings); [Payoneer Q4 2025 call](https://www.fool.com/earnings/call-transcripts/2026/02/26/payoneer-payo-q4-2025-earnings-call-transcript/)
- [Ф] Wise FY2026 (на 31.03.2026): кросс-бордер объём 243,5 млрд USD (+31%), cross-border take rate **0,52%** (было 0,58%), в Q4 FY26 0,51% — [Wise FY26 results](https://www.proactiveinvestors.com/rns/details/1894879); [Wise Q4 FY26 TU](https://www.lse.co.uk/rns/WISE/q4-fy2026-trading-update-b6ejeicy3kvmlrx.html)

**CIS/RU-ориентированные платформы:**
- [Ф, вендор] Solar Staff: комиссия компании по оборотным тирам: USD/EUR от 3,50% до 3,00%; RUB от 6,00% до 5,00%; комиссия фрилансера зависит от способа вывода (2,5% на российские карты, включая «Мир»); для части USD/EUR-сервисов Россия исключена — [Solar Staff pricing](https://solarstaff.com/pricing); [Solar Staff fees PDF](https://solar-public.s3.eu-central-1.amazonaws.com/docs/solar_staff_service_fees_and_commissions.pdf)
- [Ф, вендор] Solar Staff: ставка зависит от налогового статуса исполнителя; 1% комиссии можно переложить на исполнителя; с 01.04.2025 удерживается 3% «рекламного сбора» по задачам интернет-рекламы на РФ-аудиторию. Юрлицо в справке: ООО «СОЛАР СТАФФ РУС» — [Solar Staff help](https://help.solarstaff.com/en/articles/9239755-creating-and-paying-for-tasks)
- [Ф, low-trust: агрегатор] Solar Staff: для РФ-компаний 4,5–9% при работе с физлицами/нерезидентами и 3,5–6% с самозанятыми/ИП; EasyStaff 3–5% на payroll и 6% на инвойсы; у EasyStaff и Solar Staff вывод бесплатен, у 4Dev 2% — [vc.ru сравнение](https://vc.ru/money/1532785-sravnenie-platform-dlya-rascheta-s-frilanserami-easystaff-deel-solar-staff-4dev); [getapp](https://www.getapp.sg/software/2060606/solar-staff)
- [Ф, low-trust: SEO-подборки] 4dev.com: «3% или меньше» с оборота выплат, без подписки, для подрядчика 0%. Почти все RU-подборки 2026 г. продвигают именно 4dev — [sostav.ru](https://www.sostav.ru/blogs/289562/99531); [tenchat](https://tenchat.ru/media/5770834-alternativy-deel-v-2026-godu-5-platform-dlya-podryadchikov-i-vyplat-v-sng)

**Talent-маркетплейсы (модель Toptal):**
- [Г, low-trust] Toptal не раскрывает наценку; сторонние оценки клиентской наценки 20–50%+ (Tecla), для подрядчика комиссия 0%; выручка по оценкам от ~628 млн USD (2025) до «>1 млрд USD», надёжного источника нет — [bestjobsearchapps.com](https://bestjobsearchapps.com/articles/en/is-toptal-worth-it-in-2026-fees-markups-and-vetting); [litmus.lapaas.com](https://litmus.lapaas.com/learn/toptal-business-model)

### Inferences
- [Р] GP talentpay на подрядчика ≈ 208 EUR/мес ≈ 225–240 USD/мес (при EUR/USD ≈ 1,08–1,15). Это в **4,6–8 раз** выше подписки за contractor management у Deel/Remote/Oyster (29–49 USD) и ≈ 70% от CoR-тарифа Deel (325 USD). Текущая монетизация talentpay соответствует «премиум-CoR в сложной юрисдикции», а не массовому contractor management.
- [Р/Г] Неявный take rate talentpay. Если средняя выплата подрядчику 3 000–5 000 EUR/мес, то GP/оборот = 208 / (3 000…5 000) ≈ **4,2–6,9%**. Это сопоставимо с RUB-тарифами Solar Staff (5–6%) и верхом EasyStaff и в 3–6 раз выше Payoneer B2B (~1,8–1,9%) и Wise (0,52%). Распределение выплат клиента неизвестно, поэтому это гипотеза.
- [К] Ценовая эластичность: вне «сложных» коридоров с санкционным премиумом ставка 4–7% неконкурентоспособна. В «обычных» коридорах (LatAm, Индия, ЦВЕ) рынок держит ~1–3% all-in (FX + fee) или подписку 29–49 USD. При выходе в новые коридоры GP на подрядчика будет заметно ниже 2 500 EUR/год.
- [Р] При «нормальной» цене contractor management (49 USD ≈ 45 EUR/мес = 540 EUR/год) плюс FX ~1% от выплат 4 000 EUR/мес (≈ 480 EUR/год) GP на подрядчика ≈ 1 000 EUR/год. Тогда на 3–5 млн EUR GP нужно 3 000–5 000 подрядчиков вместо 1 200–2 000.

### Gaps
- Официальные прайс-листы Deel/Remote/Oyster/Multiplier/Papaya напрямую не открывались (данные со вторичных сайтов, проверка ~окт 2026).
- Официальной FX-наценки ни у Deel, ни у Remote нет. Mellow pricing не получен (mellow.io недоступен из среды).
- Не найдено информации о «Gozora». Возможно, название неточное или это малоизвестный игрок.
- Нет тарифов Wise Business на массовые выплаты (Batch payments) и Payoneer «Pay contractors» на уровне продукта.
- Papaya Global: тарифы на подрядчиков не собраны.

---

## 3. Структура выручки у пиров (платформа vs FX vs финуслуги/проценты)

### Takeaway
У платёжных компаний существенная часть выручки приходится на процентный доход по клиентским остаткам (float): у Payoneer около 22% в 2025 г. (26% в 2024), у Wise около 24% net revenue (FXC). Эта доля снижается вместе со ставками. Основная масса выручки — транзакционная/FX. Доля B2B у Payoneer быстро растёт (≈30% выручки без процентов). У HR-платформ (Deel/Remote) публичной разбивки нет: FX — «сантехника», но не раскрытая статья.

### Cited Findings
- [Ф] Payoneer FY2025: выручка 1 052,8 млн USD (+8%); выручка без процентов 821,2 млн (+14%, 2024: 720,9 млн); процентный доход 231,6 млн (−10%, 2024: 256,8 млн; снижение из-за ставок при росте клиентских средств +13%); capital advance income 7,7 млн (2024: 10,6 млн) — [Payoneer FY2025 release](https://investor.payoneer.com/static-files/f69403eb-17ed-46b0-b735-6f50be7a8c16)
- [Ф] Payoneer: выручка B2B SMB 237 млн USD (+28%); B2B ≈ 30% выручки без процентов (20% в 2023). Внимание: часть небазовой выручки (банковские партнёрства, FX), ранее относившаяся к SMB-продавцам маркетплейсов, переклассифицирована в B2B, поэтому +28% считается к пересчитанному 2024 г. — [Payoneer FY2025 release (SEC)](https://www.sec.gov/Archives/edgar/data/1845815/000110465926020081/payo-20260226xex99d1.htm); [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф] Payoneer: траты по картам 1,6 млрд USD в Q3 2025 (+19% г/г) и 1,6 млрд в Q4 2025 (+6% г/г) — [Payoneer Q3 2025](https://investor.payoneer.com/static-files/697f5e54-cb3c-4a17-806d-b20ac69b390f); [Payoneer FY2025](https://investor.payoneer.com/static-files/f69403eb-17ed-46b0-b735-6f50be7a8c16)
- [Ф] Wise FY2026: net revenue 2 502,8 млн USD (+19%); прибыль до налогов 660,4 млн USD; 18,9 млн активных клиентов (+21%); клиентские остатки 39,0 млрд USD (+40%) — [Wise FY26 results](https://www.proactiveinvestors.com/rns/details/1894879)
- [Ф] Wise FY2026 (GBP): underlying income 1 609,2 млн GBP (+18%); H1 FY26: underlying interest income (только первый 1% доходности) 91,5 млн GBP при underlying income 749,5 млн GBP; из них Business 34,2 млн, Personal 57,3 млн — [Wise Q4 FY26 TU](https://www.lse.co.uk/rns/WISE/q4-fy2026-trading-update-b6ejeicy3kvmlrx.html); [Wise H1 FY26](https://www.lse.co.uk/rns/WISE/fy26-half-year-results-h01va6hx15zmbr1.html)
- [Ф] FXC Intelligence: доля чистого процентного дохода Wise в net revenue снизилась с 26% (FY2024) до 24% (FY2026) — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-wise-fy-2026-earnings)
- [Ф, low-trust: аналитический чат Sacra] Тезис «Deel treats FX as plumbing»: FX как инфраструктура, а не профит-центр — [Sacra](https://sacra.com/chat/h/6a9992bb-0754-410a-8d31-f4553e36f40b/)
- [Ф, вендор] Mellow: годовой оборот €200M+, 230K+ активных подрядчиков, 1 500+ бизнесов (по сниппету llm-info); в мае 2026 запущен продукт Contractor Management «powered by Airwallex», по словам CEO — «двигатель роста Mellow в этом году» — [Mellow llm-info](https://mellow.io/llm-info); [Barchart/пресс-релиз](https://www.barchart.com/story/news/2104094/mellow-launches-contractor-management-powered-by-airwallex-to-simplify-how-companies-hire-and-pay-global-teams)

### Inferences
- [Р] Payoneer: доля процентного дохода = 231,6 / 1 052,8 = **22,0%** (2025); 256,8 / 977,7 = **26,3%** (2024).
- [Р] Payoneer: доля B2B SMB в выручке без процентов = 237 / 821,2 = **28,9%** (компания округляет до ~30%).
- [Р] Payoneer: take rate = 1 052,8 / 87 500 = 1,20%. Без процентов = 821,2 / 87 500 = **0,94%**. Чистая «транзакционная» монетизация глобального лидера < 1% от объёма.
- [Р] Wise: доля underlying interest income в H1 FY26 = 91,5 / 749,5 = **12,2%** (метрика underlying учитывает только первый 1% доходности, поэтому доля ниже, чем у FXC). Business = 34,2 / 91,5 = 37% процентного дохода.
- [Р] Wise: PBT-маржа = 660,4 / 2 502,8 = **26,4%**.
- [Р/Г] Mellow: при обороте €200M и take rate 3–5% (уровень CIS-платформ) выручка ≈ **€6–10 млн/год**. Это ориентир «соседа по рынку», выросшего из СНГ-коридора. Take rate Mellow неизвестен.
- [К] Перенос на talentpay. Стоимость float зависит от остатков и от того, позволяет ли юрисдикция/лицензия зарабатывать на них. В модели HK-CoR без e-money-лицензии этот рычаг, скорее всего, ограничен [Г]. Ближайшие рычаги — FX (уже есть), карты/кошельки для подрядчиков (interchange, у Payoneer карты — отдельная растущая линия) и early pay/advances.
- [Г] У HR-платформ (Deel, Remote) основная выручка — подписки EOR/payroll/contractor; FX и выплаты — вторичная, но нераскрытая линия. Публичных долей нет.

### Gaps
- Нет официальной разбивки выручки Deel/Remote/Rippling по линиям (подписка vs FX vs карты): компании частные.
- Не собрана выручка Payoneer от карт/финуслуг в абсолютных цифрах (только объём трат по картам).
- Нет точной полной годовой доли процентного дохода Wise по методике underlying за FY26 (только H1).
- Выручка/GP Mellow, Solar Staff, EasyStaff не найдены. Solar Staff как РФ-юрлицо, вероятно, публикует РСБУ (ГИР БО), но здесь это не проверялось.

---

## 4. Траектории роста пиров (ARR/выручка по годам) и рычаги роста

### Takeaway
Рост в 3–5x за 18–36 месяцев у лидеров был нормой. Deel вырос с 57 до 295 млн USD ARR за 2022 г. (×5,2), затем с ~295 млн до ~1,3 млрд к концу 2025 г. (оценка, ×4,4 за 3 года). Rippling вырос примерно ×1,9 за 10 месяцев 2025–2026 (оценки). Рычаги: расширение продуктовой линейки (contractor → EOR → global payroll → HRIS/IT/иммиграция), M&A (у Deel 15 сделок, ~400 млн USD к марту 2025), локальные юрлица и payroll-движки, продажа существующей базе. Тир-2 (Papaya, Oyster) после 2022 г. замедлился и сокращает штат. Payoneer за 2021–2025 вырос примерно ×2,2, причём заметную часть роста 2022–23 дал процентный доход.

### Cited Findings
- [Ф] Deel: 57 млн USD ARR на конец 2021 → 295 млн USD на конец 2022 (+417%); EBITDA-положителен с сентября 2022 — [TechCrunch, 23.01.2023](https://techcrunch.com/2023/01/23/remote-work-revolution-helps-deel-reach-295m-in-arr/embed/); [BusinessWire](https://www.businesswire.com/news/home/20230123005215/en)
- [Ф] Deel: run-rate 800 млн USD (февраль 2025, +70% г/г); 1 млрд USD run-rate в Q1 2025; до 500 млн USD выделено на M&A на 2025 г. (Reuters) — [Wikipedia](https://en.wikipedia.org/wiki/Deel,_Inc.); [AOL/Reuters](https://www.aol.com/news/deel-eyes-more-acquisitions-hitting-080541130.html); [Calcalist](https://www.calcalistech.com/ctechnews/article/mkl1xfyoe)
- [Ф] Deel: раунд 300 млн USD при оценке 17,3 млрд USD (октябрь 2025) — [OnlyCFO](https://www.onlycfo.io/p/deel-raises-300m-at-173b-valuation)
- [Г, оценка Sacra] Deel: ~1,3 млрд USD на конец 2025 г., ~1,5 млрд USD в июне 2026 г.; «$1,15 млрд/год, рост 70%+» — [Sacra](https://sacra.com/research/deel-at-1-15b-year-growing-70-yoy/); [Sacra c/deel](https://sacra.com/c/deel/)
- [Г, low-trust] Deel: валовая маржа ~85%, EBITDA-маржа 16% (2025) — вторичные блоги; другой источник отмечает, что модель Deel смешивает софт и низкомаржинальные сервисы — [hustlefund.vc](https://www.hustlefund.vc/post/angel-squad-deel-pre-ipo-shares-what-accredited-investors-should-know-in-2026)
- [Ф] Deel M&A: к марту 2025 г. 11 сделок примерно на 400 млн USD (cash + stock); всего 15 приобретений (payroll, иммиграция, комплаенс, IT, identity). Среди них PaySpace (payroll, март 2024), Zavvy, Hofy (IT), Assemble (компенсации), payroll-подразделение Safeguard Global (март 2025) — [Axios](https://axios.com/pro/fintech-deals/2025/03/11/deel-deal-spending-some-400m); [Deel blog](https://www.deel.com/blog/deel-acquires-safeguard-global-payroll-division/); [BusinessWire PaySpace](https://www.businesswire.com/news/home/20240305704396/en/Deel-Is-Acquiring-Payroll-Company-PaySpace); [BusinessCloud](https://businesscloud.co.uk/news/arsenals-sleeve-partner-deel-announces-15th-acquisition/)
- [Ф, low-trust: SEO] Deel предлагает выплаты подрядчикам в стейблкоинах USDC (через партнёрство со Stripe, 69 стран) и USDT в ряде регионов — [sostav.ru](https://www.sostav.ru/blogs/289562/109972)
- [Ф] Remote: >300 млн USD ARR и положительный денежный поток (май 2026); payroll-бизнес вырос >300% г/г; выручка на сотрудника +50% без роста штата (AI) — [Remote press](https://remote.com/news/remotes-modern-payroll-platform-surpasses-300-growth-fueling-ambitious-next-chapter-as-the-leading-global-employment-infrastructure); [TechCrunch, 27.05.2026](https://techcrunch.com/2026/05/27/payroll-startup-remote-says-it-grew-revenue-50-per-employee-without-adding-headcount/)
- [Ф] Rippling: Series G 450 млн USD при оценке 16,8 млрд USD (09.05.2025) — [SiliconANGLE](https://siliconangle.com/2025/05/09/workforce-management-startup-rippling-raises-another-450m-16-8b-valuation/)
- [Г, оценки] Rippling: ~570 млн USD выручки на момент раунда (май 2025); ~850 млн на конец 2025; ~1 млрд USD ARR в марте 2026 (+78% г/г; CNBC Disruptor 50 подтверждает «>1 млрд ARR») — [multiples.vc](https://multiples.vc/private-comps/rippling); [Sacra](https://www.sacra.com/c/rippling); [StockAnalysis](https://stockanalysis.com/private/rippling/)
- [Г, low-trust] Papaya Global: ~90 млн USD ARR (2021, по данным компании) → ~100 млн выручки (2023) → ~145 млн (2024, оценка Latka); сообщения о сокращениях в 2023 г. — [getlatka](https://getlatka.com/companies/papaya-global); [swotanalysis](https://www.swotanalysis.com/papaya-global)
- [Г, low-trust] Oyster: ~96,6 млн USD выручки (оценка, окт. 2024), оценка компании 1,2 млрд USD; штат 644 → 573 за год до ноября 2025 — [getlatka](https://getlatka.com/companies/oyster)
- [Ф] Payoneer: выручка 977,7 млн USD (2024) → 1 052,8 млн (2025); объём 87,5 млрд USD (+9%) — [Payoneer FY2025](https://investor.payoneer.com/static-files/f69403eb-17ed-46b0-b735-6f50be7a8c16)
- [Г, не проверено в сессии; по памяти модели] Payoneer: выручка ~473 млн USD (2021), ~628 млн (2022), ~831 млн (2023). Сверить с 10-K.
- [Ф] Wise: кросс-бордер объём 185,2 → 243,5 млрд USD (+31%), net revenue +19% (FY2026) — [Wise FY26](https://www.proactiveinvestors.com/rns/details/1894879)
- [Ф, вендор] Mellow: Contractor Management на инфраструктуре Airwallex (май 2026), 1 500+ клиентов — [Barchart](https://www.barchart.com/story/news/2104094/mellow-launches-contractor-management-powered-by-airwallex-to-simplify-how-companies-hire-and-pay-global-teams)
- [Ф] Solar Staff выходил на рынок США — [Financial IT](https://financialit.net/news/payments/freelance-payroll-solution-solar-staff-launches-usa)

### Inferences
- [Р] Deel 2022→2025: 1 300 / 295 ≈ **×4,4 за 3 года** (CAGR ≈ 64%). 2021→2022: 295 / 57 ≈ **×5,2 за 12 мес.** (пик remote-hiring-бума, нерепрезентативно для 2026).
- [Р] Rippling: 1 000 / 570 ≈ ×1,75 за ~10 мес. (оценки).
- [Р] Payoneer 2021→2025 ≈ 1 053 / 473 ≈ ×2,2 за 4 года (CAGR ≈ 22%), если цифра 2021 верна [Г].
- [Р] Papaya 2021→2024 ≈ 145 / 90 ≈ ×1,6 за 3 года (CAGR ≈ 17%), низкая достоверность. Oyster: плоский рост и сокращения.
- [К] Вывод для бенчмарка: ×3–5 за 18–24 мес. исторически достигали только лидеры категории в фазе бума или компании с агрессивным расширением продукта и M&A. Медианный игрок второго эшелона в 2023–2026 рос на 15–45% в год. Цель talentpay ×3–5 соответствует CAGR ≈ 73–124% за 2 года (√3 = 1,73; √5 = 2,24) [Р], что выше Deel 2023–2025 (~60–75%).
- [К] Повторяющиеся рычаги у пиров: (1) апсейл в соседний продукт с более высоким ARPU (contractor → EOR/CoR/payroll); (2) M&A ради локальных лицензий/юрлиц и payroll-движков; (3) партнёрская инфраструктура (Mellow + Airwallex) вместо собственной лицензионной сети; (4) новые рельсы (стейблкоины у Deel/Oyster); (5) операционная эффективность (Remote: +50% выручки на сотрудника за счёт AI).

### Gaps
- Нет аудированной выручки Deel/Remote/Rippling: все ARR — это run-rate компании или оценки Sacra.
- Нет данных о росте Mellow, Solar Staff, EasyStaff по годам.
- Траектория Multiplier (ARR) не найдена.
- Не проверено, как именно Mellow вырос из СНГ-коридора (доля не-СНГ подрядчиков).

---

## 5. Игроки в CIS/Россия-смежных коридорах; уходы из РФ-коридора и причины

### Takeaway
Глобальные игроки (Payoneer, Wise) ушли из РФ в 2022 г. из-за санкций и отключения от SWIFT. Deel сузил поддержку: внутри РФ только RUB, не принимает новых российских клиентов (low-trust), прекратил выводы на счета третьих лиц. Давление продолжается: 19-й санкционный пакет ЕС (конец 2025 г.) привёл к блокировке карт россиян без резидентства ЕЭЗ у Wise и ограничил выводы для «Individual»-подрядчиков из РФ у Mellow. Остались нишевые CIS-ориентированные платформы с процентной моделью 3–6% (Solar Staff, EasyStaff, 4dev, Mellow), у которых часто есть РФ-юрлицо или RUB-контур, и крипто-рельсы.

### Cited Findings
- [Ф, вторичный] Payoneer: прекратил приём заявок от связанных с РФ компаний в марте 2022 г., закрыл все ранее открытые счета к 16.12.2022; ранее прекратил выпуск карт на российские адреса — [American Banker](https://www.americanbanker.com/payments/list/these-payment-companies-are-cutting-off-russia); [IBS Intelligence](https://ibsintelligence.com/blogs/how-fintechs-are-reacting-to-russias-invasion-of-ukraine/)
- [Ф] Wise: приостановил переводы в/из РФ в начале 2022 г. (после решений по SWIFT) — [American Banker](https://www.americanbanker.com/payments/list/these-payment-companies-are-cutting-off-russia)
- [Ф] Wise (декабрь 2025): блокирует карты граждан РФ и Беларуси без документов о резидентстве/гражданстве ЕЭЗ или Швейцарии, ссылаясь на 19-й пакет санкций ЕС — [The Moscow Times, 01.12.2025](https://ru.themoscowtimes.com/2025/12/01/esche-odin-evropeiskii-platezhnii-servis-stal-blokirovat-karti-rossiyan-a181534)
- [Ф, вендор/комьюнити] Deel: поскольку банки сворачивают прямые USD/EUR-переводы в РФ, Deel поддерживает внутри РФ только RUB; российские подрядчики могут выводить средства в банки вне РФ через SWIFT и e-wallets (пост без даты) — [Deel community](https://community.deel.com/t5/about-using-deel/no-withdrawals-methods-are-available/td-p/4797)
- [Ф] Deel прекратил вывод средств на счета третьих лиц — [vc.ru](https://vc.ru/1057859-deel-perestal-vyvodit-sredstva-na-scheta-tretih-lic)
- [Ф, low-trust: SEO] Deel не берёт новых российских клиентов; для СНГ вне РФ упоминаются Deel и Native Teams — [tenchat](https://tenchat.ru/media/5770834-alternativy-deel-v-2026-godu-5-platform-dlya-podryadchikov-i-vyplat-v-sng)
- [Ф, вендор] Mellow, 19-й пакет ЕС: средства Mellow «никогда не касаются российской платёжной инфраструктуры»; изменения затрагивают выводы подрядчиков из РФ со статусом «Individual»; Mellow интегрирует e-wallet вне санкций ЕС/UK/US; инвойсы и офферы не затронуты — [Mellow sanctions page](https://mellow.io/app/sanctions)
- [Ф, вендор] Solar Staff: RUB-контур (5–6% для компании, вывод на карты «Мир» 2,5%), USD/EUR-сервисы с исключением России для части методов; юрлицо ООО «СОЛАР СТАФФ РУС»; удерживает 3% рекламного сбора РФ — [Solar Staff pricing](https://solarstaff.com/pricing); [Solar Staff help](https://help.solarstaff.com/en/articles/9239755-creating-and-paying-for-tasks)
- [Ф, low-trust] EasyStaff: ~3–6%, бесплатный вывод — [vc.ru](https://vc.ru/money/1532785-sravnenie-platform-dlya-rascheta-s-frilanserami-easystaff-deel-solar-staff-4dev)
- [Ф, low-trust] 4dev.com: ≤3%, без подписки; агрессивно продвигается в RU-SEO 2026 (sostav.ru, VK, TenChat, rabotaem.app) как замена Deel, Remote, Rippling, Papaya, Oyster, Native Teams, RiseWorks, GetOnTop для СНГ — [sostav.ru](https://www.sostav.ru/blogs/289562/99531); [rabotaem.app](https://rabotaem.app/post/3417-obzor-luchshih-platform-dlya-massovyh-vyplat-frilanseram-podryadchikam-i-ispolnitelyam-v-2026-godu)
- [Ф] Rippling публикует гайд «How to pay international contractors in Russia» — [Rippling blog](https://rippling.com/blog/how-to-pay-contractors-in-russia)

### Inferences
- [К] Причины ухода глобальных игроков — санкционный и комплаенс-риск (SWIFT, банки-корреспонденты, требования ЕС/UK/US к PSP), а не экономика коридора. Барьер для глобальных игроков одновременно даёт премиальную маржу нишевым (4–7% против 1–2% «нормального» рынка) и делает эту маржу хрупкой: каждый новый пакет санкций (19-й пакет ЕС, конец 2025 г.) отрезает рельсы.
- [К] Mellow — ближайший аналог «пути из СНГ-коридора в глобальную платформу»: 1 500+ клиентов, €200M+ оборота, партнёрство с Airwallex, отдельный продукт contractor management. При этом он продолжает испытывать санкционное давление на RU-выводы.
- [Г] Конкуренция в RU-коридоре усиливается за счёт SEO-агрессии 4dev и ценового якоря «≤3%». Это давит на take rate клиента даже в текущем коридоре, что дополнительно обосновывает диверсификацию.
- [К] Платформы с РФ-юрлицом (Solar Staff) работают в RUB-контуре и под российским регулированием (рекламный сбор, налоговые статусы). Игроки с зарубежными юрлицами (Mellow, talentpay HK) зависят от санкционных режимов ЕС/US/HK-банков.

### Gaps
- Нет первичных источников по текущему (2026) статусу Deel для РФ-подрядчиков (пост в комьюнити без даты).
- «Gozora» не найдена. Нет данных о HK/ОАЭ/Казахстан/Армения/Грузия-юрлицах конкурентов в РФ-коридоре.
- Нет данных о том, как CIS-платформы используют крипто-рельсы (USDT) официально. Есть только SEO-упоминания.
- Нет объёмов/выручки EasyStaff, 4dev, Solar Staff.

---

## 6. Бенчмарки валовой маржи (CoR / платежи)

### Takeaway
Платёжные платформы показывают ~84% «транзакционной маржи» (Payoneer: транзакционные издержки 15,7% выручки) и PBT-маржу ~26% (Wise). HR/EOR-лидеры по непроверенным данным держат ~85% gross margin (Deel), но эта цифра low-trust: EOR с локальными юрлицами и сервисной нагрузкой обычно маржинален ниже. Маркетплейсы талантов — Upwork 77,4% (2024). Модель talentpay (GP = commission + FX) по определению уже «gross profit». Более важная метрика для сравнения — GP/оборот (take rate) и contribution margin после опер. издержек на комплаенс и выплаты.

### Cited Findings
- [Ф] Payoneer: транзакционные издержки 15,7% выручки (FY2025) против 15,6% (2024) — [Payoneer FY2025](https://investor.payoneer.com/static-files/f69403eb-17ed-46b0-b735-6f50be7a8c16)
- [Ф] Wise FY2026: прибыль до налогов 660,4 млн USD при net revenue 2 502,8 млн USD; ориентир underlying PBT-маржи 13–16% (верх диапазона, с учётом затрат на двойной листинг; другая метрика) — [Wise FY26](https://www.proactiveinvestors.com/rns/details/1894879); [Wise Q4 FY26 TU](https://www.lse.co.uk/rns/WISE/q4-fy2026-trading-update-b6ejeicy3kvmlrx.html)
- [Г, low-trust] Deel: валовая маржа ~85%, EBITDA ~16% (2025); EBITDA-положителен с сентября 2022 г. (последнее подтверждено компанией) — [hustlefund.vc](https://www.hustlefund.vc/post/angel-squad-deel-pre-ipo-shares-what-accredited-investors-should-know-in-2026); [TechCrunch](https://techcrunch.com/2023/01/23/remote-work-revolution-helps-deel-reach-295m-in-arr/embed/)
- [Ф] Remote стал cash-flow positive при >300 млн USD ARR (май 2026) — [TechCrunch](https://techcrunch.com/2026/05/27/payroll-startup-remote-says-it-grew-revenue-50-per-employee-without-adding-headcount/)
- [Ф, вторичный] Upwork: валовая маржа 77,4% (2024) — [thinkinsights / Upwork IR](https://investors.upwork.com/static-files/e4a256ad-8d31-4683-a02f-878f76f9b076)

### Inferences
- [Р] Payoneer «транзакционная маржа» = 1 − 15,7% = **84,3%**. На take rate 1,20% это ≈ 1,01% от объёма, остающегося после прямых платёжных издержек (1,20% × 0,843).
- [Р] Wise PBT/net revenue = 26,4%.
- [К] Сравнение с talentpay. Если take rate клиента ≈ 4–7% от оборота (гипотеза п.2), а прямые издержки рельсов уже вычтены в GP, то GP на единицу оборота у talentpay в ~4–7 раз выше, чем у Payoneer (~1%). Это санкционная/комплаенс-премия, которая не переносится в «обычные» коридоры.
- [Г] Для чистого EOR (с локальными юрлицами, бухгалтерией, payroll-операциями) gross margin обычно заметно ниже 85% «софтового» уровня. Подтверждающих публичных цифр не найдено.

### Gaps
- Нет надёжных (аудированных) gross margin для Deel/Remote/Rippling/Papaya/Oyster/Multiplier.
- Нет маржинальности CIS-игроков (Solar Staff РСБУ не проверялась).
- Нет adjusted EBITDA Payoneer за 2025 г. и guidance 2026 в собранных данных (первоисточник недоступен из среды).
