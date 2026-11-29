# Amazon ASIN Product Sync

[![Release](https://img.shields.io/github/v/release/sni10/amazon_asin_product_sync?logo=github)](https://github.com/sni10/amazon_asin_product_sync/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/sni10/amazon_asin_product_sync/tests.yml?logo=githubactions&logoColor=white&label=tests)](https://github.com/sni10/amazon_asin_product_sync/actions/workflows/tests.yml)
![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-6.4-000000?logo=symfony&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Визначає ASIN товарів за UPC / EAN / GTIN через Amazon SP-API і синхронізує результат між Kafka та Google Sheets.

![schema](schema-app.png)

## Команди

Усі три запускає supervisord у контейнері:

| Команда | Що робить |
|---|---|
| `app:id-cross-var` | читає UPC з Kafka, шукає товари в Amazon SP-API, публікує ASIN, назву, бренд і marketplace |
| `app:asin-kafka-to-sheet` | зберігає знайдені ASIN з Kafka в Google Sheets |
| `app:asin-sheet-to-kafka` | відправляє очищені рядки з Google Sheets у Kafka (без дублів за постачальником + UPC + ASIN) |

## Налаштування

- `.env.prod` / `.env.test` на основі `.env.example`: `KAFKA_*` (брокер, топіки, ретраї), `GOOGLE_*` (таблиця, топіки, consumer group).
- Amazon SP-API: `config/amazon_credentials.json`, `config/amazon_proxy.json`.
- Google: `config/credentials.json`, `config/token.json`.

Шаблони — у `docker/configs-data/*.example`.

## Запуск

```bash
make init          # build + up + composer (test-оточення, Xdebug)
make test          # PHPUnit: unit + feature
make help          # усі команди
```

Prod: `make prod-build && make prod-up`.

Тести на PR у `dev`, реліз `vX.Y.Z` — автоматично при мержі `stage` → `main`.
