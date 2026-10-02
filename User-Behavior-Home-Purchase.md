# Поведение покупателей квартир: сколько объектов смотрят до покупки

*Продуктовое исследование для FlatSense (issue [#53](https://github.com/den-is-coding/flat-sense/issues/53)). Дата: октябрь 2026. Метод: web-исследование открытых источников, только публичные данные; у каждой цифры — источник и год. Цель — обосновать лимиты бесплатного тарифа (гость / бесплатный пользователь).*

## TL;DR

- Прямой публичной метрики «сколько объявлений просматривает покупатель до сделки» **не публикует ни одна площадка** (Циан, Авито, Домклик, Яндекс) — воронка просмотров закрыта в платных кабинетах продавца. Это одновременно и проблема, и продуктовая возможность для FlatSense.
- Лучшие опорные цифры: **20–25 офлайн-просмотров** на покупателя без риелтора (Циан/«Самолет Плюс», 2024), **медиана 7 объектов / 10 недель** поиска в США (NAR 2024, из них 2 — только онлайн), **~80 просмотров объявлений на активного пользователя в месяц** (расчёт из данных Авито 2019).
- Активная фаза поиска: **1–6 месяцев**, при этом 1,5–5 часов в день просмотров в пиковые периоды. Полный цикл «от идеи до сделки» — до 3 лет, но активный просмотр сосредоточен в последних 1–3 месяцах.
- Инвесторы анализируют на **порядки больше объектов**, чем покупатели «для себя» (сообщество инвесторов: «проанализируй 100 сделок до первой покупки»); доля инвесторов на рынке РФ растёт (7–23% в течение 2026 г. по данным застройщика).
- Практики лимитов аналогов: самый близкий аналог (DealCheck) даёт **15 сохранённых анализов одновременно** бесплатно; российские AI-сервисы — 3–5 генераций в день; Циан продаёт проверки поштучно.
- **Рекомендация для FlatSense** (финальный раздел): гость — 3 проверки, бесплатный — **12–15 проверок в месяц** с сохранением истории.

---

## 1. Сколько объектов просматривает покупатель до покупки

### 1.1 Офлайн-просмотры (визиты)

| Цифра | Рынок | Источник, год |
|---|---|---|
| **20–25 квартир** вживую — покупатель без риелтора | РФ | [Циан по данным «Самолет Плюс», 08.2024](https://www.cian.ru/novosti-na-poisk-i-pokupku-kvartiry-uhodit-do-polugoda-336272) |
| «В среднем покупатель лично просматривает 20–25 квартир» | РФ | [Est-a-Tet (н/д)](https://www.estatet.ru/articles/kak-dolgo-ya-tebya-iskala-za-skolko-mesyatsev-rossiyane-pokupayut-kvartiru) — вероятно, тот же первоисточник, что и выше |
| Медиана **7 объектов**, из них **2 — только онлайн** (в 2023: 11, из них 4) | США | [NAR Profile of Home Buyers and Sellers, 2024](https://www.lirealtor.com/docs/default-source/default-document-library/2024_profile_of_home_buyers_and_sellers_report_final.pdf) |
| Классический ориентир «**10 домов за 10 недель**» | США | NAR, издания ~2018–2019 (устарело; актуально 7/10 недель) |

Оговорки: цифра 20–25 — экспертная оценка «Самолет Плюс» через «Известия», без опубликованной методологии; NAR — репрезентативный опрос (транзакции 07.2023–06.2024). Разрыв РФ/США частично объясним: в РФ 85–90% сделок на вторичке идут через риелторов ([Циан, 2024](https://www.cian.ru/novosti-na-poisk-i-pokupku-kvartiry-uhodit-do-polugoda-336272)), а NAR считает всех покупателей.

### 1.2 Онлайн-просмотры объявлений

Прямой метрики нет — Циан держит статистику просмотров в платном «Статистика для профи» ([Циан, 2024–2025](https://www.cian.ru/novosti-statistika-dlja-profi-338309)), Авито и Домклик аналогично. Доступные прокси:

| Прокси | Цифра | Источник, год |
|---|---|---|
| Просмотры объявлений на активного пользователя Авито в месяц (расчёт: 2,66 млрд просмотров / 32,5 млн пользователей) | **~80/мес** | [РБК-Недвижимость по данным Авито, 2019](https://realty.rbc.ru/news/5d67d0239a7947d1b576e370) — старые данные, расчёт наш, не Авито |
| «Покупатель изучает 20–30 объявлений до первого звонка» (эвристика агентского сообщества, не подтверждена) | 20–30 | [VK-статья, н/д](https://m.vk.com/@agile_transform-kak-bystro-prodat-nedvizhimost-9-rabochih-strategii-kotorye) — низкая надёжность |
| Из 7 объектов NAR **2 смотрят только онлайн** (нижняя граница «онлайн-отсеянных») | 2–5 | [NAR 2024](https://www.lirealtor.com/docs/default-source/default-document-library/2024_profile_of_home_buyers_and_sellers_report_final.pdf) |

**Осторожная оценка**: до покупки покупатель просматривает **несколько десятков — несколько сотен карточек** онлайн (навигация/фильтры/сравнение), из которых 20–25 доходят до офлайн-просмотра, и 1 становится покупкой. Точной публичной цифры не существует; для продукта важен порядок величины, а он — «десятки минимум, сотни у вовлечённых».

### 1.3 Поведение на площадках

- **78% покупателей изучают объявления сразу на нескольких площадках** (Авито 66%, ЦИАН 59%, Домклик 55%, Яндекс 39%); 52% хотят видеть всё на одном ресурсе; 25% не могут оценить справедливую стоимость — [ОМИ по заказу Авито, n=1050, 12.2025](https://www.omirussia.ru/knowledge/news/137).
- 92% изучают жильё онлайн до покупки (Авито, 2019 — [РБК](https://realty.rbc.ru/news/5d67d0239a7947d1b576e370)).
- 58% проверяют рейтинг продавца, 53% доверяют бейджам «проверено» (опрос Авито, n=10 000 — [Lenta.ru, 02.2026](https://lenta.ru/articles/2026/02/12/rossiyane-vse-chasche-podbirayut-kvartiry-onlayn)).
- В активной фазе покупатели тратят **3–5 часов в день** на звонки и просмотры ([Циан/Самолет, 2024](https://www.cian.ru/novosti-na-poisk-i-pokupku-kvartiry-uhodit-do-polugoda-336272)); в начале поиска — **1,5–2 часа в день** скроллинга classifieds (эксперт, [Газета.Ru, 05.2026](https://www.gazeta.ru/social/news/2026/05/26/28546543.shtml)).
- Домклик: пользователи сравнивают объявления по 40 параметрам, но среднее число сравнений не публикует ([блог Домклик, 2022](https://blog.domclick.ru/novosti/post/analitiki-domklik-vyyasnili-kakie-kvartiry-silnee-vsego-privlekayut-vnimanie-pokupatelej)).

## 2. Длительность поиска и распределение активности

| Метрика | Цифра | Источник, год |
|---|---|---|
| Поиск+покупка без риелтора | **до 6 месяцев** (с риелтором ~1 мес) | [Циан/Самолет, 2024](https://www.cian.ru/novosti-na-poisk-i-pokupku-kvartiry-uhodit-do-polugoda-336272) |
| Выбор квартиры | **3,2 месяца** (наличные — 68 дней, ипотека — 53) | [Авито через РБК, 2019](https://realty.rbc.ru/news/5d67d0239a7947d1b576e370) |
| Активный поиск оптимального варианта | **2 недели – 2 месяца** | эксперт, [Газета.Ru, 2026](https://www.gazeta.ru/social/news/2026/05/26/28546543.shtml) |
| Классифайды ускоряют поиск «в 22 раза» vs офлайн-методы | — | [Циан по данным НИФИ/ТИАР-Центр, 2024](https://www.cian.ru/novosti-klassifajdy-uskorjajut-poisk-zhilja-v-22-raza-334611) |
| Полный цикл «от идеи до сделки» | ~**3 года**: 24% покупают в тот же год, 22% за 1–2 года, 29% через 2–3 года | [Level Group / РИАМО, 2026](https://riamo.ru/news/nedvizhimost/skolko-vremeni-rossijane-dumajut-pered-pokupkoj-kvartiry) |
| Медиана поиска, США | **10 недель** (NAR 2024 и 2025) | [NAR 2024 PDF](https://www.lirealtor.com/docs/default-source/default-document-library/2024_profile_of_home_buyers_and_sellers_report_final.pdf), [NAR 2025 highlights](https://www.nar.realtor/sites/default/files/2025-11/2025-profile-of-home-buyers-and-sellers-highlights-11-04-2025.pdf) |
| Медиана поиска, США (Zillow) | **3–4 месяца** (22% — 6+ мес) | [Zillow CHTR 2025](https://www.zillow.com/research/buyers-housing-trends-report-2025) |

Конфликт NAR (10 недель) vs Zillow (3–4 месяца) объясняется разными выборками: закрытые сделки vs опрос включая продолжающих поиск. Для РФ рабочий диапазон **активной** фазы — 1–6 месяцев, при этом плотность просмотров максимальна в первые недели и в конце (перед решением), с «плато» между ними. Цикл от идеи — годы, но пользователь-не-покупатель — не целевая аудитория лимитов.

## 3. Инвестор vs покупатель «для себя»

| Параметр | «Для себя» | Инвестор |
|---|---|---|
| Офлайн-просмотров на сделку | 20–25 (РФ), медиана ~5 вживую (NAR США) | Сообщество: правило **«100-10-1»** — посмотреть ~100 объектов, 10 офферов, 1 сделка; «проанализируй 100 сделок до первой покупки» ([BiggerPockets, практик, н/д](https://www.biggerpockets.com/blog/biggerpockets-podcast-390-leka-devatha)) |
| Критерии | «подходит для жизни», район, ремонт | количественные: доходность, cap rate, cash flow — нужен инструментальный анализ ([пример](https://investingincre.com/2026/02/27/owner-occupant-vs-investor)) |
| Срок поиска | 1–6 мес активной фазы | дольше, циклично (входят и выходят с рынком) |
| Инструменты | порталы, ипотечные калькуляторы | аналитика: DealCheck, Mashvisor, PropStream; в РФ — Циан.Аналитика |

**Доля инвесторов:**
- РФ: покупки «для инвестиций» **7,3% (янв 2026) → 22,9% (авг 2026)**, в среднем 16,8% за полугодие; «для себя» — падение с 87,5% до 66,4% ([данные «Унистрой» через finance.mail.ru, 2026](https://finance.mail.ru/article/rossiyane-stali-chashe-pokupat-kvartiry-dlya-investicij-69228647); оригинал у Циан — [captcha](https://www.cian.ru/novosti-kvartiry-stali-vtroe-chasche-priobretat-dlja-investitsij-345513)). Данные застройщика, не площадок — брать как индикатор тренда.
- США: NAR ~15,7% (2024); Cotality ~30% односемейных покупок в 2025 (широкое определение). Разброс 11–30% зависит от определения ([NAR](https://www.nar.realtor/news/real-estate-news/nar-calls-for-federal-incentives-to-spur-investor-sales)).

Вывод для FlatSense: инвесторы — целевая аудитория с априорно на порядок большим числом проверок на сделку; при этом даже покупатель «для себя» проходит десятки объявлений онлайн и 20+ офлайн-просмотров.

## 4. Воронка: просмотры → контакты → сделка

Официальных рыночных цифр воронки нет — все площадки продают её в кабинетах продавца. Что есть:

- Агенства сообщают: «3000 просмотров без единого звонка» — типичная жалоба; чем дороже объект, тем меньше просмотров и звонков (форум риэлторов Циан: [раз](https://www.cian.ru/forum-rieltorov-statistika-zvonkovprosmtotrov-260975), [два](https://www.cian.ru/forum-rieltorov-skolko-prosmotrov-i-zvonkov-dolzhno-byt-u-adekvatnogo-predlozhenija-o-prodazhe-kv-279022)) — анекдотическое.
- Со стороны продавца: правильно оценённая квартира продаётся за **5–7 офлайн-просмотров** (эвристика риелторов, [Циан-форум](https://www.cian.ru/forum-rieltorov-skolko-prosmotrov-kvartiry-dostatochno-dlja-prodazhi-323378)).
- Срок экспозиции: 1-комн. — 50–54 дня, 2-комн. — 58–61, 3-комн. — 73–75 ([Домклик/РБК, 2023](https://realty.rbc.ru/news/64da04329a79470f26340f43)); в СПб 2-комн. до 106 дней ([РБК, 2024](https://rbcrealty.ru/news/66c4b1b09a79473d2cbf8cfd)); Москва ~133 дня (Авито, ~2024 — [пересказ](https://moskvichmag.ru/gorod/133-dnya-trebuetsya-chtoby-najti-pokupatelya-na-kvartiru-v-moskve)).
- США (третьи стороны, не первоисточники): лид портала → сделка 0,4–1,2%; все лиды → 2–5% ([ConversionRealtor, 2026](https://conversionrealtor.com/conversion-research/real-estate-conversion-rate-benchmark)); Zillow 10-K: connection на показ конвертирует ~3x других действий ([SEC](https://www.sec.gov/Archives/edgar/data/1617640/000161764026000015/z-20251231.htm)).
- Рабочая (синтез, не источник) воронка покупателя РФ: **сотни онлайн-просмотров → десятки сохранённых/сравненных объявлений → 20–25 офлайн → 1 сделка**.

## 5. Практики лимитов у аналогов (freemium)

| Сервис | Что лимитировано | Бесплатно | Источник |
|---|---|---|---|
| **DealCheck** (США, анализ сделок) | сохранённые анализы (одновременно, не в месяц) | **15 объектов** | [dealcheck.io/pricing](https://dealcheck.io/pricing), 2026 |
| **Mashvisor** (США, аналитика) | нет free-плана, 7-дн. триал | — | [mashvisor.com/pricing](https://www.mashvisor.com/pricing), 2026 |
| **PropStream** (США) | 7-дн. триал | — | [propstream.com](https://www.propstream.com/7-day-free-trial-getting-started), 2026 |
| **Rentometer** (США, арендные ставки) | отчёты | базовые оценки без отчётов; 100 отч./мес на платном | [rentometer.com/pricing](https://www.rentometer.com/pricing/individual), 2026 |
| **Roofstock** | бесплатный просмотр, монетизация комиссией 0,5% | — | [roofstock.com](https://www.roofstock.com), 2026 |
| **Циан Legal check** (РФ) | поштучно, без подписки | юридическая проверка 9 900 ₽/отчёт; бесплатно — оценка стоимости, сравнение ЖК (до 10, AI) | [cian.ru/legal-check](https://www.cian.ru/legal-check/), 2026 |
| **Домклик** (РФ) | базовый отчёт бесплатно; полное сопровождение ~100–200 тыс. ₽ | — | [sberbank.ru](https://www.sberbank.ru/ru/sberpress/all/article?newsID=10d664e1-1d79-4598-a4cd-006b39663a34), 2026 |
| RU AI-сервисы недвижимости | 3–5 AI-генераций/день или триал 7–14 дней | — | [обзор DTF](https://dtf.ru/howto/5190280-ii-servisy-dlya-nedvizhimosti), 2026 |

Эвристики freemium (PLG): бесплатный тариф должен доводить до **первой ценности в первой сессии**, лимитировать **объём, а не фичи**; free-to-paid конверсия — 2–5%; для продуктов с мгновенной ценностью (AI-проверка) месячная квота лучше триала. Источники: [ProductLed](https://productled.com/playbook-chapter/introducing-the-productled-system), [Monetizely](https://www.getmonetizely.com/articles/freemium-package-design-striking-the-perfect-balance-between-free-and-paid-plans), [обзор бенчмарков](https://www.webtonic.io/blog/freemium-statistics) (2024–2026).

Паттерн рынка: ближайшие аналоги дают бесплатно **15 сохранённых анализов** (DealCheck) либо **несколько действий в день** (RU AI-сервисы); поштучная продажа проверок (Циан) — модель для разовых пользователей, не для вовлечения.

## 6. Рекомендация по лимитам FlatSense

> Рекомендация — предложение; финальное решение за владельцем продукта.

### Опорные числа

1. Покупатель «для себя» просматривает **несколько десятков — сотни объявлений онлайн** и делает 20–25 офлайн-просмотров (раздел 1). Активная фаза — 1–6 месяцев (раздел 2).
2. Инвестор проверяет на **порядок больше** объектов (раздел 3) и является целевой аудиторией.
3. Рынок аналогов: близкий аналог даёт 15 сохранённых анализов бесплатно; RU AI-сервисы — 3–5 действий в день (раздел 5).

### Логика лимита

- Бесплатный лимит должен покрывать **начало активной фазы поиска**: пользователь в первый месяц смотрит ~10–15 кандидатов в шорт-лист (десятки просмотров → первые 10–15 «стоящих» объявлений, которые стоит проверить).
- Это соответствует **10–15% от порядка онлайн-просмотров на сделку** (десятки–сотни) и совпадает с оффером ближайшего аналога (DealCheck — 15).
- Ежемесячная (не одноразовая) квота соответствует реальному циклу поиска 1–6 месяцев и удерживает пользователя в продукте на всём пути, в отличие от одноразового лимита.
- Гость (без регистрации) — точка входа: должен испытать ценность, но не сможет вести историю и сравнение. 3 проверки — ровно на «первую сессию» (один шорт-лист из 3 кандидатов), достаточная PLG-практика «первая ценность в первой сессии».

### Предложение

| Тариф | Лимит проверок | Обоснование |
|---|---|---|
| **Гость** | **3 проверки** | одна первая сессия; см. PROJECT_NOTES.md — совпадает с текущим планом |
| **Бесплатный (registered)** | **12–15 проверок в месяц**, история проверок сохраняется | начало активной фазы поиска (10–15 кандидатов первого месяца); уровень ближайшего аналога; создаёт потребность в подписке у инвесторов и на 2+ месяце поиска |
| **Платный** | безлимит / значимо выше | инвесторы и затяжной поиск: 20–25 офлайн-просмотров × несколько месяцев + сотни онлайн-кандидатов |

### Риски и что проверить после запуска

- 12–15/мес может быть много для конверсии в подписку (пользователь успевает закрыть потребность за месяц поиска) — на старте безопаснее **10**, поднять до 15 по данным retention.
- Метрики для решения: доля гостей, израсходовавших 3/3; медиана проверок бесплатного пользователя в месяц; конверсия free→paid по когортам месяца регистрации.

## Все источники

1. [Циан: «На поиск и покупку квартиры уходит до полугода»](https://www.cian.ru/novosti-na-poisk-i-pokupku-kvartiry-uhodit-do-polugoda-336272) — 15.08.2024
2. [Циан: «Классифайды ускоряют поиск жилья в 22 раза» (НИФИ/ТИАР-Центр)](https://www.cian.ru/novosti-klassifajdy-uskorjajut-poisk-zhilja-v-22-raza-334611) — 21.03.2024
3. [РБК-Недвижимость: данные Авито о просмотрах и сроках выбора](https://realty.rbc.ru/news/5d67d0239a7947d1b576e370) — 09.09.2019
4. [ОМИ для Авито: онлайн-поведение покупателей](https://www.omirussia.ru/knowledge/news/137) — 12.2025
5. [Lenta.ru: опрос Авито, n=10 000](https://lenta.ru/articles/2026/02/12/rossiyane-vse-chasche-podbirayut-kvartiry-onlayn) — 12.02.2026
6. [NAR Profile of Home Buyers and Sellers 2024 (PDF)](https://www.lirealtor.com/docs/default-source/default-document-library/2024_profile_of_home_buyers_and_sellers_report_final.pdf) — 11.2024
7. [NAR 2025 Profile highlights (PDF)](https://www.nar.realtor/sites/default/files/2025-11/2025-profile-of-home-buyers-and-sellers-highlights-11-04-2025.pdf) — 04.11.2025
8. [Zillow Consumer Housing Trends Report 2025: Buyers](https://www.zillow.com/research/buyers-housing-trends-report-2025) — 11.2025
9. [Zillow CHTR 2024: Buyers](https://www.zillow.com/research/buyers-housing-trends-report-2024) — 11.2024
10. [Rightmove: how to buy a house timeline](https://www.rightmove.co.uk/guides/buyer/buying-a-property/how-to-buy-a-house-timeline) — н/д
11. [Est-a-Tet: за сколько месяцев россияне покупают квартиру](https://www.estatet.ru/articles/kak-dolgo-ya-tebya-iskala-za-skolko-mesyatsev-rossiyane-pokupayut-kvartiru) — н/д
12. [Газета.Ru: сроки поиска, эксперт](https://www.gazeta.ru/social/news/2026/05/26/28546543.shtml) — 26.05.2026
13. [РИАМО/Level Group: сколько думают перед покупкой](https://riamo.ru/news/nedvizhimost/skolko-vremeni-rossijane-dumajut-pered-pokupkoj-kvartiry) — 20.04.2026
14. [РБК/Домклик: срок экспозиции квартир](https://realty.rbc.ru/news/64da04329a79470f26340f43) — 08.2023; [обновление СПб](https://rbcrealty.ru/news/66c4b1b09a79473d2cbf8cfd) — 09.2024
15. [Циан: «Статистика для профи»](https://www.cian.ru/novosti-statistika-dlja-profi-338309) — 2024–2025
16. [Блог Домклик: сравнение объявлений](https://blog.domclick.ru/novosti/post/analitiki-domklik-vyyasnili-kakie-kvartiry-silnee-vsego-privlekayut-vnimanie-pokupatelej) — 01.11.2022
17. [Форум риэлторов Циан: просмотры до продажи](https://www.cian.ru/forum-rieltorov-skolko-prosmotrov-kvartiry-dostatochno-dlja-prodazhi-323378) — н/д
18. [finance.mail.ru: доля инвестиционных покупок (Унистрой)](https://finance.mail.ru/article/rossiyane-stali-chashe-pokupat-kvartiry-dlya-investicij-69228647) — 2026
19. [BiggerPockets: «проанализируй 100 сделок»](https://www.biggerpockets.com/blog/biggerpockets-podcast-390-leka-devatha) — н/д
20. [NAR: investor share](https://www.nar.realtor/news/real-estate-news/nar-calls-for-federal-incentives-to-spur-investor-sales) — 2024/2025
21. [DealCheck pricing](https://dealcheck.io/pricing) — 2026; [Mashvisor pricing](https://www.mashvisor.com/pricing); [PropStream trial](https://www.propstream.com/7-day-free-trial-getting-started); [Rentometer pricing](https://www.rentometer.com/pricing/individual)
22. [Циан Legal check](https://www.cian.ru/legal-check/) — 2026; [Домклик: юридическое сопровождение](https://www.sberbank.ru/ru/sberpress/all/article?newsID=10d664e1-1d79-4598-a4cd-006b39663a34)
23. [ProductLed: freemium-система](https://productled.com/playbook-chapter/introducing-the-productled-system); [Monetizely: дизайн freemium-лимитов](https://www.getmonetizely.com/articles/freemium-package-design-striking-the-perfect-balance-between-free-and-paid-plans); [обзор freemium-бенчмарков](https://www.webtonic.io/blog/freemium-statistics)
24. [ConversionRealtor: конверсии лидов](https://conversionrealtor.com/conversion-research/real-estate-conversion-rate-benchmark) — 2026; [Zillow 10-K](https://www.sec.gov/Archives/edgar/data/1617640/000161764026000015/z-20251231.htm) — 2026
