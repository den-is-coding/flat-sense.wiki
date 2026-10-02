# Парсинг Авито и прокси

> Раздел собран 2026-10-02 по состоянию кода (PR #23 влит) и issue #22, #30–#44.
> Единственный источник правды по архитектуре проекта — `PROJECT_NOTES.md` в репозитории.

## Содержание

1. [Статус и состав модуля](#статус-и-состав-модуля)
2. [Антибот Авито (Qrator/Curator)](#антибот-авито-qrationcurator)
3. [Прокси: решение, формат, параметры](#прокси-решение-формат-параметры)
4. [Куки и JS-челлендж](#куки-и-js-челлендж)
5. [Переменные окружения](#переменные-окружения)
6. [HTTP API parser-service](#http-api-parser-service)
7. [Хранение данных](#хранение-данных)
8. [Пробелы и роадмап](#пробелы-и-роадмап)
9. [Правила безопасности](#правила-безопасности)

## Статус и состав модуля

Модуль парсинга Авито реализован и влит ([#22](https://github.com/den-is-coding/flat-sense/issues/22), PR #23, 2026-10-02). Тесты зелёные (фикстуры синтетические).

| Файл | Назначение |
|---|---|
| `services/parser-service/internal/avito/client.go` | HTTP-клиент: TLS-имперсонация, пул прокси, rotate-until-clean ретраи |
| `.../avito/parse.go` | Разбор страниц выдачи/карточки |
| `.../avito/fields.go`, `extract.go` | Маппинг и извлечение полей |
| `.../avito/filters.go` | Фильтры выборки |
| `.../avito/service.go` | Оркестрация прогона |
| `.../avito/storage.go` | PostgreSQL: `avito_listings`, `avito_parse_runs` |
| `.../avito/model.go` | Доменная модель объявления |
| `migrations/000010_avito_listings.*` | Схема таблиц |

Транспорт — `bogdanfinn/tls-client` (имитация TLS-отпечатка браузера). У каждого прокси — собственный tls-client с изолированной cookie jar: куки Авито привязаны к выходному IP, поэтому куки между прокси не шарятся.

## Антибот Авито (Qrator/Curator)

- Блок-статусы: **403, 429, 439** (`blockStatuses` в `client.go`).
- Капча/ограничение может приходить и со статусом 200 — распознаётся по маркерам в теле: «Доступ ограничен», «Antibot Challenge Page», «Доступ временно ограничен», «подтвердите, что запросы отправляли вы».
- Ответ клиента: `ErrBlocked` (все прокси заблокированы/капча) и `ErrNotFound` (404).
- Стратегия обхода: рандомные паузы между запросами (2–6 с), длинная пауза каждые 20 запросов (15–30 с), прогрев главной страницы, rotate-until-clean — при блоке ротация прокси до живого (до 8 ротаций на запрос), заблокированный прокси охлаждается 90 с.

## Прокси: решение, формат, параметры

**Требование (из `client.go`):** только российские **резидентные или мобильные** IP. Датацентр-IP и зарубежные Авито блокирует почти сразу.

**Решение (2026-10-02, зафиксировано в [#31](https://github.com/den-is-coding/flat-sense/issues/31)):** закупаем резидентные прокси РФ, ориентир 50–100 IP с ротацией по запросу. Кандидаты: Proxy-Seller, IPRoyal, ProxyLine или аналог. Закупка и оплата — вне репозитория (решение пользователя).

**Формат `AVITO_PROXIES`** (в `deploy/.env`, не коммитится):

```
AVITO_PROXIES=scheme://user:pass@host:port,scheme://user:pass@host:port
```

- Разделитель — запятая; авторизация `user:pass` опциональна.
- Если список пуст — клиент работает без прокси (`direct`), в проде так нельзя.
- `AVITO_PROXY_ROTATION_URL` — необязательный URL принудительной смены выходного IP (link-прокси мобильных операторов); вызывается при блоке текущего прокси.

**Поведение пула (defaults):** охлаждение прокси после блока 90 с; до 8 ротаций на запрос; http-таймаут 45 с.

## Куки и JS-челлендж

Текущее состояние: прогрев главной + статические куки из `AVITO_COOKIES` (формат `k1=v1; k2=v2`). Ключевая кука — `qrator_jsid`; снимать нужно с того же выходного IP, что использует прокси. Статические куки челлендж Qrator стабильно не проходят — это известный пробел.

Решение в роадмапе ([#34](https://github.com/den-is-coding/flat-sense/issues/34)): cookie-провайдер за интерфейсом (port/adapter) — внешний API решения челленджей **или** локальный Playwright/headless-контейнер. Автоматика: при блоке (403/429/439/капча) — запрос свежих кук, повтор запроса с ротацией прокси; TTL и endpoint — через env.

## Переменные окружения

| Переменная | Default | Описание |
|---|---|---|
| `AVITO_PROXIES` | пусто | Список прокси через запятую (`scheme://user:pass@host:port`) |
| `AVITO_PROXY_ROTATION_URL` | пусто | URL смены выходного IP (мобильные link-прокси) |
| `AVITO_COOKIES` | пусто | Стартовые куки `k1=v1; k2=v2` (ключевая `qrator_jsid`) |
| `AVITO_MIN_DELAY_MS` | 2000 | Минимальная пауза между запросами |
| `AVITO_MAX_DELAY_MS` | 6000 | Максимальная пауза между запросами |
| `AVITO_LONG_PAUSE_EVERY` | 20 | Длинная пауза каждые N запросов |
| `AVITO_MAX_ROTATIONS` | 8 | Максимум ротаций прокси на один запрос |
| `AVITO_BLOCKED_COOL_SEC` | 90 | Охлаждение прокси после блока |
| `AVITO_TIMEOUT_SEC` | 45 | HTTP-таймаут |
| `AVITO_TLS_INSECURE` | 0 | `1` — InsecureSkipVerify (только отладка) |

## HTTP API parser-service

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/health` | Проверка живости |
| POST | `/api/parse` | Запуск прогона парсинга |
| GET | `/api/item` | Получение объявления |
| GET | `/api/runs` | Список прогонов и их статусы |

⚠️ API сейчас открыт без авторизации — см. [#42](https://github.com/den-is-coding/flat-sense/issues/42) (токен + rate-limit, закрытие порта наружу).

## Хранение данных

Схема — `migrations/000010_avito_listings`.

- **`avito_listings`** — объявления; upsert с COALESCE-мержем (пустое новое значение не затирает старое). Повторный прогон обновляет цену на месте.
- **`avito_parse_runs`** — прогоны и их статусы.

Известное ограничение: истории цен нет — upsert перезаписывает значение ([#40](https://github.com/den-is-coding/flat-sense/issues/40), таблица `price_history`). Фото хранятся только внешними ссылками ([#41](https://github.com/den-is-coding/flat-sense/issues/41), выгрузка в MinIO-бакет `ads-photos`).

## Пробелы и роадмап

Родительская задача — [#30](https://github.com/den-is-coding/flat-sense/issues/30).

| Issue | Приоритет | Задача | Статус |
|---|---|---|---|
| [#31](https://github.com/den-is-coding/flat-sense/issues/31) | P0 | Реальные прокси: закупка (решение принято — резидентные РФ), `AVITO_PROXIES`, ротация | ожидает закупки |
| [#32](https://github.com/den-is-coding/flat-sense/issues/32) | P0 | Живой смоук-прогон, сверка маппинга полей | после #31 |
| [#34](https://github.com/den-is-coding/flat-sense/issues/34) | P0 | Cookie-провайдер (Qrator JS-челлендж) | после #31/#32 |
| [#35](https://github.com/den-is-coding/flat-sense/issues/35) | P1 | Kafka-консюмер `parse-requests` → `parsed-ads` | открыта |
| [#36](https://github.com/den-is-coding/flat-sense/issues/36) | P1 | Планировщик регулярных прогонов | открыта |
| [#37](https://github.com/den-is-coding/flat-sense/issues/37) | P1 | proxy-manager: общее состояние прокси вместо in-memory | открыта |
| [#38](https://github.com/den-is-coding/flat-sense/issues/38) | P2 | Метрики: 403/429/439, капчи, доля успеха по прокси + алерты | открыта |
| [#39](https://github.com/den-is-coding/flat-sense/issues/39) | P2 | Санити-валидация «отравленных» ответов | открыта |
| [#40](https://github.com/den-is-coding/flat-sense/issues/40) | P2 | `price_history` (история цен) | открыта |
| [#41](https://github.com/den-is-coding/flat-sense/issues/41) | P2 | Фото в MinIO (бакет `ads-photos`) | открыта |
| [#42](https://github.com/den-is-coding/flat-sense/issues/42) | P2 | Авторизация + rate-limit на HTTP API | открыта |
| [#43](https://github.com/den-is-coding/flat-sense/issues/43) | P2 | Резервный канал m.avito.ru (`/api/11/items`, `/api/15/items/{id}`) | открыта |
| [#44](https://github.com/den-is-coding/flat-sense/issues/44) | P2 | CI: go test parser-service + интеграционный тест с postgres | открыта |

## Правила безопасности

- Ключи прокси, куки и прочие секреты — **только в `deploy/.env`** (в `.gitignore`); в коде и в репозитории их быть не должно. Пример значений — `deploy/.env.example`.
- Прокси-креды при отладке маскируются (`maskProxy` в клиенте).
- Любые изменения модуля — через issue из таблицы выше; коммиты в ветки `task/issue-<N>-<slug>`.
