# Wildberries SDK

SDK-клиенты API продавца Wildberries для Python, Node.js, Go, PHP и Rust. Клиенты генерируются из официальных OpenAPI-спецификаций и выходят заново после каждого их изменения.

🌐 **Русский** · [English](docs/i18n/README.en.md) · [简体中文](docs/i18n/README.zh-CN.md) · [Türkçe](docs/i18n/README.tr.md) · [Қазақша](docs/i18n/README.kk.md) · [Oʻzbekcha](docs/i18n/README.uz.md)

- Документация: <https://eslazarev.github.io/wildberries-sdk/>, справочник по всем операциям API Wildberries с примерами на пяти языках.
- Изменения API в Telegram: [@wildberries_api_radar](https://t.me/wildberries_api_radar), пост о каждом обновлении спецификаций: новые методы, лимиты, удаления.

[![Спроси DeepWiki об этом репо](.github/images/deepwiki-badge.svg)](https://deepwiki.com/eslazarev/wildberries-sdk)

![using_sdk.gif](.github/images/using_wildberries_sdk_python.gif)

| Язык | Версия | Кол-во скачиваний | README | Репозиторий |
| --- | --- | --- | --- | --- |
| Python | [![PyPI](https://img.shields.io/pypi/v/wildberries-sdk.svg)](https://pypi.org/project/wildberries-sdk/) | [![PyPI Downloads](https://static.pepy.tech/badge/wildberries-sdk)](https://pepy.tech/project/wildberries-sdk) | [docs/python/README.md](docs/python/README.md) | [pypi.org](https://pypi.org/project/wildberries-sdk/) |
| Node.js | [![npm](https://img.shields.io/npm/v/wildberries-sdk.svg)](https://www.npmjs.com/package/wildberries-sdk) | [![NPM Downloads](https://img.shields.io/npm/dt/wildberries-sdk.svg)](https://www.npmjs.com/package/wildberries-sdk) | [docs/npm/README.md](docs/npm/README.md) | [npmjs.com](https://www.npmjs.com/package/wildberries-sdk) |
| PHP | [![Packagist](https://img.shields.io/packagist/v/eslazarev/wildberries-sdk.svg)](https://packagist.org/packages/eslazarev/wildberries-sdk) | [![Packagist Downloads](https://img.shields.io/packagist/dt/eslazarev/wildberries-sdk.svg)](https://packagist.org/packages/eslazarev/wildberries-sdk) | [docs/php/README.md](docs/php/README.md) | [packagist.org](https://packagist.org/packages/eslazarev/wildberries-sdk) |
| Go | [![Go](https://img.shields.io/github/v/tag/eslazarev/wildberries-sdk?label=go)](https://github.com/eslazarev/wildberries-sdk/tags) | — | [docs/go/README.md](docs/go/README.md) | [pkg.go.dev](https://pkg.go.dev/github.com/eslazarev/wildberries-sdk/clients/go/finances) |
| Rust | [![Rust](https://img.shields.io/github/v/tag/eslazarev/wildberries-sdk?label=rust)](https://github.com/eslazarev/wildberries-sdk/tags) | — | [docs/rust/README.md](docs/rust/README.md) | [crates.io](https://crates.io/crates/wildberries_sdk_finances) |

## Содержание

- [Установка](#установка)
- [Возможности](#возможности)
- [Для ИИ-агентов](#для-ии-агентов)
- [Обновления и релизы](#обновления-и-релизы)
- [Безопасность](#безопасность)
- [Методы API](#методы-api)

## Установка

```bash
pip install wildberries-sdk                                      # Python
npm install wildberries-sdk                                      # Node.js
composer require eslazarev/wildberries-sdk                       # PHP
go get github.com/eslazarev/wildberries-sdk/clients/go/finances  # Go, отдельный модуль на раздел API
cargo add wildberries_sdk_finances                               # Rust, отдельный crate на раздел API
```

Примеры вызовов для каждого языка есть в README из таблицы выше.

## Возможности

- Полная типизация запросов и ответов. Клиент использует нативную систему типов языка: pydantic в Python, TypeScript-интерфейсы в Node.js, структуры в Go, типизированные классы в PHP, serde-структуры в Rust. Опечатки в полях и неверные типы видны при компиляции или линтинге.
- Автодополнение в IDE. IDE подсказывает имена методов, параметры, поля моделей и значения enum без чтения документации Wildberries.
- Описания из спецификаций. Комментарии Wildberries к полям и методам переходят в код и видны при наведении в IDE.
- Валидация до отправки запроса. Клиент проверяет обязательные поля и типы. В Python pydantic также проверяет форматы, значения enum и ограничения min/max.
- Один контракт во всех языках. Имена операций, поля моделей и эндпоинты совпадают в Python, Node.js, Go, PHP и Rust. При смене стека бизнес-логику не нужно переписывать.
- Готовый транспортный слой. Аутентификация, заголовки, базовые URL, сериализация JSON и обработка HTTP-ошибок реализованы один раз в общем `api_client`, и их использует каждый метод.

## Для ИИ-агентов

Навык для Claude Code ставится одной командой:

```
/plugin install wildberries-sdk --marketplace eslazarev/wildberries-sdk
```

После установки агент находит нужную операцию среди ~350, подбирает модуль, категорию токена и хост и пишет рабочий вызов. Агентам без Claude Code пригодятся [AGENTS.md](AGENTS.md) в корне и машиночитаемый перечень операций: [llms.txt](https://eslazarev.github.io/wildberries-sdk/llms.txt), [llms-full.txt](https://eslazarev.github.io/wildberries-sdk/llms-full.txt).

MCP-сервер даёт агенту прямой доступ к API: агент ищет операцию, читает её параметры и вызывает её с вашим токеном. Подключение в Claude Code:

```
claude mcp add wildberries --env WB_API_TOKEN=<токен> -- uvx wildberries-mcp
```

Настройка для Cursor, Claude Desktop и других клиентов описана в [mcp-server/README.md](mcp-server/README.md).

## Обновления и релизы

Wildberries меняет спецификации API несколько раз в неделю. После каждого изменения GitHub Actions генерирует клиенты заново и выпускает новые версии в PyPI, npm, Packagist и crates.io, а для Go ставит тег. Новые методы и модели попадают в SDK в тот же день, поэтому изменения не нужно отслеживать вручную. История изменений есть в [CHANGELOG.md](CHANGELOG.md), календарь релизов есть [на сайте документации](https://eslazarev.github.io/wildberries-sdk/releases/).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/release-cadence-ru-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/images/release-cadence-ru-light.svg">
  <img src=".github/images/release-cadence-ru-light.svg" alt="Календарь релизов за последний год">
</picture>

## Безопасность

В репозитории работают эти проверки:

- Статический анализ кода CodeQL
- Оценка OpenSSF Scorecard
- Сканирование секретов TruffleHog в verified-режиме
- Аудит зависимостей Python (pip-audit)
- npm audit
- Composer audit
- Cargo audit
- Проверка уязвимостей Go (govulncheck)
- В опубликованных пакетах нет захардкоженных API-токенов

[![CodeQL](https://github.com/eslazarev/wildberries-sdk/actions/workflows/codeql.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/codeql.yml)
[![Scorecard](https://github.com/eslazarev/wildberries-sdk/actions/workflows/scorecard.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/scorecard.yml)
[![Secrets](https://github.com/eslazarev/wildberries-sdk/actions/workflows/secrets.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/secrets.yml)
[![Dependency Audit](https://github.com/eslazarev/wildberries-sdk/actions/workflows/dependency-audit.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/dependency-audit.yml)

## Методы API

SDK поддерживает все опубликованные спецификации Wildberries. Описания методов взяты из спецификаций без изменений.

- Общее: [`specs/01-general.yaml`](#общее-01-generalyaml)
- Работа с товарами: [`specs/02-items.yaml`](#работа-с-товарами-02-itemsyaml)
- Заказы FBS: [`specs/03-orders-fbs.yaml`](#заказы-fbs-03-orders-fbsyaml)
- Заказы DBW: [`specs/04-orders-dbw.yaml`](#заказы-dbw-04-orders-dbwyaml)
- DBS: [`specs/05-dbs.yaml`](#dbs-05-dbsyaml)
- Самовывоз: [`specs/06-in-store-pickup.yaml`](#самовывоз-06-in-store-pickupyaml)
- Поставки FBW: [`specs/07-orders-fbw.yaml`](#поставки-fbw-07-orders-fbwyaml)
- Маркетинг и продвижение: [`specs/08-promotion.yaml`](#маркетинг-и-продвижение-08-promotionyaml)
- Общение с покупателями: [`specs/09-communications.yaml`](#общение-с-покупателями-09-communicationsyaml)
- Тарифы: [`specs/10-rates.yaml`](#тарифы-10-ratesyaml)
- Аналитика и данные: [`specs/11-analytics.yaml`](#аналитика-и-данные-11-analyticsyaml)
- Отчёты: [`specs/12-reports.yaml`](#отчёты-12-reportsyaml)
- Документы и бухгалтерия: [`specs/13-finances.yaml`](#документы-и-бухгалтерия-13-financesyaml)

<!-- METHODS_LIST_START -->
### Общее (`01-general.yaml`)
- `GET /api/common/v1/rating` — Получить рейтинг продавца (getV1Rating)
- `GET /api/common/v1/subscriptions` — Получить информацию о подписке Джем (getV1Subscriptions)
- `GET /api/common/v1/tariff-constructor/options` — Получить информацию об опциях Конструктора тарифов (getV1TariffConstructorOptions)
- `GET /api/communications/v1/notifications` — Получить уведомления портала продавцов (getV1Notifications)
- `GET /api/communications/v2/news` — Получить новости портала продавцов (getV2News)
- `POST /api/v1/invite` — Создать приглашение для нового пользователя (postV1Invite)
- `GET /api/v1/seller-info` — Получить информацию о продавце (getV1SellerInfo)
- `DELETE /api/v1/user` — Удалить пользователя (deleteV1User)
- `GET /api/v1/users` — Получить список активных или приглашённых пользователей продавца (getV1Users)
- `PUT /api/v1/users/access` — Изменить права доступа пользователей (putV1UsersAccess)
- `GET /ping` — Проверка подключения (getPing)

### Работа с товарами (`02-items.yaml`)
- `GET /api/content/v1/brands` — Бренды (getV1Brands)
- `POST /api/content/v1/recommendations/list` — Список рекомендаций в карточках товаров (postV1RecommendationsList)
- `POST /api/content/v1/recommendations/set` — Установить рекомендации для товаров (postV1RecommendationsSet)
- `GET /api/content/v2/directory/okpd` — Код ОКПД2 предмета (getV2DirectoryOkpd)
- `GET /api/content/v2/directory/okpd/all` — Список кодов ОКПД2 (getV2DirectoryOkpdAll)
- `GET /api/content/v2/directory/tnved/all` — Список кодов ТН ВЭД (getV2DirectoryTnvedAll)
- `GET /api/content/v3/media/{taskId}/status` — Проверить статус загрузки медиафайлов (getV3MediaTaskIdStatus)
- `POST /api/discounts-prices/v1/upload/task/b2b/wholesale` — Установить оптовые скидки для B2B-продаж (postV1UploadTaskB2bWholesale)
- `GET /api/v2/buffer/goods/task` — Детализация необработанной загрузки (getV2BufferGoodsTask)
- `GET /api/v2/buffer/tasks` — Состояние необработанной загрузки (getV2BufferTasks)
- `GET /api/v2/history/goods/task` — Детализация обработанной загрузки (getV2HistoryGoodsTask)
- `GET /api/v2/history/tasks` — Состояние обработанной загрузки (getV2HistoryTasks)
- `GET /api/v2/list/goods/filter` — Получить товары с ценами (getV2ListGoodsFilter)
- `POST /api/v2/list/goods/filter` — Получить товары с ценами по артикулам (postV2ListGoodsFilter)
- `GET /api/v2/list/goods/size/nm` — Получить размеры товара с ценами (getV2ListGoodsSizeNm)
- `GET /api/v2/quarantine/goods` — Получить товары в карантине (getV2QuarantineGoods)
- `POST /api/v2/upload/task` — Установить цены и скидки (postV2UploadTask)
- `POST /api/v2/upload/task/club-discount` — Установить скидки WB Клуба (postV2UploadTaskClubDiscount)
- `POST /api/v2/upload/task/size` — Установить цены для размеров (postV2UploadTaskSize)
- `GET /api/v3/dbw/warehouses/{warehouseId}/contacts` — Список контактов (getV3DbwWarehousesWarehouseIdContacts)
- `PUT /api/v3/dbw/warehouses/{warehouseId}/contacts` — Обновить список контактов (putV3DbwWarehousesWarehouseIdContacts)
- `GET /api/v3/offices` — Получить список складов WB (getV3Offices)
- `POST /api/v3/stocks/{warehouseId}` — Получить остатки товаров (postV3StocksWarehouseId)
- `PUT /api/v3/stocks/{warehouseId}` — Обновить остатки товаров (putV3StocksWarehouseId)
- `DELETE /api/v3/stocks/{warehouseId}` — Удалить остатки товаров (deleteV3StocksWarehouseId)
- `GET /api/v3/warehouses` — Получить список складов продавца (getV3Warehouses)
- `POST /api/v3/warehouses` — Создать склад продавца (postV3Warehouses)
- `PUT /api/v3/warehouses/{warehouseId}` — Обновить склад продавца (putV3WarehousesWarehouseId)
- `DELETE /api/v3/warehouses/{warehouseId}` — Удалить склад продавца (deleteV3WarehousesWarehouseId)
- `POST /content/v2/barcodes` — Генерация баркодов (postV2Barcodes)
- `POST /content/v2/cards/delete/trash` — Перенос карточек товаров в корзину (postV2CardsDeleteTrash)
- `POST /content/v2/cards/error/list` — Список несозданных карточек товаров с ошибками (postV2CardsErrorList)
- `GET /content/v2/cards/limits` — Лимиты карточек товаров (getV2CardsLimits)
- `POST /content/v2/cards/moveNm` — Объединение и разъединение карточек товаров (postV2CardsMoveNm)
- `POST /content/v2/cards/recover` — Восстановление карточек товаров из корзины (postV2CardsRecover)
- `POST /content/v2/cards/update` — Редактирование карточек товаров (postV2CardsUpdate)
- `POST /content/v2/cards/upload` — Создание карточек товаров (postV2CardsUpload)
- `POST /content/v2/cards/upload/add` — Создание карточек товаров с присоединением (postV2CardsUploadAdd)
- `GET /content/v2/directory/colors` — Цвет (getV2DirectoryColors)
- `GET /content/v2/directory/countries` — Страна производства (getV2DirectoryCountries)
- `GET /content/v2/directory/kinds` — Пол (getV2DirectoryKinds)
- `GET /content/v2/directory/seasons` — Сезон (getV2DirectorySeasons)
- `GET /content/v2/directory/tnved` — Код ТН ВЭД предмета (getV2DirectoryTnved)
- `GET /content/v2/directory/vat` — Ставка НДС (getV2DirectoryVat)
- `POST /content/v2/get/cards/list` — Список карточек товаров (postV2GetCardsList)
- `POST /content/v2/get/cards/trash` — Список карточек товаров в корзине (postV2GetCardsTrash)
- `GET /content/v2/object/all` — Список предметов (getV2ObjectAll)
- `GET /content/v2/object/charcs/{subjectId}` — Характеристики предмета (getV2ObjectCharcsSubjectId)
- `GET /content/v2/object/parent/all` — Родительские категории товаров (getV2ObjectParentAll)
- `POST /content/v2/tag` — Создание ярлыка (postV2Tag)
- `POST /content/v2/tag/nomenclature/link` — Управление ярлыками в карточке товара (postV2TagNomenclatureLink)
- `PATCH /content/v2/tag/{id}` — Изменение ярлыка (patchV2TagId)
- `DELETE /content/v2/tag/{id}` — Удаление ярлыка (deleteV2TagId)
- `GET /content/v2/tags` — Список ярлыков (getV2Tags)
- `POST /content/v3/media/file` — Загрузить медиафайл (postV3MediaFile)
- `POST /content/v3/media/save` — Загрузить медиафайлы по ссылкам (postV3MediaSave)

### Заказы FBS (`03-orders-fbs.yaml`)
- `GET /api/marketplace/v3/fbs/orders/archive` — Получить список архивных сборочных заданий (getV3FbsOrdersArchive)
- `GET /api/marketplace/v3/fbs/settings/autoreturns` — Получить настройки автовозврата продавца (getV3FbsSettingsAutoreturns)
- `PATCH /api/marketplace/v3/fbs/settings/autoreturns` — Обновить настройки автовозврата продавца (patchV3FbsSettingsAutoreturns)
- `POST /api/marketplace/v3/fbs/settings/autoreturns/items` — Получить настройки автовозврата товаров (postV3FbsSettingsAutoreturnsItems)
- `PATCH /api/marketplace/v3/fbs/settings/autoreturns/items` — Обновить настройки автовозврата товаров (patchV3FbsSettingsAutoreturnsItems)
- `GET /api/marketplace/v3/fbs/settings/autoreturns/subcategories/restricted` — Получить предметы, которые не хранятся на складах WB (getV3FbsSettingsAutoreturnsSubcategoriesRestricted)
- `PATCH /api/marketplace/v3/fbs/supplies/shipping-method` — Установить параметры отгрузки поставок (patchV3FbsSuppliesShippingMethod)
- `PATCH /api/marketplace/v3/fbs/supplies/waybill` — Установить ID ЭТрН поставок (patchV3FbsSuppliesWaybill)
- `POST /api/marketplace/v3/fbs/supplies/waybill/status` — Получить статусы обработки ЭТрН поставок (postV3FbsSuppliesWaybillStatus)
- `PATCH /api/marketplace/v3/fbs/supplies/{supplyId}/orders/transfer` — Перевести сборочные задания из доставки на сборку (patchV3FbsSuppliesSupplyIdOrdersTransfer)
- `GET /api/marketplace/v3/fbs/supplies/{supplyId}/shipping-points` — Получить список пунктов отгрузки поставки (getV3FbsSuppliesSupplyIdShippingPoints)
- `POST /api/marketplace/v3/orders/meta` — Получить идентификаторы маркировки сборочных заданий (postV3OrdersMeta)
- `PUT /api/marketplace/v3/orders/{orderId}/meta/customs-declaration` — Закрепить номер ДТ за сборочным заданием (putV3OrdersOrderIdMetaCustomsDeclaration)
- `GET /api/marketplace/v3/supplies/{supplyId}/order-ids` — Получить ID сборочных заданий поставки (getV3SuppliesSupplyIdOrderIds)
- `PATCH /api/marketplace/v3/supplies/{supplyId}/orders` — Добавить сборочные задания к поставке (patchV3SuppliesSupplyIdOrders)
- `GET /api/v3/orders` — Получить информацию о сборочных заданиях (getV3Orders)
- `POST /api/v3/orders/client` — Заказы с информацией по клиенту (postV3OrdersClient)
- `GET /api/v3/orders/new` — Получить список новых сборочных заданий (getV3OrdersNew)
- `POST /api/v3/orders/status` — Получить статусы сборочных заданий (postV3OrdersStatus)
- `POST /api/v3/orders/status/history` — История статусов для сборочных заданий трансграничных поставок (postV3OrdersStatusHistory)
- `POST /api/v3/orders/stickers` — Получить стикеры сборочных заданий (postV3OrdersStickers)
- `POST /api/v3/orders/stickers/cross-border` — Получить стикеры сборочных заданий трансграничных поставок (postV3OrdersStickersCrossBorder)
- `PATCH /api/v3/orders/{orderId}/cancel` — Отменить сборочное задание (patchV3OrdersOrderIdCancel)
- `DELETE /api/v3/orders/{orderId}/meta` — Удалить идентификаторы маркировки сборочного задания (deleteV3OrdersOrderIdMeta)
- `PUT /api/v3/orders/{orderId}/meta/expiration` — Закрепить за сборочным заданием срок годности товара (putV3OrdersOrderIdMetaExpiration)
- `PUT /api/v3/orders/{orderId}/meta/gtin` — Закрепить GTIN за сборочным заданием (putV3OrdersOrderIdMetaGtin)
- `PUT /api/v3/orders/{orderId}/meta/imei` — Закрепить IMEI за сборочным заданием (putV3OrdersOrderIdMetaImei)
- `PUT /api/v3/orders/{orderId}/meta/sgtin` — Закрепить код маркировки Честного знака за сборочным заданием (putV3OrdersOrderIdMetaSgtin)
- `PUT /api/v3/orders/{orderId}/meta/uin` — Закрепить УИН за сборочным заданием (putV3OrdersOrderIdMetaUin)
- `GET /api/v3/passes` — Получить список пропусков (getV3Passes)
- `POST /api/v3/passes` — Создать пропуск (postV3Passes)
- `GET /api/v3/passes/offices` — Получить список складов, для которых требуется пропуск (getV3PassesOffices)
- `PUT /api/v3/passes/{passId}` — Обновить пропуск (putV3PassesPassId)
- `DELETE /api/v3/passes/{passId}` — Удалить пропуск (deleteV3PassesPassId)
- `GET /api/v3/supplies` — Получить список поставок (getV3Supplies)
- `POST /api/v3/supplies` — Создать новую поставку (postV3Supplies)
- `GET /api/v3/supplies/orders/reshipment` — Получить все сборочные задания для повторной отгрузки (getV3SuppliesOrdersReshipment)
- `GET /api/v3/supplies/{supplyId}` — Получить информацию о поставке (getV3SuppliesSupplyId)
- `DELETE /api/v3/supplies/{supplyId}` — Удалить поставку (deleteV3SuppliesSupplyId)
- `GET /api/v3/supplies/{supplyId}/barcode` — Получить QR-код поставки (getV3SuppliesSupplyIdBarcode)
- `PATCH /api/v3/supplies/{supplyId}/deliver` — Передать поставку в доставку (patchV3SuppliesSupplyIdDeliver)
- `GET /api/v3/supplies/{supplyId}/trbx` — Получить список грузомест поставки (getV3SuppliesSupplyIdTrbx)
- `POST /api/v3/supplies/{supplyId}/trbx` — Добавить грузоместа к поставке (postV3SuppliesSupplyIdTrbx)
- `DELETE /api/v3/supplies/{supplyId}/trbx` — Удалить грузоместа из поставки (deleteV3SuppliesSupplyIdTrbx)
- `POST /api/v3/supplies/{supplyId}/trbx/stickers` — Получить стикеры грузомест поставки (postV3SuppliesSupplyIdTrbxStickers)

### Заказы DBW (`04-orders-dbw.yaml`)
- `POST /api/marketplace/v3/dbw/orders/client` — Информация о покупателе (postV3DbwOrdersClient)
- `POST /api/marketplace/v3/dbw/orders/meta/delete` — Удалить идентификаторы маркировки сборочных заданий (postV3DbwOrdersMetaDelete)
- `POST /api/marketplace/v3/dbw/orders/meta/details` — Получить идентификаторы маркировки сборочных заданий (postV3DbwOrdersMetaDetails)
- `POST /api/marketplace/v3/dbw/orders/meta/sgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями (postV3DbwOrdersMetaSgtin)
- `POST /api/marketplace/v3/dbw/orders/status/cancel` — Отменить сборочные задания (postV3DbwOrdersStatusCancel)
- `POST /api/marketplace/v3/dbw/orders/status/confirm` — Перевести сборочные задания на сборку (postV3DbwOrdersStatusConfirm)
- `POST /api/marketplace/v3/dbw/orders/status/deliver` — Перевести сборочные задания в доставку (postV3DbwOrdersStatusDeliver)
- `GET /api/v3/dbw/orders` — Получить информацию о завершенных сборочных заданиях (getV3DbwOrders)
- `POST /api/v3/dbw/orders/courier` — Информация о курьере (postV3DbwOrdersCourier)
- `POST /api/v3/dbw/orders/delivery-date` — Получить дату и время доставки (postV3DbwOrdersDeliveryDate)
- `GET /api/v3/dbw/orders/new` — Получить список новых сборочных заданий (getV3DbwOrdersNew)
- `POST /api/v3/dbw/orders/status` — Получить статусы сборочных заданий (postV3DbwOrdersStatus)
- `POST /api/v3/dbw/orders/stickers` — Получить стикеры сборочных заданий (postV3DbwOrdersStickers)
- `PATCH /api/v3/dbw/orders/{orderId}/cancel` — Отменить сборочное задание (patchV3DbwOrdersOrderIdCancel)
- `PATCH /api/v3/dbw/orders/{orderId}/confirm` — Перевести на сборку (patchV3DbwOrdersOrderIdConfirm)
- `PUT /api/v3/dbw/orders/{orderId}/meta/gtin` — Закрепить GTIN за сборочным заданием (putV3DbwOrdersOrderIdMetaGtin)
- `PUT /api/v3/dbw/orders/{orderId}/meta/imei` — Закрепить IMEI за сборочным заданием (putV3DbwOrdersOrderIdMetaImei)
- `PUT /api/v3/dbw/orders/{orderId}/meta/uin` — Закрепить УИН за сборочным заданием (putV3DbwOrdersOrderIdMetaUin)

### DBS (`05-dbs.yaml`)
- `POST /api/marketplace/v3/dbs/orders/b2b/info` — Информация о покупателе B2B (postV3DbsOrdersB2bInfo)
- `POST /api/marketplace/v3/dbs/orders/final-price` — Получить цены продавца и суммы к оплате (postV3DbsOrdersFinalPrice)
- `POST /api/marketplace/v3/dbs/orders/meta/customs-declaration` — Закрепить номера ДТ за сборочными заданиями (postV3DbsOrdersMetaCustomsDeclaration)
- `POST /api/marketplace/v3/dbs/orders/meta/delete` — Удалить идентификаторы маркировки сборочных заданий (postV3DbsOrdersMetaDelete)
- `POST /api/marketplace/v3/dbs/orders/meta/details` — Получить идентификаторы маркировки сборочных заданий (postV3DbsOrdersMetaDetails)
- `POST /api/marketplace/v3/dbs/orders/meta/gtin` — Закрепить GTIN за сборочными заданиями (postV3DbsOrdersMetaGtin)
- `POST /api/marketplace/v3/dbs/orders/meta/imei` — Закрепить IMEI за сборочными заданиями (postV3DbsOrdersMetaImei)
- `POST /api/marketplace/v3/dbs/orders/meta/sgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями (postV3DbsOrdersMetaSgtin)
- `POST /api/marketplace/v3/dbs/orders/meta/uin` — Закрепить УИН за сборочными заданиями (postV3DbsOrdersMetaUin)
- `POST /api/marketplace/v3/dbs/orders/status/cancel` — Отменить сборочные задания (postV3DbsOrdersStatusCancel)
- `POST /api/marketplace/v3/dbs/orders/status/confirm` — Перевести сборочные задания на сборку (postV3DbsOrdersStatusConfirm)
- `POST /api/marketplace/v3/dbs/orders/status/deliver` — Перевести сборочные задания в доставку (postV3DbsOrdersStatusDeliver)
- `POST /api/marketplace/v3/dbs/orders/status/info` — Получить статусы сборочных заданий (postV3DbsOrdersStatusInfo)
- `POST /api/marketplace/v3/dbs/orders/status/receive` — Сообщить о получении заказов (postV3DbsOrdersStatusReceive)
- `POST /api/marketplace/v3/dbs/orders/status/reject` — Сообщить об отказе от заказов (postV3DbsOrdersStatusReject)
- `POST /api/marketplace/v3/dbs/orders/stickers` — Получить стикеры для сборочных заданий с доставкой в ПВЗ (postV3DbsOrdersStickers)
- `POST /api/v3/dbs/groups/info` — Получить информацию о платной доставке (postV3DbsGroupsInfo)
- `GET /api/v3/dbs/orders` — Получить информацию о завершенных сборочных заданиях (getV3DbsOrders)
- `POST /api/v3/dbs/orders/client` — Информация о покупателе (postV3DbsOrdersClient)
- `POST /api/v3/dbs/orders/delivery-date` — Получить дату и время доставки (postV3DbsOrdersDeliveryDate)
- `GET /api/v3/dbs/orders/new` — Получить список новых сборочных заданий (getV3DbsOrdersNew)

### Самовывоз (`06-in-store-pickup.yaml`)
- `POST /api/marketplace/v3/click-collect/orders/final-price` — Получить цены продавца и суммы к оплате (postV3ClickCollectOrdersFinalPrice)
- `POST /api/marketplace/v3/click-collect/orders/meta/customs-declaration` — Закрепить номера ДТ за сборочными заданиями (postV3ClickCollectOrdersMetaCustomsDeclaration)
- `POST /api/marketplace/v3/click-collect/orders/meta/delete` — Удалить идентификаторы маркировки сборочных заданий (postV3ClickCollectOrdersMetaDelete)
- `POST /api/marketplace/v3/click-collect/orders/meta/details` — Получить идентификаторы маркировки сборочных заданий (postV3ClickCollectOrdersMetaDetails)
- `POST /api/marketplace/v3/click-collect/orders/meta/gtin` — Закрепить GTIN за сборочными заданиями (postV3ClickCollectOrdersMetaGtin)
- `POST /api/marketplace/v3/click-collect/orders/meta/imei` — Закрепить IMEI за сборочными заданиями (postV3ClickCollectOrdersMetaImei)
- `POST /api/marketplace/v3/click-collect/orders/meta/sgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями (postV3ClickCollectOrdersMetaSgtin)
- `POST /api/marketplace/v3/click-collect/orders/meta/uin` — Закрепить УИН за сборочными заданиями (postV3ClickCollectOrdersMetaUin)
- `POST /api/marketplace/v3/click-collect/orders/status/cancel` — Отменить сборочные задания (postV3ClickCollectOrdersStatusCancel)
- `POST /api/marketplace/v3/click-collect/orders/status/confirm` — Перевести сборочные задания на сборку (postV3ClickCollectOrdersStatusConfirm)
- `POST /api/marketplace/v3/click-collect/orders/status/info` — Получить статусы сборочных заданий (postV3ClickCollectOrdersStatusInfo)
- `POST /api/marketplace/v3/click-collect/orders/status/prepare` — Сообщить, что сборочные задания готовы к выдаче (postV3ClickCollectOrdersStatusPrepare)
- `POST /api/marketplace/v3/click-collect/orders/status/receive` — Сообщить, что заказы приняты покупателями (postV3ClickCollectOrdersStatusReceive)
- `POST /api/marketplace/v3/click-collect/orders/status/reject` — Сообщить об отказе от заказов (postV3ClickCollectOrdersStatusReject)
- `GET /api/v3/click-collect/orders` — Получить информацию о завершённых сборочных заданиях (getV3ClickCollectOrders)
- `POST /api/v3/click-collect/orders/client` — Информация о покупателе (postV3ClickCollectOrdersClient)
- `POST /api/v3/click-collect/orders/client/identity` — Проверить, что заказ принадлежит покупателю (postV3ClickCollectOrdersClientIdentity)
- `GET /api/v3/click-collect/orders/new` — Получить список новых сборочных заданий (getV3ClickCollectOrdersNew)

### Поставки FBW (`07-orders-fbw.yaml`)
- `GET /api/supplies/v1/discrepancies/{supplyId}` — Расхождения в поставке (getV1SuppliesSupplyIdDiscrepanciesQuantity)
- `GET /api/supplies/v1/drafts` — Список черновиков (getV1Drafts)
- `POST /api/supplies/v1/drafts` — Создать черновик (postV1Drafts)
- `DELETE /api/supplies/v1/drafts/{draftId}` — Удалить черновик (deleteV1DraftsDraftId)
- `GET /api/supplies/v1/drafts/{draftId}/items` — Список товаров в черновике (getV1DraftsDraftIdItems)
- `POST /api/supplies/v1/drafts/{draftId}/items` — Добавить товары в черновик (postV1DraftsDraftIdItems)
- `DELETE /api/supplies/v1/drafts/{draftId}/items` — Удалить товары из черновика (deleteV1DraftsDraftIdItems)
- `POST /api/v1/acceptance/options` — Опции приёмки (postV1AcceptanceOptions)
- `POST /api/v1/supplies` — Список поставок (postV1Supplies)
- `GET /api/v1/supplies/{ID}` — Детали поставки (getV1SuppliesId)
- `GET /api/v1/supplies/{ID}/goods` — Товары поставки (getV1SuppliesIdGoods)
- `GET /api/v1/supplies/{ID}/package` — Упаковка поставки (getV1SuppliesIdPackage)
- `GET /api/v1/transit-tariffs` — Транзитные направления (getV1TransitTariffs)
- `GET /api/v1/warehouses` — Список складов (getV1Warehouses)

### Маркетинг и продвижение (`08-promotion.yaml`)
- `PATCH /adv/v0/auction/nms` — Изменение списка карточек товаров в кампаниях (patchV0AuctionNms)
- `PUT /adv/v0/auction/placements` — Изменение мест размещения в кампаниях с ручной ставкой (putV0AuctionPlacements)
- `GET /adv/v0/delete` — Удаление кампании (getV0Delete)
- `POST /adv/v0/normquery/bids` — Установить ставки для поисковых кластеров (postV0NormqueryBids)
- `DELETE /adv/v0/normquery/bids` — Удалить ставки поисковых кластеров (deleteV0NormqueryBids)
- `POST /adv/v0/normquery/get-bids` — Список ставок поисковых кластеров (postV0NormqueryGetBids)
- `POST /adv/v0/normquery/get-minus` — Список минус-фраз кампаний (postV0NormqueryGetMinus)
- `POST /adv/v0/normquery/list` — Списки активных и неактивных поисковых кластеров (postV0NormqueryList)
- `POST /adv/v0/normquery/set-minus` — Установка и удаление минус-фраз (postV0NormquerySetMinus)
- `POST /adv/v0/normquery/stats` — Статистика поисковых кластеров (postV0NormqueryStats)
- `GET /adv/v0/pause` — Пауза кампании (getV0Pause)
- `POST /adv/v0/rename` — Переименование кампании (postV0Rename)
- `GET /adv/v0/start` — Запуск кампании (getV0Start)
- `GET /adv/v0/stop` — Завершение кампании (getV0Stop)
- `GET /adv/v1/advert` — Информация о медиакампании (getV1Advert)
- `GET /adv/v1/adverts` — Список медиакампаний (getV1Adverts)
- `GET /adv/v1/balance` — Баланс (getV1Balance)
- `POST /adv/v1/budget/deposit` — Пополнение бюджета кампании (postV1BudgetDeposit)
- `GET /adv/v1/count` — Количество медиакампаний (getV1Count)
- `POST /adv/v1/normquery/stats` — Статистика по поисковым кластерам с детализацией по дням (postV1NormqueryStats)
- `GET /adv/v1/payments` — Получение истории пополнений счёта (getV1Payments)
- `GET /adv/v1/promotion/count` — Списки кампаний (getV1PromotionCount)
- `POST /adv/v1/stats` — Статистика медиакампаний (postV1Stats)
- `GET /adv/v1/supplier/subjects` — Предметы для кампаний (getV1SupplierSubjects)
- `GET /adv/v1/upd` — Получение истории затрат (getV1Upd)
- `POST /adv/v2/seacat/save-ad` — Создать кампанию (postV2SeacatSaveAd)
- `POST /adv/v2/supplier/nms` — Карточки товаров для кампаний (postV2SupplierNms)
- `GET /adv/v3/fullstats` — Статистика кампаний (getV3Fullstats)
- `POST /advert/v1/media/campaigns/stats` — Статистика медиакампаний (postV1MediaCampaignsStats)
- `POST /advert/v1/media/creatives/stats` — Статистика креативов медиакампаний (postV1MediaCreativesStats)
- `POST /advert/v1/media/groups/stats` — Статистика групп объявлений (postV1MediaGroupsStats)
- `GET /api/advert/v0/autobid` — Получить настройки автобиддера (getV0Autobid)
- `PUT /api/advert/v0/autobid` — Управление автобиддером (putV0Autobid)
- `GET /api/advert/v0/bids/recommendations` — Рекомендуемые ставки для карточек товаров и поисковых кластеров (getV0BidsRecommendations)
- `GET /api/advert/v0/daily-limits` — Получить настройки дневных лимитов кампаний (getV0DailyLimits)
- `PUT /api/advert/v0/daily-limits` — Настройка дневных лимитов кампаний (putV0DailyLimits)
- `GET /api/advert/v0/positions` — Позиции карточек товаров в поисковой выдаче (getV0Positions)
- `PATCH /api/advert/v1/bids` — Изменение ставок в кампаниях (patchV1Bids)
- `POST /api/advert/v1/bids/min` — Минимальные ставки для карточек товаров (postV1BidsMin)
- `GET /api/advert/v1/config` — Конфигурационные значения продвижения (getV1Config)
- `POST /api/advert/v1/normquery/bids` — Установить ставки для поисковых кластеров в валюте профиля продавца (postV1NormqueryBids)
- `GET /api/advert/v2/adverts` — Информация о кампаниях (getV2Adverts)
- `POST /api/advert/v2/budget` — Остатки бюджетов кампаний (postV2Budget)
- `GET /api/advert/v3/adverts` — Информация о кампаниях (getV3Adverts)
- `GET /api/advert/v4/fullstats` — Плоская статистика кампаний (getV4Fullstats)
- `GET /api/v1/calendar/promotions` — Список акций (getV1CalendarPromotions)
- `GET /api/v1/calendar/promotions/details` — Детальная информация об акциях (getV1CalendarPromotionsDetails)
- `GET /api/v1/calendar/promotions/nomenclatures` — Список товаров для участия в акции (getV1CalendarPromotionsNomenclatures)
- `POST /api/v1/calendar/promotions/upload` — Добавить товар в акцию (postV1CalendarPromotionsUpload)

### Общение с покупателями (`09-communications.yaml`)
- `GET /api/feedbacks/v1/pins` — Список закреплённых и откреплённых отзывов (getV1Pins)
- `POST /api/feedbacks/v1/pins` — Закрепить отзывы (postV1Pins)
- `DELETE /api/feedbacks/v1/pins` — Открепить отзывы (deleteV1Pins)
- `GET /api/feedbacks/v1/pins/count` — Количество закреплённых и откреплённых отзывов (getV1PinsCount)
- `GET /api/feedbacks/v1/pins/limits` — Лимиты закреплённых отзывов (getV1PinsLimits)
- `PATCH /api/v1/claim` — Ответ на заявку покупателя (patchV1Claim)
- `GET /api/v1/claims` — Заявки покупателей на возврат (getV1Claims)
- `GET /api/v1/feedback` — Получить отзыв по ID (getV1Feedback)
- `GET /api/v1/feedbacks` — Список отзывов (getV1Feedbacks)
- `POST /api/v1/feedbacks/answer` — Ответить на отзыв (postV1FeedbacksAnswer)
- `PATCH /api/v1/feedbacks/answer` — Отредактировать ответ на отзыв (patchV1FeedbacksAnswer)
- `GET /api/v1/feedbacks/archive` — Список архивных отзывов (getV1FeedbacksArchive)
- `GET /api/v1/feedbacks/count` — Количество отзывов (getV1FeedbacksCount)
- `GET /api/v1/feedbacks/count-unanswered` — Необработанные отзывы (getV1FeedbacksCountUnanswered)
- `POST /api/v1/feedbacks/order/return` — Возврат товара по ID отзыва (postV1FeedbacksOrderReturn)
- `GET /api/v1/new-feedbacks-questions` — Непросмотренные отзывы и вопросы (getV1NewFeedbacksQuestions)
- `GET /api/v1/question` — Получить вопрос по ID (getV1Question)
- `GET /api/v1/questions` — Список вопросов (getV1Questions)
- `PATCH /api/v1/questions` — Работа с вопросами (patchV1Questions)
- `GET /api/v1/questions/count` — Количество вопросов (getV1QuestionsCount)
- `GET /api/v1/questions/count-unanswered` — Неотвеченные вопросы (getV1QuestionsCountUnanswered)
- `GET /api/v1/seller/chats` — Список чатов (getV1SellerChats)
- `GET /api/v1/seller/download/{id}` — Получить файл из сообщения (getV1SellerDownloadId)
- `GET /api/v1/seller/events` — События чатов (getV1SellerEvents)
- `POST /api/v1/seller/message` — Отправить сообщение (postV1SellerMessage)

### Тарифы (`10-rates.yaml`)
- `GET /api/tariffs/v1/acceptance/coefficients` — Тарифы на поставку (getV1AcceptanceCoefficients)
- `GET /api/v1/tariffs/box` — Тарифы для коробов (getV1TariffsBox)
- `GET /api/v1/tariffs/commission` — Комиссия по категориям товаров (getV1TariffsCommission)
- `GET /api/v1/tariffs/pallet` — Тарифы для монопаллет (getV1TariffsPallet)
- `GET /api/v1/tariffs/return` — Тарифы на возврат (getV1TariffsReturn)

### Аналитика и данные (`11-analytics.yaml`)
- `POST /api/analytics/v1/order-feed` — Получить отчёт (postV1OrderFeed)
- `POST /api/analytics/v1/stocks-report/seller-warehouses` — Остатки на складах продавца (postV1StocksReportSellerWarehouses)
- `POST /api/analytics/v1/stocks-report/wb-warehouses` — Остатки на складах WB (postV1StocksReportWbWarehouses)
- `POST /api/analytics/v2/item-rating` — Получить отчёт (postV2ItemRating)
- `POST /api/analytics/v3/sales-funnel/grouped/history` — Статистика групп карточек товаров по дням (postV3SalesFunnelGroupedHistory)
- `POST /api/analytics/v3/sales-funnel/products` — Статистика карточек товаров за период (postV3SalesFunnelProducts)
- `POST /api/analytics/v3/sales-funnel/products/history` — Статистика карточек товаров по дням (postV3SalesFunnelProductsHistory)
- `GET /api/v2/nm-report/downloads` — Получить список отчётов (getV2NmReportDownloads)
- `POST /api/v2/nm-report/downloads` — Создать отчёт (postV2NmReportDownloads)
- `GET /api/v2/nm-report/downloads/file/{downloadId}` — Получить отчёт (getV2NmReportDownloadsFileDownloadId)
- `POST /api/v2/nm-report/downloads/retry` — Сгенерировать отчёт повторно (postV2NmReportDownloadsRetry)
- `POST /api/v2/search-report/product/orders` — Заказы и позиции по поисковым запросам товара (postV2SearchReportProductOrders)
- `POST /api/v2/search-report/product/search-texts` — Поисковые запросы по товару (postV2SearchReportProductSearchTexts)
- `POST /api/v2/search-report/report` — Основная страница (postV2SearchReportReport)
- `POST /api/v2/search-report/table/details` — Пагинация по товарам в группе (postV2SearchReportTableDetails)
- `POST /api/v2/search-report/table/groups` — Пагинация по группам (postV2SearchReportTableGroups)
- `POST /api/v2/stocks-report/offices` — Данные по складам (postV2StocksReportOffices)
- `POST /api/v2/stocks-report/products/groups` — Данные по группам (postV2StocksReportProductsGroups)
- `POST /api/v2/stocks-report/products/products` — Данные по товарам (postV2StocksReportProductsProducts)
- `POST /api/v2/stocks-report/products/sizes` — Данные по размерам (postV2StocksReportProductsSizes)

### Отчёты (`12-reports.yaml`)
- `GET /api/analytics/v1/deductions` — Подмены и неверные вложения (getV1Deductions)
- `GET /api/analytics/v1/item-returns` — Получить отчёт (getV1ItemReturns)
- `GET /api/analytics/v1/measurement-penalties` — Удержания за занижение габаритов упаковки (getV1MeasurementPenalties)
- `GET /api/analytics/v1/warehouse-measurements` — Замеры склада (getV1WarehouseMeasurements)
- `GET /api/v1/acceptance_report` — Создать отчёт (getV1AcceptanceReport)
- `GET /api/v1/acceptance_report/tasks/{task_id}/download` — Получить отчёт (getV1AcceptanceReportTasksTaskIdDownload)
- `GET /api/v1/acceptance_report/tasks/{task_id}/status` — Проверить статус (getV1AcceptanceReportTasksTaskIdStatus)
- `GET /api/v1/analytics/antifraud-details` — Самовыкупы (getV1AnalyticsAntifraudDetails)
- `GET /api/v1/analytics/banned-products/blocked` — Получить отчёт (getV1AnalyticsBannedProducsBlocked)
- `GET /api/v1/analytics/brand-share` — Получить отчёт (getV1AnalyticsBrandShare)
- `GET /api/v1/analytics/brand-share/brands` — Бренды продавца (getV1AnalyticsBrandShareBrands)
- `GET /api/v1/analytics/brand-share/parent-subjects` — Родительские категории бренда (getV1AnalyticsBrandShareParentSubjects)
- `POST /api/v1/analytics/excise-report` — Получить отчёт (postV1AnalyticsExciseReport)
- `GET /api/v1/analytics/goods-labeling` — Маркировка товара (getV1AnalyticsGoodsLabeling)
- `GET /api/v1/paid_storage` — Создать отчёт (getV1PaidStorage)
- `GET /api/v1/paid_storage/tasks/{task_id}/download` — Получить отчёт (getV1PaidStorageTasksTaskIdDownload)
- `GET /api/v1/paid_storage/tasks/{task_id}/status` — Проверить статус (getV1PaidStorageTasksTaskIdStatus)
- `GET /api/v1/supplier/orders` — Заказы (getV1SupplierOrders)
- `GET /api/v1/supplier/sales` — Продажи (getV1SupplierSales)
- `GET /api/v1/warehouse_remains` — Создать отчёт (getV1WarehouseRemains)
- `GET /api/v1/warehouse_remains/tasks/{task_id}/download` — Получить отчёт (getV1WarehouseRemainsTasksTaskIdDownload)
- `GET /api/v1/warehouse_remains/tasks/{task_id}/status` — Проверить статус (getV1WarehouseRemainsTasksTaskIdStatus)

### Документы и бухгалтерия (`13-finances.yaml`)
- `POST /api/finance/v1/acquiring/detailed` — Детализации к отчётам об издержках на приём платежей за период (postV1AcquiringDetailed)
- `POST /api/finance/v1/acquiring/detailed/{reportId}` — Детализации к отчётам об издержках на приём платежей по ID отчётов (postV1AcquiringDetailedReportId)
- `POST /api/finance/v1/acquiring/list` — Список отчётов об издержках на приём платежей (postV1AcquiringList)
- `POST /api/finance/v1/sales-reports/detailed` — Детализации к отчётам реализации за период (postV1SalesReportsDetailed)
- `POST /api/finance/v1/sales-reports/detailed/{reportId}` — Детализации к отчётам реализации по ID отчётов (postV1SalesReportsDetailedReportId)
- `POST /api/finance/v1/sales-reports/list` — Список отчётов реализации (postV1SalesReportsList)
- `GET /api/v1/account/balance` — Получить баланс продавца (getV1AccountBalance)
- `GET /api/v1/documents/categories` — Категории документов (getV1DocumentsCategories)
- `GET /api/v1/documents/download` — Получить документ (getV1DocumentsDownload)
- `POST /api/v1/documents/download/all` — Получить документы (postV1DocumentsDownloadAll)
- `GET /api/v1/documents/list` — Список документов (getV1DocumentsList)
<!-- METHODS_LIST_END -->
