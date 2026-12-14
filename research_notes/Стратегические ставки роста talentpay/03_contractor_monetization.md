# Монетизация контракторов (worker-side financial services) для talentpay: экономика, бенчмарки, ограничения

Метки: [Ф] факт с прямым источником; [К] косвенный факт/аналог с логикой переноса; [Р] расчёт (формула показана); [Г] гипотеза. Vendor-маркетинг и блоги вендоров помечены как "low-trust".
Контекст клиента (дано): ~400 контракторов, ~50 клиентов, GP ~1M EUR/год => ~2,500 EUR GP на контрактора в год; HK-юрлицо; основной коридор — Россия.
Технические ограничения сессии: прямые страницы payoneer.com, investor.payoneer.com и deel.com не открывались (сетевые ограничения среды), поэтому часть цифр Payoneer/Deel взята из поисковых выдержек первичных релизов (URL указаны) и из вторичных аналитиков (FXC Intelligence). Перед использованием в финальном отчёте ключевые цифры Payoneer желательно сверить с 10-K.
Допущение для пересчёта: 1 EUR = 1.15 USD [Г].

## 1. Сколько зарабатывают пиры на worker-side продуктах (Payoneer, Wise, Deel и др.): доход на пользователя, attach rates

### Takeaway
У публичных пиров worker-/account-side монетизация даёт порядка $20–40 на клиента в год по картам и $40–430 по процентному доходу на остатки, а весь ARPU Payoneer — $488 в год. Это примерно в 5 раз меньше, чем talentpay уже зарабатывает с одного контрактора (~2,500 EUR GP). Финуслуги для работника — это надстройка над ядром, а не замена ему. Процентный доход к тому же сильно зависит от ставок: в 2026 Payoneer ждёт падения на ~44%.

### Cited Findings
**Payoneer (FY2025)**
- [Ф] Выручка FY2025 $1,052.8M; выручка без процентного дохода $821.2M (+14% г/г); процентный доход $231.6M (−10% г/г), то есть ~22% выручки. — [Payoneer Q4/FY2025 release](https://www.payoneer.com/press/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results/); [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф] ARPU FY2025 $488 против $425 в 2024 (+15%). ARPU без процентного дохода +21% (по релизу компании). Investing.com пишет о +60%; вероятно, это ошибка: на звонке упоминался рост ICP ARPU "более чем на 50%" с 2023. — [Payoneer release](https://www.payoneer.com/press/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results/); [Investing.com](https://www.investing.com/news/company-news/payoneer-q4-2025-slides-record-annual-results-overshadowed-by-miss-93CH-4528539)
- [Ф] Активных ICP (клиенты с объёмом >$500 в месяц) 536 тыс. на Q4 2025 против 560 тыс. годом ранее (−4%). — [Finviz / Payoneer release](https://finviz.com/news/323073/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results); [Seeking Alpha PR](https://seekingalpha.com/pr/20415104)
- [Ф] Траты по картам Payoneer $6.1B за год (+18% г/г) за счёт роста трат на клиента. В июле 2025 продлён долгосрочный договор с Mastercard по мультивалютной карте. Выручку от карт отдельной строкой в найденных материалах я не нашёл. — [Finviz / Payoneer release](https://finviz.com/news/323073/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results)
- [Ф] Прогноз процентного дохода на 2026: >$130M против $231.6M в 2025. — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф] Модель оплаты Payoneer: получение средств с баланса другого клиента Payoneer бесплатно. Монетизируется вывод: по обзорам 1.2–4% при конвертации; для PHP до 2% сверх mid-market; с 2026 3% на вывод для пользователей в Пакистане. Годовая плата за карту $29.95. — [Payoneer fees](https://www.payoneer.com/about/fees/); [Merchant Maverick](https://www.merchantmaverick.com/reviews/payoneer-review/); [Express Tribune](https://tribune.com.pk/story/2543768/payoneer-imposes-3-withdrawal-fee-on-pakistani-users-raising-concerns-among-freelancers); [Wise blog (конкурент, low-trust)](https://wise.com/ph/blog/payoneer-fees)

**Wise (FY26, год до 31.03.2026)**
- [Ф] Чистая выручка $2,502.8M (+19%); процентный доход на остатки клиентов $806.1M (FY25: $758.3M); выручка от карт $391.6M (FY25: $280.5M); средства клиентов $39B (+40%); траты по картам $44B (+37%); ~19M клиентов (физлица и бизнес). — [Wise FY26 Results](https://owners.wise.com/news-releases/news-release-details/wise-fy26-results)
- [Ф] Структура чистой выручки (аналитика): cross-border 50%, карты 16%, прочее 10%, чистый процент 24%. В FY24 на cross-border приходилось 56%. Средняя доходность остатков снизилась с 3.9% до 3.0%. — [Investing.com](https://in.investing.com/news/company-news/wise-fy26-slides-31-volume-growth-amid-strategic-pricing-cuts-93CH-5471553)
- [Ф] Политика Wise по процентам: компания оставляет себе первый 1% доходности на покрытие расходов по счетам и 20% доходности сверх 1%, целевая доля для клиентов 80%. — [Wise FY26 Results](https://owners.wise.com/news-releases/news-release-details/wise-fy26-results)

**Deel**
- [Ф] Deel Advance: выплата до 30 дней раньше, без проверки кредитной истории, "не заём, без процентов". Аванс до $50 за выплату бесплатен. Доступен только верифицированным контракторам на контрактах Fixed / Pay-As-You-Go. — [Deel blog](https://www.deel.com/blog/introducing-deel-advance-get-your-paycheck-up-to-30-days-early/); [Deel: three ways to access money faster](https://www.deel.com/blog/three-ways-to-access-money-faster-with-deel/)
- [Ф] Новая Deel Card выпущена на Stripe Issuing и позволяет контракторам тратить баланс в стейблкоинах. У Deel также есть стейблкоин-кошелёк на Stripe ("hold, earn, and spend"). Две версии карты: мультивалютная (без FX-комиссии в 10 валютах) и стейблкоин-карта с кэшбэком. Точную дату запуска я не нашёл. — [Stripe newsroom: Deel Card](https://stripe.com/newsroom/news/stripe-powers-new-deel-card-that-lets-contractors-spend-their-earnings-in-stablecoins-globally); [Stripe newsroom: Deel & Stripe wallet](https://stripe.com/newsroom/news/deel-and-stripe)
- [К] Sacra описывает экспансию Deel в "contractor fintech" (кошелёк, карта, аванс) как стратегию монетизации исполнителей. Источник вторичный. — [Sacra](https://sacra.com/chat/h/7df3c71c-0cd9-4959-8ce0-cd3e89015edb/)

**EWA-провайдеры (США, B2C/B2B2C)**
- [Ф] DailyPay: перевод за 1–3 дня бесплатно, мгновенный $3.49 (размер зависит от работодателя). EarnIn: Lightning Speed $2.99–5.99 по одному источнику и $3.99–8.99 по другому. — [Chime enterprise blog (low-trust)](https://enterprise.chime.com/blog/best-earned-wage-access-providers-2026/); [Rise blog (low-trust)](https://www.riseworks.io/blog/daily-pay-vs-earned-wage-access)
- [Ф] Средняя комиссия employer-integrated EWA $2.60 за транзакцию и $69 на пользователя в год (CRS по данным CFPB 2024). — [CRS IF12727](https://sgp.fas.org/crs/misc/IF12727.pdf)
- [К] Южная Каролина, 2025: в среднем $4.52 комиссий и чаевых за транзакцию, $88.22 на пользователя в год. Цифры пересказаны в вендорском блоге, по первоисточнику я их не проверил. — [Rise blog (low-trust)](https://www.riseworks.io/blog/daily-pay-vs-earned-wage-access)
- [Ф] По публичным показаниям EarnIn, ~40% её выручки дают чаевые. — [Center for Responsible Lending testimony, CT 2025](https://www.cga.ct.gov/2025/badata/TMY/2025SB-01396-R000304-Burks,%20Monica,%20Policy%20Counsel-Center%20for%20Responsible%20Lending-Opposes-TMY.PDF)

### Inferences
- [Р] Карточная выручка Wise на клиента: $391.6M / 19M ≈ $20.6/год. Карточная выручка к тратам: $391.6M / $44B ≈ 0.89%. Это смешанная ставка: interchange + FX на тратах + комиссии за ATM и выпуск.
- [Р] Процентный доход Wise на клиента (gross): $806.1M / 19M ≈ $42/год. Доля чистого процента 24% × $2,502.8M ≈ $600M, то есть ≈ $32 на клиента.
- [Р] Процентный доход Payoneer на ICP: $231.6M / 536k ≈ $432/год. Это верхняя граница: доход генерируют все клиенты, а не только ICP, и у мерчантов остатки крупные. На 2026: $130M / 536k ≈ $243.
- [Р] Траты по картам Payoneer на ICP: $6.1B / 536k ≈ $11.4k/год. Это нижняя оценка на держателя карты, поскольку не все ICP держат карту.
- [Р] Весь ARPU Payoneer $488 ≈ 424 EUR ≈ 17% от текущего GP talentpay на контрактора (2,500 EUR). Даже полностью "Payoneer-подобный" набор worker-side монетизации добавил бы порядка 10–20% к GP/контрактора, а не кратный рост.
- [К] Процентный доход на остатках сильно зависит от ставок. Падение у Payoneer с $231.6M до >$130M (−44%) показывает, что yield нельзя считать "устойчивой" выручкой на горизонте 18–24 месяцев.
- [Г] Deel даёт EWA до $50 бесплатно. Значит, у глобальных EoR/CoR аванс выполняет роль удержания и привлечения в кошелёк, а не служит центром прибыли. Монетизация, вероятно, идёт через карту и стейблкоин-кошелёк (interchange/FX и float).

### Gaps
- Отдельная выручка от карт Payoneer, attach rate карты и доля клиентов с картой в найденных материалах отсутствуют (10-K не открылся).
- Remote, Revolut Business, Airwallex, Mercury, Upwork/Fiverr, Tapcheck, Branch, Wagestream: доход на пользователя и attach rates для worker-side продуктов в этой сессии не найдены. Эти компании либо частные, либо не раскрывают такие данные.
- Attach rate Deel Card / Deel Advance (доля контракторов, которые пользуются) не раскрыт.

## 2. Экономика EWA: комиссии, потери, капитал, регулирование (США/UK/ЕС) и применимость к контракторам

### Takeaway
EWA в США — продукт с малым чеком (~$2.60–4.50 за транзакцию, ~$69–88 на пользователя в год) и высокой возвратностью (~97% по advocacy-данным). Регулирование в США в декабре 2025 смягчилось: "covered EWA" не считается кредитом по TILA. Однако режим EWA строится вокруг верифицированной зарплаты работника. Для контракторов аналогом является аванс под подтверждённый инвойс (invoice advance / factoring), и это уже кредитный или полукредитный продукт с капиталом на балансе.

### Cited Findings
- [Ф] CFPB, Data Spotlight (июль 2024): иллюстративная APR типичной транзакции employer-partnered EWA составляет 109.5%. Выборка: 8 фирм, чуть меньше половины рынка employer-partnered. — [CFPB Data Spotlight](https://www.consumerfinance.gov/data-research/research-reports/data-spotlight-developments-in-the-paycheck-advance-market/); [CRS IF12727](https://sgp.fas.org/crs/misc/IF12727.pdf)
- [Ф] Без субсидии работодателя ~90% работников платили хотя бы одну комиссию, ~82% транзакций были платными (по пересказу данных CFPB 2024). — [Boostpoint (вторичный, low-trust)](https://boostpoint.com/earned-wage-access/)
- [Ф] Возвратность: EWA-фирмы обычно возвращают ~97% авансов через интеграцию с payroll или прямое списание. UW Evans School, июнь 2025; цифра восходит к advocacy-источникам и данным DFPI (Калифорния). — [UW Evans EWA Report](https://evans.uw.edu/wp-content/uploads/2025/08/EWA-report-1.pdf); [NCLC brief 2023](https://www.nclc.org/resources/data-on-earned-wage-advances-and-fintech-payday-loan-tips-show-high-costs-for-low-wage-workers/)
- [Ф] Пример из UW Evans: аванс $50 с комиссией $4 на 7 дней ≈ 417% APR. Чем меньше аванс, тем выше APR. — [UW Evans](https://evans.uw.edu/wp-content/uploads/2025/08/EWA-Report-1.pdf)
- [Ф] Хронология регулирования в США. Advisory opinion января 2025 отозван в мае 2025, что фактически восстановило позицию 2020 года. 23.12.2025 CFPB выпустил advisory opinion: "Covered EWA" не является кредитом по TILA/Reg Z; плата за ускорение и чаевые в обычном порядке не считаются finance charges. Proposed interpretive rule 2024 отозван. Условия "covered EWA": доступ только к уже заработанной зарплате; без андеррайтинга и оценки кредитного риска; без права регресса за невозврат; без репортинга в кредитные бюро. Opinion не обязателен для штатов, и штаты могут регулировать по-своему. — [CFPB AO PDF](https://files.consumerfinance.gov/f/documents/cfpb_earned-wage-access-advisory-opinion_2025-12.pdf); [Morrison Foerster](https://www.mofo.com/resources/insights/260107-cfpb-reestablishes-position-that-certain-earned-wage); [ABA Banking Journal](https://bankingjournal.aba.com/2025/12/cfpb-earned-wage-access-products-not-subject-to-truth-in-lending-act/); [K&L Gates](https://www.klgates.com/thought-leadership/To-Z-or-Not-to-Z-CFPB-Clarifies-the-Regulation-Z-Treatment-of-Certain-Earned-Wage-Access-Products-1-12-2026)
- [К] UK: по вторичному гиду, FCA в 2022 году заключила, что employer salary advance в пределах уже заработанного не является consumer credit. Типичная комиссия £1–2 за вывод. Wagestream в открытом письме называет EWA "не кредитом". Её отдельные workplace loans регулируются FCA как consumer credit с проверкой affordability. — [Kaeltripton guide (вторичный)](https://www.kaeltripton.com/earned-wage-access-uk/); [Wagestream open letter](https://wagestream.com/en/open-letter-2025-09-01); [Parliamentary question](https://www.parallelparliament.co.uk/question/75115/wagestream-loans)
- [Ф] HM Treasury 14.07.2026 опубликовал консультацию по модернизации регулирования платёжных услуг и e-money; охват EWA не подтверждён. — [Skadden](https://www.skadden.com/insights/publications/2026/07/hm-treasury-proposes-major-overhaul); [GOV.UK consultation](https://www.gov.uk/government/consultations/modernising-payment-services-regulation/modernising-payment-services-regulation-consultation)

### Inferences
- [К] Применимость к контракторам. Критерии CFPB опираются на "уже заработанную зарплату" и связь с работодателем или payroll. У CoR-платформы аналог — подтверждённый клиентом инвойс или акт: talentpay сама получает деньги от клиента и выплачивает контрактору. Аванс под одобренный инвойс с погашением из входящего платежа клиента структурно близок к EWA (низкий риск, автоматическое погашение). Юридически же это скорее B2B-авансирование или факторинг, и регулирование определяется юрисдикцией HK-сущности и страной контрактора, а не режимом CFPB для потребителей. [Г] Риск невозврата смещается с работника на клиента: неоплата или спор по инвойсу.
- [Р] Юнит-экономика аванса для контрактора talentpay, на одного пользующегося контрактора в год:
  - Формула: Net = n·A·f − n·A·L − (A·d/365·n)·k, где n — число авансов в год, A — сумма, f — комиссия, L — потери от принципала, d — средний срок в днях, k — стоимость капитала.
  - Base: n=6, A=€1,500, f=2%, L=0.2%, d=15, k=10% → 180 − 18 − 37 = €125 на пользователя. При adoption 15% это ≈ €19 на среднего контрактора.
  - High: n=10, A=€3,000, f=2%, L=0.3%, d=15, k=10% → 600 − 90 − 123 = €387 на пользователя. При adoption 30% ≈ €116 на среднего контрактора.
  - Low (Deel-like, бесплатный или фиксированный €3 × 10 раз, adoption 5%) → ≈ €1.5 на контрактора.
- [Р] Капитал под авансы при base: средний остаток на пользователя = 1,500 × 15/365 × 6 ≈ €370. На 400 контракторов при adoption 15%: 60 × €370 ≈ €22k рабочего капитала. В high: 120 × €1,233 ≈ €148k. Капитал небольшой, но для HK-сущности нужно проверить, не требуется ли лицензия money lender.
- [Г] 2% за 15 дней ≈ 49% APR эквивалента. Для B2B tech-контракторов с высоким доходом (а это ЦА talentpay) спрос на дорогие авансы, вероятно, ниже, чем у низкооплачиваемых почасовых работников в США. Основной сегмент EWA в США — именно они.

### Gaps
- Фактические charge-off rates из CFPB Data Spotlight я в выдержках не нашёл. 97% — оценка advocacy-источников.
- ЕС: специального режима EWA не найдено. Применимость Consumer Credit Directive 2 (CCD2) к EWA не проверена.
- Режим money lending в Гонконге (Money Lenders Ordinance) для B2B-авансов контракторам-нерезидентам в этой сессии не проверен.

## 3. Выпуск карт для кросс-бордер фрилансеров: экономика программы, партнёры, ограничения по географии (в т.ч. Россия и санкции)

### Takeaway
Карточная программа даёт в среднем ~0.9% от трат (benchmark Wise, вместе с FX) и ~$20 на клиента в год. В ЕС interchange ограничен 0.2/0.3%. Программа без собственной лицензии отдаёт BIN-спонсору 15–50% interchange и платит setup и минимумы. При 400 контракторах собственная программа нерентабельна, жизнеспособен только white-label с rev-share. Для резидентов РФ карты Visa/Mastercard от регулируемых западных эмитентов или крипто-карточных платформ фактически недоступны. Остаются UnionPay от немногих несанкционных банков РФ и карты банков третьих стран, но окно сужается: ограничения Казахстана в 2025, санкции ЕС против центральноазиатских банков в 2025 и почти 100 банков РФ в 2026.

### Cited Findings
- [Ф] ЕС: interchange ограничен 0.2% по дебету и 0.3% по кредиту. США: для эмитентов с активами ≥$10B Reg II = 21¢ + 5 bps (+1¢ fraud adjustment). Банки-спонсоры с активами <$10B получают неограниченный (Durbin-exempt) interchange, поэтому большинство neobank-программ строится на них. — [Codego glossary (vendor, low-trust)](https://codegotech.com/glossary/interchange-fee); [Growth Market Reports (low-trust)](https://growthmarketreports.com/report/bin-sponsorship-market)
- [К] Программ-менеджер обычно получает 50–85% gross interchange в зависимости от объёма, типа карты и затрат спонсора. Плюс setup fee, per-transaction fees и залог (collateral) под расчётный риск у спонсора. На prepaid-программах в юрисдикциях с жёстким капом экономика "намного тоньше". — [Cruel Critic substack](https://thecruelcritic.substack.com/p/the-bank-behind-the-fintech-card); [Private Law wiki](https://wiki.private.law/en/bin-sponsorship); [Aerapass (vendor)](https://aerapass.io/blog/card-issuing-platforms-for-fintechs-what-to-evaluate/)
- [Ф] Marqeta закрыла покупку TransactPay 31.07.2025 и получила e-money лицензии и BIN sponsorship в UK, Гибралтаре и EEA. — [Growth Market Reports (low-trust)](https://growthmarketreports.com/report/bin-sponsorship-market)
- [К] По оценке исследовательской фирмы, rev-share от interchange — крупнейшая модель дохода спонсоров (45% выручки 2025); 66% выручки спонсоров приходится на chartered banks. Источник единичный. — [Growth Market Reports](https://growthmarketreports.com/report/bin-sponsorship-market)
- [К] Interchange сам по себе часто не окупает крипто- и стейблкоин-карты. Нужны FX-маржа, подписки, спред при конвертации (vendor-блог). — [Fystack (vendor, low-trust)](https://fystack.io/blog/the-unit-economics-of-crypto-cards-why-interchange-isnt-enough-and-how-to-run-a-profitable-operation); [BlindPay (vendor)](https://blindpay.com/resources/more/how-stablecoin-card-issuers-make-money)
- [Ф] Rain (стейблкоин-эмиссия карт): в марте 2025 стала principal member Visa и привлекла $24.5M (Norwest). В августе 2025 Series B $58M (Sapphire). Затем Series C $250M (Iconiq) при оценке $1.95B, всего привлечено $338M. Rain может спонсировать и вести карточные программы во многих странах с расчётами в стейблкоинах. Список исключённых стран в источниках не указан. — [Fortune](https://fortune.com/crypto/2025/03/24/crypto-card-rain-funding-norwest-venture-partners/); [Decrypt](https://decrypt.co/337238/fintech-rain-raises-58-million-to-fuel-stablecoin-push-on-visa-network?.tsrc=rss); [Cointelegraph](https://cointelegraph.com/news/rain-stablecoin-platform-visa-member-250-million-raise)
- [Ф] Deel использует Stripe Issuing для карты контракторов, включая стейблкоин-баланс. — [Stripe newsroom](https://stripe.com/newsroom/news/stripe-powers-new-deel-card-that-lets-contractors-spend-their-earnings-in-stablecoins-globally)

**Россия и соседние юрисдикции**
- [Ф] Казахстан: крупнейшие банки в начале 2025 перестали выпускать карты иностранцам. Регулятор ограничил карты нерезидентов сроком 12 месяцев и пятью картами на клиента в одном банке. Россияне переключились на Узбекистан, Кыргызстан и Таджикистан. — [Kun.uz, 03.2025](https://kun.uz/en/news/2025/03/10/russians-turn-to-uzbekistan-for-card-tourism-following-kazakhstans-restrictions)
- [Ф] По Известиям (2026), россияне чаще всего оформляют карты в Казахстане, Узбекистане и Беларуси; в большинстве стран теперь требуется личный визит. — [Известия EN, 2026](https://iz.ru/en/node/2016688)
- [Ф] UnionPay: за рубежом работают карты лишь немногих банков РФ; по одному отчёту, по всей Европе и Азии работает только Азиатско-Тихоокеанский банк, который не под санкциями. Карты UnionPay Газпромбанка за рубежом неработоспособны после санкций. — [Известия EN](https://en.iz.ru/en/1924818/taibat-agasieva/unpaid-benefit-unionpay-cards-only-one-russian-bank-work-europe); [KD Partners](https://en.kdpartners.ru/legal-knowledge-base/legal-articles/sanctions_render_gazprombank's_unionpay_cards_unusable_abroad/)
- [Ф] Июль 2026: новые санкции ЕС против почти 100 российских банков затронули ключевые маршруты переводов для уехавших россиян, в том числе два из трёх банков, выпускающих UnionPay в РФ. Сохранится ли их работа с UnionPay, неясно. — [Meduza, 24.07.2026](https://meduza.io/en/feature/2026/07/24/eu-sanctions-on-nearly-100-russian-banks-disrupt-key-money-transfer-routes-used-by-russians-who-left-after-the-full-scale-invasion)
- [Ф] Пакет ЕС октября 2025 ввёл запрет на транзакции с двумя кыргызскими банками и казахстанским филиалом ВТБ. Банковский и крипто-сектор Центральной Азии всё чаще попадает под санкции ЕС, UK и США. — [The Diplomat, 10.2025](https://thediplomat.com/2025/10/more-central-asian-banks-sanctioned-by-the-eu/)
- [К] Гайды 2026 года называют для россиян карты банков Казахстана, Армении, Грузии и Узбекистана, а также виртуальные карты через криптобиржи, без деталей. Источник низкого качества. — [Marix guide (low-trust)](https://marix.app/library/guides/international-card-russians-2026)
- [К] Mir: внутренняя платёжная система РФ, за рубежом практически не принимается после санкций. — [Wikipedia: Mir](https://en.wikipedia.org/wiki/Mir_(payment_system))

### Inferences
- [Р] Карточная выручка на среднего контрактора, формула: attach × годовые траты × чистая ставка (net после доли BIN-спонсора и процессинга, вместе с FX-маржой на тратах):
  - Low: 15% × €6k × 0.4% ≈ €3.6
  - Base: 35% × €12k × 0.8% ≈ €34. Ставка 0.8% выбрана чуть ниже бенчмарка Wise 0.89% (gross).
  - High: 60% × €20k × 1.2% ≈ €144. Предполагает FX-наценку на тратах в валюте, отличной от баланса, и non-EEA/US-exempt interchange.
- [Р] На всю базу при base: 400 × €34 ≈ €13.6k в год. Это, вероятно, ниже минимальных платежей и setup собственной программы ([Г]: минимумы программ-менеджеров не раскрыты). Вывод: только white-label с готовой карточной платформой (rev-share, без минимумов) или партнёрство с кошельком вроде Payoneer или Rain-подобных стейблкоин-эмитентов.
- [Г] Резиденты РФ. Западные BIN-спонсоры, Visa principal members (включая Rain и Stripe Issuing), а также Nium, Airwallex и Marqeta связаны санкционным комплаенсом. Выпуск карт резидентам РФ через них практически исключён. Карточный продукт talentpay реалистичен только для контракторов вне РФ, в том числе для релокантов с ВНЖ в Сербии, Грузии, Армении, Казахстане и ЕС. Даже для них возможны ограничения по гражданству РФ.
- [Г] Каналы "карта банка третьей страны для россиянина" нестабильны: Казахстан 2025, санкции ЕС 2025–2026. Строить на них продукт с выручкой — высокий регуляторный и репутационный риск для HK-сущности, которая работает с западными PSP и банками.

### Gaps
- Публичные тарифы BIN-спонсоров и программ-менеджеров (Marqeta, Nium, Rapyd, Airwallex, Stripe Issuing) по setup и минимумам в этой сессии не найдены: они раскрываются только по запросу.
- Межрегиональные кап-ставки interchange (non-EEA карта в EEA, CNP) и interchange в HK/APAC из первоисточников Visa/Mastercard не получены.
- Не проверено по первоисточнику: запрет ЕС (Регламент 833/2014, ст. 5b) на услуги крипто-кошельков, счетов и кастодиальные услуги гражданам и резидентам РФ, независимо от размера. Это ключевое ограничение для стейблкоин-кошелька и карты для россиян; требует юридической проверки.
- Политика Rain и Stripe Issuing по странам (sanctioned / high-risk jurisdictions) явно не найдена.

## 4. Страхование для фрилансеров (здоровье, доход): комиссии embedded-дистрибуции, примеры

### Takeaway
Embedded-страхование даёт дистрибутору обычно 15–30% премии (низкодоверенные источники). Attach у добровольного страхования среди фрилансеров невысокий. При премии €500–2,400 в год и attach 3–15% вклад на среднего контрактора составляет единицы, максимум десятки евро. SafetyWing — страховщик и MGA с прямыми продажами, а не пример комиссионной дистрибуции.

### Cited Findings
- [К] Embedded-модель: платформа получает от страховщика wholesale-тариф и сама ставит розничную цену, спред — её маржа. По менее авторитетному источнику, типичная комиссия 15–30% премии. — [Curacel (vendor, low-trust)](https://www.curacel.co/post/blog-5-revenue-models-embedded-insurance); [Insurance Thought Leadership](https://www.insurancethoughtleadership.com/ecosystems/9-keys-embedded-insurance)
- [К] Индия (IRDAI): средняя комиссия по групповому медстрахованию ~12%, максимальная средняя по страховщику 32%. Другой материал упоминает пиковую комиссию дистрибутору до 93%. Рынок не сопоставим напрямую. — [Moneylife](https://www.moneylife.in/article/insurance-commissions-soar-to-38-percentage-distributor-posts-44-percentage-profit-on-commission-income-irdai-chief-ajay-seth-questions-value-to-policyholders/81820.html)
- [Ф] SafetyWing: выручка >$1M в 2019, $12M в 2021 (CB Insights), $24M по словам основателя (апрель 2023). Nomad Insurance стоила $45 в месяц ($35 на запуске). — [CB Insights](https://www.cbinsights.com/company/safetywing/financials); [Latka (low-trust)](https://getlatka.com/blog/how-safetywing-grew-to-24-million-revenue-by-revolutionizing-digital-nomad-insurance)
- [К] FCA Market Study MS24/1 о цепочках дистрибуции и комиссиях в UK general insurance — полезный первоисточник по take rates посредников (в сессии не разобран). — [FCA MS24/1 Annex 1](https://www.fca.org.uk/publication/market-studies/ms24-1-annex-1.pdf)

### Inferences
- [Р] Страховой доход на среднего контрактора = attach × премия × комиссия:
  - Low: 3% × €500 × 15% ≈ €2
  - Base: 8% × €1,200 × 20% ≈ €19
  - High: 15% × €2,400 × 25% ≈ €90
- [Р] Ориентир премии: Nomad Insurance $45 в месяц × 12 = $540 ≈ €470 в год, отсюда low-сценарий. Полноценное международное медстрахование для удалёнщиков дороже; [Г] €1,200–2,400 в год.
- [Г] Для контракторов-резидентов РФ международные страховщики обычно ограничивают покрытие или продажу (санкционный комплаенс, расчёты). Продукт релевантнее для релокантов и контракторов из других стран.
- [Г] Страхование полезнее как часть client-side пакета "benefits for contractors", который оплачивает клиент. По найденным данным, у Deel benefits продаются работодателям, но цифр по этому сегменту не найдено. Это сдвигает выручку на клиентскую сторону.

### Gaps
- Данные по attach rate страхования у Deel, Remote, Genki и SafetyWing среди контракторов не найдены.
- Лицензирование страхового посредника в HK (Insurance Authority) для продаж нерезидентам не проверено.

## 5. Доходность на остатках (USD) и стейблкоин-кошельки: модели выручки и регуляторные ограничения

### Takeaway
Float на остатках — самый крупный worker-side источник выручки у Wise (24% net revenue) и Payoneer (22%). Но он требует, чтобы деньги лежали на платформе, а для этого нужны лицензия на хранение средств и сейфгардинг. Выручка процикличная: падает со ставками. У CoR, где контрактор сразу выводит деньги, средний остаток мал. Стейблкоин-yield: в США по GENIUS Act эмитент не может платить проценты, а посредники (биржи) пока используют "rewards"-лазейку. В HK с 01.08.2025 эмиссия фиат-стейблкоинов лицензируется HKMA, и предлагать стейблкоины розничным клиентам HK могут только лицензированные лица.

### Cited Findings
- [Ф] Wise: средняя доходность на остатках снизилась с 3.9% до 3.0%, средние остатки выросли на 36% до ~$30B. Компания удерживает первый 1% и 20% доходности сверх него. — [Investing.com](https://in.investing.com/news/company-news/wise-fy26-slides-31-volume-growth-amid-strategic-pricing-cuts-93CH-5471553); [Wise FY26](https://owners.wise.com/news-releases/news-release-details/wise-fy26-results)
- [Ф] Payoneer: процентный доход $231.6M в 2025 (−10%), прогноз >$130M в 2026. — [FXC Intelligence](https://www.fxcintel.com/research/reports/ct-payoneer-q4-2025-earnings)
- [Ф] GENIUS Act (США) запрещает эмитентам платить доходность держателям; запрет касается эмитентов, а не посредников. Coinbase и PayPal продолжают давать rewards. Финальное правило OCC сохраняет прямой запрет для эмитентов, убирает презумпцию против third-party rewards и рассматривает схемы case-by-case. Clarity Act (застрял в Сенате) разрешил бы activity-based rewards; банки называют это "backdoor yield". — [Columbia Blue Sky Blog, 01.2026](https://clsbluesky.law.columbia.edu/2026/01/23/closing-the-stablecoin-yield-loophole-in-the-post-genius-era/?amp=1); [Decrypt](https://decrypt.co/333472/coinbase-paypal-stablecoin-rewards-genius-prohibitions-how?.tsrc=rss&amp=1); [American Banker](https://www.americanbanker.com/news/occ-leaves-room-for-stablecoin-yield-maneuvers-in-final-rule); [CRS IF13174](https://www.everycrsreport.com/reports/IF13174.html)
- [Ф] Hong Kong Stablecoins Ordinance действует с 01.08.2025. Лицензия HKMA нужна для эмиссии фиат-стейблкоинов в HK и для HKD-стейблкоинов за рубежом. Активный маркетинг публике HK тоже требует лицензии. Розничным клиентам HK можно предлагать только стейблкоины лицензированных эмитентов и только через назначенные лицензированные учреждения. — [HKMA](https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/stablecoin-issuers); [Linklaters](https://www.linklaters.com/insights/blogs/fintechlinks/2025/august/hong-kong-launches-new-stablecoin-regime); [Davis Polk](https://www.davispolk.com/insights/client-update/hong-kong-s-new-stablecoin-licensing-and-regulatory-regime)
- [Ф] Deel строит стейблкоин-кошелёк на Stripe, чтобы контракторы могли "hold, earn, and spend". — [Stripe newsroom](https://stripe.com/newsroom/news/deel-and-stripe)

### Inferences
- [Р] Удерживаемая маржа по модели Wise при доходности 3.0%: 1% + 20% × (3.0% − 1%) = 1.4% годовых от среднего остатка.
- [Р] Доход на среднего контрактора = средний остаток × удерживаемый спред:
  - Low: €500 × 1.0% ≈ €5 (контракторы выводят сразу)
  - Base: €2,000 × 1.5% ≈ €30
  - High: €6,000 × 2.5% ≈ €150 (кошелёк становится основным счётом; спред выше, так как пользователю не передаётся доходность)
- [К] Бенчмарк сверху: Payoneer ≈ $432 на ICP в 2025 и ≈ $243 в 2026. Это достижимо только при модели "кошелёк как операционный счёт", где деньги лежат неделями.
- [Г] Для talentpay (HK) хранение средств контракторов с доходностью, скорее всего, требует лицензии SVF (HKMA) либо партнёрской схемы, где средства держит лицензированный партнёр (EMI/банк) и делится доходом. Для стейблкоин-кошелька — партнёр-кастодиан вне HK-ритейла. Для россиян — см. открытый вопрос о запрете ЕС на крипто-кошельки (раздел 3, Gaps).
- [Г] Доходность на USD-остатках может также стать конкурентным оффером для удержания контракторов, особенно из стран с нестабильной валютой. Тогда выручка ближе к low-сценарию, потому что большая часть доходности уходит пользователю.

### Gaps
- Требования SVF и MSO в HK для кошелька с остатками и выплатами нерезидентам в этой сессии не проверены.
- Данных о среднем остатке на контрактора у CoR/EoR-платформ (Deel, Remote) не найдено.

## 6. Позволяет ли worker-side монетизация модель "бесплатно для клиента"? Примеры и применимость к B2B-выплатам контракторам

### Takeaway
Да, но только при масштабе и когда кошелёк становится основным счётом получателя. У Payoneer получение платежа бесплатное, а платит получатель при выводе (1.2–4%) и за карту ($29.95 в год). Wise монетизирует обе стороны, и около 40% его net revenue приходится на карты и проценты. Для talentpay заменить ~2,500 EUR GP на контрактора за счёт финуслуг для работника нельзя: даже весь ARPU Payoneer (~€420) покрывает около 17%. Реалистичный вариант — перенести часть FX-спреда или комиссии с клиента на контрактора (по-прежнему выплатная монетизация) и добавить финуслуги как надбавку в 4–20%.

### Cited Findings
- [Ф] Payoneer: "receive from another Payoneer customer — Free". Комиссии при получении с маркетплейсов зависят от маркетплейса. Монетизация на выводе: 1.2–4% по обзорам, 2% для PHP, 3% для Пакистана с 2026. Годовая плата за карту $29.95. — [Payoneer fees](https://www.payoneer.com/about/fees/); [Merchant Maverick](https://www.merchantmaverick.com/reviews/payoneer-review/); [Express Tribune](https://tribune.com.pk/story/2543768/payoneer-imposes-3-withdrawal-fee-on-pakistani-users-raising-concerns-among-freelancers)
- [Ф] Payoneer: ARPU $488; процентный доход 22% выручки; число ICP снижается (−4%) при росте ARPU. Компания повышает монетизацию на клиента, а не базу. — [Payoneer release](https://www.payoneer.com/press/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results/); [Finviz](https://finviz.com/news/323073/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results)
- [Ф] Wise: доля cross-border в net revenue снизилась с 56% (FY24) до 50% (FY26). Карты и процент вместе ~40%. Компания при этом снижает цены на переводы ("strategic pricing cuts"). — [Investing.com](https://in.investing.com/news/company-news/wise-fy26-slides-31-volume-growth-amid-strategic-pricing-cuts-93CH-5471553)
- [Ф] Deel даёт контракторам бесплатный аванс до $50, мультивалютную и стейблкоин-карту с кэшбэком. Worker-side продукты встроены в EoR/CoR-платформу, клиентская подписка сохраняется. — [Deel blog](https://www.deel.com/blog/introducing-deel-advance-get-your-paycheck-up-to-30-days-early/); [Stripe newsroom](https://stripe.com/newsroom/news/stripe-powers-new-deel-card-that-lets-contractors-spend-their-earnings-in-stablecoins-globally)

### Inferences
- [К] Wise показывает, что выручку от карт и остатков можно использовать для субсидирования снижения цены перевода. Но это работает при $39B остатков и $44B трат. При 400 контракторах и base-сценарии worker-side выручка ≈ €40k в год (раздел 7), то есть около 4% текущего GP. Такой суммы недостаточно для существенного снижения клиентской комиссии.
- [Г] Payoneer-модель "бесплатно для плательщика" в B2B CoR работает, если комиссия платформы фактически переезжает к контрактору через спред при выводе. Для talentpay это прежде всего ценовая переупаковка существующего FX-дохода, а не новая выручка. Её смысл — снизить видимую цену для клиента и ускорить привлечение клиентов.
- [Г] Устойчивый "free for clients" в CoR возможен только при доходе с контрактора, сопоставимом с текущим GP (~€2,500). Для этого нужен оборот через кошелёк и карту порядка €50–100k в год на контрактора при марже 2.5–5%, то есть та же логика FX и выплат, а не EWA или страхование.

### Gaps
- Прямых кейсов B2B CoR/EoR-платформ с полностью бесплатной клиентской моделью, финансируемой worker-side доходом, не найдено. Модели Upwork и Fiverr (fees с фрилансера) в сессии не проверены.
- Ценовая эластичность контракторов к переносу комиссий (отток на альтернативные рельсы, в т.ч. крипту) не исследована.

## 7. Бенчмарк прироста GP на контрактора (low/base/high) и что нужно, чтобы сдвинуть ~2,500 EUR

### Takeaway
[Р] Полный набор worker-side финуслуг (карта, остатки, аванс, страхование) даёт ≈ €12 (low) / €100 (base) / €500 (high) GP на среднего контрактора в год, то есть +0.5% / +4% / +20% к текущим ~2,500 EUR. При 400 контракторах это €5k / €40k / €200k в год против цели +€2–4M (рост в 3–5 раз). Финуслуги для работника — инструмент удержания и дифференциации с ограниченным вкладом в GP. Основной рост в 3–5 раз должен идти от количества контракторов и клиентов. Для резидентов РФ большинство продуктов (карты, стейблкоин-кошелёк, международное страхование) через регулируемых партнёров практически недоступно.

### Cited Findings
- [Ф] Ключевые входные бенчмарки (см. разделы 1–5): Wise карта ≈ 0.89% от трат и ≈ $20.6 на клиента; процент ≈ $42 gross на клиента; удержание 1% + 20%. Payoneer: ARPU $488, процент ≈ 22% выручки. EWA ≈ $69–88 на пользователя в год. Embedded-страхование: комиссия 15–30% (low-trust). — [Wise FY26](https://owners.wise.com/news-releases/news-release-details/wise-fy26-results); [Payoneer release](https://www.payoneer.com/press/payoneer-reports-fourth-quarter-and-full-year-2025-financial-results/); [CRS IF12727](https://sgp.fas.org/crs/misc/IF12727.pdf); [Curacel](https://www.curacel.co/post/blog-5-revenue-models-embedded-insurance)

### Inferences
**[Р] Сводная модель, EUR GP на среднего контрактора в год (не на пользователя продукта):**

| Продукт | Low | Base | High | Формула / ключевые допущения |
|---|---|---|---|---|
| Карта (interchange + FX на тратах, net) | 3.6 | 34 | 144 | attach × траты × net rate: 15%×6k×0.4% / 35%×12k×0.8% / 60%×20k×1.2% |
| Доход на остатках (float) | 5 | 30 | 150 | ср. остаток × удерживаемый спред: 500×1% / 2,000×1.5% / 6,000×2.5% |
| Аванс под инвойс (EWA-аналог), net потерь и капитала | 1.5 | 19 | 116 | adoption × (n·A·f − n·A·L − A·d/365·n·k); см. раздел 2 |
| Страхование (комиссия) | 2 | 19 | 90 | attach × премия × комиссия: 3%×500×15% / 8%×1,200×20% / 15%×2,400×25% |
| **Итого** | **≈12** | **≈102** | **≈500** | сумма |
| % к текущему GP 2,500 | 0.5% | 4% | 20% | итого / 2,500 |
| На базу 400 контракторов, €/год | ≈5k | ≈41k | ≈200k | итого × 400 |
| Доля от цели +€2M (3x) | 0.2% | 2% | 10% | (итого × 400) / 2M |

- [Р] Проверка против Payoneer: весь ARPU $488 ≈ €424 близок к high-сценарию (€500). High по сути означает "talentpay становится основным финансовым счётом контрактора". Для нишевой CoR-платформы на 400 человек это маловероятно на горизонте 18–24 месяцев [Г].
- [Р] Затраты на запуск (оценка, [Г], прямых прайсов нет). Карта white-label с rev-share: €0–50k на интеграцию и комплаенс. Собственная программа с BIN-спонсором: setup плюс минимумы плюс залог, вероятно, €100k+. Капитал под авансы: ≈ €22k (base) / €148k (high) рабочего капитала (раздел 2). Лицензии HK (SVF, money lender, страховой посредник) — время и юристы. При base-выручке ≈ €41k в год окупаемость собственной программы не достигается. Единственная разумная модель — партнёрская, с rev-share.
- [Г] Что сдвигает GP на контрактора заметно сильнее: (1) расширение FX-спреда и комиссий за вывод на стороне контрактора по модели Payoneer (1.2–4% от вывода) — при выплатах контрактору €50–70k в год каждый 1 п.п. даёт €500–700; (2) мультивалютный кошелёк с удержанием средств, который даёт float и FX при тратах; (3) client-side benefits (страхование и пособия, оплачиваемые клиентом) как продукт с наценкой.
- [Г] География. Для резидентов РФ санкционный комплаенс партнёров (Visa/Mastercard principal members, Stripe, Rain, западные EMI) делает карты и стейблкоин-кошельки практически недоступными; UnionPay-каналы сужаются (санкции ЕС 07.2026). Worker-side продукты реалистичны в первую очередь для контракторов вне РФ: СНГ-релоканты, LatAm, Азия, Восточная Европа. Поскольку рост в РФ-коридоре вне scope, это согласуется с диверсификацией базы. Но существующие ~400 контракторов (преимущественно РФ-коридор) эти продукты в большинстве не смогут использовать. Реальный прирост на текущей базе ближе к low-сценарию.

### Gaps
- Нет данных talentpay о среднем объёме выплат на контрактора, о доле нерезидентов РФ и о средней задержке между поступлением и выводом. Это ключевые параметры модели; модель следует перекалибровать на внутренних данных.
- Нет публичных прайсов программ-менеджеров (setup, минимумы, rev-share) для HK-сущности.
- Attach rates для worker-side продуктов в CoR/EoR (Deel, Remote) публично не раскрыты. Входные параметры attach в модели — гипотезы [Г].
