Welcome to the flat-sense wiki!

## Разделы

- **[[Avito-Parsing-and-Proxies]]** — парсинг Авито: антибот (Qrator), прокси (решение, формат `AVITO_PROXIES`, параметры пула), куки, env-переменные, HTTP API, хранение, роадмап issue.
- **[[User-Behavior-Home-Purchase]]** — продуктовое исследование: сколько объектов покупатель просматривает до покупки, длительность поиска, инвестор vs «для себя», freemium-лимиты аналогов, рекомендация по лимитам free-тарифа FlatSense (issue [#53](https://github.com/den-is-coding/flat-sense/issues/53)).
- **[[Competitors-Russia]]** — конкурентная карта РФ: сервисы аналитики/оценки недвижимости (Авито, Циан, Яндекс, Домклик, ЕРЗ, БН, M2, Revkit, ADRstat и др.) — функционал, тарифы с датами, лимиты, выводы: ниши, ценообразование, риски копирования (issue [#54](https://github.com/den-is-coding/flat-sense/issues/54)).
- **[[Hosting-Analysis]]** — исследование хостингов для staging/прода (issue [#78](https://github.com/den-is-coding/flat-sense/issues/78)): сравнительная таблица 13 провайдеров (цены на 2026-10-04, free tier/trial, оплата из РФ, 152-ФЗ), карточки с источниками; рекомендация: staging — Selectel VDS 2-2-40 (400 ₽/мес), прод — Selectel VDS 4-8-80 (1 100 ₽/мес).

## Источники правды в репозитории

- `PROJECT_NOTES.md` — архитектура, бизнес-требования, план этапов.
- `docs/SEO_NOTES.md` — SEO-стратегия (ветка `task/project-notes-docs`).

## Статус конвейера (обновляет директор после закрытия задач)

| Дата | Задачи | Суть |
|---|---|---|
| до 05.10 | #17, #22, #53, #54, #57, #58, #64, #66, #67, #78, #107 | CI-базис, парсер, research, админка, планировки, оценка, карта-макет |
| 05.10 | #2 | gRPC-контракты ads/analyzer (buf + генерация в pkg/proto) — PR #120 |
| 05.10 | #46 | Черновики оферты и политики 152-ФЗ (docs/legal) — PR #119 |
| 05.10 | #3 | pkg/kafka: продюсер/консьюмер (segmentio/kafka-go), конверт event_id, DLQ, graceful shutdown — PR #123 |
| 05.10 | #4 | parser: консьюмер parse-requests → parsed-ads (parsed_ad/parse_error), KAFKA_BROKERS-флаг, живой e2e — PR #124; follow-up #125 |
| 05.10 | #5 | ads-service: проекция ads (000018), консьюмер parsed-ads, gRPC 4 метода, живой e2e — PR #126 |
| 05.10 | #6 | analyzer в потоке: консьюмер parsed-ads → ad_roi_results → gRPC UpdateAnalysis → analysis_results; gRPC 50056 — PR #127 |

## Эпики (issues)

- [#1](https://github.com/den-is-coding/flat-sense/issues/1) — Этап 1: MVP
- [#9](https://github.com/den-is-coding/flat-sense/issues/9) — SEO
- [#16](https://github.com/den-is-coding/flat-sense/issues/16) — CI/CD
- [#30](https://github.com/den-is-coding/flat-sense/issues/30) — Парсер Авито: работоспособность
