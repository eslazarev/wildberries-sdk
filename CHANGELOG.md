# Changelog

## Unreleased
### Changed (2026.12.30)
- Цены и скидки: снижены лимиты запросов для методов категории — для Персонального/Сервисного/«Базовый с секретом» с 10 запросов за 6 сек (интервал 600 мс) до 5 запросов за 6 сек (интервал 1200 мс); всплеск 5 запросов без изменений.
- Финансы: уточнены описания полей в схемах — `kvwBase` («% Базовый»), `forPay` («К перечислению Продавцу за реализованный Товар»), `vwNds` («НДС с Вознаграждения Wildberries»), `country` теперь «Страна доставки» (вместо «Страна продажи»), `acquiringFee` («в т.ч. НДС»).

### Changed (2026.12.29)
- Контент (Items)
  - Исправлена ссылка в описании метода «Код ОКПД2 предмета»: обновлён якорь на `operation/getV2ObjectAll` вместо устаревшего `paths/.../get`.
  - Уточнено условие в описании поля `quantum` (B2B): теперь «Только при `"enabled": true`» вместо `"enable": true` (в нескольких схемах/ответах).
  - Обновлены лимиты burst для двух методов категории «Контент»: при лимите 300 запросов/мин и интервале 200 мс всплеск увеличен с 2 до 20 запросов.

- Финансы (Finances)
  - Добавлено поле `agencyVatSum` (string) — «Удержание Агентского НДС» в агрегированных суммах отчёта.
  - Добавлено поле `agencyVatAmount` (string) — «Удержание Агентского НДС» на уровне детализации по операции/заказу.
  - Удалено поле `agencyVat` (number, %) — «Удержание Агентского НДС, % (только для продавцов из Кыргызстана)».
  - Изменены описания полей:
    - `paidAcceptanceSum`: «Стоимость операций при приёмке» → «Стоимость обработки товара».
    - `paidAcceptance`: «Операции на приёмке» → «Операции при приёмке».
    - `cashbackDiscountSum`: уточнено описание на «В том числе Компенсация скидки по программе лояльности».
  - Переформатировано описание enum `reportType` без изменения значений (1 — основной, 2 — по выкупам).

### Changed (2026.12.25)
- Товары (Items): в двух методах снижён параметр «Всплеск» rate limit с 20 до 2 запросов при лимите 300 запросов/мин и интервале 200 мс.
- Заказы FBS: для операции, где возможна ошибка `LogisticsWaybillNotFound`, изменён HTTP-код ответа с `404` на `409` (ЭТрН не найдена).
- Продвижение (Promotion): уточнено описание поля `sum` в статистике — теперь явно указано, что сумма затрат в рублях включает промо-бонусы (1 бонус = 1 ₽).
- Продвижение (Promotion): уточнено описание поля `cost` — добавлено примечание, что значение может отличаться от фактических списаний в методе получения истории затрат (`getV1Upd`).
- Продвижение (Promotion): в нескольких схемах для массивов исправлено ограничение размера — вместо `maximum: 100` указано `maxItems: 100`.

### Changed (2026.12.24)
- Товары (Контент): обновлены лимиты запросов для одного из методов — 1 мин: 80→100 запросов, интервал 750→600 мс (всплеск 5 без изменений).
- Товары (Контент): обновлены лимиты запросов для одного из методов — 1 мин: 8→10 запросов, интервал 7500 мс→6 сек (всплеск 5 без изменений).
- Товары (Контент): в описаниях лимитов/исключений для ряда методов добавлены/переставлены разделители `<hr>` (документационные правки, без изменения API).
- Склады/Логистика: схема `Warehouse` изменена — добавлено поле `storeId` (int64, внутренний технический ID склада).
- Склады/Логистика: схема `Warehouse` — уточнены описания и примеры полей (`name`, `officeId`, `id`, `deliveryType`), убраны `nullable: false` у ряда полей (смягчение требований в схеме).
- Склады/Логистика: исправлено написание типа доставки `EDBS` (ранее `ЕDBS` с кириллической «Е») в описаниях `deliveryType`.
- Коммуникации: схема ответа с `data` — удалено явное `type: object` у `data` (остался `allOf` с `$ref` на `Data`).

### Changed (2026.12.23)
- Общие
  - Удалены поля пользователя `firstName`, `secondName`, `patronymic` из схемы и примеров (ранее помечены как deprecated).
  - Унифицированы схемы ошибок: поля `title`, `detail`, `requestId`, `origin`, `status`, `message` переведены на переиспользуемые `$ref`-схемы (`Title`, `Detail`, `RequestId`, `Origin`, `Status`, `Message`); описание `requestId` приведено к «ID запроса».

- Товары (Контент / Item management)
  - Медиафайлы: добавлен новый endpoint `GET /api/content/v3/media/{taskId}/status` для проверки статуса загрузки (возвращает `data.status=success`), лимит 200 req/min (интервал 300 мс, всплеск 5).
  - Медиафайлы: ответы `POST /api/content/v3/media/file` и `POST /api/content/v3/media/save` изменены — теперь `200` возвращает `data.taskId` (UUID задания на загрузку); добавлены компоненты `MediaFilesUpload` и `MediaFilesTaskIdStatus`.
  - Медиафайлы: для `POST /api/content/v3/media/save` обновлена обработка ошибок — `409` переименован в «Конфликт» и добавлены примеры; добавлен `429 Too Many Requests`; удалён `422 Отсутствует параметр nmId` (валидация перенесена в `400` с примером).
  - Медиафайлы: тела запросов вынесены в `requestBodies` (`MediaFilesFile` для multipart с обязательным `uploadfile`, `MediaFilesSave` с обязательными `nmId` и `data`).
  - Листинги/проверки документов: в ответах добавлено поле `issues[]` (код ошибки + `documentTypes[]` с перечислением типов документов) для списка документов с ошибками.
  - Множественные ответы контента: поля `error`, `errorText`, `additionalErrors`, `data` унифицированы через новые схемы (`fieldsErrors_Error`, `ErrorText`, `AdditionalErrors`, `Data`); добавлены общие схемы `CreatedAt`, `UpdatedAt`, `Total`, `Limit`, `StatusText`.

- Заказы FBS
  - Унификация схем ошибок: добавлены общие схемы (`Title`, `Detail`, `RequestId`, `Origin`, `StatusText`, `Timestamp`, `Message`, `Data`, `Status`, `CreatedAt`) и переведены существующие ответы/модели на `$ref`.
  - Документация: в `UpdateSuppliesDispatchMethodRequest.shippingPointId` обновлена ссылка на метод получения пунктов отгрузки (на `getV3FbsSuppliesSupplyIdShippingPoints`).

- Заказы DBW
  - Унификация ошибок/идентификаторов: `requestId` и коды ошибок переведены на `$ref` (`RequestId`, `Code`, `Origin`, `Title`, `Message`, `AdditionalErrors`, `CreatedAt`); описание `requestId` приведено к «ID запроса».

- Заказы DBS
  - Унификация ошибок/идентификаторов: `requestId`, `code`, `message`, `data`, `createdAt` переведены на общие `$ref`-схемы (`RequestId`, `Code`, `Message`, `Data`, `CreatedAt`, `Origin`, `Title`, `Detail`).

- Самовывоз из магазина (In-store pickup)
  - Унификация ошибок/идентификаторов: `requestId`, `code`, `detail`, `title`, `origin`, `message`, `createdAt` переведены на общие `$ref`-схемы (`RequestId`, `Code`, `Detail`, `Title`, `Origin`, `Message`, `CreatedAt`, `AdditionalErrors`).

- Заказы FBW
  - Поставки/расхождения: уточнено описание метода расхождений — исключены поставки на ПВЗ и ПФЦ; уточнена формулировка про период «не позднее года назад».
  - Поставки: уточнено поведение поля расхождений — возвращается только для `boxTypeID=5` (монопаллеты) в СЦ/склады и может изменяться при выявлении расхождений после приёмки.
  - Унификация схем: вынесены общие типы (`StatusId`, `BoxTypeId`, `NeedKiz`, `VendorCode`, `NmId`, `StorageCoef`, `DraftId`, `CreatedAt`, `UpdatedAt`, `Total`, `DateFrom`, `DateTo`, `TechSize`) и переведены поля моделей на `$ref`.

- Продвижение (Promotion)
  - Медиакампании: в описаниях методов (`количество`, `список`, `информация`, `статистика`) добавлено/уточнено ограничение «только для кампаний сервиса WB Медиа»; метод статистики помечен как отключаемый 15 февраля (уточнение текста).
  - Статистика WB Медиа: для нескольких `403`-ответов добавлен пример `Response403TokenType`.
  - Схемы: `PlacementType` перенесён/нормализован в общем разделе компонентов; унифицированы схемы ошибок через `$ref` (`Title`, `Detail`, `RequestId`, `Origin`, `Status`, `Message`, `ErrorText`).

- Коммуникации (Вопросы/Отзывы/Чаты/Претензии)
  - Унификация ответов: поля `error`, `errorText`, `requestId`, `title`, `detail`, `origin`, `status`, `total` переведены на общие `$ref`-схемы (`Error`, `ErrorText`, `RequestId`, `Title`, `Detail`, `Origin`, `Status`, `Total`, `Data`); в ряде ответов добавлен `example: null` для `additionalErrors`.
  - Тексты: `productDetails` описание локализовано на русский («Информация о товаре»).

- Тарифы/Коэффициенты (Rates)
  - Унификация схем: `storageCoef`, `deliveryBaseLiter`, `storageBaseLiter`, `subjectName` и ошибки (`status`, `detail`, `requestId`, `origin`, `title`) переведены на общие `$ref`-схемы; добавлены новые общие схемы (`SubjectName`, `StorageCoef`, `DeliveryBaseLiter`, `StorageBaseLiter`, `Status`, `Title`, `Detail`, `Origin`, `RequestId`).

- Аналитика (Analytics)
  - Остатки/склады: расширены модели складов — добавлены `countryName` и `cargoType` (enum `XLRG`/`""`), обновлены описания `regionName` как «регион отгрузки» и ссылки на релиз-ноты `id=628`; обновлены обязательные поля (`required`) в `TableOfficeItem`, `TableDispatchOfficeItem`, `InventoryWbResponse.items[]`, `InventorySellerResponse.items[]`.
  - Остатки: в описаниях методов уточнено, что агрегированные данные возвращаются отдельно для складов продавца и ПФЦ (значения `regionName/officeName`).
  - Пагинация: параметры `limit/offset` во множестве запросов переведены на общие схемы `Limit`/`Offset` (с сохранением default/maximum).
  - Унификация ошибок: ответы ошибок переведены на `$ref`-схемы (`Title`, `Detail`, `RequestId`, `Origin`, `StatusText`, `Timestamp`, `Data`); для `ErrorObject400` добавлен явный `example`.
  - CSV-описания: обновлены ссылки на релиз-ноты для полей `RegionName/OfficeName` (с `id=605` на `id=628`) и примеры значений складов.

- Отчёты (Reports)
  - Retentions: для `400` и `403` добавлены именованные `examples` (`Response400Retentions`, `Response403Retentions`) и сами примеры в components.
  - Унификация ошибок: `Response400Retentions`/`Response403Retentions` и прочие ошибки переведены на `$ref`-схемы (`Title`, `Detail`, `RequestId`, `Origin`, `Status`); описание `requestId` приведено к «ID запроса».
  - Мелкие правки: форматирование описаний (`returnReason`, порядок `nullable` у `kiz`) без изменения контракта.

- Финансы (Finances)
  - Пагинация: параметры `limit` и `offset` в запросах отчётов переведены на общие схемы `Limit`/`Offset` (с сохранением `default` и `maximum`).
  - Унификация ошибок: добавлены общие схемы (`Status`, `Title`, `Detail`, `RequestId`, `Origin`) и переведены ответы ошибок на `$ref`; для нескольких `4xx`-ответов добавлены явные `example`-объекты.

### Changed (2026.12.19)
- Orders FBS: обновлено описание установки параметров отгрузки/ЭТрН — указывать до передачи поставки в доставку (`patchV3SuppliesSupplyIdDeliver`); при сканировании поставки ошибка `409` теперь возвращается в объектах поставок внутри ответа `200`, статус обработки ЭТрН проверять через `postV3FbsSuppliesWaybillStatus`
- Orders FBS: удалён пример ошибки `WaybillUUIDConflict` (409) из ответов и из `components/examples`
- Orders FBS: изменены правила добавления грузомест — теперь в одном грузоместе может быть несколько заказов; введено ограничение на максимальное число грузомест: не более половины количества заказов (округление вверх для нечётного числа)
- Orders FBS: для метода добавления грузомест добавлен ответ `409` с ошибкой `409SupplyDeliverError` и примером `FailedToAddSupplyTrbx`
- DBS: переименование поля признака B2B-продажи `isB2b` → `isB2B` (в т.ч. в `required`, описаниях и ссылках на условия/ошибки); клиентам нужно обновить сериализацию/десериализацию
- DBS: поле `wbStickerId` изменено на `nullable: true` (может отсутствовать/быть `null` даже при типе `integer`)

### Changed (2026.12.17)
- Orders FBS: обновлён набор примеров ошибок для одного из методов — удалён пример `WarehouseNameInvalid`, добавлены `IncorrectRequest`, `IncorrectParameter`, `PassValidationError`.
- Orders FBS: добавлен пример ошибки `PassValidationError` (код `PassValidationError`) — валидация данных пропуска не пройдена (например, истёк срок действия; сообщение: `the pass is expired, incorrect pass_date_valid_to`).

### Changed (2026.12.16)
- Orders FBS: в методах работы с поставками добавлены новые примеры ошибок — `NoOrders` (409, нет заказов в поставке), `SupplyNeedBoxes` (ПВЗ не примет поставку без грузомест), `WaybillRequired` (не указан/не прошёл проверку ID ЭТрН)
- Orders FBS: уточнена логика добавления грузомест — теперь в одном грузоместе может быть только один заказ (ранее допускалось несколько)
- Orders FBS: в схеме `UpdateSupplyShippingMethod` поле `shippingDt` исключено из `required`; в описании уточнено, что дата отгрузки обязательна только для заказов МГТ (`cargoType: 1`) и КГТ+ (`cargoType: 3`)
- Orders DBW: исправлена ссылка в описании процесса перевода задания «на сборку» (`postV3DbwOrdersStatusConfirm` вместо опечатки `...Cnfirm`)
- Orders DBW: из ответов некоторых методов удалён статус `402` (ссылка на `#/components/responses/402`)
- Orders DBW: изменён формат примеров batch-ошибок — поле `detail` теперь строка (`''`), а не объект (`{}`)
- Promotion (Управление кампаниями): добавлены новые эндпоинты автобиддера для CPC-кампаний — `GET /api/advert/v0/autobid` (получить настройки, лимит 5 rps) и `PUT /api/advert/v0/autobid` (включение/выключение и обновление настроек, лимит 1 rps)
- Promotion (Управление кампаниями): добавлены схемы автобиддера `V0GetAutobidResponse`, `V0PutAutobidRequest` и связанные структуры (`positionRange`, `maxBid`, `currency`); `positionRange` обязателен при `enabled=true` и допускает только диапазоны 1–2, 3–10, 11–34
- Promotion (Кампании): метод `GET /.../getV3Adverts` помечен как read-only (`x-readonly-method: true`) и получил явный ответ `403`
- Promotion (Статистика): `GET /.../getV3Fullstats` помечен как `deprecated` и будет отключён 8 февраля (ссылка на release notes)
- Promotion (Статистика): для `GET /.../getV4Fullstats` детализирован ответ `403` (problem+json с примерами `Response403TokenCategory/Type`); уточнено описание параметра `advertIds` («ID кампаний»)
- Promotion (Конфиг): в `V2GetConfigResponse` добавлены поля `cpcMaxBid`, `cpmMaxBid` и уточнены описания ставок/шагов как «в разменных единицах (0,01 базовой валюты)»; пример ответа вынесен в `components/examples/V2GetConfigResponseExmpl`
- Promotion (Ошибки/примеры): обновлён текст ошибки несовместимости параметров — `advertIds` теперь нельзя использовать вместе с `statuses`, `paymentType`, `next`, `limit`; в примере ставок изменён `bids[].type` с `search` на `combined`
- Analytics: правки формулировок в описаниях полей («покупатель» вместо «пользователь/клиент»), а также обновлён пример `offset` на `0` (ранее `500000`)
- Reports (Возвраты): добавлен query-параметр `locale` для локализации полей ответа `returnType`, `returnStatus`, `subjectName`, `repaymentMethod` (ru/en/zh/hy/ka/kk/tg/tr/uz) с особыми правилами для `dstOfficeAddress`
- Reports (Возвраты): в модели элемента возврата добавлены поля `repaymentMethod` и `trackingNumber` (только для трансграничных возвратов); примеры значений обновлены, `kiz` перенесён ниже по списку полей (без изменения смысла)
- Reports (Возвраты): удалён пример ответа `ReportExample` из `components/examples` и из описания `200`-ответа метода
- Reports (Акцизный отчёт): для `models.ExciseReportResponseData` добавлены обязательные поля (`currency_name_short`, `excise_short`, `fiscal_dt`, `name`, `price`, `srid`) в `required` списка элементов массива

### Changed (2026.12.15)
- Заказы DBW: добавлены batch-эндпоинты перевода статусов — `POST /api/marketplace/v3/dbw/orders/status/confirm` (из `new` в `confirm`) и `POST /api/marketplace/v3/dbw/orders/status/cancel` (из `new`/`confirm` в `cancel`), тело `api.OrdersRequestV2`, ответ `api.StatusSetResponses`
- Заказы DBW: помечены как deprecated и объявлены к отключению 8 февраля одиночные методы `PATCH /api/v3/dbw/orders/{orderId}/confirm` и `PATCH /api/v3/dbw/orders/{orderId}/cancel` (замена на batch-методы)
- Заказы DBW: для `POST /api/v3/dbw/orders/status/deliver` изменён контракт — `200` теперь `api.StatusSetDeliverResponses` (вместо `api.StatusSetResponses`), ошибки `400/403` теперь `api.BatchError` с примерами `IncorrectRequestBatch`/`AccessDeniedBatch`
- Заказы DBW: в `api.OrdersRequestV2.ordersIds` добавлено ограничение `minItems: 1` (по-прежнему `maxItems: 1000`)
- Заказы DBW: добавлены схемы/структуры для ответов доставки и ошибок (`api.StatusSetDeliverResponses`, `api.StatusSetDeliverResponse`, `api.BatchErrorResponse`, `api.BatchErrorDeliverResponse`), уточнены описания/примеры `requestId` и `orderId` в `api.StatusSetResponses`/`api.StatusSetResponse`
- Заказы DBW: унифицирован `origin` в примерах/схемах на `dbw-public-api` (вместо `dbs-public-api`)
- Заказы DBW: обновлена терминология в описаниях — «метаданные» переименованы в «идентификаторы маркировки» для методов `dbwLabelIdentifiers`
- Продвижение / Статистика (WB Медиа): метод `POST /advert/v1/stats` (`postV1Stats`) помечен как deprecated и будет отключён 15 февраля
- Продвижение / Статистика (WB Медиа): добавлены новые эндпоинты статистики с пагинацией и отдельными срезами — `POST https://advert-media-api.wildberries.ru/advert/v1/media/campaigns/stats`, `/advert/v1/media/groups/stats`, `/advert/v1/media/creatives/stats`; поддержка токенов `personal`, `service`, `base-with-secret`
- Продвижение / Статистика (WB Медиа): введены query-параметры пагинации `next` (cursor) и `limit` (1..50, default 20) для новых медиа-эндпоинтов
- Продвижение / Статистика (WB Медиа): добавлены новые схемы для запросов/ответов и ошибок — `MediaStatsBaseRequest` (обязательные `dateFrom/dateTo`, опциональные `campaignIds`), `MediaGroupStats`, `MediaCreativesStats`, `Attribution*`, `CampaignAttribution*`, `VideoStats`, `StatsError` + примеры ошибок (`InvalidBody`, `MissingDates`, `MultipleFields`, `InvalidDates`, `InvalidCursor`, `SupplierAccess`)
- Продвижение / Статистика (WB Медиа): для новых медиа-эндпоинтов установлен лимит 10 запросов/мин (интервал 6 сек, всплеск 10)

### Changed (2026.12.12)
- Авторизация: в JWT `payload` добавлено поле `c` (string) — страна регистрации продавца в формате ISO 3166-1 Alpha-2 (в нижнем регистре, пример: `cn`)
- Новости (newsApi): в описании 403-ответов заменён пример `Response403TokenCategory` на `Response403TokenType` (ошибка «Неверный тип токена» вместо «Неверная категория токена»)

### Changed (2026.12.11)
- Orders FBS: в ответе со схемой `Supply` добавлены поля `rejectDt` (date-time, RFC3339) и `rejectReason` (string) — информация об отклонении поставки на складе
- Orders FBS: в схему заказа добавлено поле `isPickupPointShipmentAllowed` (boolean) с пометкой «Не используется»
- Orders FBS: в схему позиции/заказа добавлено поле `userId` (uint64, nullable) — ID для группировки заказов одного покупателя в одну посылку (возвращается при подключенной тарифной опции)
- Orders FBS: изменена схема `Trbx` — поле `orders` (array<int>) добавлено в `properties` и стало обязательным (`required`), содержит ID сборочных заданий грузоместа

### Changed (2026.12.10)
- Finances: для методов получения списка отчётов реализации и детализаций по ним добавлена поддержка типа токена `base-with-secret` (базовый токен с секретом) в `x-token-types` и описании авторизации.
- Finances: для методов получения списка отчётов по издержкам на приём платежей (acquiring) и детализаций по ним (по ID и за период) добавлена поддержка типа токена `base-with-secret` (базовый токен с секретом) в `x-token-types` и описании авторизации.

### Changed (2026.12.04)
- Orders FBS / Поставки FBS: добавлен PATCH `/api/marketplace/v3/fbs/supplies/waybill` — установка `waybillUuid` (ID ЭТрН) для поставок; до 100 поставок за запрос, доступно только для продавцов из РФ; лимит 300 req/min (burst 20, интервал 200 мс), ответы 4XX считаются как 10 запросов; возможные ошибки включают `409 SupplyShippingRequired`, `409 UnsuitableShippingType`, `409 WaybillUUIDIsProcessing`, `409 WaybillUUIDAlreadyUsed(InSupply)`, `409 Logistics*` и др.
- Orders FBS / Поставки FBS: добавлен POST `/api/marketplace/v3/fbs/supplies/waybill/status` — получение статусов обработки ЭТрН по `supplyIds` (до 100); статусы `processing|complete|error|inconsistentTareType`; доступно только для РФ; тот же лимит 300 req/min (в песочнице дополнительно: максимум 1 rps суммарно для методов Маркетплейса).
- Orders FBS / Поставки FBS: обновлён сценарий и описание `patchV3FbsSuppliesShippingMethod` — для `"shippingType":"transportCompany"` требуется предварительно установить ЭТрН через новый метод; при смене `transportCompany -> selfShipping` ЭТрН сбрасывается и при возврате нужно задавать заново; уточнено, что после сканирования поставки или её грузомест метод возвращает `409`, а обработка ЭТрН проверяется отдельным методом статуса.
- Orders FBS / Поставки FBS: в схемах доставки уточнена обязательность `waybillUuid` при `shippingType=transportCompany`; текст ошибки `409 SupplyAlreadyScanned` изменён с «короба» на «грузоместа».
- Orders FBS / Поставки FBS: при удалении поставки (DELETE поставки) добавлено уточнение — привязанная к поставке ЭТрН удаляется вместе с поставкой.

### Changed (2026.12.03)
- General: поля `firstName`, `secondName`, `patronymic` помечены как `deprecated: true`; в описании указано, что будут отключены 21 декабря (release-notes id=619).

### Changed (2026.12.02)
- Общие сведения: обновлены описания подразделов Seller Information и Seller User Management (уточнена формулировка «С помощью методов этого подраздела…»), без изменений эндпоинтов/схем
- Товары (Контент / Item management): исправлены и унифицированы описания подразделов (создание карточек, карточки товаров, медиафайлы, ярлыки, рекомендации, цены и скидки, склады продавца, остатки) и ссылки в документации; API/поля/лимиты без изменений
- Заказы FBS: усилена валидация контрактов — добавлены `required` для множества ответов/схем (в т.ч. обязательность `orders`, `stickers`, `next`, `id`, полей статусов, `metaDetails`, `orderIds`, `transferredOrders`, обязательные поля адреса `fullAddress/longitude/latitude`, `options.isB2B` и др.)
- Заказы FBS: переименование поля в схемах поставок/заказов — `isPickupPointDispatchAllowed` → `isPickupPointShipmentAllowed` (breaking change для клиентов, использующих старое имя)
- Заказы FBS: из `CrossborderTurkeyClientInfo` удалены поля `phone` и `phoneCode` (breaking change)
- Заказы FBS: для одного из методов добавлено `requestBody.required: true` (тело запроса стало обязательным)
- Заказы FBS: в примере статуса исправлено значение `SORTED` → `sorted`; также исправлены ссылки в описаниях (переход на относительные `./...`)
- Заказы DBW: обновлены описания подразделов/шагов работы и формулировки (в т.ч. «покупатель» вместо «клиент»), без изменений эндпоинтов/схем
- Заказы DBS: обновлены описания порядка работы и формулировки, без изменений эндпоинтов/схем
- Самовывоз (In-store pickup): обновлены описания раздела и порядка работы; исправлены ссылки на получение токена, без изменений эндпоинтов/схем
- Заказы FBW (Поставки на склады WB): усилена валидация контрактов — добавлены `required` в схемах `models.TransitTariff`, `models.VolumeTariff`, `models.GoodInSupply`, `models.SupplyDetails`, `models.Supply`, `models.WarehousesResultItems`, `models.OptionsResultModel` и вложенных объектов
- Продвижение: расширено описание возможностей раздела (в т.ч. поисковые кластеры, дневные лимиты); добавлены упоминания новых методов статистики/управления в описаниях (в т.ч. `getV4Fullstats`, `getV0Positions`, `get/putV0DailyLimits`)
- Продвижение: уточнено поведение — создание кампании описано как CPC (`cpc`) с выбором размещений; метод изменения размещений теперь для `cpm` и `cpc`
- Продвижение: в статистике поисковых запросов добавлены поля `shks` и `spend` (и отражено в схемах как обязательные); также добавлены/уточнены `required` во множестве схем ответов (рекомендации ставок, списки кластеров, статистика, минус-фразы), и изменена nullable-семантика для `excluded`/`archived` (теперь `nullable: false`)
- Общение с покупателями: добавлено поле `sign` в примере ответа отправки сообщения; усилена валидация контрактов — добавлены `required` для схем `Chat`, `Event`, `Listing` и объекта `result` (включая `sign`)
- Тарифы: переработаны описания подразделов (убраны отдельные фразы про конкретные методы в описаниях тегов), без изменений эндпоинтов/схем
- Аналитика: расширено описание подраздела «История остатков» (добавлены остатки на складах продавца и детализация по складам/таблицам в тексте); уточнено ограничение генерации CSV («максимум 20 отчётов в сутки»), без изменений эндпоинтов/схем
- Отчёты: переработаны описания раздела и подразделов (удержания, доля бренда и др.), без изменений эндпоинтов/схем
- Финансы (Документы и бухгалтерия): переработаны описания раздела/подразделов (баланс, финансовые отчёты, документы), без изменений эндпоинтов/схем

### Changed (2026.12.01)
- Самовывоз из магазина: в ответах/моделях усилена валидация — добавлены обязательные поля: `isError` (в объекте с `orderId`), `ok` (api.CheckedIdentity), `code` и `message` (Error), `code` (api.Error), `orders` (api.NewOrders, api.OrderClientInfoResp, api.OrderStatusesV2), `next` и `orders` (api.Orders), `detail` (в ошибке с `origin/requestId/title`), `code` и `detail` (api.BatchErrorResponse), а также расширены required-наборы для api.NewOrder/api.Order (включая цены/валюты/идентификаторы/`options`) и для `options` добавлено обязательное `isB2b`; в api.OrderClientInfo обязательными стали `phone`, `firstName`, `orderID`, `phoneCode`; в api.OrderStatusesV2 для элемента заказа обязательны `supplierStatus`, `wbStatus`, `errors`; в структуре ошибок/решений добавлено обязательное поле `value` (в объекте с `decision/key`).

### Changed (2026.11.28)
- Orders FBS: переименованы схемы и ответы для работы с пунктами/методом отгрузки поставок: `SupplyShippingPointsResponse` → `SupplyDispatchPointsResponse`, `SupplyShippingPoint` → `SupplyDispatchPoint`, `UpdateSuppliesShippingMethodRequest/Response` → `UpdateSuppliesDispatchMethodRequest/Response`, `UpdatedSuppliesShippingMethod` → `UpdatedSuppliesDispatchMethod` (включая пример `UpdatedSuppliesDispatchMethod`)
- Orders FBS: обновлены названия полей `isPickupPointShipmentAllowed` → `isPickupPointDispatchAllowed` (в нескольких схемах)
- Orders FBS: переименованы примеры ошибок `ShippingDtRequired` → `DispatchDtRequired`, `SupplyShippingRequired` → `SupplyDispatchRequired` (коды/сообщения в значениях примеров при этом остались `ShippingDtRequired` и `SupplyShippingRequired`)
- Analytics: переименованы схемы для отчёта по остаткам/метрикам по складам: `TableShippingOfficeRequest/Response/Item/Metrics` → `TableDispatchOfficeRequest/Response/Item/Metrics`, а также `CommonShippingOfficeFilters` → `CommonDispatchOfficeFilters` (эндпоинт тот же, изменены ссылки на компоненты)

### Changed (2026.11.26)
- Orders FBW: в моделях ответа добавлено поле `correctedQuantity: integer` — количество товара по Акту корректировки, не входящее в `acceptedQuantity`; возвращается только при наличии расхождений, зафиксированных при приёмке (обновлены примеры с `correctedQuantity: 1`).

### Changed (2026.11.25)
- Товары (цены и скидки): уточнено правило в `Items` — в запросе цена и скидка не могут отсутствовать одновременно (ранее формулировка про «пустыми одновременно»).
- Заказы FBS: метод получения списка пунктов отгрузки поставки — в описании добавлено ограничение «только для продавцов из РФ».
- Заказы FBS: в объекте `address` (точный адрес покупателя) изменена семантика — теперь поле возвращается только для продавцов из Турции, в остальных случаях `null`; добавлен `example: null`, убраны примеры для `fullAddress/longitude/latitude`.
- Заказы DBS: для «Добавочного кода» изменено значение «не назначен» — теперь это `0` вместо пустой строки `""`.
- Аналитика: из описания отчёта удалены пояснения про расчёт `pastPeriod` (приведение `pastPeriod.start` к `текущая дата — 365 дней`).
- Аналитика: усилена валидация схем — добавлены обязательные поля (`required`) для `MainResponse` (включая `groups`), `VisibilityInfo` (visibility/openCard/byDay/byWeek/byMonth), `TableItem`, `TableSearchTextItem`, `NmReportRetryReportRequest` (`downloadId` обязателен).
- Аналитика: в одной из сущностей отчёта ослаблены требования — из `required` убраны `title`, `brandName`, `tagName`, `tagId` (остались `nmId`, `vendorCode`, `subjectId/subjectName`, рейтинги и пр.).
- Аналитика: обновлены справочные ссылки в описаниях `status`/`cancelType` (URL без `/ru/ru`).
- Аналитика: изменены значения/описания складских полей — `warehouseName` для складов WB в РФ теперь `Склад WB РФ` или `Склад WB СГТ РФ` (вместо `Склад WB`), `warehouseRegion` переопределён как «регион отгрузки» (пример: `Россия`), обновлён пример `isMp` на `false`.
- Отчёты: добавлены `required` для структур остатков/складов — обязательны `warehouses`, а внутри `warehouses` обязательны `warehouseName` и `quantity`.
- Отчёты: для одного из массивов отчёта добавлены обязательные поля (`count`, `giCreateDate`, `incomeId`, `nmID`, `shkCreateDate`, `subjectName`, `total`).
- Отчёты: обновлён пример `barcode` (теперь непустой, например `'2043628791644'`).
- Отчёты: для ответа с `report` добавлены обязательные поля верхнего уровня (`report`) и элементов отчёта (`brand`, `nmId`, `title`, `vendorCode`, `reason`).
- Отчёты: для `OrdersItem` и `SalesItem` существенно расширен список обязательных полей (`required`) — теперь обязательны ключевые атрибуты заказа/продажи (даты, склад/регион, идентификаторы, цены/скидки, признаки отмены/реализации, `srid` и др.).
- Отчёты (акциз/маркировка): `ExciseReportResponse` и `models.ExciseReportResponse` — добавлены обязательные поля (`response`, `data`); в элементах данных переставлены/уточнены поля (явно выделен `barcode` как «Баркод», `price` как «Цена товара, с НДС»), добавлены поля фискализации (`fiscal_doc_number`, `fiscal_drive_number`, `fiscal_dt`) с описаниями «если есть».
- Отчёты: в ответе с замерами добавлены обязательные поля для элементов (`nmId`, `subjectName`, `dimId`, `volume`, `width`, `length`, `height`, `photoUrls`).
- Отчёты (платное хранение): для `ResponsePaidStorage` добавлен большой набор обязательных полей (`date`, коэффициенты, идентификаторы, SKU/баркоды, объём, тарифные даты и пр.); описание `date` уточнено («Дата расчёта или перерасчёта»).
- Отчёты (задачи/таски): для `GetTasksResponse`, `GetTasksResponseData`, `CreateTaskResponse`, `CreateTaskResponseData` добавлены обязательные поля (`data`, `id`, `status`, `taskId`).
- Отчёты: обновлён пример данных в одном из отчётов возвратов/задач (значения `sku/brand/dates/ids/techSize` и др.).
- Отчёты: для ответа с `details` добавлены обязательные поля (`details` и внутри: `currency`, `dateFrom`, `dateTo`, `nmID`, `sum`); поля `nmID`/`sum` переставлены без изменения смысла.
- Отчёты: для отчёта удержаний/замен добавлены обязательные поля элементов (старые/новые SKU/цвет/размер/артикулы, суммы/типы бонусов, `photoUrls` и пр.).
- Отчёты: для отчёта с фотофиксацией добавлены обязательные поля (`report` и внутри: `amount`, `date`, `incomeId`, `nmID`, `photoUrls`, `shkID`, `sku`); в примерах URL заменён шаблон `{{ .baseDomain }}` на фиксированный домен `wb.ru`.
- Отчёты: для ответов справочников добавлены обязательные поля — `SuccessBrandsResponse.data`, `SuccessBrandCategoriesResponse.data` (в элементах обязательны `parentId`, `parentName`), а также для одного из отчётов обязательны `applyDate`, `brandRating`, `pricePercent`, `qtyPercent`.

### Changed (2026.11.24)
- Товары (Item Management): обновлено описание раздела/песочницы (редакционные правки), изменений в эндпоинтах/полях/лимитах нет
- Заказы FBS: обновлено описание раздела/песочницы (редакционные правки), изменений в эндпоинтах/полях/лимитах нет
- DBS: переработано описание раздела и инструкции по процессу работы со сборочными заданиями (уточнены формулировки, добавлено явное упоминание операций добавления/редактирования/удаления идентификаторов маркировки); изменений в эндпоинтах/полях/лимитах нет
- Самовывоз (In-store pickup): обновлено описание раздела/песочницы (редакционные правки), изменений в эндпоинтах/полях/лимитах нет
- Коммуникации с покупателями: обновлено описание раздела/песочницы (редакционные правки), изменений в эндпоинтах/полях/лимитах нет

### Changed (2026.11.21)
- Orders FBS: в методе получения статусов сборочных заданий добавлена рекомендация использовать архивный метод `getV3FbsOrdersArchive` для заданий старше 3 месяцев
- Orders FBS: расширен перечень значений `wbStatus` — добавлен статус `postponed_delivery` (отложена курьерская доставка) и новый статус `delivering_by_carrier` (трансграничные поставки)
- Orders FBS: статусы `accepted_by_carrier` и `sent_to_carrier` помечены как заменённые на `delivering_by_carrier` с 12 ноября (только для трансграничных поставок)
- Orders FBS: удалён endpoint `GET /api/marketplace/v3/fbs/shipping-points` (deprecated, планировался к отключению 20 ноября) и связанные схемы `ShippingPoint`, `ShippingPointsResponse`
- Orders FBS: удалены SPOT-методы и модели: `GET /api/marketplace/v3/fbs/dictionaries/countries/oksm`, `PUT /api/marketplace/v3/fbs/supplies/{supplyId}/spot`, `POST /api/marketplace/v3/fbs/supplies/spot/list`, `GET /api/marketplace/v3/fbs/supplies/{supplyId}/stickers/spot`, а также схемы/примеры `CountriesOKSMList`, `SupplySpotData*`, `SupplySpotQRCode`, `SpotApiError409V3`, `ApiError404V3`; из описаний убраны ссылки на SPOT
- Finances (Promotion/Advert): удалён deprecated endpoint `GET /adv/v1/budget` (планировался к отключению 16 ноября)

### Changed (2026.11.18)
- Orders FBS: уточнено описание поля рекомендуемой даты отгрузки СГТ — теперь это дата, когда нужно отгрузить сверхгабаритный товар на склад, с указанием часового пояса UTC+3 и ссылкой на инструкцию (поле для `cargoType: 2`).
- Promotion/Реклама (Статистика): добавлен новый endpoint `GET https://advert-api.wildberries.ru/api/advert/v4/fullstats` — плоская статистика кампаний по `advertIds` (1..50) и диапазону дат (макс. 31 день), для статусов кампаний `7/9/11`; лимиты: personal/service/secret 3 запроса/мин (интервал 20с, всплеск 1), basic 1 запрос/час.
- Promotion/Реклама (Статистика): добавлен новый endpoint `GET https://advert-api.wildberries.ru/api/advert/v0/positions` — медианные позиции карточек в поисковой выдаче и распределение показов/кликов по диапазонам позиций; параметры `advertIds` (до 50), опционально `nmIds`, `beginDate/endDate`; доступ только для токенов personal/service; лимит 10 запросов/мин (интервал 6с, всплеск 1).
- Promotion/Реклама (Статистика): добавлены новые схемы ответов `V4FullStatsResponse/Row` (в т.ч. `placement`, `conversionType`, `avgPos`) и `V0PositionsResponse/Row/Range`; добавлены примеры ошибок 400 для некорректных `advertIds/beginDate/endDate` и пример успешного ответа для `v4/fullstats`.
- Promotion/Реклама: массово обновлены описания полей в статистических моделях (терминология): `atbs` → «Сколько раз товар добавили в корзину», `ctr` → «Кликабельность… %», `canceled` → «Количество отмен», `cr` → описание без аббревиатуры.
- Reports: для параметров запроса добавлены значения по умолчанию — `status=archive`, `take=1000`, `skip=0`.

### Changed (2026.11.14)
- Авторизация: обновлено описание типов токенов/правил использования (технических изменений API-методов нет)
- Товары (Контент): снижены лимиты запросов для одного из методов — 100→80 запросов/мин, интервал 600→750 мс (burst 5 без изменений)
- Товары (Контент): снижены лимиты запросов для одного из методов — 10→8 запросов/мин, интервал 6 сек→7500 мс (burst 5 без изменений)
- Заказы FBS: в ответе поле `stickers` (array) помечено как `nullable: true` — теперь может возвращаться `null`
- Заказы FBW (Поставки): в описании раздела добавлено упоминание управления черновиками поставок (`supplyDrafts`) (новых/удалённых endpoint’ов в диффе не показано)
- Аналитика: для CSV-отчёта `SEARCH_QUERIES_PREMIUM_REPORT_TEXT` удалены поля `OpenCardPercentile`, `AddToCartPercentile`, `OpenToCartPercentile`, `OrdersPercentile`, `CartToOrderPercentile` (обновлены описание и пример CSV)

### Changed (2026.11.13)
- Общие
  - Добавлен новый scope/раздел в перечисление `components` для прав доступа: `reportRating` — отчёт «Оценка товара».

- Товары / Контент (item-management)
  - Уточнено описание лимитов: лимит `10 запросов/мин` теперь явно указан как общий для всех методов категории «Контент», добавлен список исключений (создание/обновление/восстановление карточек и методы рекомендаций).
  - Обновлены/унифицированы описания ограничений песочницы: добавлена ссылка на `/sandbox`, для части методов добавлено правило «1 запрос/сек суммарно для всех методов» (в т.ч. для некоторых методов карточек/медиа/цен и скидок); в одном месте удалён дублирующий блок про лимит песочницы.

- Заказы FBS
  - Добавлено описание rate limit для методов сборочных заданий/поставок/пропусков/настроек автовозврата FBS: `300 запросов/мин`, интервал `200 мс`, всплеск `20`; запросы с ответами `4XX` считаются как `10` запросов.

- Заказы FBW
  - Изменена схема `models.Box`: поля `packageCode`, `quantity`, `barcodes` помечены как обязательные (`required`).
  - Поле `packageCode` переописано как «закодированное значение стикера упаковки» (ранее «штрих-код упаковки»).
  - Добавлено новое поле `packageId` (ID стикера упаковки).
  - Удалён inline `example` у `models.Box`, добавлен пример ответа `GetPackageSuccessResponse` в `components/examples` и подключён в ответ метода (через `examples`).

- Продвижение / Реклама (promotion)
  - Для метода «Информация о кампаниях» (`getV3Adverts`) добавлен `x-category: advert`.
  - Заполнены лимиты запросов для `getV3Adverts`: `5 запросов/сек` (персональный/сервисный/базовый с секретом), для базового — `1 запрос/ч`.

- Коммуникации / Вопросы и отзывы
  - Во все методы категории добавлено ограничение песочницы: `1 запрос/сек` суммарно для методов категории «Вопросы и отзывы» (с ссылкой на `/sandbox`).

- DBS (Маркетплейс)
  - В описании лимита песочницы добавлена ссылка на `/sandbox` (без изменения численных лимитов).

- Самовывоз (in-store pickup)
  - Переименовано описание группы лимитов: вместо «получения и удаления идентификаторов маркировки Самовывоз» теперь «сборочных заданий Самовывоз».
  - Удалено упоминание лимита песочницы для методов «Маркетплейса» из описания этого эндпоинта.

### Changed (2026.11.12)
- Контент: обновлено описание лимита в песочнице — добавлена ссылка на раздел `/sandbox` (лимит без изменений: 1 запрос/сек суммарно для всех методов Контента).
- Отчёты / Аналитика: удалён раздел «Продажи по регионам» (`salesByRegions`) из тегов документации.
- Отчёты / Аналитика: удалён endpoint `GET https://seller-analytics-api.wildberries.ru/api/v1/analytics/region-sale` (ранее был `deprecated` и планировался к отключению 3 ноября); вместе с ним удалена схема ответа `SuccessRegionSaleResponse` и связанные описания/лимиты для этого метода.

### Changed (2026.11.11)
- Orders FBS: в ответах ошибок `application/problem+json` схема изменена с `oneOf` на `anyOf` (для `ArhiveOrderError400`/`Response4XX`).
- Orders FBW: для одного из ответов ошибок `application/problem+json` вместо единственного `$ref: Response4XX` теперь используется `anyOf` (`Response4XX` или `models.SupplyAcceptedMoreThanYearAgo`); добавлен пример ошибки `SupplyAcceptedMoreThanYearAgo`.
- Promotion: в одном из ответов `application/json` схема изменена с `oneOf` на `anyOf` (между `V0BidsRecommendationsCpmResponse1` и `V0BidsRecommendationsCpcResponse2`).
- Promotion: поле `timestamps` в `Advert` (на уровне схемы) переведено с `Timestamps` на `TimestampsV2`; при этом добавлена/зафиксирована отдельная схема `Timestamps` (created/updated/started/ended, где `started`/`ended` nullable).
- Promotion: обновлены примеры — в `ConflictingModes` параметр `advertIds` оформлен как код; в примере кампании изменён список `placements` (удалены `search` и `recommendations`, оставлен `combined`), в `timestamps` добавлено поле `ended: null`.

### Changed (2026.11.10)
- Товары (Items): в схеме загрузки файла добавлено `additionalProperties: true` (разрешены дополнительные поля в объекте).
- Заказы FBS: уточнено описание проверки возможности отмены сборочного задания — ссылка/текст теперь про «получение статусов сборочных заданий» и поле `isCancellable` (без изменения эндпоинта).
- Самовывоз из магазина (Click&Collect): обновлены формулировки/ссылки в описаниях полей `finalPrice`/`convertedFinalPrice` — теперь ссылаются на метод получения «цены продавца и суммы к оплате» (без изменения контрактов).
- Заказы FBW: унифицированы ответы `403` для ряда методов по черновикам поставок/поставкам — вместо `$ref` добавлено явное описание `application/problem+json` со схемой `Response4XX` и примерами `Response403TokenCategory`/`Response403TokenType`; удалён частный `application/json`-пример `models.SupplyAcceptedMoreThanYearAgo` из `403`; добавлен пример `Response403TokenType` («base token is not allowed»).
- Продвижение (Promotion): добавлен новый эндпоинт `GET /api/advert/v3/adverts` (информация о кампаниях) с пагинацией (`next`, `limit`), фильтрами (`statuses`, `paymentType`) и режимом выборки по `advertIds` (нельзя сочетать с другими параметрами); добавлены схемы `V3GetAdvertsResponse`, `V3GetAdverts` и связанные (`V3AdvertSettings`, `V3AdvertNMsSettings`, `V3AdvertBidsKopecks`, `V3Placements`), а также примеры ошибок `400` (`ConflictingModes`, `InvalidStatus`, `InvalidId`) и успешного ответа.
- Продвижение (Promotion): `GET /api/advert/v2/adverts` помечен как `deprecated: true`, в описании указано отключение 10 января; обновлены ссылки в документации на новый `getV3Adverts`; в схеме `Timestamps` удалено поле `deleted` (время удаления кампании больше не возвращается/не описывается).
- Продвижение (Promotion): для методов управления кампаниями обновлён формат ответа `403` на `application/problem+json` со схемой `Response4XX` и примерами `Response403TokenCategory`/`Response403TokenType`.

### Changed (2026.11.04)
- Общие: для одного из методов добавлен ответ `402` (`#/components/responses/402`) в список возможных ошибок.
- Товары (Items): для ряда методов добавлен ответ `402` (`#/components/responses/402`) наряду с `401/403` (в т.ч. методы рекомендаций, а также справочники офисов/складов).
- Заказы FBS: для множества методов добавлен ответ `402` (`#/components/responses/402`) в список возможных ошибок (включая методы со стандартными `401/403/404/429`).
- DBS: добавлен ответ `402` (`#/components/responses/402`) для метода (к `401/403`).
- Самовывоз из магазина (In-store pickup): добавлен ответ `402` (`#/components/responses/402`) для нескольких методов (к `401/403`).
- Заказы FBW: добавлен ответ `402` (`#/components/responses/402`) для набора методов (в т.ч. склады/тарифы/черновики; к `401/403/404/429`).
- Аналитика: добавлен ответ `402` (`#/components/responses/402`) для нескольких методов (к `401/403`).
- Аналитика (остатки/склады): обновлена семантика полей в схемах и CSV-описаниях — `regionName` теперь трактуется как **страна отгрузки**, `officeName/warehouseName` — как **название склада** (ссылки на release-notes `id=605`), обновлены примеры значений (например, `Россия`, `Склад WB РФ`, `СЦ Ереван` вместо `Склад WB`).
- Аналитика (stocks report): уточнено, что агрегированные записи по складам продавца могут иметь `regionName: "Свой склад"` **или** `"Свой склад СГТ"` (и соответствующие примеры/CSV обновлены).
- Аналитика (TableShippingOfficeResponse): поле `regions` добавлено в `required` (теперь обязательно в ответе).
- Отчёты (Reports): для одного метода удалён ответ `402`, для другого метода добавлен ответ `402` (`#/components/responses/402`).

### Changed (2026.10.31)
- Авторизация: обновлено описание категорий токенов — ссылки на разделы **DBS** и **Самовывоз** заменены (вместо «Заказы DBS»/«Заказы Самовывоз» теперь «DBS»/«Самовывоз»), без изменения механики авторизации/лимитов.
- Отчёты: из вступительного списка отчётов удалён пункт «Продажи по регионам» (salesByRegions) из перечисления доступных отчётов.
- Отчёты → Возвраты и перемещение товаров: удалён deprecated-метод `GET /api/v1/analytics/goods-return` (operationId `getV1AnalyticsGoodsReturn`), который планировался к отключению.
- Отчёты → Возвраты и перемещение товаров: переименован operationId для `GET /api/analytics/v1/item-returns` с `getV1GoodsReturn` на `getV1ItemReturns`; схема ответа переименована с `GoodsReturn200Response` на `ItemReturns200Response` (структура ответа по ссылке на новую схему).
- Отчёты: обновлены ссылки в описаниях/справочном центре для отчётов «Заблокированные карточки» и «Возвраты и перемещение товаров», а также ссылка на страницу отчёта о возвратах (URL без `/active`).

### Changed (2026.10.29)
- API коммуникаций: для `GET /v1/notifications` добавлены поддерживаемые типы токенов `personal` и `service`; в описании закреплено, что метод доступен только по персональному/сервисному токену; убрана поддержка токенов «Базовый» и «Базовый с секретом» (и соответствующие лимиты).

### Changed (2026.10.28)
- API информация / Коммуникации: добавлен новый endpoint `GET /api/communications/v1/notifications` для получения уведомлений портала продавцов (только РФ) с пагинацией через `from`, параметрами `timezone` (IANA) и `limit` (5–100, default 10); введены новые схемы `SellerNotificationsResponse` (поля `date`, `id`, `title`, `text`, опционально `linkData{linkHref,linkText}`) и `SellerNotificationsError`, добавлены примеры ответов/ошибок
- API информация / Коммуникации: переименован тег раздела с «API новостей» на «API коммуникаций»; метод новостей `GET /api/v2/news` перенесён под новый тег и обновлено описание/summary (функционально без изменения контракта)
- Общие ошибки (несколько разделов): для схемы `Response4XX` добавлены обязательные поля `requestId`, `origin`, `statusText`, `timestamp` (и зафиксирован `required`-набор) — требуется учитывать при валидации ошибок 4XX
- Лимиты: для `GET /api/communications/v1/notifications` заданы отдельные rate limits — персональный/сервисный/базовый с секретом: 1 запрос/мин (burst 10), базовый без секрета: 1 запрос/час (burst 1)

### Changed (2026.10.22)
- Общее: удалены sandbox-серверы из списка `servers` для **Статистики** (`https://statistics-api-sandbox.wildberries.ru`) и **Продвижения** (`https://advert-api-sandbox.wildberries.ru`)
- Заказы FBW (Поставки): удалены sandbox-серверы (`https://supplies-api-sandbox.wildberries.ru`) из методов `POST /api/v1/acceptance/options` и `GET /api/v1/warehouses`
- Заказы FBW (Поставки): из описаний лимитов удалено примечание про песочницу «максимум 1 запрос/сек суммарно для всех методов»
- Продвижение: удалены sandbox-серверы (`https://advert-api-sandbox.wildberries.ru`) у методов `/adv/v1/promotion/count`, `/adv/v2/seacat/save-ad`, `/adv/v1/supplier/subjects`, `/adv/v2/supplier/nms`, `/adv/v0/delete`, `/adv/v0/rename`, `/adv/v0/start`, `/adv/v0/pause`, `/adv/v0/stop`, `/adv/v1/balance`, `/adv/v1/budget`, `/adv/v1/budget/deposit`, `/adv/v1/upd`, `/adv/v1/payments`
- Продвижение: удалено упоминание о тестировании методов в песочнице и о специальных sandbox-методах для управления тестовым балансом
- Продвижение: из описания статистики кампаний удалены ограничения/особенности песочницы (доступность за последние 30 дней, генерация только для статуса `9`, тип `8`, 9 раз в сутки)
- Отчёты/Статистика: удалены sandbox-серверы (`https://statistics-api-sandbox.wildberries.ru`) у методов `GET /api/v1/supplier/orders` и `GET /api/v1/supplier/sales`
- Отчёты/Статистика: из описаний `GET /api/v1/supplier/orders` и `GET /api/v1/supplier/sales` удалено ограничение песочницы на диапазон `dateFrom/dateTo` (только последние 4 месяца)
- Отчёты: для метода получения отчёта по возвратам товаров продавцу добавлены лимиты запросов: 1 запрос/мин (burst 10) для Персонального/Сервисного/Базового с секретом; для Базового — 2 запроса/час (интервал 30 мин, burst 1)

### Changed (2026.10.21)
- Товары (Items): для одного из методов расширен ответ `400` — теперь `oneOf` с `responseBodyContentError400` и новым `responseBodyContentError400InvalidSyntax` (строковое сообщение об ошибке декодирования/парсинга path-аргументов)
- Товары (Items): в запросе списка карточек уточнена семантика `settings.sort` — сортировка по `updatedAt`, описание `ascending` заменено на «Порядок сортировки»
- Товары (Items): в фильтре карточек `filter.withPhoto` установлен `default: 0` и изменено описание значений: `0` теперь однозначно «любые карточки товаров» (без оговорок про даты), `2` — «только без фото»
- Товары (Items): в методе получения карточек из корзины (`trashed`) сделаны nullable: `settings.sort`, `settings.cursor.trashedAt`, `settings.cursor.nmID`, `settings.filter`, `settings.filter.textSearch`; сортировка описана как по `trashedAt`, описание `ascending` унифицировано
- Товары (Items): для операций со стоками по SKU обновлены примеры ошибок `SKUUploadDisabled*` — разделены на `SKUUploadDisabledPut/Delete/Post` с разными описаниями (обновление/удаление/получение остатков по баркодам недоступно, используйте `chrtId`)
- Товары (Items): в схеме склада WB поле `federalDistrict` перемещено выше (в начало списка свойств), семантика не изменена
- Товары (Items): в методе обновления контактов склада продавца уточнено описание (DBW с ссылкой на раздел orders-dbw), без изменения контракта

- Заказы FBS: добавлен новый endpoint `GET /api/marketplace/v3/fbs/supplies/{supplyId}/shipping-points` — получение доступных пунктов отгрузки для конкретной поставки; query-параметры: `city` (обяз.), `officeType` (обяз., CSV: `sc|sw|pp|pfc|gpp`), `shippingDt` (опц., обязателен для cargoType 1/3); добавлены ответы `404 supply not found`, `409 SupplyHasZeroOrders`
- Заказы FBS: endpoint `GET /api/marketplace/v3/fbs/shipping-points` помечен как `deprecated` и будет отключён 20 ноября (ссылка на release-notes)
- Заказы FBS: добавлена ошибка `ShippingDtRequired` (400) для случаев, когда для МГТ/КГТ+ не передан `shippingDt`
- Заказы FBS: расширены схемы пунктов отгрузки — добавлено обязательное поле `available: boolean` (доступность пункта для отгрузки; для ПВЗ может быть `false` при перегрузе на дату), добавлены новые схемы `SupplyShippingPoint` и `SupplyShippingPointsResponse`

- Заказы DBW: усилена валидация схем — добавлены `required` поля в ответах/моделях (в т.ч. `orders`, `requestId`, обязательные поля заказа/клиента/курьера, `metaDetails` и обязательные поля элементов `metaDetails`)

- Заказы DBS: усилена валидация схем — добавлены `required` поля в ответах/моделях (в т.ч. `orders`, `next`, `requestId/results`, `orderId/isError`, обязательные поля заказа/адреса/опций, `metaDetails` и обязательные поля элементов `metaDetails`, обязательные поля B2B-клиента)

- Заказы FBW / Тарифы: правки документации (исправлены ссылки «временно отключён»), контракт без изменений

- Аналитика: правки документации/описаний (исправлены ссылки, уточнены тексты; `cancelType.other` переописан как «иное»), контракт без изменений

- Отчёты: параметр `flag` разделён на два параметра в компонентах — `FlagOrders` и `FlagSales` (оба `name: flag`, `default: 0`) с разными описаниями для заказов и продаж; в путях заменены ссылки на соответствующие параметры
- Отчёты: в одной из схем изменено описание поля `shkID` с «Штрихкод товара в WB» на «Штрихкод»

- Финансы: обновлён пример значения даты УПД/УКД (`example` для `date` изменён на `2026-10-12`)

### Changed (2026.10.17)
- Orders FBS: исправлена ссылка в описании поля `canTransferFromDeliveryToAssembly` — операция перевода сборочного задания из доставки на сборку теперь указывает на `patchV3FbsSuppliesSupplyIdOrdersTransfer` (вместо `patchV3PortalSuppliesSupplyOrdersTransfer`).
- Orders DBS: уточнены описания полей `finalPrice`/`convertedFinalPrice` — ссылка на метод расчёта заменена на «получение цен продавца и сумм к оплате» (`postV3DbsOrdersFinalPrice`), логика использования `finalPrice`/`convertedFinalPrice` при `"data": null` без изменений.
- Orders FBW: обновлены ссылки в описаниях методов «Опции приёмки», «Список складов», «Транзитные направления» (временно отключены) — переход с внешних URL на относительные `/release-notes?id=570` (изменение документации).
- Promotion: в описании метода «Бюджет кампании» обновлена ссылка на заметку об отключении (16 ноября) на относительную `/release-notes?id=582`; в схеме `dailyLimit` добавлена корректная ссылка на `GET /api/advert/v1/config` (`./promotion#tag/campaignManagement/operation/getV1Config`) для поля `minDailyLimit`.
- Rates: обновлена ссылка в описании метода «Тарифы на поставку» (временно отключён) на относительную `/release-notes?id=570` (изменение документации).
- Analytics: массово обновлены ссылки на release notes `id=570` в описаниях CSV-отчётов и полей (регион/склад/локализация и пр.) на относительные `/release-notes?id=570` (изменение документации; замечены некорректные маркдауны вида `]На данный момент]`).
- Reports: обновлены ссылки на release notes `id=570` в описаниях полей (`logWarehouseCoef`, `officeId`, `warehouse`, `palletPlaceCode`) на относительные `/release-notes?id=570` (изменение документации).

### Changed (2026.10.16)
- Orders FBS: изменён query-параметр `type` для получения стикера — описание уточнено с «Тип стикера» на «Формат стикера», добавлен `example: png`, удалено ограничение `enum` (ранее: `svg`, `zplv`, `zplh`, `png`)
- Orders FBS: в ответе эндпоинта со стикерами у массива `stickers` убрано ограничение `minItems: 1`, у корневого объекта ответа удалён `nullable: false`
- Orders FBS: в схему заказа добавлено поле `trackNumber` (string) — трек-номер для трансграничной поставки
- Orders FBS: в схеме `TrbxStickers` ослаблены ограничения — у `barcode` удалён `minLength: 1`; у `file` удалены `format: byte` и `minLength: 1`, описание изменено (убрано указание на base64), обновлён пример (теперь ZPL/текст вместо base64)

### Changed (2026.10.15)
- Общие/Профиль продавца: в описаниях лимитов запросов по всему API термин «аккаунт продавца» заменён на «профиль продавца» (без изменения численных лимитов)
- Общие/Профиль продавца: в ответе метода получения данных продавца добавлено поле `country` (страна регистрации профиля продавца)

- Товары/Контент и склады: в методе обновления остатков на складах продавца элементы массива `stocks` теперь требуют обязательные поля `chrtId` и `amount`
- Товары/Контент и склады: для обновления/получения остатков обновлены описания ошибок — `406` теперь «Не применимо» (пример `StocksUpdateBlock`), `409` переименован в «Конфликт»; добавлены новые примеры конфликтов `SubjectRestriction` и `TnvedRequired`, удалён пример `ItemPropertyConflict`
- Товары/Контент и склады: для методов работы с остатками по `sku` уточнён кейс ошибки — пример `IncorrectSkuParameter` заменён на `SKUUploadDisabled`; `404` для удаления остатков приведён к общему `$ref` `NotFound`
- Товары/Склады продавца: из примеров ошибок для создания/обновления склада удалён `WarehouseNameInvalid`
- Товары/Ошибки: схемы `Error` и `UpdateBlocked` изменены — добавлены `required: [code, message]`, поле `message` переописано как «Детали ошибки», удалено поле `data`; для `StocksWarehouseError` добавлены обязательные поля и уточнены описания (`sku` помечен как «Не используется», `chrtId` как «ID размера»)

- Заказы FBS/Поставки: добавлен новый endpoint `PATCH /api/marketplace/v3/fbs/supplies/{supplyId}/orders/transfer` — перевод сборочных заданий из статуса `complete` (в доставке) в `confirm` (на сборке) с переносом в другую поставку (`newSupplyId`)
- Заказы FBS/Сборочные задания: в ответе метода статусов добавлено поле `isTransferable` (возможность переноса из доставки на сборку); в описании статуса `confirm` добавлена ссылка на новый перенос
- Заказы FBS/Схемы: добавлены схемы `v3.TransferOrdersToAssemblyResponse` и `v3.TransferOrderToAssembly` + пример ответа `v3.TransferOrdersToAssemblyResponse`
- Заказы FBS: текст `406` изменён на «Неприменимо для данного профиля» (ранее «аккаунта»)

- Аналитика: переименованы схемы в компонентах — `TableItemItem` → `TableItem`, `TableItemItemSt` → `TableItemSt` (обновлены все ссылки)
- Отчёты: уточнена логика фильтра `flag=0` — теперь `lastChangeDate` должен быть строго больше `dateFrom` (ранее «больше или равно»)

### Changed (2026.10.13)
- Общие
  - `/ping`: расширен список `servers` с явными доменами и описаниями по сервисам (common/content/analytics/discounts-prices/marketplace/statistics/advert/feedbacks/buyer-chat/supplies/returns/documents/finance/user-management, включая sandbox-окружения); из описания убрана таблица соответствия «Категория → URL», оставлена общая формулировка про разные домены.

- Товары (Items/Контент)
  - Уточнено описание асинхронной проверки документов/карточки: удалён лишний HTML-разрыв строки перед фразой «Проверки документов и карточки выполняются асинхронно…» (без изменения API).

- Заказы FBS
  - Обновлены правила добавления сборочных заданий в пустую поставку: теперь явно указано, что можно добавлять любые задания только с одного склада; поставка наследует признаки первого задания по полям `crossBorderType`, `cargoType`, `isB2b`, и далее допускаются только задания с теми же значениями этих признаков.

### Changed (2026.10.10)
- Orders FBS: для операций с поставками добавлен новый пример ошибки `SupplyIsProcessing` (код `SupplyIsProcessing`, сообщение о том, что поставка обрабатывается и запрос нужно повторить позже) в ответах `400` для соответствующих эндпоинтов управления поставками.
- Orders FBS: поле `orderIds` (массив ID сборочных заданий) помечено как `nullable: true` — теперь допускается `null` вместо массива.

### Changed (2026.10.08)
- Контент / Медиафайлы / Цены и скидки: в описаниях методов обновлена формулировка лимита для песочницы — убрана ссылка на `/sandbox` (текст «В песочнице — максимум 1 запрос в секунду…» вместо «В <a href='/sandbox'>песочнице</a> — …»); сами лимиты не изменились.
- Маркетплейс (DBS): в описании лимитов для песочницы убрана ссылка на `/sandbox`; лимиты без изменений.
- Заказы FBW: в описании лимитов для песочницы убрана ссылка на `/sandbox`; лимиты без изменений.
- Аналитика: частота обновления данных отчётов изменена с «1 раз в час» на «1 раз в 2 часа» (в т.ч. для CSV-отчётов и отчётов по поисковым запросам); добавлено явное указание «Данные отчётов обновляются 1 раз в 2 часа» в общем описании.
- Аналитика: из описаний `reportType` в схемах (DETAIL_HISTORY_REPORT, GROUPED_HISTORY_REPORT, STOCK_HISTORY_REPORT_CSV, STOCK_HISTORY_DAILY_CSV) убрано текстовое примечание про обновление «1 раз в 2 часа» (информация перенесена/уточнена в описаниях эндпоинтов).
- Финансы: косметические правки описания (добавлены пустые строки/разделители в markdown/HTML), без изменений API/полей/лимитов.

### Changed (2026.10.07)
- Orders FBS: для одного из методов настроек автоворота добавлен ответ `406 Not Acceptable` (схема `ApiErrorV3`) с примером `NotAcceptable` — ошибка для аккаунтов без складов FBS
- Orders FBS: добавлен пример ошибки `components/examples/NotAcceptable` с пояснением про отсутствие складов FBS
- Orders FBS: уточнено описание поля `scanDt` — теперь это «дата сканирования поставки», при `scanDt: null` поставка не сканировалась
- Orders FBS: изменён enum для типа товара/габаритов — удалено значение `0` (остались `1`, `2`, `3`)
- Orders DBW: для `additionalPhones[]` перенесён/уточнён пример — теперь пример задан на уровне `items` (строка `79871234567`), вместо примера массива
- DBS: в модели данных покупателя/контактов добавлены поля `additionalPhones[]` и `replacementAdditionalPhones[]` (массивы строк) для дополнительных номеров и дополнительных подменных номеров
- DBS: поле `phone` (резервный подменный номер) перемещено в схеме (семантика/тип без изменений)

### Changed (2026.10.06)
- Content Analytics: `GET /v1/analytics/region-sale` помечен как `deprecated`; в описании указано отключение метода 3 ноября (ссылка на release notes id=590), удалено прежнее описание про отчёт и ограничение периода до 31 дня.

### Changed (2026.10.03)
- Товары: добавлено поле `gtin` (string) — дополнительный GTIN, возвращается/передаётся только при заполнении; доступно только для продавцов из РФ; при указании требуется, чтобы этот GTIN ранее использовался в `skus` и не дублировался в `skus` разных карточек/размеров.
- Отчёты: в эндпоинте получения возвратов параметры query `status`, `limit`, `offset` больше не обязательные (`required: true` удалён).

### Changed (2026.10.02)
- Товары (карточки): в ответе списка карточек расширено описание объекта `documents`: добавлены пояснения про асинхронную проверку (до 3 дней), появление/отсутствие `items[].verdict` и `overallVerdict`, а также то, что изменения результатов проверки обновляют `updatedAt` (рекомендована пагинация по возрастанию для получения новых вердиктов)
- Товары (карточки): изменена семантика `documents.excludeDocuments` — теперь это подтверждение продавца, что разрешительные документы не требуются; при `true` все переданные `documents` очищаются, а если документы обязательны, карточка «не пройдёт проверку» (ранее формулировка была про «исключить из проверки»)
- Товары (карточки): в методе редактирования карточек уточнено, что объект `documents` полностью перезаписывается при обновлении; добавлена поддержка добавления/изменения документов через `documents` (для изменения требуется `documents.items[].id`), после изменений запускается повторная проверка (до 3 дней), результаты смотреть в `documents.items[].verdict` и `documents.overallVerdict`
- Товары (карточки): в методах создания карточек добавлена/уточнена возможность прикреплять документы через `documents` и подтверждать их отсутствие через `excludeDocuments=true`; описана асинхронная проверка документов/карточки (до 3 дней) и где смотреть результаты (`verdict`/`overallVerdict`)
- Товары (карточки): для `documents.items[].type` уточнены допустимые типы и их привязка к `charcID` (через характеристики предмета); в запросах подчёркнуто, что `type` обязателен для каждого документа
- Товары (карточки): уточнены тексты по `kiz` (подтверждение обязательной маркировки) — заменено «модерацию» на «проверку» и переформулированы значения `false` (продавец не подтверждает)
- Товары (карточки): в описании ошибки проверки (`components/.../error`) добавлено, что возвращается только 1 причина; при исправлении первой может вернуться следующая
- Заказы FBS / Поставки: удалён endpoint `PATCH /api/marketplace/v3/fbs/supplies/waybill` (установка ID ЭТрН), а также связанные схемы/ответы/примеры (`UpdateSuppliesWaybill*`, `UpdateSupplyWaybill`, `UpdatedSuppliesWaybill`)
- Заказы FBS / Поставки: в схемах `shippingType=transportCompany` убрано требование обязательного `waybillUuid` и ссылки на удалённый метод; описание `waybillUuid` стало без пометки «обязателен»
- Заказы FBS / Поставки: методы получения пунктов отгрузки и установки параметров отгрузки (`.../shipping-method`) помечены как доступные только для продавцов из РФ (документационное ограничение)

### Changed (2026.10.01)
- Контент / Категории, предметы и характеристики: уточнены формулировки в методе получения ТН ВЭД по предмету — summary «Код ТН ВЭД предмета», описание и поле ответа `tnved` теперь описаны как «Код ТН ВЭД»; параметр `search` переименован в описании на «поиск по коду ТН ВЭД» (без изменения схемы).
- Контент / Категории, предметы и характеристики: добавлен GET `/api/content/v2/directory/tnved/all` — справочник всех кодов ТН ВЭД с фильтром `search` (первые цифры, до 10 символов) и `locale` (`ru|en`); ответ `data[]: { tnved, description }`; лимит категории Контент: 100 запросов/мин, интервал 600 мс, всплеск 5.
- Контент / Категории, предметы и характеристики: добавлен GET `/api/content/v2/directory/okpd` — получение кодов ОКПД2 по `subjectId` (обязательный) и `search` (строка, фрагмент вида `61.06`), `locale=ru`; ответ `data[]: { okpd2, description }`; лимит категории Контент: 100 запросов/мин, интервал 600 мс, всплеск 5.
- Контент / Категории, предметы и характеристики: добавлен GET `/api/content/v2/directory/okpd/all` — справочник всех кодов ОКПД2 с фильтром `search` (в спецификации указан тип `number`, пример `61.06`) и `locale=ru`; ответ `data[]: { okpd2, description }`; лимит категории Контент: 100 запросов/мин, интервал 600 мс, всплеск 5.
- Аналитика: в описании CSV для отчёта `SEARCH_QUERIES_PREMIUM_REPORT_TEXT` помечены к отключению (12 октября) поля: `OpenCardPercentile`, `AddToCartPercentile`, `OpenToCartPercentile`, `OrdersPercentile`, `CartToOrderPercentile` (изменение документации/декларация депрекации полей).

### Changed (2026.09.30)
- Orders FBS: методы настроек автовозврата переведены на дополнительные типы токенов — помимо `personal` теперь поддерживаются `service` и `base-with-secret` (GET/ PATCH настроек продавца, POST/ PATCH настроек товаров, GET списка restricted subcategories)
- Orders FBS: переименованы `operationId` для методов автовозврата: `getMarketplaceV3FbsSettingsAutoreturns` → `getV3FbsSettingsAutoreturns`, `patchMarketplaceV3FbsSettingsAutoreturns` → `patchV3FbsSettingsAutoreturns`, `postMarketplaceV3FbsSettingsAutoreturnsItems` → `postV3FbsSettingsAutoreturnsItems`, `patchMarketplaceV3FbsSettingsAutoreturnsItems` → `patchV3FbsSettingsAutoreturnsItems`, `getMarketplaceV3FbsSettingsAutoreturnsSubcategoriesRestricted` → `getV3FbsSettingsAutoreturnsSubcategoriesRestricted`
- Orders FBS: обновлены ссылки в описаниях/enum на метод restricted subcategories (замена `...getMarketplaceV3FbsSettingsAutoreturnsSubcategoriesRestricted` на `...getV3FbsSettingsAutoreturnsSubcategoriesRestricted`)
- Вопросы и отзывы: переименованы `operationId` для закрепления отзывов: `getFeedbacksV1Pins` → `getV1Pins`, `postFeedbacksV1Pins` → `postV1Pins`, `deleteFeedbacksV1Pins` → `deleteV1Pins`, `getFeedbacksV1PinsCount` → `getV1PinsCount`, `getFeedbacksV1PinsLimits` → `getV1PinsLimits`; обновлены ссылки в описаниях на новый `operationId`
- Аналитика: переименован `operationId` отчёта остатков на складах продавца — `postAnalyticsV1StocksReportSellerWarehouses` → `postV1StocksReportSellerWarehouses`
- Отчёты: переименован `operationId` метода `GET /api/v1/goods-return` — `getAnalyticsV1GoodsReturn` → `getV1GoodsReturn`

### Changed (2026.09.29)
- Аналитика: для отчётов по товарам/карточкам и воронке продаж обновление данных изменено с 1 раза в час на 1 раз в 2 часа (в т.ч. для `DETAIL_HISTORY_REPORT` и `GROUPED_HISTORY_REPORT`).
- Финансы: в составе финансовых сущностей добавлены новые обязательные поля `buyerTaxRegistrationReasonCode` (КПП B2B-покупателя), `utdUcdNumber` (номер УПД/УКД), `utdUcdDate` (дата УПД/УКД, `date`).

### Changed (2026.09.26)
- Общие
  - Добавлены `x-tagKey` для методов проверки подключения (`connectionCheck`), новостей (`newsApi`), информации о продавце (`sellerInformation`) и управления пользователями продавца (`sellerUserManagement`) — изменение только группировки/тегов в документации, без изменения контрактов.

- Товары / Контент / Цены и скидки / Склады
  - Массово добавлены `x-tagKey` для разделов: категории/характеристики, ярлыки (tags), карточки/листинги, медиафайлы, рекомендации, цены и скидки, склады/остатки — изменение структуры документации.
  - В схемах ошибок поле `errorText` переописано как «Описание ошибки» (ранее «Текст ошибки»); добавлены/уточнены примеры для `ResponseError`-подобных схем и ряда error-examples (в т.ч. тексты про `nmID/nmIDs`, некорректный формат запроса, дубли).
  - Уточнены тексты примеров ошибок (например, убраны `!`, заменены формулировки `item No.` → `nmID`, `size` → `sizeID`).

- Заказы FBS / Поставки FBS
  - Переразмечены и частично переставлены эндпоинты поставок: добавлены/обновлены серверы **Prod/Sandbox** для `PATCH /api/marketplace/v3/supplies/{supplyId}/orders` и `GET|DELETE /api/v3/supplies/{supplyId}`; добавлено ограничение песочницы: **1 rps суммарно для всех методов Маркетплейса** (в описаниях).
  - `PATCH /api/marketplace/v3/supplies/{supplyId}/orders` (добавление сборочных заданий к поставке): изменён контракт ответа с `200` (тело `UpdateSuppliesResponse`) на `204 No Content`; добавлены ответы `402` и `404`; `409` теперь возвращает схему `Error` и пример `FailedToAddSupplyOrder`.
  - `GET /api/v3/supplies/{supplyId}` (информация о поставке): добавлены ответы `402` и `404`; возвращаемая схема — `Supply`.
  - `DELETE /api/v3/supplies/{supplyId}` (удаление поставки): `409` теперь описывает конфликт «за поставкой закреплены сборочные задания» и пример `SupplyHasOrders`.
  - `GET /api/marketplace/v3/supplies/{supplyId}/order-ids`: изменён путь (ранее был `GET /api/v3/supplies/{supplyId}`), теперь возвращает только список ID сборочных заданий (`v3.SupplyOrderIDsAPI`); параметр `supplyId` описан явно в path.
  - Возвращены/восстановлены эндпоинты FBS по отгрузке и ЭТрН в прежних путях:
    - `GET /api/marketplace/v3/fbs/shipping-points` (список пунктов отгрузки) — снова доступен.
    - `PATCH /api/marketplace/v3/fbs/supplies/shipping-method` (параметры отгрузки) — снова доступен; ответ `200` теперь с `UpdateSuppliesShippingMethodResponse` (выделен отдельный тип ответа).
    - `PATCH /api/marketplace/v3/fbs/supplies/waybill` (ID ЭТрН) — снова доступен; ответ `200` теперь с `UpdateSuppliesWaybillResponse` (выделен отдельный тип ответа).
  - В `POST /api/v3/supplies/{supplyId}/deliver` добавлен новый вариант ошибки `FulfillmentSupplyBoxesRequired` (409) — требуется минимум одно грузоместо для фулфилмент-отгрузок.
  - В схемах ответов батч-операций по поставкам разделены типы: `UpdateSuppliesShippingMethodResponse` и `UpdateSuppliesWaybillResponse`; детализированы структуры ошибок для `UpdatedSuppliesShippingMethod` и `UpdatedSuppliesWaybill`.
  - В примерах `shippingType` изменён example: `transportCompany` → `selfShipping`.

- Заказы DBW / DBS / Самовывоз из магазина / Заказы FBW
  - Добавлены `x-tagKey` для группировки методов (сборочные задания, идентификаторы маркировки и т.п.) — изменения только в документации.
  - FBW: метод `GET /api/supplies/v1/discrepancies/{supplyId}` теперь доступен также по **service** токену (добавлен в `x-token-types` и описание).

- Продвижение (Реклама)
  - Добавлено поле `minDailyLimit` в ответ `GET /api/advert/v1/config` (минимально допустимый дневной лимит в разменных единицах).
  - Новый ресурс дневных лимитов CPC-кампаний: `GET|PUT /api/advert/v0/daily-limits`
    - `GET` — получение настроек дневных лимитов по списку `advertIds` (до 100), лимит: **5 запросов/мин** (personal/service).
    - `PUT` — включение/выключение и установка `dailyLimit` + `carryOverEnabled` для `advertIds` (до 100); добавлены ошибки `AdvertIdsCountInvalid`, `DailyLimitTooLow`.
  - Добавлены новые схемы: `V0GetDailyLimitsResponse`, `V0DailyLimitAdvert`, `V0PutDailyLimitsRequest/Response` и результаты по кампаниям; в `V0PutDailyLimitsRequest` расширен `advertIds` до 100 и добавлены поля `enabled`, `dailyLimit`, `carryOverEnabled`.

- Отчёты / Аналитика (seller-analytics)
  - `GET /api/v1/analytics/goods-return` помечен как **deprecated** и будет отключён **26 октября** (описание заменено на уведомление).
  - Добавлен новый эндпоинт отчёта по возвратам: `GET /api/analytics/v1/item-returns`
    - Параметры: `dateFrom`, `dateTo`, `status` (`active|archive`), `limit` (≤1000), `offset`; ответы `200` (новая схема `GoodsReturn200Response`) и `204` (нет данных).
  - Переименование схемы ошибок: `4xxResponse` → `4XXResponse` и обновление ссылок на неё в нескольких методах отчётов (контракт не меняется, только имя компонента).
  - Добавлены `x-tagKey` для разделов отчётов (основные отчёты, остатки, удержания, платное хранение и т.д.) — изменения в документации.

- Финансы / Документы
  - Добавлены `x-tagKey` для баланса, финансовых отчётов и документов — изменения только в структуре документации.

### Changed (2026.09.19)
- Общие
  - Ужесточён лимит запросов: было 99 запросов за 990 сек, стало 3 запроса за 30 сек (интервал 10 сек, burst 99 без изменений).

- Товары (Item Management)
  - Поля идентификаторов размеров `chrtID/chrtId` переведены на формат `uint64` (в т.ч. в массивах `chrtIds` и связанных схемах/ответах), ранее местами был `int64`.

- Заказы FBS
  - Добавлены новые методы для трансграничных поставок:
    - `POST /api/v3/orders/stickers/cross-border` — получение PDF-стикеров для cross-border заказов (до 100 `orderId` за запрос), в ответе статусы генерации `awaitingTrackNumber|ready`, `parcelId`, `file` (base64 PDF), `partA/partB`, `barcode`.
    - `POST /api/v3/orders/status/history` — история статусов cross-border сборочных заданий (до 100 `orderId`), возвращает `deliveryDate` и массив `statuses{date, code}`.
    - `POST /api/v3/orders/client` — получение данных покупателя по ID сборочного задания (только cross-border из Турции), ответ `200` со схемой `CrossborderTurkeyClientInfoResp`.
  - Методы идентификаторов маркировки FBS переразложены/переопределены:
    - `POST /api/marketplace/v3/orders/meta` теперь явно описан как получение метаданных маркировки (operationId `postV3OrdersMeta`), ответ `200` (ранее в этом месте был другой endpoint).
    - `DELETE /api/v3/orders/{orderId}/meta` — удаление одного ключа метаданных по query-параметру `key` (`imei|uin|gtin|sgtin|customsDeclaration`), operationId `deleteV3OrdersOrderIdMeta` (перенос/замена прежнего delete-метода).
    - PUT-методы закрепления метаданных сохранены, но получили/обновили `operationId` и местами изменили тела запросов (например, `sgtin` — массив `sgtins[]` до 100).
  - Добавлен `GET /api/marketplace/v3/fbs/orders/archive` (operationId `getV3FbsOrdersArchive`) — получение архивных сборочных заданий (>3 месяцев) с пагинацией `next/limit` и фильтром `year/month`.
  - Для FBS-методов массово добавлены `operationId`, а также обновлены ключи тегов/ссылки в описаниях (переход на `x-tagKey`: `fbsAssemblyOrders`, `fbsSupplies`, `fbsPasses`).
  - Поля `chrtId` в схемах FBS (в т.ч. настройки автовозврата) переведены на `uint64`.

- Заказы DBW / DBS / Самовывоз
  - Поля `chrtId` в схемах ответов/моделей переведены на формат `uint64`.

- Заказы FBW / Поставки (supplies-api)
  - Добавлен endpoint `GET /api/supplies/v1/discrepancies/{supplyId}` — получение расхождений по поставке (только персональный токен), лимит 1 запрос/мин; возвращает видеофиксацию и детализацию по SKU/сканам, `403` при поставке старше 1 года.
  - В модели статуса поставки добавлено поле `discrepancies` (кол-во расхождений), заполняется только при `statusID=5`.
  - Для ряда endpoints supplies-api добавлен ответ `403`.
  - Параметр `draftId` в `/api/supplies/v1/drafts/{draftId}` помечен форматом `UUID`.
  - Уточнены тексты ошибок в примерах: требования к `ID` изменены с `int64` на `int32`.

- Аналитика / Отчёты / Продвижение / Коммуникации / Финансы
  - В аналитических/отчётных схемах и CSV-описаниях `ChrtID/chrtId` переведён на `uint64` (ранее `int64`).
  - В финансах обновлены ссылки на теги/операции (без изменения контрактов данных).

### Changed (2026.09.18)
- Общие: для метода `GET /ping` изменена категория `x-category` с `all` на `commonapi`; обновлено описание лимитов — вместо «3 запроса за 30 секунд» теперь таблица лимитов на аккаунт продавца: период 990 сек, лимит 99 запросов, интервал 10 сек, всплеск 99 запросов (лимит по-прежнему действует отдельно по доменам); для тегов добавлены `x-tagKey` (Введение, Авторизация, Проверка подключения к WB API, API новостей, Информация о продавце, Управление пользователями продавца).
- Товары (Items): для всех тегов раздела добавлены `x-tagKey` (категории/характеристики, создание карточек, карточки, медиафайлы, ярлыки, рекомендации, цены и скидки, склады, остатки).
- Заказы FBS: добавлены `x-tagKey` для тегов «Идентификаторы маркировки FBS» и «Настройки автовозврата».
- Заказы DBW: добавлены `x-tagKey` для тегов «Сборочные задания DBW» и «Идентификаторы маркировки DBW».
- Заказы DBS: добавлены `x-tagKey` для тегов «Сборочные задания DBS» и «Идентификаторы маркировки DBS».
- Самовывоз: добавлены `x-tagKey` для тегов «Сборочные задания Самовывоз» и «Идентификаторы маркировки Самовывоз».
- Заказы FBW: добавлены `x-tagKey` для тегов «Информация для формирования поставок», «Информация о поставках», «Черновики поставок».
- Продвижение: добавлены `x-tagKey` для тегов кампаний/управления/кластеров/финансов/медиа/статистики/календаря акций.
- Коммуникации: добавлены `x-tagKey` для тегов «Вопросы», «Отзывы», «Закреплённые отзывы», «Чат с покупателями», «Возвраты покупателями».
- Тарифы и комиссии: добавлены `x-tagKey` для тегов «Комиссии», «Тарифы на поставку», «Тарифы на остаток», «Стоимость возврата продавцу».
- Аналитика: для ряда отчётов изменена частота обновления данных с 1 раза в час на 1 раз в 2 часа (в описаниях методов и в `reportType` для `STOCK_HISTORY_REPORT_CSV` и `STOCK_HISTORY_DAILY_CSV`); для тегов раздела добавлены `x-tagKey` (воронка продаж, лента заказов, поисковые запросы, история остатков, оценка товара, CSV-аналитика).
- Отчёты: для всех тегов раздела добавлены `x-tagKey` (основные отчёты, остатки на складах, обязательная маркировка, удержания, приёмка, платное хранение, продажи по регионам, доля бренда, заблокированные карточки, возвраты и перемещение).
- Финансы: добавлены `x-tagKey` для тегов «Баланс», «Финансовые отчёты», «Документы».

### Changed (2026.09.17)
- Orders FBS: обновлена ссылка в описании поля массива кодов маркировки «Честный знак» (якорь инструкции изменён с `#bfd5fce8-e0fd-4f15-9d8b-e616fac02c2e` на `#1a16df06-567b-4260-a36d-659a60e3a0fd`); API-контракт без изменений.

### Changed (2026.09.16)
- Цены и скидки: обновлено описание карантина цен — критерий изменён с «в 3 раза меньше старой» на «меньше порогового значения»; ссылка на ошибку перенесена на метод детализации загрузки `getV2HistoryGoodsTask` (вместо упоминания «состояний загрузок`/getV2HistoryTasks`).
- Цены и скидки: в схеме `Items` изменена ссылка `Good` → `Item` (переименование компонента).
- Цены и скидки: удалено поле `isBadTurnover` из схем `Good/Item` и `SizeGood` (признак неликвидного товара больше не возвращается).
- Цены и скидки: обновлены пример и описание `errorText` — оставлен кейс про Price Quarantine с пороговым значением; пример текста ошибки изменён.

- Заказы DBW / Склады: терминология обновлена — «доставка курьером WB (DBW)» переименована в «Деливери WB (DBW)» в описаниях методов и перечислениях типов доставки (значение `3` без изменения).

- Продвижение / Финансы: добавлен новый метод `POST /api/advert/v2/budget` (operationId `postV2Budget`) для получения остатков бюджетов по списку кампаний (`advertIds` 1..50); лимит 20 запросов/мин (интервал 3 сек, всплеск 4), базовый — 4/час.
- Продвижение / Финансы: метод `GET /adv/v1/budget` помечен как `deprecated` и будет отключён 16 ноября (ссылка на release notes).
- Продвижение / Финансы: в описаниях документации и пополнения бюджета обновлены ссылки — получение бюджетов теперь через `postV2Budget` (вместо `getV1Budget`).
- Продвижение: в ответе рекомендаций ставок изменены ссылки на схемы `V0BidsRecommendationsCpmResponse` → `V0BidsRecommendationsCpmResponse1` и `V0BidsRecommendationsCpcResponse` → `V0BidsRecommendationsCpcResponse2` (переименование компонентов).

- Финансы: для отчётов реализации и их детализаций изменена доступность данных — с 01.01.2025 на 29.01.2024.
- Финансы: для методов sales-reports и acquiring заменены ссылки на 400-ответы: `response400FinancialReports` → `response400SalesReports` / `response400AcquiringReports`; добавлены новые схемы ошибок с обязательными полями (`status`, `title`, `detail`, `requestId`, `origin`).
- Финансы: добавлены 404-ответы `response404SalesReports` и `response404AcquiringReports` для методов получения детализаций по ID отчёта.
- Финансы: в схемах отчётов удалён тип отчёта `3` («по выкупам для Грузии») — теперь только `1` и `2`.
- Финансы: переименовано поле `docTypeName` → `documentType` (в т.ч. в required/примерных списках полей).
- Финансы: изменён тип поля `sellerPromo` со `string` на `number`.
- Финансы: обновлены описания/примеры ряда полей (например, `deliveryServiceSum` — «Стоимость доставки», `deductionSum` — «Прочие удержания/выплаты», `acquiringBank` пример → «Вайлдберриз Банк», уточнения формулировок по вознаграждению Wildberries и логистике).

### Changed (2026.09.15)
- Товары/Контент: раздел документации переименован/перенесён с `/openapi/work-with-products` на `/openapi/item-management`; обновлены ссылки на теги (в т.ч. `pricesAndDiscounts`, `sellerWarehouses`, `sellerWarehousesInventory`).
- Товары/Контент: для большинства методов добавлены `operationId` (в т.ч. `getV2ObjectParentAll`, `getV2ObjectAll`, `getV2ObjectCharcsSubjectId`, `getV2Directory*`, `getV1Brands`, `getV2Tags`, `postV2Tag`, `patchV2TagId`, `deleteV2TagId`, `postV2TagNomenclatureLink`, `postV2GetCardsList`, `postV2CardsErrorList`, `postV2CardsUpdate`, `postV2CardsMoveNm`, `postV2CardsDeleteTrash`, `postV2CardsRecover`, `postV2GetCardsTrash`, `getV2CardsLimits`, `postV2Barcodes`, `postV2CardsUpload`, `postV2CardsUploadAdd`, `postV3MediaFile`, `postV3MediaSave`).
- Товары/Контент: в схемах ответов упрощены ссылки на причины ошибок — `reason` теперь напрямую `$ref` на `reasonDocument`/`reasonListing` (убран `allOf`-обёртка).
- Товары/Медиафайлы: уточнены требования к ссылкам при загрузке медиа по URL (ссылка должна быть прямой на файл и заканчиваться расширением; добавлено предупреждение, что Google Drive и подобные хранилища могут не давать прямые ссылки).
- Цены и скидки: добавлены `operationId` для методов загрузки/истории/буфера/получения товаров и размеров (`postV2UploadTask`, `postV2UploadTaskSize`, `postV2UploadTaskClubDiscount`, `getV2HistoryTasks`, `getV2HistoryGoodsTask`, `getV2BufferTasks`, `getV2BufferGoodsTask`, `getV2ListGoodsFilter`, `postV2ListGoodsFilter`, `getV2ListGoodsSizeNm`, `getV2QuarantineGoods`).
- Цены и скидки: обновлена логика описания карантина цен — вместо правила «в 3 раза меньше старой» указано «меньше порогового значения» (с ссылкой на документацию порога) в описании `Items`.
- Склады продавца/Остатки (FBS): добавлены `operationId` для методов остатков и складов (`putV3StocksWarehouseId`, `deleteV3StocksWarehouseId`, `postV3StocksWarehouseId`, `getV3Offices`, `getV3Warehouses`, `postV3Warehouses`, `putV3WarehousesWarehouseId`, `deleteV3WarehousesWarehouseId`, `getV3DbwWarehousesWarehouseIdContacts`, `putV3DbwWarehousesWarehouseIdContacts`).
- Заказы FBS/DBW/Самовывоз/DBS: обновлены ссылки на раздел общения с покупателями — `/openapi/user-communication` → `/openapi/customer-communication`; ссылки на фин. детализации — `/openapi/financial-reports-and-accounting` → `/openapi/documents-and-accounting`.
- DBS: обновлены ссылки на документацию раздела — `/openapi/orders-dbs` → `/openapi/dbs` (в т.ч. для статусов сборочных заданий и методов маркировки).
- Общение с покупателями: раздел документации переименован/перенесён с `/openapi/user-communication` на `/openapi/customer-communication` (обновлены все внутренние ссылки на вопросы/отзывы/чаты/возвраты).
- Тарифы: раздел документации переименован/перенесён с `/openapi/wb-tariffs` на `/openapi/rates`; в описании комиссий обновлена ссылка на родительские категории на `item-management`.
- Аналитика: ссылки на фин. детализации обновлены на `/openapi/documents-and-accounting#tag/financialReports`; в отчётах по остаткам изменено обозначение агрегированных данных по складам продавца с `"Маркетплейс"` на `"Свой склад"` (в описаниях и CSV-примерах).
- Отчёты: ссылки на фин. детализации обновлены на `/openapi/documents-and-accounting#tag/financialReports`.
- Финансы: раздел документации переименован/перенесён с `/openapi/financial-reports-and-accounting` на `/openapi/documents-and-accounting` (баланс/финансовые отчёты/документы); в описаниях полей `srid/rid` обновлена ссылка на DBS (`./orders-dbs` → `./dbs`).

### Changed (2026.09.11)
- Товары (Контент)
  - Поле `wholesale` переименовано/уточнено по смыслу: описание изменено с «Оптовая продажа» на «B2B-продажа».
  - `wholesale.enabled`: обновлена семантика — теперь флаг означает «только для B2B» (`true`) vs «для B2B и B2C» (`false`); для ряда схем добавлен `default: false`.
  - `wholesale.quantum`: изменено описание — теперь это минимальное количество единиц в одной корзине B2B-покупателя (применимо только при `enabled=true`), вместо «количество единиц в упаковке».
  - Обновлены описания лимитов в песочнице: 1 rps суммарно теперь указан для всех методов «Маркетплейса» (вместо «Контента»).
  - В одном из методов добавлено правило тарификации лимитов: запрос с ответом `4XX` учитывается как 10 запросов.

- Заказы FBW / Поставки
  - Добавлен новый раздел и набор методов «Черновики поставок» (supplies-api):
    - `GET /api/supplies/v1/drafts` — список черновиков (query: `limit` 0..1000, `offset`, `sort`=`createDt|updateDt`, `order`=`asc|desc`), лимит 30/мин (интервал 2 сек, всплеск 10).
    - `POST /api/supplies/v1/drafts` — создать пустой черновик, лимит 30/мин (2 сек, всплеск 10).
    - `DELETE /api/supplies/v1/drafts/{draftId}` — удалить черновик, ответ `204`, лимит 30/мин (2 сек, всплеск 10).
    - `GET /api/supplies/v1/drafts/{draftId}/items` — список товаров в черновике, лимит 30/мин (2 сек, всплеск 10).
    - `POST /api/supplies/v1/drafts/{draftId}/items` — добавить товары (атомарно; при ошибке хотя бы одного `sku` ничего не добавляется), `items` max 1000, лимит 30/мин (2 сек, всплеск 10).
    - `DELETE /api/supplies/v1/drafts/{draftId}/items` — удалить товары по списку `skus` (без валидации баркодов), лимит 30/мин (2 сек, всплеск 10).
  - Добавлены новые схемы/ошибки для черновиков: `errors.DraftError`, `models.DraftCreateResponse`, `models.ListDraftsResponse`, `models.ListDraftItemsResponse`, `models.DraftAdditemsRequest`, `models.DraftDeleteitemsRequest`, а также структуры результатов ошибок добавления/удаления товаров.

- Отчёты
  - В объекте удержаний добавлены обязательные поля (`required`): `nmId`, `subjectName`, `dimId`, `prcOver`, `volume`, `width`, `length`, `height`, `volumeSup`, `widthSup`, `lengthSup`, `heightSup`, `photoUrls`.
  - В удержания добавлены новые поля периода действия коэффициента: `dateStart` и `dateEnd` (оба `string(date-time)`).

### Changed (2026.09.10)
- Товары (Content/Items): удалено поле `quantity` из объекта документа (электронный сертификат/документы медизделий) и из примера ответа/запроса
- Товары (Content/Items): для метода обновления карточек/листингов заменён inline `example` на именованный `examples.UpdateListings` (добавлен `components/examples/UpdateListings`), структура примера расширена блоком `documents` (с `items`, `excludeDocuments`)
- Товары (Content/Items): в примерах ошибок для `413 Request Entity Too Large` изменён `origin` с `s2s-api-auth-content` на `ag-content`
- Заказы FBS/FBW/DBS/DBW, Коммуникации, Промо, Тарифы, Отчёты, Финансы, Общие: в примерах ошибок `401/403/429` изменены значения `origin` (в т.ч. `s2s-api-auth-catalog`, `s2s-finance` → `ag-marketplace`)
- Аналитика: в примере ошибки `429` изменён `origin` с `s2s-api-auth-stat` на `ag-analytics` (прочие `401/403/429` также приведены к `ag-marketplace`)

### Changed (2026.09.09)
- Products: в ответы методов работы с карточками/листингами добавлен новый объект `documents` с результатами проверки документов: `items[]` (поля `id`, `type`, `number`, `productNumber`, `tradeName`, `applicant`, `quantity`, `startDate`, `endDate`, `isEndless`, `createdAt`, `verdict{verified,status,reason,additionalData,createdAt}`), `overallVerdict{isFullyChecked,status,reason,createdAt}`, `excludeDocuments`
- Products: в запросы создания/обновления карточек добавлен объект `documents` → `items[]` (по схеме `documentsRequest`) и флаг `excludeDocuments` (default `false`); при `excludeDocuments=true` переданные значения в `documents` заменяются на пустые и документы не участвуют в проверке карточки
- Products: добавлены новые схемы компонентов `documentsRequest`, `reasonDocument` (коды причин для `verdict.status=2`) и `reasonListing` (коды причин для `overallVerdict.status=2`) для унификации валидации/проверок документов и карточки товара

### Changed (2026.09.08)
- Общие: добавлен ответ `403` для `/api/communications/v2/news`; унифицировано описание `403` для `/api/common/v1/subscriptions`, `/api/common/v1/tariff-constructor/options`, `/api/v1/users`, `/api/v1/users/access`, `/api/v1/user` — теперь `application/problem+json` со схемой `Response4XX` и примерами `Response403TokenCategory`/`Response403TokenType`
- Общие: добавлена схема ошибок `Response4XX` (поля `title`, `detail`, `code`, `requestId`, `origin`, `status`, `statusText`, `timestamp`) и примеры `Response403TokenCategory`/`Response403TokenType`; обновлён `components/responses/403` — вместо одиночного `example` используются `examples`

- Товары (Content/Items): для большинства методов Content добавлена поддержка `403` и/или альтернативный формат ошибки `application/problem+json` со схемой `Response4XX` (в т.ч. `/content/v2/object/all`, `/api/content/v1/brands`, `/content/v2/cards/upload`, `/content/v2/media/*`, методы задач/истории/буфера/списков v2, методы складов `/api/v3/warehouses` и др.)
- Товары (Content/Items): заменена схема `Response403General` на `Response4XX` (в т.ч. в ответах `403`), добавлены примеры `Response403TokenCategory`/`Response403TokenType`; удалён `components/responses/AccessDenied` (как response) и перенесён в `components/examples` как пример `AccessDenied`

- Заказы FBS: для большинства эндпоинтов заменён `403` с `$ref ...AccessDenied` на расширенный ответ `403` с двумя форматами — `application/json` (`Error` + пример `AccessDenied`) и `application/problem+json` (`Response4XX` + пример `Response403TokenCategory`)
- Заказы FBS: добавлен `403` (через `$ref '#/components/responses/403'`) для `/api/marketplace/v3/fbs/shipping-points`, `/api/marketplace/v3/fbs/supplies/{supplyId}/spot`, `/api/marketplace/v3/fbs/supplies/{supplyId}/stickers/spot`, `/api/v3/countries`
- Заказы FBS: для `/api/marketplace/v3/fbs/settings/autoreturns*` унифицирован `403` как `application/problem+json` со схемой `Response4XX` и примерами `Response403TokenCategory`/`Response403TokenType`
- Заказы FBS: в одном из методов (архивация) `application/problem+json` для `403` теперь `oneOf: [ArhiveOrderError400, Response4XX]` + добавлен пример `Response403TokenCategory`
- Заказы FBS: добавлены `components/schemas/Response4XX` и примеры `Response403TokenCategory`/`Response403TokenType`; удалён `components/responses/AccessDenied` (как response) и перенесён в `components/examples`

- Заказы DBW: для всех методов заменён `403` с `$ref ...AccessDenied` на ответ с `application/json` (`Error` + `AccessDenied`) и `application/problem+json` (`Response4XX` + `Response403TokenCategory`); добавлены `components/schemas/Response4XX` и пример `Response403TokenCategory`, удалён `components/responses/AccessDenied` (как response)

- Заказы DBS: унифицированы ответы `403` — добавлен `application/problem+json` (`Response4XX` + `Response403TokenCategory`) для batch-методов и методов со стандартным `AccessDenied`; для `/api/marketplace/v3/dbs/orders/stickers` заменён `Response403General` на `Response4XX` + примеры `Response403TokenCategory`/`Response403TokenType`
- Заказы DBS: обновлено описание времени формирования `data:{}` в ответах сборочных заданий — максимальное время уменьшено с ~3 минут до ~1 минуты
- Заказы DBS: удалены `components/responses/AccessDenied` и `AccessDeniedBatch` (как responses), вместо этого добавлены/используются `components/examples` (`AccessDenied`, `AccessDeniedBatch`, `IncorrectRequestBatch`) и `Response4XX`

- Самовывоз (Click&Collect): унифицированы ответы `403` — добавлен `application/problem+json` (`Response4XX` + `Response403TokenCategory`) для методов с `AccessDenied`/`AccessDeniedBatch`; удалены `components/responses/AccessDenied` и `AccessDeniedBatch` (как responses), добавлены соответствующие `components/examples`
- Самовывоз (Click&Collect): добавлено поле `tireService: boolean` в моделях заказа (в т.ч. в примерах и схемах) — признак необходимости услуги шиномонтажа
- Самовывоз (Click&Collect): обновлено описание времени формирования `data:{}` — максимум ~1 минута вместо ~3 минут

- Заказы FBW: добавлен общий `components/responses/403` (формат `application/problem+json` + пример `Response403TokenCategory`); в ряде методов `403` теперь ссылается на этот response, а также добавлен `403` для `/api/v1/tariffs`, `/api/v1/supplies` и связанных методов

- Продвижение/Реклама: массово добавлен `403` (через `$ref '#/components/responses/403'`) для множества рекламных методов; для normquery-методов `403` переработан — теперь `application/json` (`StandardizedBatchError` + пример `AccessDenied`) и `application/problem+json` (`Response4XX` + `Response403TokenCategory`)
- Продвижение/Реклама: добавлена схема `Response4XX` и примеры `Response403TokenCategory`/`Response403TokenType`; `AccessDenied` перенесён из response в `components/examples`

- Коммуникации (вопросы/отзывы/чаты): добавлен альтернативный формат `403` `application/problem+json` со схемой `Response4XX` и примером `Response403TokenCategory` для методов, где ранее был только `application/json`; для ряда методов добавлен `403` через `$ref '#/components/responses/403'`
- Коммуникации: добавлены `components/schemas/Response4XX`, `components/responses/403` (problem+json) и пример `Response403TokenCategory`

- Аналитика: унифицирован `403` — вместо `AuthorizationErrorResponse` как response теперь `403` описан с `application/json` (`ErrorObject` + пример `AuthorizationErrorResponse`) и `application/problem+json` (`Response4XX` + `Response403TokenCategory`)
- Аналитика: для методов nm-report/search-report/stocks-report/item-rating добавлен `application/problem+json` (`Response4XX`) и/или заменён `Response403General` на `Response4XX` + примеры `Response403TokenCategory`/`Response403TokenType`; `AuthorizationErrorResponse` перенесён в `components/examples`

- Отчёты: добавлен `403` (через `$ref '#/components/responses/403'`) для множества отчётных методов; для некоторых `403` добавлен `application/problem+json` (`Response4XX` + `Response403TokenCategory`); добавлены `components/schemas/Response4XX`, `components/responses/403` (problem+json) и пример `Response403TokenCategory`

- Финансы: добавлен `403` для `/api/finance/v1/balance`, `/api/finance/v1/sales-reports/detailed`, `/api/v1/documents/*` и др.; для `/api/finance/v1/sales-reports/list`, `/api/finance/v1/sales-reports/detailed/{reportId}`, `/api/finance/v1/acquiring/*` ответ `403` детализирован как `application/problem+json` со схемой `Response4XX` и примерами `Response403TokenCategory`/`Response403TokenType`
- Финансы: добавлена схема `Response4XX` и примеры `Response403TokenCategory`/`Response403TokenType`; обновлён `components/responses/403` — вместо одиночного `example` используются `examples`

### Changed (2026.09.04)
- Товары (Items): в ответах/моделях для `chrtID` добавлен формат `int64` (ранее только `integer`)
- Товары (Items): схема дополнительных ошибок `oneOf` изменена — убрана `nullable: true` у object-варианта, вместо этого поле `string` внутри объекта стало `nullable: true`
- Товары (Items): `responseIncorrectDate` теперь требует обязательное поле `error` (`required: ["error"]`)
- Заказы FBS / Поставки FBS: добавлен GET `/api/marketplace/v3/fbs/dictionaries/countries/oksm` — справочник стран ОКСМ (код + полное название)
- Заказы FBS / Поставки FBS: добавлен PUT `/api/marketplace/v3/fbs/supplies/{supplyId}/spot` — добавление данных СПОТ в поставку (обязательные поля: `carrierTaxNumber`, `carrierName`, `carrierCountryCode` (3 символа ОКСМ), `vehicleRegistrationNumber`; опционально `trailerRegistrationNumber`); возможна ошибка `409 SpotActionNotAllowed`
- Заказы FBS / Поставки FBS: добавлен POST `/api/marketplace/v3/fbs/supplies/spot/list` — получение данных СПОТ для списка поставок (`supplyIds`, до 100); ответ `SupplySpotDataResponse` с `spot.status` (`pending|completed|failed`) и `errorCode=doppFailed` при `failed`
- Заказы FBS / Поставки FBS: добавлен GET `/api/marketplace/v3/fbs/supplies/{supplyId}/stickers/spot` — получение QR-кода СПОТ (PNG base64) после `status=completed`
- Заказы FBS / Поставки FBS: в модели `Supply` добавлено обязательное поле `spotAvailable` (boolean) — признак доступности СПОТ для поставки
- Заказы FBS: обновлены/унифицированы схемы ошибок — для архива заказов `400/403` заменены ссылки на `ArhiveOrderError400` (вместо `v3.APIErrorV2`), для методов автовозврата `400` используется `ApiErrorV3`/`ApiError400V3` (вместо `AutoreturnError400`)
- Заказы FBS / Поставки FBS: уточнено ограничение на количество грузомест — допускается не более 50% от числа заказов в поставке (пример: 10 заказов → ≤5 грузомест; 20 → ≤10; 100 → ≤50), вместо прежнего правила «товаров + 1»
- Заказы FBS: в описаниях лимитов удалено упоминание ограничения песочницы «1 запрос/сек суммарно для всех методов Маркетплейса»; правило про учёт `4XX` как 10 запросов оставлено без изменений (текстовая правка)

### Changed (2026.09.02)
- Orders FBS: для эндпоинтов настроек авто-возвратов добавлен ответ `403 Forbidden` (ссылка на `#/components/responses/403`) для операций `GET/PATCH` по путям `/api/marketplace/v3/fbs/settings/autoreturns/*`.
- Orders FBS: добавлен общий компонент ответа `components.responses.403` с `Content-Type: application/problem+json` и полями `title`, `detail`, `code`, `requestId`, `origin`, `status`, `statusText`, `timestamp` (пример: `base token is not allowed`).
- Promotion (Реклама): для эндпоинтов `/api/advert/v1/normquery/bids` и `/adv/v0/normquery/bids` добавлен ответ `403 Forbidden` (ссылка на `#/components/responses/403`).
- Promotion (Реклама): добавлен общий компонент ответа `components.responses.403` в формате `application/problem+json` с тем же набором полей и примером.
- Analytics: изменено описание ответа `403` — удалён вариант `application/problem+json` со схемой `Response403General`, оставлен только `application/json` со схемой `ErrorObject403`.

### Changed (2026.09.01)
- Общие: в ряде схем удалены пустые элементы `allOf` (`- {}`) — косметическая правка без изменения модели данных.
- Товары (Items): для одного из ответов `400` схема ошибки упрощена с `oneOf: [responseBodyContentError400]` до прямого `$ref` на `responseBodyContentError400` (поведение/контракт не меняется).
- Заказы FBS / Поставки FBS: добавлен GET `/api/marketplace/v3/fbs/shipping-points` — получение списка пунктов отгрузки с обязательными query-параметрами `city` (string, кириллица) и `cargoType` (enum 1/2/3).
- Заказы FBS / Поставки FBS: добавлен PATCH `/api/marketplace/v3/fbs/supplies/shipping-method` — пакетная установка параметров отгрузки для поставок (до 100): `shippingType` (`selfShipping|transportCompany`), `shippingDt` (YYYY-MM-DD), `shippingPointId`; при сканировании поставки возвращает `409`.
- Заказы FBS / Поставки FBS: добавлен PATCH `/api/marketplace/v3/fbs/supplies/waybill` — пакетная установка `waybillUuid` (UUID ЭТрН) для поставок (до 100); применимо при `shippingType=transportCompany`.
- Заказы FBS / Поставки FBS: в модели поставки добавлены поля `shippingDt`, `shippingPointId`, `shippingType` (enum), `waybillUuid` (nullable) для отражения параметров отгрузки.
- Заказы FBS / Поставки FBS: уточнено описание поля `whId` — теперь это «ID склада хранения сборочных заданий в поставке», а не «склад назначения поставки».
- Заказы FBS / Поставки FBS: при закрытии/операциях с поставкой добавлено требование для продавцов РФ указывать параметры отгрузки (иначе `409`), добавлен пример ошибки `SupplyShippingRequired`; также добавлен пример `WaybillUUIDConflict`.
- Заказы FBS / Поставки FBS: для новых методов и связанных операций явно указан лимит — 300 запросов/мин на аккаунт (интервал 200 мс, всплеск 20); ответы `4XX` считаются как 10 запросов.
- Промо (Promotion): для одного из ответов схема упрощена с `oneOf: [ResponseWithReturn]` до прямого `$ref` на `ResponseWithReturn`.
- Аналитика (Analytics): удалён ответ `402` из одного метода (теперь не документируется как возможный код ответа).

### Changed (2026.08.26)
- Контент / Медиафайлы: обновлена формулировка в описаниях лимитов для sandbox — «В песочнице…» вместо «В Песочнице…» (без изменения самих лимитов).
- Контент / Цены и скидки: в методе «Получить товары в карантине» добавлено примечание для sandbox — товары автоматически удаляются из карантина через 3 дня; также унифицирована формулировка «В песочнице…» в блоке лимитов.
- Заказы FBS: унифицирована формулировка в описаниях лимитов для sandbox — «В песочнице…» вместо «В Песочнице…» (лимиты без изменений).
- DBS: унифицирована формулировка в описаниях лимитов для sandbox — «В песочнице…» вместо «В Песочнице…» (лимиты без изменений).
- Самовывоз (Click&Collect): унифицирована формулировка в описаниях лимитов для sandbox — «В песочнице…» вместо «В Песочнице…» (лимиты без изменений).
- Заказы FBW: унифицирована формулировка в описаниях лимитов для sandbox — «В песочнице…» вместо «В Песочнице…» (лимиты без изменений).

### Changed (2026.08.25)
- Аналитика → История остатков: добавлен новый endpoint `POST /api/analytics/v1/stocks-report/seller-warehouses` (сервер `https://seller-analytics-api.wildberries.ru`) для получения текущих остатков по складам продавца; доступ по personal/service токенам, данные обновляются раз в 30 минут, лимит 3 запроса/мин (интервал 20 сек, всплеск 1).
- Аналитика → История остатков: для `POST /api/analytics/v1/stocks-report/seller-warehouses` добавлены ответы `204 No Content`, `400` (ErrorObject400), `401`, `402`, `403` (ErrorObject403/Response403General), `429`.
- Аналитика → История остатков: добавлена схема ответа `InventorySellerResponse` с обязательным `items[]` (поля элемента: `nmId`, `chrtId`, `warehouseId`, `warehouseName`, `regionName`, `quantity`; все обязательные).

### Changed (2026.08.21)
- Контент / Товары (категории, характеристики, ярлыки, карточки, создание карточек, цены и скидки, медиафайлы): добавлено ограничение для Sandbox — максимум 1 запрос/сек суммарно для всех методов «Контента» (в т.ч. загрузка медиафайлов, карантин цен, массовые операции и др.)
- Заказы FBS: добавлено ограничение для Sandbox — максимум 1 запрос/сек суммарно для всех методов «Маркетплейса»; уточнено описание лимитов (для 4XX добавлена точка в конце фразы)
- Заказы FBS: изменены значения поля `type` (тип автовозврата малогабаритных товаров) — `allToWarehouse`→`byWarehouse`, `allToPickupPoint`→`byPickupPoint`; удалены `byCourier` из `enum` и описания
- DBS: добавлено ограничение для Sandbox — максимум 1 запрос/сек суммарно для всех методов «Маркетплейса»; уточнено описание лимитов (для 4XX добавлена точка)
- Самовывоз (Click&Collect): добавлено ограничение для Sandbox — максимум 1 запрос/сек суммарно для всех методов «Маркетплейса»; уточнено описание лимитов (для 4XX добавлена точка)
- Заказы FBW: добавлено ограничение для Sandbox — максимум 1 запрос/сек суммарно для всех методов
- Продвижение: для метода установки ставок по поисковым кластерам добавлен/перемещён блок `description_token` (доступ по персональному и сервисному токенам); функционально без изменения эндпоинта/параметров
- Коммуникации (вопросы и отзывы): в методе ответа на вопрос добавлено требование — все ответы продавцов проходят предварительную модерацию перед публикацией
- Коммуникации (отзывы): уточнена логика «обработанного» отзыва (есть ответ или отзыв только с оценкой без текста/фото) в методах «Количество отзывов» и «Список отзывов»
- Коммуникации (отзывы): в методе «Количество отзывов» параметр `isAnswered` теперь `required: true`; убран `default: true`, обновлено описание параметра («вернуть только обработанные отзывы»)

### Changed (2026.08.18)
- Товары (Items): для поля `imtID/imtId` в запросах/схемах добавлен формат `int64` (ранее просто `integer`)
- Товары (Items): поля `price` и `discount` в схеме цен/скидок помечены как `nullable: true` (теперь могут быть `null`)
- Заказы FBS: в ответе со стикером поле `file` больше не имеет `format: byte`; описание обновлено (base64 больше не указана явно)
- Заказы FBS: `orders` (информация по клиенту для трансграничных поставок из Турции) теперь `nullable: true`
- Заказы FBW: методы «Опции приёмки», «Список складов», «Транзитные направления» помечены как временно отключённые (release-notes id=570)
- Тарифы на поставку (Rates): метод получения тарифов на поставку помечен как временно отключённый (release-notes id=570)
- Тарифы на поставку (Rates): для query-параметра `date` добавлен `example` (`'2026-08-15'`); уточнены описания/примеры `geoName` и `warehouseName` (теперь «местонахождение склада», обновлены примеры)
- Аналитика (Analytics): в описаниях CSV-отчётов и схемах метрик добавлены ограничения/фиксированные значения для складов WB (например, `regionName=Склад WB`, `officeID=-999999`, `officeName=""`, `offices=[]`, `localizationPercent=100`, `localizationPercentDynamic=0`); обновлены примеры CSV (замена конкретных складов на `Склад WB`/`Маркетплейс`)
- Отчёты (Reports): обновлены примеры `warehouseName` (например, `Подольск` → `Склад WB РФ`), расширены примеры остатков (добавлены `Склад WB СГТ РФ`, `Минск`)
- Отчёты (Reports): в отчёте «бренды продавца» изменено условие отбора — теперь «есть в наличии, вне зависимости от склада хранения» (вместо «есть на складе WB»)
- Отчёты (Reports): в платном хранении/коэффициентах уточнены текущие допустимые значения (по release-notes id=570): `logWarehouseCoef` только `0`, `officeId` только `0`, `warehouse` только `Склад WB РФ`, `palletPlaceCode` только `0`; `warehouseCoef` переописан как «коэффициент хранения»
- Финансы (Finances): в схему операции добавлено новое обязательное поле `warehouseLogisticsCoeff` (number) — «коэффициент логистики» (пример `0`)

### Changed (2026.08.15)
- Товары (Контент / Рекомендации): для `/api/content/v1/recommendations/get` и `/api/content/v1/recommendations/set` добавлен ответ `403 Forbidden` (новый общий `components/responses/403` с `application/problem+json`).
- Товары (Контент / Рекомендации): уточнена семантика поля `recommendations` — передача пустого массива `[]` теперь явно описана как удаление всех текущих рекомендаций для указанного `nmId`.
- Товары (Контент / Рекомендации): расширено описание поля `recommendations[].sort` — формализованы режимы `1–20` (фиксированная позиция) и `0` (автосортировка) с разным поведением для `replace: true/false`.

- Заказы FBS (Настройки автовозврата): методы `GET/PATCH /marketplace/v3/fbs/settings/autoreturns`, `POST/PATCH /marketplace/v3/fbs/settings/autoreturns/items`, `GET /marketplace/v3/fbs/settings/autoreturns/subcategories/restricted` помечены как доступные по `personal` токену (добавлен `x-token-types: [personal]` и соответствующее описание).

- Продвижение (Кампании/Финансы/Статистика/Календарь акций): добавлены/проставлены `operationId` для ряда существующих методов (в т.ч. `getV2Adverts`, `getV1Balance`, `getV1Budget`, `postV1BudgetDeposit`, `getV3Fullstats`, методы promoCalendar и др.) — влияет на генерацию SDK/клиентов.
- Продвижение (Ставки): `GET /adv/v0/bids/recommendations` расширен — теперь применим для кампаний с типом оплаты `cpm` и `cpc` (ранее только `cpm`).
- Продвижение (Ставки): изменён контракт ответа `GET /adv/v0/bids/recommendations` — вместо `V0BidsRecommendationsResponse` используется `oneOf`:
  - `V0BidsRecommendationsCpmResponse` (добавлено поле `paymentType: cpm`, структура как ранее для CPM),
  - `V0BidsRecommendationsCpcResponse` (новая структура с `levels[]` и диапазонами позиций `range1To2`, `range3To10`, `range11To34`, поле `paymentType: cpc`).
- Продвижение (Документация): переименованы/нормализованы ссылки на теги в описаниях (например, `campaigns`, `media`, `finances`, `statistics`, `creatingCampaigns`, `campaignManagement`, `searchClusters`), добавлены `x-displayName` для тегов — функционально API не меняет.

- Аналитика: удалён устаревший эндпоинт `POST /api/analytics/v1/item-rating` (вместе со схемами `ItemRatingRequestV1`, `ItemRatingResponseV1`, `DistributionTableItemV1`).
- Отчёты (Аналитика / Заблокированные карточки): удалён устаревший эндпоинт `GET /api/v1/analytics/banned-products/shadowed` («Скрытые из каталога»).

### Changed (2026.08.13)
- General: поле `promotion` в схеме опций планов переведено на `allOf` (сохранён `$ref` на `PlanBuilderPromotion`, уточнено описание; поведение «не возвращается без акции/после истечения» без изменений).
- Товары (Items): обновлено описание ошибки `ItemPropertyConflict` — теперь «Продажа оптового товара невозможна по этой схеме» (вместо привязки к DBS).
- Заказы FBS: в методе получения стикеров сборочных заданий уточнены ограничения — доступны только статусы `confirm`/`complete`, максимум 100 стикеров за запрос; добавлено требование обязательного номера ДТ (customs declaration), иначе стикеры не выдаются.
- Заказы FBS: для метода получения стикеров добавлен ответ `409 Conflict` с примером ошибки `CustomsDeclarationIsRequired`.
- Заказы FBS: в методе закрепления номера ДТ изменено ограничение по статусу — теперь только `confirm` (статус `complete` больше не допускается); добавлено важное примечание для продавцов из Армении (обязательность ДТ при доставке в РФ для товаров вне ЕАЭС).
- Заказы FBS: в требованиях к передаче поставки в доставку термин «валидация» заменён на «проверка»; обновлена логика по статусам проверки `customsDeclaration`: запрещён `required`, разрешён `optional` (вместо разрешения `required`).
- Заказы FBS: поля `metaDetails` в схемах (`v3.Order`, `v3.OrderMetaAPI`) переведены на `allOf` (сохранён `$ref` на `MetaDetails`, уточнено описание).
- Заказы DBW: схема ответа удаления метаданных (`api.MetaDeleteResponses`) обёрнута в `allOf` для корректного примера (структура ответа без изменений).
- Самовывоз (In-store pickup): добавлен новый метод `POST /api/marketplace/v3/click-collect/orders/final-price` для получения «цены продавца» и «суммы к оплате» с учётом скидок/кэшбека; добавлены схемы `api.OrdersFinalPriceResponse`, `api.OrderFinalPriceResult` и ошибки `api.BatchErrorFinalPriceResponse` (в т.ч. `422 PriceNotCalculated` для заказов, созданных ранее 23.07.2026).
- Самовывоз (In-store pickup): обновлены описания полей `finalPrice`/`convertedFinalPrice` в ответах — теперь указано, что их следует использовать только если `POST .../final-price` вернул `"data": null`, иначе брать `originalFinalPrice`/`convertedOriginalFinalPrice`.
- Самовывоз (In-store pickup): расширен список `detail` в `api.BatchErrorResponse` (добавлены `ImeiIsNotFilled`, `OrderNotB2B`, `InvalidOriginCountryCode`); у `api.BatchErrorResponse` снята обязательность `code`/`detail`.
- Самовывоз (In-store pickup): в ответе `400` для метода получения metaDetails убраны inline-examples (используется общий response `IncorrectRequest`); добавлен пример `GetFinalPriceSuccess`.
- Продвижение (Promotion/Ads): переименованы схемы/примеры для ошибок (`responseAdvError1` → `ResponseAdvError1`, `incorrectRequestBody` → `IncorrectRequestBody`), обновлены ссылки в ответах; `DaysV3` и `BoosterStatsV3` явно объявлены как `type: array`, а поля `days`/`boosterStats` переведены на `allOf` с сохранением `$ref`.
- Аналитика (Analytics): `TableSizeRequest` и `TableShippingOfficeRequest` переведены на `allOf` (сохранены `$ref` на общие фильтры, уточнены описания).

### Changed (2026.08.08)
- Orders FBS/DBW/DBS/Самовывоз: в описаниях поля `rid` обновлены ссылки на методы-источники `srid` и добавлена ссылка на новый отчёт «Лента заказов» (analytics `postV1OrderFeed`)
- Коммуникации: переименованы/нормализованы теги в ссылках документации (questions/feedbacks/pinnedFeedbacks/buyersChat/buyersReturns), добавлены `x-displayName` для тегов
- Коммуникации: для существующих методов добавлены `operationId` (в т.ч. `getV1NewFeedbacksQuestions`, `getV1Questions*`, `patchV1Questions`, `getV1Feedbacks*`, `postV1FeedbacksAnswer`, `patchV1FeedbacksAnswer`, `postV1FeedbacksOrderReturn`, `getFeedbacksV1Pins*`, `getV1SellerChats`, `getV1SellerEvents`, `postV1SellerMessage`, `getV1SellerDownloadId`, `getV1Claims`, `patchV1Claim`); функционально эндпоинты не изменены
- Analytics: добавлен новый эндпоинт «Лента заказов» `POST /api/analytics/v1/order-feed` (`postV1OrderFeed`) с фильтрами `nmIds/subjectIds/brandNames/tagIds`, периодом до 31 дня, пагинацией через `snapshotTime/offset/limit` и статусами заказов (`created/buyout/cancel/return/returnDefective`) + `cancelType`
- Analytics: для «Ленты заказов» введены новые схемы `OrderFeedRequest`, `OrderFeedResponse`, `Order`
- Analytics: обновлено описание поля `timezone` — теперь явно формат IANA, задан `default: Europe/Moscow` и пример
- Analytics/Reports/Коммуникации: массово добавлены `operationId` к существующим операциям и обновлены внутренние ссылки на новые идентификаторы тегов/операций
- Reports: в описании отчёта заказов добавлена ссылка на API-версию «Ленты заказов» (/openapi/analytics#tag/orderFeed) вместо ссылки на ЛК
- Reports: метод `GET /api/v1/analytics/banned-products/shadowed` (`getV1AnalyticsBannedProductsShadowed`) помечен как `deprecated: true` и изменены лимиты: персональный/сервисный/базовый с секретом с 1 запроса/10 сек (burst 6) на 1 запрос/24 ч (burst 1); базовый без изменений (1 запрос/1 ч)

### Changed (2026.08.05)
- Самовывоз (Click&Collect) / Идентификаторы маркировки: удалён endpoint `POST /api/marketplace/v3/click-collect/orders/meta/info` (ранее помечен `deprecated`, `x-readonly-method: true`) для получения идентификаторов маркировки сборочных заданий
- Самовывоз (Click&Collect) / Идентификаторы маркировки: удалены схемы ответов `api.OrdersMetaResponse` и `api.OrderMetaV2` (поля: `error`, `orderId`, `gtin`, `imei`, `sgtin[]`, `uin`, `customsDeclaration`) как связанные с удалённым методом

### Changed (2026.08.01)
- Orders FBS: для ряда методов добавлено обязательное тело запроса (`requestBody.required: true`)
- Orders FBS: параметр query `key` сделан обязательным (`required: true`)
- Orders FBS: в одном из запросов поле `sgtins` стало обязательным (добавлено в `schema.required`)
- Orders FBS: в одном из запросов поле `expiration` стало обязательным (добавлено в `schema.required`)
- Orders FBS: в одном из запросов поле `customsDeclaration` стало обязательным (добавлено в `schema.required`)
- Orders FBS: переименованы `operationId` у методов настроек автовозвратов на префикс `get/patch/postMarketplaceV3Fbs...` (без изменения путей), обновлены ссылки в описаниях на новые operationId
- Orders FBS: уточнено описание поля `success` в ответе обновления настроек автовозврата товара: теперь означает «настройки ... обновлены»

- Orders DBW: удалён устаревший endpoint `GET /api/v3/dbw/orders/{orderId}/meta` (ранее `deprecated: true`, планировался к удалению 27 июля)
- Orders DBW: удалена схема `Meta` (идентификаторы маркировки сборочного задания), использовавшаяся удалённым методом
- Orders DBW: для ряда методов добавлено обязательное тело запроса (`requestBody.required: true`)
- Orders DBW: в схемах запросов добавлены обязательные поля: `api.SGTINs` теперь требует `orderId` и `sgtins`; `api.OrdersRequestV2` требует `ordersIds`; `api.OrdersMetaDleteRequestV2` требует `key` и `ordersIds`

- Orders DBS: удалён устаревший endpoint `POST /api/marketplace/v3/dbs/orders/meta/info` (ранее `deprecated: true`, планировался к удалению 27 июля) и связанные схемы ответа `api.OrdersMetaResponse`/`api.OrderMetaV2`
- Orders DBS: для ряда методов добавлено обязательное тело запроса (`requestBody.required: true`)
- Orders DBS: в методе закрепления ДТ уточнены условия применения: только для B2B (`isB2b:true`), статусы `confirm`/`deliver`, и наличие `customsDeclaration` в метаданных маркировки
- Orders DBS: в запросе закрепления ДТ поле `orders` сделано обязательным (добавлено в `schema.required`)
- Orders DBS: в схемах идентификаторов маркировки добавлены обязательные поля: `api.GTIN` (`orderId`, `gtin`), `api.IMEI` (`orderId`, `imei`), `api.SGTINs` (`orderId`, `sgtins`), `api.UIN` (`orderId`, `uin`); `api.OrdersRequestV2` требует `ordersIds`

- In-store pickup: для ряда методов добавлено обязательное тело запроса (`requestBody.required: true`)
- In-store pickup: в одном из запросов поле `orders` сделано обязательным (добавлено в `schema.required`)
- In-store pickup: уточнено поле `originCountryCode` — указывать только для B2B-сборочных заданий (`"isB2b": true`)
- In-store pickup: `api.OrdersRequestV2` теперь явно требует `ordersIds` (добавлено в `required`)

### Changed (2026.07.31)
- Товары → Остатки на складах продавца: уточнены лимиты — общий лимит применяется ко всем методам, кроме `/api/v3/stocks/{warehouseId}/delete` (удаление остатков выделено отдельно).
- Товары → Остатки на складах продавца: для одного из методов убрано примечание «запрос с 4XX учитывается как 10 запросов» (в описании лимитов).
- Товары → Склады продавца: обновлены описания методов — `GET /api/v3/offices` теперь позиционируется для привязки при создании/редактировании склада продавца; `GET /api/v3/warehouses` — «для работы с остатками» (ссылка на раздел).
- Товары → Склады продавца: изменены ограничения/описания для `POST /api/v3/warehouses` и `PUT /api/v3/warehouses/{warehouseId}` — операции не применимы к складам для СГТ (сверхгабарит), добавлены/уточнены правила привязки `officeId` (нельзя привязывать уже используемый склад WB; для обновления — менять не чаще 1 раза в сутки).
- Товары → Склады продавца: в схеме `cargoType` удалено значение `2` (СГТ) из enum (теперь только `1` МГТ и `3` КГТ+).
- Заказы FBS → Настройки автовозврата: добавлен новый тег/раздел «Настройки автовозврата».
- Заказы FBS → Настройки автовозврата: добавлены новые endpoints:
  - `GET /api/marketplace/v3/fbs/settings/autoreturns` — получить настройки автовозврата продавца (type: `allToWarehouse|allToPickupPoint|manual`).
  - `PATCH /api/marketplace/v3/fbs/settings/autoreturns` — обновить настройки автовозврата продавца (только для `"cargoType":1`), ответ `204`.
  - `POST /api/marketplace/v3/fbs/settings/autoreturns/items` — получить настройки автовозврата по товарам (до 1000 `chrtIds`), в ответе per-item `type` (`auto|byWarehouse|byPickupPoint|byCourier`) и `changeable`.
  - `PATCH /api/marketplace/v3/fbs/settings/autoreturns/items` — обновить настройки автовозврата по товарам (только для `"cargoType":1`), per-item результат/ошибки; добавлена ошибка `SupplierSettingMustBeManual`.
  - `GET /api/marketplace/v3/fbs/settings/autoreturns/subcategories/restricted` — получить список `subjectId`, которые не хранятся на складах WB (пагинация `next/limit`).
- Заказы FBS: обновлено описание rate limit для группы методов — теперь лимит «для сборочных заданий, поставок, пропусков и настроек автовозврата FBS» (без изменения чисел: 300/мин, 200 мс, всплеск 20); для новых autoreturn-методов явно указано, что 4XX считается как 10 запросов.
- Заказы FBS: добавлены схемы/примеры ошибок для autoreturn (`AutoreturnError400`, `AutoreturnError400Parameter`, `SupplierSettingMustBeManual`); у общего поля `errors` уточнено описание («Информация об ошибке»).

### Changed (2026.07.30)
- Orders FBS: у параметра `limit` (int32, min 100 / max 1000) удалено значение по умолчанию `default: 100` — теперь значение нужно передавать явно или оно определяется сервером.
- Finances: в модели (components schema) добавлено обязательное поле `paidWithSocialCertificate` (boolean) — признак оплаты социальным сертификатом (example: `false`).
- Finances: поле `agencyVat` — изменено форматирование описания (без изменения смысла): описание сведено в одну строку.

### Changed (2026.07.28)
- Самовывоз (Сборочные задания): для методов раздела добавлены/уточнены лимиты запросов — 1 запрос/сек, интервал 1 сек, всплеск до 10 запросов; запросы с ответами 4XX учитываются как 10 запросов.
- Самовывоз (Сборочные задания): для одного из методов получения данных по сборочным заданиям расширено описание ответа 400 — добавлен пример `IncorrectRequest` (components/examples/IncorrectRequest).

### Changed (2026.07.23)
- Orders FBS: метод получения идентификаторов маркировки сборочных заданий теперь возвращает также статусы проверки; уточнено правило доступности ключей по `requiredMeta`/`optionalMeta` (если ключа нет — добавить нельзя)
- Orders FBS: для методов закрепления `sgtin`/`uin`/`imei`/`gtin`/`expiration`/`customsDeclaration` уточнены предусловия — можно закреплять только в статусе `confirm` (для `customsDeclaration` также `complete`) и только если соответствующий ключ присутствует в meta сборочного задания
- Orders FBS: добавлен пример ошибки `MetaKeyNotRequired` (код `MetaKeyNotRequired`, message `Order doesn't require ID`) для методов обновления meta (PUT/POST по идентификаторам маркировки)
- Orders FBS: обновлены формулировки/описания по проверочным статусам маркировки (термин «валидация» → «проверка», правки текста без изменения API)

- Orders DBW: метод получения идентификаторов маркировки сборочных заданий — «статусы валидации» заменены на «статусы проверки»; добавлено правило: если `requiredMeta` не содержит ключ — добавить его нельзя
- Orders DBW: для методов закрепления `sgtin`/`uin`/`imei`/`gtin` уточнены предусловия — статус `confirm` и наличие соответствующего ключа в meta; для IMEI добавлено правило про указание только IMEI/IMEI1 (без IMEI2)
- Orders DBW: уточнено наименование `sgtin` как «код маркировки Честного знака» в описаниях

- Orders DBS: метод получения идентификаторов маркировки сборочных заданий — «статусы валидации» заменены на «статусы проверки»; добавлено правило: если `requiredMeta` не содержит ключ — добавить его нельзя; исправлено имя поля `originCountryCode` (убран лишний пробел)
- Orders DBS: метод удаления meta — уточнено, что при удалении `customsDeclaration` также удаляется `originCountryCode`; `sgtin` переименован в описании на «код маркировки Честного знака»
- Orders DBS: для методов закрепления `sgtin`/`uin`/`imei`/`gtin`/`customsDeclaration` уточнены предусловия — статус (`confirm` для большинства, `confirm`/`deliver` для ДТ) и наличие соответствующего ключа в meta; для IMEI добавлено правило про указание только IMEI/IMEI1 (без IMEI2)

- Самовывоз (In-store pickup): метод получения идентификаторов маркировки — добавлено правило: если `requiredMeta` не содержит ключ — добавить его нельзя; удалено утверждение про «пустую структуру meta» как признак невозможности добавления
- Самовывоз (In-store pickup): метод удаления meta — уточнено, что при удалении `customsDeclaration` также удаляется `originCountryCode`
- Самовывоз (In-store pickup): для методов закрепления `sgtin`/`uin`/`imei`/`gtin`/`customsDeclaration` уточнены предусловия — статус `confirm` (для ДТ: `confirm`/`prepare` + `isB2b:true`) и наличие соответствующего ключа в meta; для IMEI добавлено правило про указание только IMEI/IMEI1 (без IMEI2)

### Changed (2026.07.18)
- Товары (Items): поле `errorText` в `ItemStatus` стало `nullable: true` (теперь может возвращаться `null`).
- Заказы DBW: добавлены `operationId` для всех методов; обновлены ссылки/якоря тега сборочных заданий на `dbwAssemblyOrders` (документационное изменение, без новых/удалённых endpoint’ов).
- Заказы DBS: добавлены `operationId` для всех методов; обновлены ссылки/якоря тега сборочных заданий на `dbsAssemblyOrders` (документационное изменение, без новых/удалённых endpoint’ов).
- Самовывоз (Click&Collect): добавлены `operationId` для всех методов; обновлены ссылки/якоря тега сборочных заданий на `inStorePickupAssemblyOrders` (документационное изменение, без новых/удалённых endpoint’ов).
- Продвижение (Promotion): метод завершения кампании больше не поддерживает завершение кампаний в статусе `4` («готово к запуску») — в описании оставлены только статусы `9` и `11`.
- Продвижение (Promotion): в схеме поисковых кластеров добавлено поле `archived` (массив строк, `nullable`) для архивных кластеров; примеры обновлены (часть значений перенесена в `archived`).
- Аналитика (Analytics): уточнено описание CSV-отчётов — явно сопоставлены типы отчётов (`DETAIL_HISTORY_REPORT`, `GROUPED_HISTORY_REPORT`, `SEARCH_QUERIES_PREMIUM_REPORT_*`, `STOCK_HISTORY_REPORT_CSV`, `STOCK_HISTORY_DAILY_CSV`) с разделами/полями (изменение документации).
- Отчёты (Reports): у query-параметров дат убран `format: date-time` (тип остался `string`) для фильтра по времени последнего изменения заказа и продажи/возврата.
- Финансы (Finances): обновлены ссылки в описании `srid/rid` на новые якоря тегов сборочных заданий DBW/DBS/Самовывоз (документационное изменение).

### Changed (2026.07.17)
- Promotion (Реклама): в ответе/схеме конфигурации кампаний добавлено обязательное поле `minTopUp` — минимальная сумма пополнения бюджета в minor units (0,01 от базовой валюты аккаунта продавца); обновлены описания ставок/шагов ставок с формулировкой «0,01 от базовой валюты» (ранее «от базовой единицы валюты»).
- Analytics (Оценка товара): добавлен новый endpoint `POST /api/analytics/v2/item-rating` (operationId `postV2ItemRating`) с расширенными ответами ошибок (`403`, `429`).
- Analytics (Оценка товара): `POST /api/analytics/v1/item-rating` помечен как `deprecated` и будет удалён 30 июля; сохранён как read-only.
- Analytics (Оценка товара): введены версии схем для v1 (`ItemRatingRequestV1`, `ItemRatingResponseV1`, `DistributionTableItemV1`), исправлено имя схемы периода `PastPeriodItemRating` (ранее `pastPeriodItemRating`).
- Analytics (Оценка товара): обновлён контракт v2 — новый `ItemRatingRequest` (обязательные `currentPeriod`, `orderBy`, `offset`; добавлены фильтры `subjectIds`, `brandNames`, `tagIds`, флаги `isNotIncludeNmsWithoutSales`, `onlyShadowedNms`, пагинация `limit` до 1000) и новый `ItemRatingResponse` (поле `items` вместо `cards`); `DistributionTableItem` расширен и теперь включает обязательные поля (в т.ч. `tagName`, `tagId`, `pinnedFeedback`, `isShadowed`) и детализированные метрики по отзывам/звёздам.
- Reports (Контент-аналитика): раздел/тег переименован с «Скрытые товары» на «Заблокированные карточки»; для отчёта по заблокированным карточкам обновлён `summary` на «Получить отчёт».
- Reports (Контент-аналитика): endpoint получения «Скрытые из каталога» помечен как `deprecated` и будет удалён 30 июля (описание заменено на уведомление об устаревании).

### Changed (2026.07.16)
- Товары (Items): обновлены ссылки в описаниях/параметрах/ошибках (knowledge-base, release-notes) с абсолютных `https://dev.wildberries.ru/...` на относительные пути (`/knowledge-base/...`, `/release-notes?...`); функциональных изменений эндпоинтов/полей/лимитов нет
- Заказы FBS: обновлены ссылки в описаниях (инструкция, проверка `isCancellable`, статусы маркировки) на относительные; контракт API без изменений
- Заказы DBW: уточнены ссылки в описании deprecated-метода получения идентификаторов маркировки (ссылка на release notes стала относительной); статус устаревания/дата удаления не изменены
- Заказы DBS: обновлены ссылки на раздел лимитов и release notes в описаниях (в т.ч. для deprecated-метода получения идентификаторов маркировки) на относительные; функциональных изменений нет
- Самовывоз (In-store pickup): обновлена ссылка в описании deprecated-метода получения идентификаторов маркировки (release notes → относительная); остальное без изменений
- Заказы FBW: обновлены ссылки в описаниях ошибок (business-solutions → относительная); без изменений API
- Продвижение (Promotion): обновлены ссылки в описаниях ошибок (business-solutions → относительная); без изменений API
- Общение с покупателями (Communications): обновлены ссылки в описаниях (в т.ч. про `imtId` и закрепление отзывов) на относительные; без изменений API
- Тарифы (Rates): обновлены ссылки в описаниях ошибок (business-solutions → относительная); без изменений API
- Аналитика (Analytics): обновлены ссылки в описаниях ошибок (business-solutions → относительная); без изменений API
- Отчёты (Reports): обновлена ссылка на инструкцию по сохранению отчёта в таблицы (на knowledge-base, относительная); без изменений API
- Финансы (Finances): удалён устаревший эндпоинт `GET /api/v5/supplier/reportDetailByPeriod` (Отчёт о продажах по реализации) вместе со схемой ответа `DetailReportItem` и связанными параметрами/описанием лимитов; обновлены ссылки в описаниях (Google Таблицы, business-solutions) на относительные
- Общее (General): обновлены ссылки в описаниях ошибок (business-solutions → относительная); без изменений структуры ошибок/полей

### Changed (2026.07.14)
- Promotion/Реклама: в ответах кампаний добавлено новое обязательное поле `restrictions` (объект «Ограничения кампании») с флагом `can_change_nms: boolean`, определяющим, можно ли изменять список товаров (НМ) в кампании.
- Promotion/Календарь промо: из описания `servers` для эндпоинтов `GET /api/v1/calendar/promotions`, `GET /api/v1/calendar/promotions/details`, `GET /api/v1/calendar/promotions/nomenclatures`, `POST /api/v1/calendar/promotions/upload` удалён sandbox-сервер `https://dp-calendar-api-sandbox.wildberries.ru` (остаётся только `https://dp-calendar-api.wildberries.ru`).

### Changed (2026.07.11)
- Promotion: изменён тип query-параметра `status` с `integer` на `string` (пример теперь `1,3,7`, что указывает на передачу списка статусов строкой).
- Promotion: в схеме `stats` удалено ограничение `maxItems: 100` (массив `stats` больше не ограничен 100 элементами на уровне спецификации).

### Changed (2026.07.10)
- Общие (API Information): добавлены `operationId` для методов `/ping` (`getPing`), `/api/communications/v2/news` (`getV2News`), `/api/v1/seller-info` (`getV1SellerInfo`), `/api/v1/rating` (`getV1Rating`, ранее `getCommonV1Rating`), `/api/v1/subscriptions` (`getV1Subscriptions`, ранее `getCommonV1Subscriptions`), `/api/v1/tariff-constructor/options` (`getV1TariffConstructorOptions`, ранее `getCommonV1TariffConstructorOptions`); добавлены `x-displayName` для тегов; обновлены ссылки на разделы `introduction/authorization/...` (без изменения контрактов/лимитов)
- Управление пользователями продавца: добавлены `operationId` для `/api/v1/invite` (`postV1Invite`), `/api/v1/users` (`getV1Users`), `/api/v1/users/access` (`putV1UsersAccess`), `/api/v1/user` (`deleteV1User`); обновлены внутренние ссылки на новые теги/operationId
- Товары / Контент: в описаниях лимитов убраны упоминания методов `POST /content/v2/cards/error/list` и `POST /content/v2/cards/delete/trash` из списка «исключений» для лимитов категории «Контент» (документационное изменение)
- Товары / Характеристики: лимиты переразмечены по типам токенов — для персонального/сервисного/базового с секретом: `100/мин` (интервал `600 мс`, всплеск `5`), для базового: `2/час` (интервал `30 мин`, всплеск `1`) вместо единого лимита `100/мин`
- Товары / Ярлыки: лимиты переразмечены по типам токенов аналогично (персональный/сервисный/базовый с секретом `100/мин`, базовый `2/час`) вместо единого лимита `100/мин`
- Товары / Медиафайлы: лимиты переразмечены по типам токенов (персональный/сервисный/базовый с секретом `100/мин`, базовый `2/час`) и выделены как лимиты методов «Медиафайлов» (ранее относились к общим лимитам «Контента» с перечнем исключений)
- Товары / Карточки: для метода переноса карточек в корзину (`POST /content/v2/cards/delete/trash`) изменён лимит с `3 запроса/мин` (интервал `20 сек`) на раздельные лимиты по типам токенов: персональный/сервисный/базовый с секретом `100/мин` (600 мс, всплеск 5), базовый `2/час` (30 мин, всплеск 1)
- Товары / Карточки: для методов «лимиты карточек» (`GET /content/v2/cards/limits`) и «несозданные карточки с ошибками» (`POST /content/v2/cards/error/list`) явно выделен отдельный лимит `10 запросов/мин` (интервал `6 сек`, всплеск `5`)
- Заказы DBS: поля `dDateFrom` и `dDateTo` в модели сборочного задания помечены как «Не используется» (примеры очищены)
- Поставки FBW: добавлены `operationId` для методов `/api/v1/acceptance/options` (`postV1AcceptanceOptions`), `/api/v1/warehouses` (`getV1Warehouses`), `/api/v1/transit/tariffs` (`getV1TransitTariffs`), `/api/v1/supplies` (`postV1Supplies`), `/api/v1/supplies/{id}` (`getV1SuppliesId`), `/api/v1/supplies/{id}/goods` (`getV1SuppliesIdGoods`), `/api/v1/supplies/{id}/package` (`getV1SuppliesIdPackage`); добавлены `x-displayName` для тегов; обновлены ссылки на новые теги/operationId
- Тарифы WB: добавлены `operationId` для `/api/v1/tariffs/commission` (`getV1TariffsCommission`), `/api/v1/acceptance/coefficients` (`getV1AcceptanceCoefficients`), `/api/v1/tariffs/box` (`getV1TariffsBox`), `/api/v1/tariffs/pallet` (`getV1TariffsPallet`), `/api/v1/tariffs/return` (`getV1TariffsReturn`); добавлены `x-displayName` для тегов; обновлены ссылки на новые теги/operationId
- Аналитика: переименованы `operationId` методов воронки продаж — `postSalesFunnelProducts`→`postV3SalesFunnelProducts`, `postSalesFunnelProductsHistory`→`postV3SalesFunnelProductsHistory`, `postSalesFunnelGroupedHistory`→`postV3SalesFunnelGroupedHistory`
- Отчёты: переименованы `operationId` — `getMeasurementPenalties`→`getV1MeasurementPenalties`, `getWarehouseMeasurements`→`getV1WarehouseMeasurements`, `getDeductions`→`getV1Deductions`
- Финансы: добавлены `operationId` для баланса и документов — `/api/v1/account/balance` (`getV1AccountBalance`), `/api/v1/documents/categories` (`getV1DocumentsCategories`), `/api/v1/documents/list` (`getV1DocumentsList`), `/api/v1/documents/download` (`getV1DocumentsDownload`), `/api/v1/documents/download/all` (`postV1DocumentsDownloadAll`); метод `/api/v5/supplier/reportDetailByPeriod` помечен как `deprecated` и будет удалён 15 июля
- Продвижение: изменён контракт запроса для удаления ставок по поисковым кластерам — вместо `V0SetNormQueryBidsRequest` используется `V0DeleteNormQueryBidsRequest` (в элементах `bids[]` удалено поле `bid`, обязательны `advert_id`, `nm_id`, `norm_query`); добавлены схемы `V0DeleteNormQueryBidsRequest`/`Item`
- Продвижение: в схему ошибки добавлено поле `type` (тип ошибки)
- Заказы DBW/DBS/Самовывоз: отмечены устаревшие методы (deprecation notice) с датами удаления — DBW/DBS: удаление 27 июля, Самовывоз: удаление 15 июля (без изменения эндпоинтов в диффе)
- Сквозное: массово обновлены ссылки на разделы лимитов/авторизации (`Vvedenie/Avtorizaciya/...` → `introduction/authorization/...`) и на теги финансовых отчётов (`Finansovye-otchyoty` → `financialReports`) — изменения в документации/навигации без изменения API-контрактов и фактических лимитов (кроме явно перечисленных выше)

### Changed (2026.07.09)
- Общие (Common/Users): для ряда методов добавлен ответ `403 Forbidden` (`/api/common/v1/balance`, `/api/common/v1/subscriptions`, `/api/common/v1/tariff-constructor/options`, `/api/common/v1/tariff-constructor/plan`, `/api/v1/users`, `/api/v1/users/access`, `/api/v1/user`) и введён общий формат ошибки `application/problem+json` (schema `components.responses.403` с полями `title/detail/code/requestId/origin/status/statusText/timestamp`).
- Товары (Items): для `403` в одном из методов заменён формат ответа с `application/json` + пример `Result403V3` на `application/problem+json` со схемой `Response403General`; удалён пример `components/examples/Result403V3`; добавлена схема `components/schemas/Response403General`; уточнено описание параметра `objectIDs` (“ID” вместо “id”).
- Заказы DBS (Orders DBS): для `/api/marketplace/v3/dbs/orders/status/deliver` переработан ответ `403` — вместо `$ref` на `AccessDenied` теперь описаны два формата: `application/json` (schema `Error`, пример `code: AccessDenied`) и `application/problem+json` (schema `Response403General`); в модели заказа сокращено описание поля ГТД до “Номер ДТ”; добавлена схема `components/schemas/Response403General`.
- Продвижение (Promotion / Календарь акций): переименованы/перепривязаны компоненты и ссылки для раздела календаря акций (tag в ссылках `Kalendar-akcij` → `promoCalendar`); параметр запроса переименован `limitPromotion` → `limitPromo`; переименованы компоненты: `PromotionsSuccessResponse`→`PromoSuccessResponse`, `PromotionsGetByIDSuccessResponse`→`PromosGetByIDSuccessResponse`, `ResponsePromotionsItemsLists`→`ResponsePromoItemsLists`, `PromotionsItemsList`→`PromoItemsList`, `PromotionsSupplierTaskRequest`→`PromoSupplierTaskRequest`; расширен формат ошибки `FullStatsError` — добавлено поле `errors[]` (с `detail` и `field`), обновлены `required` (убран обязательный `detail`, порядок/набор обязательных полей скорректирован), добавлен пример `MaxDateRangeError` (ограничение диапазона дат 31 день).
- Аналитика (Analytics): для методов `/api/v2/stocks-report/products` и `/api/v2/stocks-report/products/groups` добавлен альтернативный ответ `403` в формате `application/problem+json` со схемой `Response403General`; добавлена схема `components/schemas/Response403General`.
- Финансы (Finances): для методов финансовых отчётов и эквайринга добавлен ответ `403 Forbidden` (`/api/finance/v1/sales-reports/detailed/{reportId}`, `/api/finance/v1/sales-reports/detailed`, `/api/finance/v1/acquiring/detailed/{reportId}`, `/api/finance/v1/acquiring/detailed`, а также метод(ы) финансовых отчётов в начале файла); добавлен общий `components.responses.403` в формате `application/problem+json` (единая структура с `code/requestId/origin/...`).

### Changed (2026.07.04)
- Orders DBS: исправлены ссылки в описании идентификаторов маркировки `customsDeclaration` и `originCountryCode` на корректные пути `/v3/dbs/orders/meta/customs-declaration` (ранее частично указывался `/v3/dbs/meta/...`).
- Orders DBS: исправлена ошибка в описании удаления идентификаторов — вместо дублирования `customsDeclaration` теперь указан `originCountryCode` (уточнение: при удалении номера ДТ также удаляется `originCountryCode`).

- Продвижение: добавлен GET `/api/advert/v1/config` — получение валюты/кода валюты аккаунта продавца и шагов ставок `cpcStep`/`cpmStep`; лимит 1 запрос/мин (burst 10).
- Продвижение: добавлен POST `/api/advert/v1/normquery/bids` — установка ставок для поисковых кластеров в валюте аккаунта продавца (minor units, 0.01 базовой единицы); лимит 2 запроса/сек (burst 4) для personal/service; новые схемы `V1SetNormQueryBidsRequest/Response`.
- Продвижение: метод минимальных ставок для карточек товаров — ставки теперь описаны как «в разменных единицах 0,01 от базовой единицы валюты аккаунта», в ответе для каждой ставки добавлено обязательное поле `currency` (ISO 4217).
- Продвижение: в ряде ответов добавлено поле `currency` (ISO 4217) и обновлены описания денежных полей на «в валюте аккаунта продавца»: финансы кампаний (balance/net/bonus/total), история пополнений, статистика/поисковые кластеры, статистика кампаний.
- Продвижение: для `/adv/v0/normquery/bids` уточнено, что метод устанавливает ставки **в рублях**; в ответе по ставкам добавлены обязательные поля `bid_kopecks` (ставка в minor units) и `currency`.
- Продвижение: в запросе пополнения бюджета убрана `nullable: true` у `cashback_sum` и `cashback_percent`; обновлены примеры ошибок 400 — заменены частные кейсы на общий `MinimumDepositAmountError` с сообщением `minimum deposit amount is 1000`.

### Changed (2026.07.03)
- Заказы DBS / Идентификаторы маркировки DBS: добавлен новый тип идентификатора `originCountryCode` (числовой код страны происхождения по ОКСМ) в `meta` и в перечисление ключей
- Заказы DBS / Идентификаторы маркировки DBS: исправлена ссылка для `customsDeclaration` (путь без `/orders/`: `/api/marketplace/v3/dbs/meta/customs-declaration`)
- Заказы DBS / Идентификаторы маркировки DBS: метод закрепления ДТ расширен — теперь обновляет **номер ДТ + originCountryCode**, разрешён для статусов сборочного задания `confirm` и `deliver` (ранее только `deliver`)
- Заказы DBS / Идентификаторы маркировки DBS: в запросе закрепления ДТ добавлено обязательное поле `originCountryCode` (maxLength: 3), требуется только для B2B-заказов (`"isB2b": true`); добавлены ошибки `OrderNotB2B`, `InvalidOriginCountryCode`, в схеме ошибок добавлен код `400`
- Заказы DBS / Идентификаторы маркировки DBS: изменён ответ метода закрепления ДТ — вместо `204` теперь `200` с телом `api.StatusSetResponses`; удалён пример ошибки `IncorrectParameter`
- Самовывоз (Click&Collect) / Идентификаторы маркировки: добавлен новый endpoint `POST /api/marketplace/v3/click-collect/orders/meta/customs-declaration` для закрепления **номера ДТ + originCountryCode** (batch до 1000), ответ `200` с `api.CustomsDeclarationSetResponse`
- Самовывоз (Click&Collect) / Идентификаторы маркировки: для нового метода закрепления ДТ введены ограничения — только B2B (`options.isB2b=true`) и статусы `confirm` или `prepare`; у одного задания только один ДТ
- Самовывоз (Click&Collect) / Идентификаторы маркировки: расширены правила удаления — добавлен тип `customsDeclaration`; при удалении `customsDeclaration` также удаляется `originCountryCode`
- Самовывоз (Click&Collect): в схемы заказов добавлено поле `options.isB2b` (признак B2B-продажи)
- Самовывоз (Click&Collect) / Идентификаторы маркировки: добавлены схемы/ошибки для batch-ответов по ДТ (`api.StatusSetCustomsDeclarationResponse`, `api.BatchCustomsDeclarationErrorResponse`) с деталями `OrderNotB2B`, `InvalidOriginCountryCode` и кодами `400/404/409/422`

### Changed (2026.07.02)
- Товары (Контент): добавлена информация о возможности тестирования методов в песочнице (/sandbox) и о наличии специальных sandbox-методов для управления карточками товаров
- Товары (Контент): уточнено поведение параметра `locale` — в песочнице не используется, данные песочницы возвращаются только на русском языке (обновлено в нескольких методах)
- Товары (Контент): обновлены ссылки/теги в описаниях лимитов и исключений (переезд ссылок на `listingItems`, `listings`, `recommendations` вместо старых `Sozdanie-kartochek-tovarov`, `Kartochki-tovarov`, `promotion/Rekomendacii`) — изменения документационные, без изменения путей API
- Товары (Контент): для `POST /content/v2/cards/upload` и `POST /content/v2/cards/upload/add` добавлено уточнение — в песочнице карточка создаётся сразу, без асинхронного ожидания
- Товары (Склады продавца): исправлены ссылки в описаниях методов контактов склада (убран ошибочный префикс `/openapi/openapi/...`)

- Заказы FBS: добавлена информация о тестировании методов в песочнице (/sandbox) и о специальных sandbox-методах для эмуляции действий пользователя
- Заказы FBS: для `POST /api/v3/orders/status/history` добавлены `servers` для Prod и Sandbox; в описании указано, что в песочнице метод всегда возвращает `200`
- Заказы FBS: для метода получения стикеров трансграничных поставок добавлено примечание — в песочнице всегда возвращается `200`
- Заказы FBS: массово исправлены ссылки в описаниях (убран `/openapi/openapi/...`, актуализированы относительные ссылки), без изменения контрактов/эндпоинтов

- Заказы DBW: исправлены ссылки в описаниях методов (убран `/openapi/openapi/...`), без изменения контрактов/эндпоинтов

- Заказы DBS: добавлена информация о тестировании методов в песочнице (/sandbox) и о специальных sandbox-методах для эмуляции действий пользователя
- Заказы DBS: исправлены ссылки на методы для `customsDeclaration` (номер ДТ) — корректный путь включает `/dbs/orders/meta/customs-declaration`
- Заказы DBS: в описании закрепления номера ДТ обновлена ссылка на метод статуса — вместо `/api/v3/dbs/orders/status/post` указано `/api/marketplace/v3/dbs/orders/status/info/post` (документационное уточнение)

- Самовывоз (In-store pickup): добавлена информация о тестировании методов в песочнице (/sandbox) и о специальных sandbox-методах для эмуляции действий пользователя

- Поставки FBW: добавлено примечание о сценарии песочницы — карточки создавать в песочнице Контента, затем использовать баркоды в песочнице Поставок

- Продвижение: добавлена информация о тестировании методов в песочнице (/sandbox) и о специальных sandbox-методах для управления тестовым балансом
- Продвижение: уточнены ограничения статистики в песочнице — доступна за последние 30 дней, генерируется только для кампаний в статусе `9`, тип `8`, 9 раз в сутки
- Продвижение (Календарь акций): для `/api/v1/calendar/promotions`, `/details`, `/nomenclatures`, `/upload` добавлены `servers` для Sandbox (`https://dp-calendar-api-sandbox.wildberries.ru`) помимо Prod

- Коммуникации (Вопросы/Отзывы/Чаты/Возвраты): добавлена информация о тестировании методов в песочнице (/sandbox) и о специальных sandbox-методах для управления тестовыми вопросами и отзывами

- Отчёты: для отчётов заказов и продаж/возвратов добавлено ограничение песочницы — диапазон `dateFrom`/`dateTo` можно задавать только за последние 4 месяца от текущей даты

### Changed (2026.07.01)
- Finances: в модели ответа добавлено новое обязательное поле `b2bCustomerTin` (string) — ИНН B2B‑покупателя (пример: `010101010101`)
- Finances: в схеме (snake_case) добавлено поле `b2b_customer_tin` (string) — ИНН B2B‑покупателя (пример: `010101010101`)

### Changed (2026.06.27)
- Тарифы на поставку: добавлен GET `/api/tariffs/v1/acceptance/coefficients` (common-api) — получение коэффициентов/тарифов приёмки по складам на ближайшие 14 дней; новый query-параметр `warehouseIDs` (CSV), добавлены ответы `403`/`404`, изменён формат ошибки `400` на `application/json` с моделью `models.ErrorModel`; лимиты снижены до 6 запросов/мин (интервал 10 сек, всплеск 6) для персонального/сервисного/базового с секретом; для метода явно задана `HeaderApiKey` security
- Тарифы на остаток: эндпоинты `/api/v1/tariffs/box` и `/api/v1/tariffs/pallet` сохранены, но обновлены описания/примеры ошибок `400` (для `/box` теперь `detail: Invalid date param`)
- Тарифы на остаток / Стоимость возврата продавцу: в моделях `models.WarehousesBoxRates`, `models.WarehousesPalletRates`, `models.WarehousesReturnRates` добавлено поле `currency` (string, валюта тарифов, пример `RUB`)

### Changed (2026.06.26)
- Управление пользователями продавца: в перечень кодов прав доступа (enum `code`) добавлены `brandzone` (Бренд‑зона. Публикация изменений) и `brandzoneSubscribe` (управление подпиской бренд‑зоны); обновлены примеры ответов со включением новых прав
- Товары (Контент) / Рекомендации: добавлен новый раздел «Рекомендации» и новые методы `POST /api/content/v1/recommendations/list` (получение списка рекомендаций в карточках) и `POST /api/content/v1/recommendations/set` (установка/обновление/удаление рекомендаций); токены: personal/service; лимит: 100 запросов/мин (интервал 600 мс, всплеск 5); добавлены схемы `GetRecomReq/GetRecomRes/SetRecomReq/SetRecomRes` и ответы ошибок `400`, `208`
- Продвижение: удалён раздел «Рекомендации» и эндпоинты `POST /api/content/v1/recommendations/list` и `POST /api/content/v1/recommendations/set` (перенесены в спецификацию «Товары/Контент»); удалены связанные схемы (`GetRecom*`, `SetRecom*`, `response400*`, `response208*`)
- Заказы DBS: для метода получения стикеров для сборочных заданий с доставкой в ПВЗ добавлен тип токена `base-with-secret` (базовый с секретом) в `x-token-types`
- Аналитика / История остатков: для `POST /api/v1/stocks/report/wbWarehouses` добавлен тип токена `base-with-secret` (базовый с секретом) в `x-token-types`
- Отчёты (Statistics): удалён устаревший метод `GET /api/v1/supplier/stocks` (ранее deprecated) и схема ответа `StocksItem` из components
- Финансы: изменений в контракте/лимитах нет (только переразметка описаний по типам токенов)

### Changed (2026.06.25)
- Информация о продавце: добавлен GET `/api/common/v1/tariff-constructor/options` (common-api.wildberries.ru) для получения подключённых опций и пакетов Конструктора тарифов; доступ по сервисному токену, query-параметр `locale` (`ru|en`, default `ru`)
- Информация о продавце: введён лимит для GET `/api/common/v1/tariff-constructor/options` — 1 запрос/мин на аккаунт (интервал 1 мин, всплеск до 10)
- Информация о продавце: добавлены схемы ответа/ошибок для нового метода — `PlanBuilderOptionsInfo` (поля `activeOptionCount`, `activePackageCount`, `totalCommissionRate`, массивы `packages`/`options`), `PlanBuilderPackage`, `PlanBuilderOption`, `PlanBuilderOptionShort`, `PlanBuilderPromotion`, `PlanBuilderErrors`; добавлены примеры ответов 200/400/404 (в т.ч. коды `INVALID_LOCALE`, `OPTIONS_NOT_AVAILABLE`)

### Changed (2026.06.24)
- Товары/Остатки: для ответа `406 Not Acceptable` при обновлении остатков заменён `$ref` на `#/components/responses/StatusNotAcceptable` на инлайн-описание с `schema: #/components/schemas/UpdateBlocked` и примерами `StatusNotAcceptable` + новый `WarehouseStocksUpdateBlock`.
- Товары/Остатки: добавлена схема ошибки `UpdateBlocked` (поля `code`, `message`, `data`) для случаев блокировки обновления остатков.
- Товары/Остатки: удалён компонент `components.responses.StatusNotAcceptable` (его структура перенесена в `components.schemas.UpdateBlocked` + `components.examples`).
- Товары/Остатки: добавлен пример ошибки `WarehouseStocksUpdateBlock` (работы на складе; обновление остатков временно невозможно, повторить позже); пример `StatusNotAcceptable` перенесён/оформлен как `components.examples.StatusNotAcceptable`.

### Changed (2026.06.23)
- Общие/Права доступа: удалены коды прав `wbPoint` (WB Point) и `feedbacksQuestions` (вопросы+отзывы/жалобы на отзывы) из перечня доступных разрешений и обязательных значений (enum) в компонентах спецификации.

### Changed (2026.06.20)
- Communications: удалено поле `date` из объекта `attachments.goodCard` (в т.ч. из схемы «Информация о заказе»); поле было помечено как `deprecated` и планировалось к отключению 16 июня.

### Changed (2026.06.19)
- Товары (Content API): для всех методов раздела добавлен Sandbox-сервер `https://content-api-sandbox.wildberries.ru` (помимо Prod `https://content-api.wildberries.ru`) в `servers` у эндпоинтов `/content/v2/*` и `/content/v3/media/*`.
- Цены и скидки (Discounts & Prices API): для всех методов раздела добавлен Sandbox-сервер `https://discounts-prices-api-sandbox.wildberries.ru` (помимо Prod `https://discounts-prices-api.wildberries.ru`) в `servers` у эндпоинтов `/api/v2/*`.
- Marketplace (остатки/склады/офисы): добавлен Sandbox-сервер `https://marketplace-api-sandbox.wildberries.ru` (помимо Prod) в `servers` для `/api/v3/stocks/{warehouseId}`, `/api/v3/offices`, `/api/v3/warehouses`, `/api/v3/warehouses/{warehouseId}`.
- Заказы FBS (Marketplace): добавлен Sandbox-сервер `https://marketplace-api-sandbox.wildberries.ru` (помимо Prod) в `servers` для всех эндпоинтов раздела (`/api/v3/passes*`, `/api/v3/orders*`, `/api/v3/supplies*`, `/api/marketplace/v3/*`).
- Заказы FBS (Marketplace): уточнено описание поля `scanDate` в схеме поставки — теперь «Дата сканирования поставки или первого заказа (RFC3339)» (ранее только «Дата скана поставки»).
- Заказы DBS (Marketplace): добавлен Sandbox-сервер `https://marketplace-api-sandbox.wildberries.ru` (помимо Prod) в `servers` для всех эндпоинтов `/api/v3/dbs/*` и `/api/marketplace/v3/dbs/*`.
- Самовывоз из магазина (Click&Collect, Marketplace): добавлен блок `servers` с Prod/Sandbox (`https://marketplace-api.wildberries.ru`, `https://marketplace-api-sandbox.wildberries.ru`) для всех эндпоинтов раздела `/api/v3/click-collect/*` и `/api/marketplace/v3/click-collect/*`.
- Заказы FBW (Supplies API): добавлен Sandbox-сервер `https://supplies-api-sandbox.wildberries.ru` (помимо Prod `https://supplies-api.wildberries.ru`) в `servers` для `/api/v1/acceptance/options` и `/api/v1/warehouses`.
- Продвижение (Advert API): добавлен Sandbox-сервер `https://advert-api-sandbox.wildberries.ru` (помимо Prod `https://advert-api.wildberries.ru`) в `servers` для всех эндпоинтов раздела `/adv/*`.
- Коммуникации (вопросы/отзывы, Feedbacks API): добавлен Sandbox-сервер `https://feedbacks-api-sandbox.wildberries.ru` (помимо Prod `https://feedbacks-api.wildberries.ru`) в `servers` для всех эндпоинтов `/api/v1/*` раздела.
- Отчёты (Statistics API): добавлен Sandbox-сервер `https://statistics-api-sandbox.wildberries.ru` (помимо Prod `https://statistics-api.wildberries.ru`) в `servers` для `/api/v1/supplier/stocks`, `/api/v1/supplier/orders`, `/api/v1/supplier/sales`.
- Финансы (Statistics API): для deprecated-эндпоинта `/api/v5/supplier/reportDetailByPeriod` добавлен Sandbox-сервер `https://statistics-api-sandbox.wildberries.ru` (помимо Prod) в `servers` (статус `deprecated: true` без изменений).

### Changed (2026.06.18)
- Карточки товаров: из описаний методов получения списка карточек товаров и списка карточек товаров в корзине удалено примечание о доступности только по токену с категорией «Контент» или «Продвижение» (изменение документации по авторизации, без изменения эндпоинтов).
- Orders FBS: добавлено новое поле `isPickupPointShipmentAllowed` (boolean, non-null) в моделях/ответах заказов — признак, можно ли отгрузить заказ на ПВЗ (`true`/`false`).
- Orders FBS: обновлены описания, связанные с проверкой маркировки — термин «валидация» заменён на «проверка», а также добавлены ссылки на KB для статусов/требований по маркировке (`decision`, `requiredMeta`, `optionalMeta`, `meta.status`).

### Changed (2026.06.17)
- Работа с товарами: спецификация переименована из `02-products.yaml` в `02-items.yaml`; соответственно клиентские модули `products` переименованы в `items` (пакеты `wildberries-sdk-products` → `wildberries-sdk-items`). Содержимое API не изменилось — это переименование вслед за источником Wildberries.

### Changed (2026.06.16)
- Orders FBS: уточнено описание статуса валидации маркировки `sgtinWithdrawn` — теперь «Выбыл. Проверка не пройдена» (вместо «Списан. Проверка не пройдена»)
- Самовывоз (Click&Collect) / Идентификаторы маркировки: добавлен новый метод `POST /api/marketplace/v3/click-collect/orders/meta/details` для получения идентификаторов маркировки сборочных заданий со статусами их проверки; ответ — `api.OrdersMetaDetailsResponse`
- Самовывоз (Click&Collect) / Идентификаторы маркировки: метод `POST /api/marketplace/v3/click-collect/orders/meta/info` помечен как `deprecated` и будет удалён 15 июля; добавлено явное предупреждение в описании
- Самовывоз (Click&Collect) / Идентификаторы маркировки: обновлены ссылки в описаниях методов удаления/закрепления маркировок (sgtin/uin/imei/gtin) на новый endpoint `/meta/details` вместо `/meta/info`
- Самовывоз (Click&Collect) / Идентификаторы маркировки: для нового метода получения деталей добавано описание лимитов — 150 запросов/мин на аккаунт (интервал 400 мс, всплеск 20), запросы с 4XX считаются как 10
- Самовывоз (Click&Collect) / Схемы: добавлены `api.MetaDetailsResponse`, `api.OrdersMetaDetailsResponse` и `MetaDetailsErrors` (детализация ошибок валидации по ключам `imei/uin/sgtin/gtin/expiration/customsDeclaration` с полями `key`, `value`, `decision`)

### Changed (2026.06.12)
- Orders FBS: в описаниях/ошибках по УИН заменена формулировка «спецификация с договором на поставку» на «спецификация с договором на доставку» (в т.ч. для `uinNotFound` и рекомендаций по повторному добавлению УИН).
- Orders DBW: удалён устаревший endpoint `PATCH /api/v3/dbw/orders/{orderId}/assemble` (перевод в доставку; ранее помечен deprecated и планировался к удалению 5 июня).
- Orders DBW: удалены устаревшие методы работы с маркировкой — `DELETE /api/marketplace/v3/dbw/orders/meta` (удаление идентификаторов по `key`) и `PUT /api/v3/dbw/orders/{orderId}/meta/sgtin` (привязка SGTIN; ранее deprecated, удаление 5 июня).
- Orders DBW: для batch-ошибок изменена схема `api.BatchError.detail`: было `object` (пример `{}`), стало `string`, `nullable: true` (пример `null`); обновлены примеры ответов (detail теперь `null`).
- Orders DBW: в одном из методов с `400`-ответом расширена схема ошибки до `allOf: [Error, api.BatchError]` и добавлен пример `UploadDataLimit` (превышен лимит загрузки).
- Orders DBW: для списка `orders` добавлено ограничение `maxItems: 1000` (лимит количества ID заказов в запросе).
- In-store pickup: `api.OrderClientInfo` — перенесены/уточнены примеры на уровне полей (`phone`, `firstName`, `orderID`, `phoneCode`), удалён общий `example`; также убрана точка в конце описания `phone`.
- In-store pickup: `api.OrderClientInfoResp` — удалены поля `supplierStatus` и `wbStatus` и соответствующий пример ответа.

### Changed (2026.06.11)
- Products / Цены и скидки: обновлено описание лимитов запросов — вместо единого лимита добавлена разбивка по типам (Персональный/Сервисный/Базовый с секретом: 6 сек, 10 запросов, интервал 600 мс, всплеск 5; Базовый: 1 ч, 4 запроса, интервал 15 мин, всплеск 1) для методов категории.
- Orders DBS: уточнено описание метода «Получить дату и время доставки» — теперь речь о доставке заказов (вместо «сборочных заданий»).
- Orders DBS: расширена модель данных доставки — поле `dDate` уточнено как «дата доставки, указанная покупателем» (обновлён пример), добавлены новые nullable-поля `dDateFrom` и `dDateTo` для интервала доставки, если он указан покупателем.

### Changed (2026.06.10)
- Products: исправлены ссылки в описаниях методов «Список контактов» и «Обновить список контактов» для складов продавца (обновлён путь документации на `/openapi/openapi/work-with-products#...`).
- Orders FBS: переименован tag для «идентификаторов маркировки» с `fbs-label-identifiers` на `fbsLabelIdentifiers` (обновлены все ссылки на раздел/методы маркировки).
- Orders FBS: массово обновлены ссылки в описаниях методов (пропуска/сборочные задания/поставки/стикеры/статусы) на новый базовый путь документации `/openapi/openapi/...`.
- Orders DBW: переименован tag для «метаданных/идентификаторов маркировки» с `dbw-label-identifiers` на `dbwLabelIdentifiers` (обновлены все ссылки).
- Orders DBW: исправлена ссылка в таблице статусов для перевода в `complete` — endpoint изменён с `/status/assemble` на `/status/deliver` (в документации).
- Orders DBW: обновлены ссылки в описаниях методов на новый базовый путь документации `/openapi/openapi/...`.
- Orders DBS: переименован tag для «идентификаторов маркировки» с `dbs-label-identifiers` на `dbsLabelIdentifiers` (обновлены все ссылки, включая тексты ошибок/requiredMeta).
- In-store pickup (Самовывоз): переименован tag для «идентификаторов маркировки» с `in-store-pickup-label-identifiers` на `inStorePickupLabelIdentifiers` (обновлены все ссылки в методах удаления/закрепления).

### Changed (2026.06.06)
- Общие: обновлены описания авторизации для методов «Получить информацию о продавце» и «Получить информацию о подписке Джем» — изменена ссылка на раздел про категории токенов (без изменения эндпоинтов/схем).

### Changed (2026.06.05)
- Общие: для `/api/common/v1/supplier-rating` и `/api/common/v1/subscriptions` добавлен новый вариант ответа `402` (Payment Required) помимо `401/429`.
- Товары (Контент/карточки): в описания лимитов/исключений для методов контента добавлены ссылки на новые методы рекомендаций (`postV1RecommendationsList`, `postV1RecommendationsSet`).
- Товары (Контент/медиа): переименованы компоненты ответов `208 Already Reported` — `Responses208` → `Response208`, `Responses208V3` → `Response208V3`; обновлены `$ref` в соответствующих методах. В `Response208V3` изменены описания полей `title` и `detail` с «ошибки» на «ответа».
- Заказы FBS: для ряда методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/404/429`.
- Заказы DBW: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/429`.
- Заказы DBS: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/404/429`.
- Самовывоз из магазина: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/429`.
- Продвижение/Маркетинг: добавлен новый раздел (tag) **«Рекомендации»**.
- Продвижение/Рекомендации: добавлены новые endpoints контента:
  - `POST https://content-api.wildberries.ru/api/content/v1/recommendations/list` — получение списка рекомендаций в карточках товаров (read-only), токены: personal/service, лимит 100 req/min (600 мс, burst 5); схемы `GetRecomReq/GetRecomRes`, ошибки `response400GetRecom`.
  - `POST https://content-api.wildberries.ru/api/content/v1/recommendations/set` — установка/обновление/удаление рекомендаций, токены: personal/service, лимит 100 req/min (600 мс, burst 5); ответы `200/208/400`, схемы `SetRecomReq/SetRecomRes`, ошибки `response208SetRecom/response400SetRecom`.
- Коммуникации: для методов (pins/claims/chats) добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/429`.
- Тарифы: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403/404`.
- Аналитика: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403`.
- Отчёты: для методов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/403`.
- Финансы: для методов финансовых отчётов/документов добавлен ответ `402` (Payment Required) в дополнение к существующим `401/429`.

### Changed (2026.06.04)
- Products: в описаниях лимитов запросов уточнено правило тарификации — любой запрос с ответом `4XX` теперь учитывается как 10 запросов (ранее только `409`).
- Orders FBS: в описаниях лимитов запросов уточнено правило тарификации — любой запрос с ответом `4XX` теперь учитывается как 10 запросов (ранее только `409`), включая метод с лимитом 1 запрос/10 минут.
- Orders FBS: удалена устаревшая схема `Meta` (помечалась deprecated, планировалось отключение 30 апреля) и поле `meta` из `v3.GetMetaMultiResponse` — используйте `metaDetails`.
- Orders FBS: расширены и уточнены статусы проверки маркировки в `MetaDetails.status`: добавлены ошибки для `sgtin` (`sgtinNoGS`, `sgtinHasInvalidSymbols`, `sgtinHasNonLatinSymbols`, `sgtinInvalidPattern`), обновлены формулировки `pending/required`, переработано описание допустимости перевода поставки в доставку; добавлены/уточнены статусы (`imeiMaySell`, `imeiSoldB2B`, `sgtinIntroduced`, `sgtinSoldB2B`, `sgtinWithdrawn`, `sgtinDisaggregation`).
- Orders DBW: в описаниях лимитов запросов уточнено правило тарификации — любой запрос с ответом `4XX` теперь учитывается как 10 запросов (ранее только `409`).
- Orders DBS: в описаниях лимитов запросов уточнено правило тарификации — любой запрос с ответом `4XX` теперь учитывается как 10 запросов (ранее только `409`); также обновлены ссылки на раздел лимитов на `https://dev.wildberries.ru/docs/...`.
- In-store pickup: в описаниях лимитов запросов уточнено правило тарификации — любой запрос с ответом `4XX` теперь учитывается как 10 запросов (ранее только `409`); в ряде методов таблица лимитов заменена на плейсхолдер `<no value>`.
- Promotion: в теле запроса для создания/обновления кампании поле `name` стало обязательным (`required`).

### Changed (2026.06.03)
- Communications: во всех методах раздела заменена схема ошибок `responsefeedbackErr` → `responseFeedbackQuestionErr` (переименование/унификация модели ответа об ошибке)
- Communications: для PATCH-операции по вопросам добавлен ответ `422 Unprocessable Entity` («Ошибка обработки параметров запроса») с примером `ResponsePatchQuestion`
- Communications: для получения архивных отзывов добавлен ответ `422 Unprocessable Entity` («Ошибка обработки параметров запроса») с примером `ResponseGetFeedbackArchive`
- Communications: добавлены новые examples в components: `ResponseGetFeedbackArchive`, `ResponsePatchQuestion`
- Communications: поле `date` в одной из схем помечено как `deprecated: true` и добавлено описание о плановом отключении 16 июня (release-notes id=534)

### Changed (2026.05.30)
- Общая информация: изменена разметка описания (обёртка в `<div class="api-block">`, переразметка списков) — функциональных изменений API нет
- Товары (Products): изменена разметка описания (добавлен `<div class="api-block">`, блок ссылки на инструкцию вынесен отдельно) — функциональных изменений API нет
- Заказы FBS: изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Заказы DBW: в описании раздела переименовано «идентификаторы маркировки» → «метаданные» для сборочных заданий (ссылка на тот же tag `dbw-label-identifiers`), добавлен `<div class="api-block">` — изменений эндпоинтов не показано
- Заказы DBS: изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Заказы Самовывоз: изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Заказы FBW: изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Продвижение (Promotion): в одном из ответов поле/схема массива «Карточки товаров для кампаний» помечено как `nullable: true` (теперь может быть `null` вместо массива); также изменена разметка описания (добавлен `<div class="api-block">`)
- Общение с покупателями (Communications): изменена разметка описания (добавлен `<div class="api-block">`, блок ссылки на инструкцию вынесен отдельно) — функциональных изменений API нет
- Тарифы (Tariffs): изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Аналитика (Analytics): изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Отчёты (Reports): изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет
- Финансы (Finances): изменена разметка описания (добавлен `<div class="api-block">`) — функциональных изменений API нет

### Changed (2026.05.29)
- Products / Цены и скидки: добавлен POST `/api/discounts-prices/v1/upload/task/b2b/wholesale` для установки оптовых скидок B2B (personal/service token), асинхронная загрузка с ответами `200` (SuccessTaskResponseV3) и `208` (Responses208V3), лимит категории «Цены и скидки» — 10 запросов/6 сек (интервал 600 мс, всплеск 5)
- Products / Цены и скидки: расширены модели данных — добавлены `B2BWholesale`, `WholesaleDiscountThresholdReq/Res`, `B2BWholesaleTaskRequest`; в ответах товаров добавлено поле `wholesaleDiscountThreshold` (многоуровневые оптовые скидки для B2B)
- Products / Цены и скидки: обновлены описания методов истории задач `/api/v2/history/tasks` и детализации `/api/v2/history/goods/task`, а также методов получения цен (по одному артикулу и по списку) — теперь явно включают оптовые скидки B2B
- Products / Цены и скидки: поле `price` в схеме размера товара сделано `nullable: true`
- Products / Цены и скидки: введён новый формат ошибок V3 — `ResponseErrorV3`, новые примеры `UploadLimitExceededV3`, `InvalidDataFormatV3`, `InvalidItemNoV3`, `Result208V3`, `Result403V3`, а также примеры валидации уровней/значений скидок; обновлён текст `UnexpectedResult` (категория поддержки «Интеграции по API»)
- Products / Цены и скидки: уточнён лимит размера загрузки — пример `UploadLimitExceeded` теперь указывает максимум 1 000 items (вместо 10 000)
- Orders FBS: раздел «Метаданные FBS» переименован в «Идентификаторы маркировки FBS» (обновлены теги/описания/тексты ошибок и лимитов; функционально методы те же)
- Orders DBW: раздел «Метаданные DBW» переименован в «Идентификаторы маркировки DBW» (обновлены теги/описания/лимиты и тексты ошибок); deprecated-методы получения/удаления для одного задания остаются deprecated, но переименованы в терминах «идентификаторов маркировки»
- Orders DBS: раздел «Метаданные DBS» переименован в «Идентификаторы маркировки DBS» (обновлены теги/описания/лимиты и тексты ошибок; deprecated-метод получения метаданных также переименован терминологически)
- In-store pickup: раздел «Метаданные Самовывоз» переименован в «Идентификаторы маркировки Самовывоз» (обновлены теги/описания/лимиты и параметры удаления)
- Promotion: поле `nm_settings` помечено как `nullable: true` в ответе кампании
- Promotion: у поля `payment_type` убран `enum` (значения `cpm/cpc` остаются только в описании, без формального ограничения схемой)

### Changed (2026.05.28)
- Сборочные задания DBW: изменён summary метода «Дата и время доставки» → «Получить дату и время доставки» (без изменений контракта/параметров).
- Orders DBS: изменён summary метода «Дата и время доставки» → «Получить дату и время доставки» (без изменений контракта/параметров).

### Changed (2026.05.27)
- Orders FBS / Метаданные FBS: в описаниях и параметрах метаданных `customsDeclaration` термин «номер ГТД» заменён на «номер ДТ» (декларация на товары); обновлены summary/description, описание поля и текст ошибки `409`.
- Orders FBS / Метаданные FBS: уточнено правило — у сборочного задания может быть только один номер ДТ; ДТ обязательно для товаров, произведённых вне ЕАЭС; добавление по-прежнему доступно только в статусах `confirm` или `complete`.
- Orders DBS / Метаданные DBS: в описаниях и параметрах метаданных `customsDeclaration` термин «номер ГТД» заменён на «номер ДТ»; обновлены summary/description и описание поля.
- Orders DBS / Метаданные DBS: правило «один номер на сборочное задание» актуализировано для ДТ; ограничение по статусу без изменений — добавление только для заданий в статусе `deliver`.

### Changed (2026.05.26)
- Orders FBS: обновлено описание поля `sgtins` (массив кодов маркировки) — добавлен пример, уточнено что поддерживаются полный и короткий форматы кодов Честного знака, и что GS-разделитель нужно передавать как Unicode-экранирование `\u001D`.
- Communications: уточнено описание поля `rid/srid` — обновлены ссылки на источники `srid`, добавлены ссылки на новые методы детализаций финансовых отчётов (реализация и эквайринг: по ID отчётов и за период).
- Analytics: обновлены ссылки в описаниях отчётов — вместо прямой ссылки на `reportDetailByPeriod` теперь ссылка на раздел «Финансовые отчёты» (детализации к отчётам реализации).
- Reports: обновлены ссылки в описаниях методов заказов/продаж — вместо прямой ссылки на `reportDetailByPeriod` теперь ссылка на раздел «Финансовые отчёты» (детализации к отчётам реализации).

### Changed (2026.05.22)
- Общие: у поля `inviteUrl` убран формат `uri` (теперь просто `string`), валидация URL на уровне схемы ослаблена.
- Заказы DBS: обновлены ссылки в описании лимитов запросов на абсолютные (`https://dev.wildberries.ru/docs/...`) вместо относительных; сами лимиты/эндпоинты не изменены.
- Отчёты: в примере `photoUrls` домен `wildberries.ru` заменён на шаблон `{{ .baseDomain }}` (URL теперь параметризован по базовому домену).

### Changed (2026.05.21)
- Promotion: для метода получения данных по медиакампании добавлен ответ `400 Bad Request` (`text/plain`) с примерами ошибок `InvalidRcIdAdv`, `IncorrectName`, `IncorrectSupplierIdAdv`.
- Analytics: добавлен новый раздел/тег **«Оценка товара»**.
- Analytics: добавлен новый endpoint `POST /api/analytics/v1/item-rating` (read-only) для формирования отчёта по оценкам товаров (обновление данных 1 раз в час); лимит — **3 запроса/мин** (интервал 20 сек, всплеск 3).
- Analytics: для `POST /api/analytics/v1/item-rating` добавлены схемы `ItemRatingRequest`/`ItemRatingResponse` и связанные типы (периоды `currentPeriod`/`pastPeriod`, фильтры `nmIds`/`subjectIds`/`brandNames`/`tagIds` до 50, пагинация `limit` до 1000 и `offset`, сортировка `orderBy.field` по `feedbackRating|feedbackCount|fiveStar|...|disqualified` и `mode asc|desc`).
- Analytics: уточнены формулировки в описаниях percentile-метрик в CSV/схемах — заменено «карточек конкурентов» на «карточек других продавцов».

### Changed (2026.05.20)
- Общие: добавлен новый тип токена «Базовый с секретом» в таблицы лимитов (1 мин: 1 запрос; всплеск 10) для общих методов
- Товары: расширен фильтр `withPhoto` (enum: добавлены `-1` и `2`), изменена семантика значений и пример запроса (`withPhoto` по умолчанию/в примере теперь `-1`); добавлены лимиты для токена «Базовый с секретом» во множестве методов (в т.ч. «Цены и скидки»/карантин: 6 сек — 10 запросов, интервал 600 мс, всплеск 5)
- Заказы DBW: добавлены лимиты для токена «Базовый с секретом» (1 мин — 300 запросов, интервал 200 мс, всплеск 20; 409 считается за 10)
- Заказы DBS: добавлены лимиты для токена «Базовый с секретом» (1 мин — 500 запросов, интервал 120 мс, всплеск 20; 409 считается за 10); уточнён блок описания доступных токенов (текст/ссылка)
- Самовывоз (Click&Collect): удалены устаревшие endpoints сборочных заданий `/api/v3/click-collect/orders/{orderId}/confirm|prepare|receive|reject|cancel` и `/api/v3/click-collect/orders/status`, а также устаревшие методы метаданных `/api/v3/click-collect/orders/{orderId}/meta` (GET/DELETE) и `/api/v3/click-collect/orders/{orderId}/meta/{sgtin|uin|imei|gtin}` (PUT); актуальные методы закрепления метаданных стандартизированы на `/api/marketplace/v3/click-collect/orders/meta/{sgtin|uin|imei|gtin}` (POST) с ответом `200` и схемами `api.Orders*SetRequest`/`api.MetaSetResponses`; унифицирован лимит для закрепления метаданных: 1 мин — 20 запросов, интервал 3 сек, всплеск 500; удалены связанные схемы/примеры ошибок (`api.*Request`, `api.baseMeta`, `api.OrderStatuses`, `StatusMismatch`, `FailedToUpdateMeta` и др.)
- Заказы FBW: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела (значения совпадают с персональным/сервисным в таблицах)
- Продвижение: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела; исправлен пример `RespStatCampaignNotFound` — теперь массив объектов вместо одиночного объекта
- Коммуникации: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела
- Тарифы: добавлены лимиты для токена «Базовый с секретом» (в т.ч. тарифы для коробов/монопаллет/возвратов: 1 мин — 60 запросов, интервал 1 сек, всплеск 5; и др.)
- Аналитика: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела; уточнён блок описания доступных токенов для отчёта остатков на складах WB (текст/ссылка)
- Отчёты: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела
- Финансы: добавлены лимиты для токена «Базовый с секретом» во всех методах раздела; уточнены блоки описания доступных токенов для методов отчётов реализации/эквайринга (текст/ссылка)

### Changed (2026.05.16)
- Products: изменён текст ошибки в примере для валидации поля «WB Club Discount» — вместо шаблонных значений `{{.WbClubMinDiscount}}/{{.WbClubMaxDiscount}}` теперь выводится `<no value>` для обеих границ.
- Orders DBS: в ответе `DbsOnlyClientInfoResp` поле `orders` помечено как `nullable: true` (теперь может быть `null`).
- Orders FBW: поле `supplierAssignName` помечено как `nullable: true` (теперь может быть `null`).
- Самовывоз (Click&Collect): обновлено описание лимитов запросов для методов смены статусов/получения статусов — убрано уточнение «для методов сборочных заданий Самовывоз» и удалено правило «запрос с кодом ответа 409 учитывается как 10 запросов» (численные лимиты 1 rps, burst 10 сохранены).
- Самовывоз (Click&Collect): в описаниях ответов `409` для методов добавления маркировки исправлена формулировка — удалена точка в конце («Ошибка добавления маркировки»).
- Promotion: для метода получения статистики добавлен новый вариант ответа/схема `StatCampaignNotFound` (поля `advert_id`, `error`) и пример `RespStatCampaignNotFound` для случая «кампания не найдена».

### Changed (2026.05.15)
- Products: уточнено описание поля `isVariable` (добавлена ссылка на KB; изменена формулировка про отличия вариантов по характеристике)
- Products: в примерах для фильтра `withPhoto` изменено значение по умолчанию с `-1` на `0`
- Products: параметр `filter.withPhoto` теперь ограничен `enum: [0, 1, -1]`; обновлена семантика значений с 3 июня (переопределены значения `0` и `-1`), `default` остаётся `0`
- Products: поле `sizeID` помечено как `nullable: true`
- Products: поля `newPrice` и `newDiscount` помечены как `nullable: true`
- Products: в схеме истории загрузки добавлено `nullable: true` для `uploadID` и `historyGoods`
- Promotion: объект `adverts` помечен как `nullable: true`

### Changed (2026.05.13)
- Общие: расширен список кодов разделов/доступов (enum `code`) — добавлены `brandsFlow` (Мои бренды), `copyrightComplaints` (Обращения правообладателей), `pretrialClaims` (Досудебные претензии), `sellersChat` (Чат с покупателями); обновлены примеры пользователей/ролей с этими новыми кодами.
- Заказы DBW: для одного из эндпоинтов добавлен новый возможный ответ `402` (подключена общая схема ответа `#/components/responses/402`).

### Changed (2026.05.09)
- Orders FBS: параметр `key` для удаления метаданных ограничен `enum` значениями `imei|uin|gtin|sgtin|customsDeclaration` (вместо текстового перечисления в описании); уточнено описание поля `ddate` — «планируемая дата доставки заказа покупателю» (для СГТ, `cargoType: 2`).
- Orders DBW: поле `key` (удаление метаданных) теперь строго ограничено `enum` `imei|uin|gtin|sgtin`; в описаниях `rid` обновлены ссылки на финансовые отчёты — вместо «Отчет о продажах по реализации» добавлены новые операции детализаций (реализация/эквайринг) по ID отчётов и за период.
- Orders DBS: поле `key` (удаление метаданных) теперь имеет `enum` `imei|uin|gtin|sgtin|customsDeclaration`; у поля `rid` убраны явные `type: string` и `nullable: false` (осталось только описание/пример), а также обновлены ссылки на финансовые отчёты аналогично (детализации реализация/эквайринг по ID и за период).
- In-store pickup: поле `key` (удаление метаданных) теперь строго ограничено `enum` `imei|uin|gtin|sgtin`; в описаниях `rid` обновлены ссылки на финансовые отчёты — добавлены операции детализаций (реализация/эквайринг) по ID и за период вместо старой ссылки на отчёт по реализации.
- Orders FBW: для ответа `400` изменён `Content-Type` с `application/json` на `text/plain; charset=utf-8` при сохранении схемы `models.ErrorModel`.

### Changed (2026.05.08)
- Products: добавлен новый пример ошибки `SKUUploadDisabled` (code: `SKUUploadDisabled`) — загрузка остатков по ключу `sku` запрещена, требуется использовать `chrtId`; этот пример подключён в ответы 400 для нескольких методов (в т.ч. как `SKUUploadDisabled` и как `IncorrectSkuParameter`, ссылающийся на тот же пример).
- Orders FBS: уточнено ограничение метода получения информации о сборочных заданиях — возвращаются только задания, созданные не более 3 месяцев назад; для более старых данных необходимо использовать метод получения списка архивных заказов `/api/marketplace/v3/fbs/orders/archive` (GET).

### Changed (2026.05.07)
- Orders FBS: в ответ метода POST `/api/v3/orders/status` добавлено поле `isCancellable` (boolean, not nullable) — признак доступности отмены сборочного задания
- Orders FBS: уточнено описание PATCH `/api/v3/orders/{orderId}/cancel` — отмена возможна только до передачи задания Wildberries; рекомендовано предварительно проверять `isCancellable` через POST `/api/v3/orders/status`

### Changed (2026.05.06)
- Orders DBW: добавлен batch-эндпоинт перевода в доставку `POST /api/marketplace/v3/dbw/orders/status/deliver` (из `confirm` в `complete`) с телом `api.OrdersRequestV2(ordersIds[])` и ответом `200 api.StatusSetResponses` (постатусно: `isError`, `errors`, `metaDetails`); обновлена ссылка для статуса `complete` на новый метод
- Orders DBW: `PATCH /api/v3/dbw/orders/{orderId}/assemble` помечен как `deprecated` и будет удалён 5 июня (старый одиночный перевод в доставку, ответ `204`)
- Orders DBW / Метаданные: добавлен batch-эндпоинт удаления метаданных `POST /api/marketplace/v3/dbw/orders/meta/delete` с телом `api.OrdersMetaDleteRequestV2(key, ordersIds[])` и ответом `200 api.MetaDeleteResponses` (постатусно по orderId)
- Orders DBW / Метаданные: добавлен batch-эндпоинт закрепления маркировок `POST /api/marketplace/v3/dbw/orders/meta/sgtin` (несколько заказов, `api.OrdersSGTINsSetRequest`) с ответом `200 api.StatusSetResponses`; лимит для метода изменён до 300/мин (200 мс, всплеск 20) вместо 1000/мин (60 мс)
- Orders DBW / Метаданные: `DELETE /api/v3/dbw/orders/{orderId}/meta` помечен как `deprecated` и будет удалён 5 июня (удаление метаданных по `key` в query)
- Orders DBW / Метаданные: `PUT /api/v3/dbw/orders/{orderId}/meta/sgtin` помечен как `deprecated` и будет удалён 5 июня; уточнены ограничения для `sgtins[]` (16–135 символов на код)
- Orders DBW: добавлены схемы для batch-операций и ошибок: `api.StatusSetResponses`, `api.BatchErrorResponse` (в т.ч. `MetaValidationFail` с `metaDetails.decision`), `api.MetaDeleteResponses`, `api.OrdersSGTINsSetRequest`, `api.OrdersMetaDleteRequestV2`; `api.OrdersRequestV2` перенесена/актуализирована (max 1000 id)
- Orders DBS: для ответа перевода в доставку заменена схема `api.StatusSetResponses` → `api.StatusSetDeliverResponses` (добавлена детализация `MetaValidationFail` с `metaDetails`); добавлены схемы `api.StatusSetDeliverResponses`, `api.BatchErrorDeliverResponse`
- Orders DBS / Метаданные: в описаниях заменено “код маркировки Честного знака” → “код маркировки”; уточнение: если `meta` пустой, метаданных нет и добавить нельзя (ранее упоминался `metaDetails`); удалён ответ `409` “Ошибка обновления метаданных” для одного из методов метаданных
- Analytics: обновлено описание rate limit — добавлено разбиение по типам токена (Персональный/Сервисный: 3/мин; Базовый: 2/час)
- Finances: обновлено описание rate limit — добавлено разбиение по типам токена (Персональный/Сервисный: 1/мин; Базовый: 2/24ч)

### Changed (2026.05.05)
- Products: в модели характеристики добавлено поле `existNamedField: boolean` — указывает, как передавать характеристику в запросах создания/создания с присоединением/редактирования карточек (`true` — отдельным параметром запроса, `false` — внутри массива `characteristics`); обновлён пример ответа (добавлено `existNamedField: true`).
- Orders FBS: уточнена логика выборки сборочных заданий по периоду — в ответ попадают задания, **созданные** в указанном интервале `dateFrom`–`dateTo` (макс. 30 дней).
- Orders FBS: параметры `dateFrom` и `dateTo` уточнены по часовому поясу — Unix timestamp в UTC (для `dateFrom` также сохранено значение по умолчанию «30 дней до запроса»).
- Orders FBS: поле `createdAt` (RFC3339) уточнено — время в UTC.

### Changed (2026.05.04)
- Orders DBS / Метаданные DBS: во всех методах работы с метаданными сборочных заданий обновлены ссылки в описаниях с `/v3/dbs/orders/meta/info` на `/v3/dbs/orders/meta/details` (удаление метаданных, закрепление кодов маркировки «Честный знак», УИН, IMEI, GTIN, номера ГТД); функциональные изменения эндпоинтов/полей и лимитов в диффе не зафиксированы.

### Changed (2026.05.01)
- Products: уточнены описания полей, связанных с маркировкой — `isKiz`, `needKiz`, `kizMarked` и подтверждение нанесения кода теперь явно относятся к коду маркировки [Честного знака](https://честныйзнак.рф/); без изменения схем/типов
- Products: переработаны описания параметров сортировки `ascending` (для `updatedAt` и `trashedAt`) и фильтра `allowedCategoriesOnly` (форматирование/семантика без изменения поведения)

- Orders FBS: в методах метаданных `sgtin` и в PUT закрепления маркировки обновлены summary/description — терминология приведена к «код маркировки Честного знака»; в схеме запроса `sgtins[]` уточнено описание элемента (ссылка на ЧЗ), убрано дублирование ограничений из описания массива (ограничения по длине остаются в описании элемента)
- Orders FBS / Поставки: термин «короба» заменён на «грузоместа» в методах `.../trbx` (получение списка, добавление, удаление, получение стикеров) и в описаниях полей (`trbxIds`, `id` в `Trbx`); эндпоинты не менялись
- Orders FBS: добавлено поле `recommendedWhId` (int64) в модели поставки — «ID рекомендуемого склада для приёмки поставки для Москвы и МО», `0` если не определён

- Orders DBW: в методах метаданных `sgtin` и в PUT закрепления маркировки обновлены summary/description — терминология приведена к «код маркировки Честного знака»; в схеме запроса `sgtins[]` уточнено описание элемента (ссылка на ЧЗ), убрано дублирование ограничений из описания массива

- Orders DBS: в методах метаданных `sgtin` и массового закрепления маркировок обновлены тексты/summary — терминология приведена к «код маркировки Честного знака»
- Orders DBS: исправлено описание: при пустой структуре метаданных теперь указано `metaDetails` вместо `meta` (уточнение документации)

- In-store pickup: в методе массового закрепления `sgtin` обновлены summary/description — терминология приведена к «коды маркировки Честного знака»

- Orders FBW: поле `needKiz` — уточнено описание, что речь о «коде маркировки Честного знака» (без изменения схемы)

- Finances: поля `kiz` и описание «Код маркировки» уточнены как «Код маркировки [Честного знака](https://честныйзнак.рф/)» (без изменения схем/типов)

### Changed (2026.04.30)
- Основные отчёты: обновлено описание лимитов запросов для методов раздела — вместо единого лимита «1 запрос/мин (всплеск 1)» введены типы лимитов (Персональный/Сервисный/Базовый) с разными периодами и всплесками; для части методов всплеск увеличен до 10 запросов, базовый лимит изменён на 1 запрос/3 ч или 1 запрос/2 ч (в зависимости от метода).

### Changed (2026.04.29)
- Orders FBS: добавлен GET `/api/marketplace/v3/fbs/orders/archive` для получения списка архивных сборочных заданий (старше 3 месяцев) с пагинацией `year`+`month`+`next`+`limit` (limit 100–1000) и лимитом 300 req/min (200 мс, burst 20); добавлены схемы ответа `v3.ArchiveOrders`/`v3.ArchiveOrder` и новый формат ошибок `v3.APIErrorV2` (в т.ч. ответы `401-2`, `429-2`).
- Orders DBW: добавлен batch-метод POST `/api/marketplace/v3/dbw/orders/meta/details` (тело `api.OrdersRequestV2.ordersIds` до 1000) для получения метаданных сборочных заданий и статусов их валидации; новый ответ `api.OrdersMetaDetailsResponse`, ошибки `api.BatchError`; лимит 300 req/min (200 мс, burst 20).
- Orders DBW: GET `/api/v3/dbw/orders/{orderId}/meta` помечен как `deprecated` и будет удалён 27 июля (замена — новый batch endpoint).
- Orders DBS: endpoint переименован/заменён с POST `/api/marketplace/v3/dbs/orders/meta/info` на POST `/api/marketplace/v3/dbs/orders/meta/details` с поддержкой статусов валидации; добавлены `api.OrdersRequestV2` и `api.OrdersMetaDetailsResponse`, ошибки `api.BatchError`.
- Orders DBS: POST `/api/marketplace/v3/dbs/orders/meta/info` помечен как `deprecated` и будет удалён 27 июля; для нового `/meta/details` обновлён лимит до 300 req/min (200 мс, burst 20) вместо 150 req/min (400 мс), правило «409 считается как 10 запросов» сохранено.

### Changed (2026.04.28)
- Products: в модели характеристик добавлено новое булево поле `isVariable` (признак меняющейся характеристики для различий вариантов товара); обновлён пример ответа с `isVariable: true`.
- Orders FBS: исправлена опечатка в перечислении ключей обязательной маркировки — `сustomsDeclaration` → `customsDeclaration`.
- Orders DBS: удалены устаревшие методы v3 `/api/v3/dbs/orders/status`, `/api/v3/dbs/orders/{orderId}/cancel|confirm|deliver|receive|reject`, а также `/api/v3/dbs/orders/{orderId}/meta` (GET/DELETE) и `/api/v3/dbs/orders/{orderId}/meta/{sgtin|uin|imei|gtin}` (PUT); удалены связанные компоненты (`Order`, `OrderDBS`, `Code`, `Meta`, примеры `InvalidWBCode`, `SGTINIsNotFilled`).
- Orders DBS: актуализированы batch-методы метаданных в `/api/marketplace/v3/dbs/orders/meta/*` (info/delete/sgtin/uin/imei/gtin/customs-declaration) — унифицированы схемы запросов/ответов (для `meta/info` используется `api.OrdersRequestV2` → `api.OrdersMetaResponse`, для set-методов — `api.*SetRequest` → `api.StatusSetResponses`), и обновлены лимиты: для получения/удаления метаданных — 150 req/min (интервал 400 ms, burst 20), для закрепления `sgtin` явно добавлены типы лимитов (персональный/сервисный/базовый).

### Changed (2026.04.25)
- Orders FBS: Терминология кроссбордера заменена на «трансграничные поставки» (в т.ч. для статуса `cancel_carrier`/`canceled_by_carrier`, методов стикеров и истории статусов, а также ограничения «только для Турции»).
- Orders FBS: Обновлены описания поля `crossBorderType` в схемах — `0` теперь «внутренняя поставка», `1` — «трансграничная поставка» (enum без изменений).
- Orders FBS: Уточнено правило добавления в пустую поставку — можно добавлять сборочные задания «трансграничных или внутренних поставок»; тип поставки определяется первым добавленным заказом по `crossBorderType`.
- Orders DBS: Изменена логика отмены — метод отмены переводит в `cancel` только из статусов `new` и `confirm`; отмена из `deliver` больше не допускается (явно указано).
- Promotion: Обновлено описание лимитов запросов — вместо единого лимита добавлены типы лимитов `Персональный` и `Сервисный` (с прежними значениями) и введён `Базовый` лимит (почасовые ограничения) для множества методов (кампании/создание/управление/финансы/статистика/рекомендованные ставки и др.).

### Changed (2026.04.23)
- Products: в примерах ошибок заменён шаблонный домен `openapi.{{ .baseDomain }}` на фиксированный `openapi.wildberries.ru` (поле `detail`)
- Products: для массива `chrtIds` добавлено ограничение `maxItems: 1000`
- Promotion: в примере ответа заменён шаблонный домен `www.{{ .baseDomain }}` на `www.wildberries.ru` (поле `url`)
- Reports: в примере ответа заменён шаблонный домен `static-basket-03.{{ .baseDomain }}` на `static-basket-03.wildberries.ru` (элементы `photoUrls`)
- Orders DBW: правка документации/форматирования описания поля `contacts` (без изменения схемы)

### Changed (2026.04.22)
- Products: в ответах методов с характеристиками добавлено поле `hasFilter: boolean` (признак ключевой/фильтруемой характеристики для покупателей)
- Products / Цены и скидки: обновлено описание лимитов — вместо единого лимита добавлены типы лимитов (Персональный/Сервисный: 10 запросов за 6 сек, Базовый: 4 запроса за 1 ч); применено ко всем методам категории, включая «Получить товары в карантине»
- Orders DBS: для устаревших методов добавлено описание лимитов запросов для «сборочных заданий DBS» (Персональный/Сервисный: 100/мин, Базовый: 50/ч; запрос с HTTP 409 считается за 10)
- Orders DBS: для устаревших методов добавлено описание лимитов запросов для «закрепления метаданных DBS» (Персональный/Сервисный: 300/мин или 1000/мин в зависимости от метода, Базовый: 10/ч; запрос с HTTP 409 считается за 10)
- Самовывоз (In-store pickup): для устаревших методов добавлено описание лимитов запросов для «сборочных заданий Самовывоз» (Персональный/Сервисный: 100/мин; Базовый: 10/ч или 50/ч в зависимости от метода; запрос с HTTP 409 считается за 10)
- Orders FBW: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный сохраняют прежние значения; добавлен Базовый: 2 запроса/ч для большинства методов)
- Promotion / Календарь акций: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный: 10 запросов за 6 сек; Базовый: 1 запрос/ч)
- Communications / Вопросы и отзывы: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный: 3 запроса/сек; Базовый: 5 запросов/ч)
- Communications / Чат с покупателями: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный: 10 запросов/10 сек; Базовый: 1 запрос/ч)
- Tariffs: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный сохраняют прежние значения; добавлен Базовый: 5 запросов/ч или 1 запрос/ч в зависимости от метода)
- Analytics: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный: 3 запроса/мин; Базовый: 2 запроса/ч или 1 запрос/ч в зависимости от метода)
- Reports: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный сохраняют прежние значения; добавлены/уточнены Базовые лимиты: 4 запроса/ч, 2 запроса/ч или 1 запрос/ч; для одного метода Базовый: 1 запрос/3 ч)
- Finances / Финансовые отчёты: для устаревшего метода обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный: 1 запрос/мин с всплеском 10; Базовый: 2 запроса/24 ч)

### Changed (2026.04.21)
- Введение: обновлено описание лимитов запросов — вместо одной строки добавлена типизация лимитов (Персональный/Сервисный/Базовый); для базового лимита добавлены новые окна 1 ч (1 запрос/1 ч, всплеск 1) и 24 ч (1 запрос/24 ч, всплеск 1) для соответствующих методов.
- Товары: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный/Базовый); для базового лимита введено ограничение 1 запрос/час (всплеск 1) для методов раздела «Категории, предметы и характеристики».
- Продвижение: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный/Базовый); для базового лимита введены ограничения 5 запросов/час (интервал 12 мин, всплеск 1) для методов управления кампаниями и 1 запрос/час для части методов (в т.ч. финансовых/прочих в этом файле).
- Коммуникации: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный/Базовый); для базового лимита введено ограничение 10 запросов/час (интервал 6 мин, всплеск 1) для соответствующего метода.
- Аналитика: уточнено требование к генерации отчётов — каждый новый отчёт должен иметь уникальный `ID` (предупреждение о возможных ошибках при повторном использовании).
- Аналитика: изменены ограничения по `limit` для топа поисковых запросов — максимум 100 теперь указан для тарифов «Джема» **Продвинутый** и **Премиальный** (вместо только «Продвинутый»); аналогичное уточнение в описании массива поисковых запросов в схемах.
- Аналитика: уточнено описание метода «Заказы и позиции по поисковым запросам товара» — данные сгруппированы по дням, максимальный период 7 дней; добавлено ограничение: отчёт можно получить максимум за последние 365 дней.
- Отчёты: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный/Базовый); для базового лимита введены новые ограничения 6 ч (1 запрос/6 ч), 1 ч (1 запрос/1 ч) для ряда методов.
- Финансы: обновлены лимиты запросов — добавлены типы лимитов (Персональный/Сервисный/Базовый); для базового лимита введено ограничение 1 запрос/24 ч (всплеск 1) для методов баланса/справочников/операций, где ранее были минутные/секундные окна.

### Changed (2026.04.18)
- Продукты (карточки товаров): обновлено описание лимитов запросов — вместо одной строки добавлены типы лимитов (Персональный/Сервисный: 3 запроса/мин, интервал 20 сек, всплеск 5; добавлен Базовый: 2 запроса/ч, интервал 30 мин, всплеск 1).
- Продукты (карточки товаров): обновлено описание лимитов запросов для второго метода — Персональный/Сервисный: 10 запросов/мин, интервал 6 сек, всплеск 5; добавлен Базовый: 1 запрос/2 ч, интервал 2 ч, всплеск 1.

- Заказы FBS: уточнены условия передачи поставки в доставку — теперь требуется, чтобы обязательная маркировка была указана для всех сборочных заданий и вся маркировка прошла валидацию; добавлено примечание про обязательный УИН и необходимость заранее загрузить спецификацию с договором (обработка статусов УИН в ГИИС ДМДК ~30 минут).
- Заказы FBS (метаданные/маркировка): нормализованы значения типа маркировки в описаниях статусов (IMEI/UIN/SGTIN/GTIN/Expiration/Customs declaration → `imei`/`uin`/`sgtin`/`gtin`/`expiration`/`customsDeclaration`; также `сustomsDeclaration` исправлено на `customsDeclaration` в одном месте).
- Заказы FBS (метаданные/маркировка): расширено описание ошибки `uinNotFound` — ссылка на ГИИС ДМДК и рекомендации (проверка УИН в спецификации, перезагрузка через удаление/добавление, корректность/статус «в обороте»); уточнено написание «Честном знаке» в `sgtinNotFound`.

- Заказы DBW: обновлено описание лимитов запросов для методов управления сборочными заданиями — добавлены типы лимитов (Персональный/Сервисный: 300 запросов/мин, интервал 200 мс, всплеск 20; добавлен Базовый: 10 запросов/ч, интервал 6 мин, всплеск 1).

- Заказы DBS: обновлено описание лимитов запросов для методов закрепления метаданных — добавлены типы лимитов (Персональный/Сервисный: 500 запросов/мин, интервал 120 мс, всплеск 20; добавлен Базовый: 10 запросов/ч, интервал 6 мин, всплеск 1).

- Самовывоз (in-store pickup): обновлено описание лимитов запросов для методов закрепления метаданных — добавлены типы лимитов (Персональный/Сервисный: 300 запросов/мин, интервал 200 мс, всплеск 20; добавлен Базовый: 10 запросов/ч, интервал 6 мин, всплеск 1).
- Самовывоз (in-store pickup): обновлено описание лимитов запросов для второго метода закрепления метаданных — добавлены типы лимитов (Персональный/Сервисный: 1000 запросов/мин, интервал 60 мс, всплеск 20; добавлен Базовый: 10 запросов/ч, интервал 6 мин, всплеск 1).

- Заказы FBW: обновлено описание лимитов запросов для 2 методов — добавлены типы лимитов (Персональный/Сервисный: 6 запросов/мин, интервал 10 сек, всплеск 6/10; добавлен Базовый: 1 запрос/12 ч, интервал 12 ч, всплеск 1).

- Продвижение (кампании/медиа/статистика): во всех затронутых методах обновлено описание лимитов запросов — добавлены типы лимитов (Персональный/Сервисный сохраняют прежние значения), добавлен Базовый с ограничениями 1–5 запросов/ч (в зависимости от метода; для части методов 2 запроса/ч с интервалом 30 мин, для медиа/статистики — 1 запрос/ч, для одного медиа-метода — 5 запросов/ч с интервалом 12 мин).

- Коммуникации: обновлено описание лимитов запросов для 2 методов — добавлены типы лимитов (Персональный/Сервисный: 20 запросов/мин, интервал 3 сек, всплеск 10; добавлен Базовый: 1 запрос/ч, интервал 1 ч, всплеск 1).

- Тарифы: обновлено описание лимитов запросов для методов тарифов (короба, монопаллеты, возврат) — добавлены типы лимитов (Персональный/Сервисный: 60 запросов/мин, интервал 1 сек, всплеск 5; добавлен Базовый: 1 запрос/ч, интервал 1 ч, всплеск 1).

- Аналитика: обновлено описание лимитов запросов для множества методов — добавлены типы лимитов (Персональный/Сервисный: 3 запроса/мин, интервал 20 сек, всплеск 3), добавлен Базовый (обычно 1 запрос/ч; для части методов 2 запроса/ч с интервалом 30 мин).

- Отчёты: обновлено описание лимитов запросов — добавлены типы лимитов (Персональный/Сервисный: 10 запросов/5 ч, интервал 30 мин, всплеск 10; добавлен Базовый: 2 запроса/24 ч, интервал 12 ч, всплеск 1).
- Отчёты: обновлено описание лимитов запросов для второго метода — добавлены типы лимитов (Персональный/Сервисный: 1 запрос/мин; добавлен Базовый: 4 запроса/ч, интервал 15 мин, всплеск 1).

### Changed (2026.04.17)
- Общие: в примере `inviteUrl` заменён шаблонный домен `seller.{{ .baseDomain }}` на фиксированный `seller.wildberries.ru`
- Общие / Products / Orders FBS / Orders DBW / Orders DBS / In-store pickup / Orders FBW / Promotion / Communications / Tariffs / Analytics / Reports / Finances: обновлено описание и пример для ошибки `402 Payment required` — теперь указано, что ошибка возвращается только сервисам из «Каталога решений для бизнеса», и изменён текст `detail` + ссылка на пополнение баланса на `https://dev.wildberries.ru/company`
- Orders DBW: в описании лимитов для DBW уточнены формулировки («методы DBW», «управление сборочными заданиями»)
- Orders DBW: удалено примечание о тарификации ответа `409` как 10 запросов в блоке лимитов для методов сборочных заданий
- Orders DBW: переименован блок лимитов для метаданных с «закрепления метаданных модели DBW» на «закрепления метаданных DBW» (без изменения численных лимитов)
- In-store pickup: для устаревших методов закрепления метаданных добавлены блоки rate limit (в т.ч. правило: ответ `409` считается как 10 запросов); указаны лимиты 300/мин (200 мс, всплеск 20) и 1000/мин (60 мс, всплеск 20) соответственно

### Changed (2026.04.16)
- Orders FBS: уточнено описание статуса `ready_for_pickup` — теперь «заказ прибыл на ПВЗ» (ранее «сборочное задание прибыло на ПВЗ»).
- Orders DBS: уточнено описание статуса `ready_for_pickup` — теперь «заказ прибыл на ПВЗ» (ранее «сборочное задание прибыло на ПВЗ»).
- Самовывоз (Click&Collect): в методе получения статусов сборочных заданий уточнено описание `wbStatus=ready_for_pickup` — теперь «заказ готов к выдаче» (ранее «сборочное задание готово к выдаче»).

- Finances / Финансовые отчёты: добавлен POST `https://finance-api.wildberries.ru/api/finance/v1/sales-reports/list` — список отчётов реализации за период (доступно с 01.01.2025), поддержка токенов `personal`/`service`, лимит 1 запрос/мин.
- Finances / Финансовые отчёты: добавлен POST `https://finance-api.wildberries.ru/api/finance/v1/sales-reports/detailed/{reportId}` — детализация отчёта реализации по `reportId` (BigInt/int64), токены `personal`/`service`, лимит 1 запрос/мин; пагинация через `rrdId`, выбор полей через `fields`.
- Finances / Финансовые отчёты: добавлен POST `https://finance-api.wildberries.ru/api/finance/v1/sales-reports/detailed` — детализация отчётов реализации за период (доступно с 29.01.2024), лимит 1 запрос/мин; параметры `dateFrom/dateTo`, `period (daily|weekly)`, `rrdId`, `limit`, `fields`.
- Finances / Финансовые отчёты: добавлены отчёты по эквайрингу:
  - POST `/api/finance/v1/acquiring/list` — список отчётов об издержках на приём платежей, токены `personal`/`service`, лимит 1 запрос/мин.
  - POST `/api/finance/v1/acquiring/detailed/{reportId}` — детализация по ID отчёта, токены `personal`/`service`, лимит 1 запрос/мин; `rrdId/limit/fields`.
  - POST `/api/finance/v1/acquiring/detailed` — детализация за период, токены `personal`/`service`, лимит 1 запрос/мин; `dateFrom/dateTo`, `rrdId/limit/fields`.
- Finances / Deprecations: GET `https://statistics-api.wildberries.ru/api/v5/supplier/reportDetailByPeriod` помечен как `deprecated` и будет удалён 15 июля; для ошибок `400` теперь используется общий ответ `response400FinancialReports`.
- Finances / Ошибки: унифицирован формат `400` для фин. отчётов — `Content-Type: application/problem+json`, поле `request_id` переименовано в `requestId`, обновлены примеры и `origin` (`open-api-finreports`).
- Finances / Схемы: обновлены описания полей эквайринга (`acquiring_fee`, `acquiring_percent`, `payment_processing`) на формулировки «компенсация платёжных услуг/комиссия за интеграцию платёжных сервисов».
- Finances / Схемы: изменена семантика `reportType` — удалено значение `4`, обновлены описания типов (1 — основной, 2 — по выкупам, 3 — по выкупам для Грузии).

### Changed (2026.04.15)
- Products: обновлены ссылки в описаниях/документации (инструкция «Работа с товарами» и якоря про объединение/разъединение карточек по `imtID`), без изменений эндпоинтов, схем, полей и лимитов
- Orders FBS: обновлена ссылка на инструкцию (перенос с `news/127` в knowledge-base), без изменений API
- Orders DBW: обновлена ссылка на инструкцию (перенос с `news/241` в knowledge-base), без изменений API
- Communications (Общение с покупателями): обновлена ссылка на инструкцию (перенос с `news/278` в knowledge-base) и ссылки в описаниях полей/параметров `imtId` и логики закрепления отзывов для объединённых карточек, без изменений эндпоинтов, схем, полей и лимитов

### Changed (2026.04.13)
- Общие: в примере ответа для инвайта изменён `inviteUrl` на шаблонный домен `https://seller.{{ .baseDomain }}/...` вместо `https://seller.wildberries.ru/...`; в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Товары (Products): в примерах ошибок обновлён `detail` со ссылкой на документацию на `https://openapi.{{ .baseDomain }}/content/api/ru/` вместо `https://openapi.wildberries.ru/...`; в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Заказы FBS: в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Заказы DBW: в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Заказы DBS: в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Самовывоз (In-store pickup): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Заказы FBW: в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Продвижение (Promotion): в примере объекта акции/рекламы обновлено поле `url` на `https://www.{{ .baseDomain }}/promotions/...` вместо `https://www.wildberries.ru/...`; в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Коммуникации (Communications): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Тарифы (Tariffs): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Аналитика (Analytics): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`
- Отчёты (Reports): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`; в примере данных отчёта обновлены `photoUrls` на `https://static-basket-03.{{ .baseDomain }}/...` вместо `https://static-basket-03.wildberries.ru/...`
- Финансы (Finances): в примере ошибки 402 обновлён URL пополнения баланса на `https://dev.{{ .baseDomain }}/company`

### Changed (2026.04.10)
- Products: добавлено поле `kizMarked` (boolean, default `false`, non-nullable) — подтверждение продавца, что обязательный код маркировки «Честный знак» нанесён на товар; добавлено в модели/примеры карточек и вариантов (в т.ч. в запросах на создание/обновление), при этом обязательность маркировки определяется по `needKiz` (если `needKiz=true` и `kizMarked=false`, карточка не пройдёт модерацию).
- Products: уточнено описание поля `needKiz` (форматирование/перечень значений без изменения типа: boolean).

### Changed (2026.04.09)
- Orders FBS: поля `partA` и `partB` в ответе со стикерами изменены с `integer` на `string` (примеры теперь строковые), уточнены описания («…для печати подписи»).
- Orders FBS: в ответ со стикерами добавлены поля `partA`, `partB`, `barcode` (закодированное значение стикера) и обновлён пример ответа (в т.ч. для статуса `awaitingTrackNumber` добавлены пустые значения).
- Orders DBW: обновлены описания полей `partA`/`partB` («…для печати подписи»), изменён пример значения `partB` с `'9753'` на `'97523'`.

### Changed (2026.04.08)
- Finances: в схему ответа добавлены поля `article_substitution` (ID подменного артикула), `sale_price_affiliated_discount_prc` (скидка по подменному артикулу, %), `agency_vat` (удержание агентского НДС, %; только для продавцов из Кыргызстана; возвращается при наличии значения), `sale_price_wholesale_discount_prc` (оптовая скидка для бизнеса, %)

### Changed (2026.04.07)
- Products: в ответе для пакетов ошибок (PublicErrorsOutput) добавлено поле `updatedAt` (string, date-time) — дата/время создания или редактирования пакета; обновлены примеры (в т.ч. `cursor.updatedAt` и `subjects[].updatedAt`).
- Products: для операций изменения цен/скидок добавлен новый ответ `409 Conflict` — ошибка конвертации/смены валюты (`ResponseError`, пример `Result409`: “You can't change prices and discounts while switching to another currency”).

### Changed (2026.04.03)
- Информация о продавце: добавлен GET `/api/common/v1/rating` (feedbacks-api) — получение рейтинга продавца и количества отзывов; доступ только по сервисному токену категории «Вопросы и отзывы»; лимит 1 запрос/мин (всплеск 1)
- Информация о продавце: добавлен GET `/api/common/v1/subscriptions` (common-api) — информация о подписке «Джем» (state/activationSource/level/since/till), при отсутствии подписки возможен пустой ответ `200`; доступ по сервисному токену; лимит 1 запрос/мин (всплеск 10)
- Информация о продавце: обновлено описание/summary метода получения информации о продавце — теперь явно указано, что можно использовать токен любой категории (убрано ограничение про «Тестовый контур»)

- Orders FBS: добавлен статус `cancel_carrier` (отменено перевозчиком) и `wbStatus` `canceled_by_carrier` — только для кроссбордера
- Orders FBS: ужесточены условия для PATCH `/api/v3/supplies/{supplyId}/deliver` — в поставке не должно быть сборочных заданий с отсутствующей обязательной маркировкой или с маркировкой, не прошедшей валидацию
- Orders FBS: для PATCH `/api/v3/supplies/{supplyId}/deliver` изменён формат ошибки `409` — вместо `Error` используется `409SupplyDeliverError`; заменён пример `UinIsNotFilled` на `MetaValidationFail` с деталями по заказам/метаданным
- Orders FBS: добавлена схема `MetaDetails` и поле `metaDetails` (массив) в ответах по метаданным сборочных заданий; поле `meta` помечено как `deprecated`, схема `Meta` помечена как устаревшая и будет отключена 30 апреля

- Продвижение: методы статистики поисковых кластеров теперь поддерживают кампании с моделями оплаты `cpm` и `cpc` (ранее только `cpm`)
- Продвижение: в моделях статистики поисковых кластеров поля `views`, `ctr`, `cpm` сделаны `nullable`; для кампаний `cpc` эти значения возвращаются `null` (обновлены описания)

### Changed (2026.03.27)
- General: в перечисление прав доступа (components.schemas.*.permissions[].code) добавлены новые коды `oldAnalyticsReports` (Отчёты) и `marketplace` (Свой склад); они также появились в примерах ответов для списков пользователей/ролей с `disabled: false`.

### Changed (2026.03.25)
- Orders FBS: в ответе метода получения PDF-стикеров сборочных заданий кроссбордера добавлено поле `status` (enum: `awaitingTrackNumber`, `ready`) — статус генерации стикера; обновлено описание с рекомендацией повторять запрос до `ready`.
- Orders FBS: изменена схема элемента `stickers`: поле `file` (base64 PDF) перемещено ниже (после `parcelId`), добавлен пример ответа, где при `awaitingTrackNumber` поля `parcelId`/`file` могут быть пустыми.

### Changed (2026.03.24)
- Аналитика / История остатков: добавлен новый read-only endpoint `POST /api/analytics/v1/stocks-report/wb-warehouses` (токены: personal, service) для получения текущих остатков по складам WB; обновление данных раз в 30 минут; лимит 3 запроса/мин (интервал 20 сек, всплеск 1 запрос).
- Аналитика / История остатков: добавлены схемы `InventoryRequest` (фильтры `nmIds` до 1000, опционально `chrtIds`, пагинация `limit` до 250000 и `offset`) и `InventoryWbResponse` (поля по размеру и складу: `nmId`, `chrtId`, `warehouseId`, `warehouseName`, `regionName`, `quantity`, `inWayToClient`, `inWayFromClient`).
- Отчёты / Склады: метод «Склады» помечен как `deprecated: true`; в описании указано, что будет удалён 23 июня (ссылка на release notes).

### Changed (2026.03.21)
- Общие: в ответе с данными продавца добавлено поле `tin` (string) — ИНН
- Товары (Контент / Карточки товаров): добавлены новые методы `POST /content/v2/cards/delete/trash` (перенос карточек в корзину) и `POST /content/v2/cards/recover` (восстановление карточек из корзины)
- Товары (Контент / Карточки товаров): поле `updatedAt` в выдаче списка карточек помечено как `nullable: true` (может быть `null`)
- Товары (Контент): обновлено описание лимитов для части методов карточек — убран список «исключений» из общего лимита (теперь формулировка «лимит на один аккаунт продавца» без перечисления исключений)
- Товары (Контент / Медиафайлы): в описании лимитов для загрузки медиа добавлены в список исключений новые методы корзины (`/content/v2/cards/delete/trash`, `/content/v2/cards/recover`)
- Продвижение: метод «Изменение ставок в кампаниях» расширен — теперь явно поддерживает кампании с моделью оплаты `cpc` (за клики) помимо единой/ручной ставки
- Продвижение: метод «Установка и удаление минус-фраз» — изменено описание применимости: теперь для кампаний с единой и ручной ставкой (вместо ограничения на ручную ставку и `cpm`)
- Коммуникации: в примерах `photoLinks` изменены расширения ссылок изображений с `.jpg` на `.webp`
- Коммуникации: удалено поле `clientID` (ранее `deprecated`) из схем/примеров сообщений чата с покупателем
- Коммуникации: удалено поле `statusID` (ранее `deprecated`) из схемы товара в коммуникациях
- Тарифы: уточнены описания — тарифы для коробов совпадают с тарифами для «Суперсейфа», для монопаллет — с тарифами для «Поштучных паллет» (лимиты без изменений: 60/мин)

### Changed (2026.03.19)
- Products: добавлены примеры ошибок 400 для операций с объединёнными карточками — `MissingRequiredCharacteristics` (не заполнены обязательные характеристики) и `NonUniqueCharacteristicsInOneGroup*` (неуникальные характеристики в группе) для методов создания/добавления характеристик
- Orders FBS: переименовано поле опций заказа `isB2b` → `isB2B` (breaking change в схемах)
- Orders DBW: добавлен новый endpoint `POST /api/marketplace/v3/dbw/orders/client` для получения информации о покупателе по ID сборочных заданий; введены схемы ответа `ClientInfoResp`/`ClientInfo` (поля: `replacementPhone`, `phone`, `phoneCode`, `additionalPhones`, `additionalPhoneCodes`, `firstName`, `fullName`, `orderId`); уточнено описание поля ошибки `Error.data`
- Orders DBS: в описаниях лимитов удалено правило «ответ 409 считается как 10 запросов»; расширена модель ошибки — `detail` дополнено значением `ImeiIsNotFilled`, описание `code` уточнено (404/409)
- Orders FBW: добавлено поле `isBoxOnPallet` (boolean) для поставок типа «Поштучная палета», возвращается только при `boxTypeID=2`; расширены/уточнены описания `boxTypeID` и опций доступных типов поставки по складам (добавлен флаг `isBoxOnPallet`)
- Promotion (Маркетинг/Реклама): добавлен endpoint `GET /api/advert/v0/bids/recommendations` (только для кампаний `cpm`) для получения рекомендуемых ставок по карточке (`base`) и поисковым кластерам (`normQueries`); лимит 5 запросов/мин; добавлены схемы `V0BidsRecommendationsResponse` и связанные; добавлены примеры ошибок 400 `IncorrectTypeAdv`, `IncorrectUsingMethods`; в ответах `V0GetNormQueryMinusResponseItem` и `V0GetNormQueryMinusResponse` сняты требования `required` (поля `advert_id`, `nm_id`, `items` больше не обязательны)
- Communications: в модели чата уточнено поле `addTime` (Unix Timestamp в мс, «дата и время создания чата») и добавлено новое поле `sign` (подпись чата)
- Reports: удалён (ранее deprecated) endpoint `GET /api/v1/supplier/incomes` «Поставки» и схема `IncomesItem`; переименован раздел/теги «Платная приёмка» → «Операции при приёмке» (эндпоинты `/api/v1/acceptance_report*` без изменения путей, обновлены ссылки/описания)

### Changed (2026.03.11)
- Orders FBS: уточнены правила добавления коробов в поставку — только в открытую; лимит по количеству коробов: не больше количества товаров в поставке + 1.
- Orders DBW: метод получения стикеров сборочных заданий — расширены допустимые статусы заказов для получения стикеров: `confirm` (на сборке) и `complete` (в доставке) вместо только `confirm`; ограничение «максимум 100 стикеров за запрос» сохранено и вынесено в описание; формулировки по форматам стикеров уточнены («доступные форматы»).

### Changed (2026.03.06)
- Общие: уточнено описание поля `detail` в ошибке (Payment Required) — теперь явно указывает на недостаток средств на балансе сервиса из Каталога бизнес‑решений; правки описания query-параметра `fromDate` (без изменения контракта)
- Товары: в ответах/моделях остатков изменена семантика массива — теперь «массив ID размеров (chrtId) и их остатков» вместо «баркодов и остатков»; удалены deprecated-поля/параметры, связанные с баркодами: `sku` (в элементах массива) и `skus` (массив баркодов) — ранее помечались как отключаемые 9 февраля; в компонентной модели добавлено поле `chrtId` (ID размера товара) рядом с `sku` и `amount`; уточнено описание `detail` для Payment Required
- Заказы FBS: уточнено описание `detail` для ошибки Payment Required (недостаточно средств на балансе сервиса)
- Заказы DBW: в ответе со стикером поле `file` больше не имеет `format: byte` (остается `string` с base64); пример `phone` приведён к строке (в кавычках); уточнено описание `detail` для Payment Required
- Заказы DBS: в ответе со стикером поле `file` больше не имеет `format: byte` (остается `string` с base64); изменён пример ошибки `SGTINIsNotFilled` — `code` теперь строковый (`SGTINIsNotFilled`), `message` пустая строка (вместо `code: 409`, `message: SGTINIsNotFilled`); уточнено описание `detail` для Payment Required
- Заказы FBW: удалена модель `models.AcceptanceCoefficient` и связанные примеры/ответы (`ResponseCoefficients`, `Response400CoefficientsNew`) — из спецификации исключено описание структуры коэффициентов приёмки; уточнено описание `detail` для Payment Required
- Продвижение: для query-параметра `status` убран фиксированный `enum` (остался `string`, пример `-1,4,8`); параметр `promotionIDs` изменён с `string` на `array<integer>`; уточнено описание `detail` для Payment Required
- Коммуникации: уточнено описание `detail` для ошибки Payment Required
- Тарифы: уточнено описание `detail` для ошибки Payment Required
- Аналитика: уточнено описание `detail` для ошибки Payment Required
- Отчёты: правки описаний query-параметров (перенос `description` на уровень параметра) без изменения контракта; уточнено описание `detail` для Payment Required
- Финансы: правки описаний query-параметров (перенос `description` на уровень параметра) без изменения контракта; уточнено описание `detail` для Payment Required
- WBD: поле `path` (список `id`) — заменено `x-nullable: true` на стандартное `nullable: true` (контракт по nullable сохранён)

### Changed (2026.03.05)
- Управление пользователями продавца: для методов `/api/v1/invite` (POST), `/api/v1/users` (GET), `/api/v1/users` (PUT), `/api/v1/users` (DELETE) явно задан тип токена `x-token-types: [personal]` и обновлено описание авторизации (методы доступны только по персональному токену)
- Общие изменения: добавлен новый тип ошибки `402 Payment Required` (components/responses/402, `application/problem+json` с полями `title`, `detail`); `402` добавлен в ответы ряда методов (в т.ч. в 01-general.yaml)
- Products: для множества методов добавлен ответ `402 Payment Required` (ссылка на `#/components/responses/402`), добавлено описание/схема ошибки `402` в components
- Orders FBS: для всех основных методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Orders DBW: для всех основных методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Orders DBS: добавлен ответ `402 Payment Required` для методов; для метода получения стикеров для сборочных заданий с доставкой в ПВЗ добавлен `x-token-types: [personal, service]` и обновлён блок описания авторизации (без изменения доступных типов токенов)
- In-store pickup: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Orders FBW: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Promotion: для методов календаря промо добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Communications: для методов добавлен ответ `402 Payment Required`; для `/api/v1/seller/download/{id}` дополнительно явно добавлены ответы `401/402/429` (ранее отсутствовали в описании); добавлено описание/схема ошибки `402` в components
- Tariffs: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Analytics: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components; обновлены примеры данных в одном из CSV-ответов (изменены значения в строках примера)
- Reports: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components
- Finances: для методов добавлен ответ `402 Payment Required`, добавлено описание/схема ошибки `402` в components

### Changed (2026.03.03)
- Orders FBS: в схему поставки добавлено поле `isB2b: boolean|null` — признак B2B-продажи (`true/false/null`, где `null` означает отсутствие признака, т.к. сборочные задания не добавлены к поставке).
- Orders DBS: изменён формат ответа для метода обновления статуса/данных (ранее `$ref api.StatusSetResponses`) — теперь явно описан объект с `requestId` и массивом `results[]` (элементы: `orderId`, `isError`, `errors[] {code, detail}`).
- Orders DBS: добавлен новый тип ошибки `SGTINIsNotFilled` (HTTP 409) и пример ответа; ошибка возвращается, если обязательный код маркировки SGTIN не указан.
- Orders DBS: обновлена документация метода закрепления кодов маркировки — уточнено, что статус должен быть `confirm` («на сборке»).
- Orders DBS: унифицированы значения `errors.detail` — вместо `not found/status conflict` теперь `NotFound/StatusMismatch` (обновлены описание и пример).
- Orders DBS: уточнено описание поля `orderId` в результатах обновления — «с успешно обновлёнными данными» вместо «метаданными».

### Changed (2026.02.27)
- Communications / Возвраты покупателями: в ответе по заявкам добавлены поля `origin_id_info` (nullable, результат сверки IMEI для возврата через ПВЗ WB; применимо к Apple/«Смартфоны» subjectId=515 при цене от 40000 с учётом скидки) и `delivery_dt` (дата/время получения заказа покупателем)
- Reports: для ряда отчётных методов добавлен ответ `204 No Content` с описанием «Нет данных» (когда по запросу отсутствуют данные)

### Changed (2026.02.22)
- Orders DBS: для метода получения стикеров сборочных заданий с доставкой в ПВЗ добавлено явное требование авторизации — использовать персональный и сервисный токены категории «Маркетплейс» (обновлено описание, без изменений в контракте/параметрах).

### Changed (2026.02.20)
- Products: ужесточены лимиты запросов для двух методов раздела — с 100 запросов/мин (интервал 600 мс) до 3 запросов/мин (интервал 20 сек), всплеск без изменений (5 запросов)
- Orders DBS: добавлен новый endpoint `POST /api/marketplace/v3/dbs/orders/stickers` для получения PDF-стикеров (только `type=pdf`, `width=58`, `height=40`; до 100 `orderId` в запросе) для сборочных заданий с доставкой в ПВЗ в статусах `confirm` и `deliver`; ответ содержит `stickers[]` с `orderId`, `partA`, `partB`, `barcode`, `file` (base64)
- Orders DBS: расширен enum `deliveryType` — добавлено значение `dbsPickupPoint` (доставка силами продавца в ПВЗ)
- Orders DBS: уточнено поле `address` в моделях заказов — при доставке в ПВЗ возвращается адрес ПВЗ
- Orders DBS: добавлены поля, специфичные для ПВЗ: `wbStickerId` (ID стикера, только для заказов в ПВЗ) и `scanPrice` (цена приёмки в ПВЗ, в копейках, nullable; только для заказов в ПВЗ)
- Analytics: в CSV-аналитике добавлен новый тип отчёта `STOCK_HISTORY_DAILY_CSV` (схема запроса `InventoryHistoryReportReq`, пример ответа `InventoryHistoryReportRes`) для отчёта по истории остатков по дням
- Analytics: переименована/уточнена модель запроса для `STOCK_HISTORY_REPORT_CSV`: `StocksReportReq` → `InventoryMetricsReportReq`, описание изменено с «истории остатков» на «статистике остатков»; обновлены соответствующие примеры ответа (`StocksReportRes` → `InventoryMetricsReportRes`)
- Analytics: заменён компонент периода `PeriodSt` → `PeriodInv` во всех связанных схемах фильтров остатков
- Analytics: обновлены тексты документации/ограничений: отчёты за период до года привязаны к типам `DETAIL_HISTORY_REPORT` и `GROUPED_HISTORY_REPORT` и доступны только по подписке «Джем»; отчёты по остаткам без подписки — типы `STOCK_HISTORY_REPORT_CSV` и `STOCK_HISTORY_DAILY_CSV`
- Analytics: параметр `skipDeletedNm` переописан как «Скрыть удалённые товары» (вместо «карточки товаров»/«nmID»); уточнены описания `stockType` (приведение к нижнему регистру в тексте) и пример сообщения о старте генерации отчёта (было `Created`, стало «Началось формирование файла/отчета»)

### Changed (2026.02.19)
- Products: в ответах ошибок для метода управления остатками/складом удалены примеры `SubjectDBSRestriction` и `SubjectFBSRestriction`; добавлены новые примеры ошибок `ProductPropertyConflict` (оптовый товар доступен только по схеме DBS) и `DeliveryTypeRestriction` (категория недоступна для выбранного типа доставки, возвращает `data` со `sku/chrtId/amount`).
- Orders FBW (Поставки): удалён (ранее `deprecated`) endpoint `GET /api/v1/acceptance/coefficients` на домене `supplies-api.wildberries.ru` (коэффициенты приёмки; в описании был указан перенос в Tariffs API).

### Changed (2026.02.18)
- Сборочные задания Самовывоз: добавлены batch-эндпоинты смены статуса (POST) с телом `api.OrdersRequestV2(ordersIds[])` и ответом `api.StatusSetResponses`: `/api/marketplace/v3/click-collect/orders/status/confirm` (new→confirm), `/status/prepare` (confirm→prepare), `/status/receive` (prepare→receive), `/status/reject` (prepare→reject), `/status/cancel` (new|confirm|prepare→cancel); лимит для этих методов изменён на 1 запрос/сек (burst 10), при 409 запрос считается за 10
- Сборочные задания Самовывоз: добавлен новый метод получения статусов по списку ID — `POST /api/marketplace/v3/click-collect/orders/status/info` (request `api.OrdersRequestV2`, response `api.OrderStatusesV2`); лимит 1 запрос/сек (burst 10), 409=10 запросов
- Сборочные задания Самовывоз: помечены как устаревшие и запланированы к удалению 19 мая старые single-order методы (PATCH): `/api/v3/click-collect/orders/{orderId}/confirm`, `/prepare`, `/receive`, `/reject`, а также `POST /api/v3/click-collect/orders/status`
- Метаданные Самовывоз: добавлены batch-эндпоинты (POST) — `/api/marketplace/v3/click-collect/orders/meta/info` (получение метаданных, response `api.OrdersMetaResponse`) и `/meta/delete` (удаление метаданных по `key` для списка `ordersIds`, request `api.OrdersMetaDeleteRequest`, response `api.OrdersResponses`); общий лимит для получения/удаления метаданных: 150 запросов/мин (интервал 400 мс, burst 20), 409=10 запросов
- Метаданные Самовывоз: добавлены batch-эндпоинты закрепления метаданных (POST) — `/meta/sgtin` (`api.OrdersSGTINsSetRequest`), `/meta/uin` (`api.OrdersUINSetRequest`), `/meta/imei` (`api.OrdersIMEISetRequest`), `/meta/gtin` (`api.OrdersGTINSetRequest`), ответы `api.MetaSetResponses`; лимит для закрепления метаданных: 20 запросов/мин (интервал 3 сек, burst 500), 409=10 запросов
- Метаданные Самовывоз: помечены как устаревшие и запланированы к удалению 19 мая старые single-order методы: `GET /api/v3/click-collect/orders/{orderId}/meta`, `DELETE /api/v3/click-collect/orders/{orderId}/meta`, `PATCH /api/v3/click-collect/orders/{orderId}/meta/sgtins`, `/meta/uin`, `/meta/imei`, `/meta/gtin`
- Схемы/контракты: добавлены новые модели для batch-операций и ошибок (`api.OrdersRequestV2`, `api.StatusSetResponses`, `api.OrderStatusesV2`, `api.OrdersMetaResponse`, `api.OrdersMetaDeleteRequest`, `api.MetaSetResponses`, `api.BatchError*`, `api.*ErrorResponse`) и новые ответы `IncorrectRequest` и `AccessDeniedBatch` (для batch-методов)
- Схемы/примеры: обновлены примеры `api.GTINRequest`, `api.IMEIRequest`, `api.UINRequest` — значения больше не массивы, а строки (`gtin`, `imei`, `uin`)

### Changed (2026.02.17)
- Самовывоз: в методе обновления IMEI для сборочного задания уточнено ограничение по статусам — теперь IMEI можно добавлять только для заданий в статусе `confirm` (ранее `confirm` и `prepare`) при доставке силами WB
- Самовывоз: описание поля `availableMeta` упрощено — удалено примечание про обязательность IMEI для предмета «Смартфоны» (`subjectId: 515`) и ссылки на связанные методы/разделы

- Коммуникации (Отзывы): в ответах/моделях отзыва добавлено новое поле `orderStatus` со значениями `buyout` / `rejected` / `returned` / `notSpecified`
- Коммуникации (Отзывы): в схеме отзыва скорректирован порядок/расположение полей — `text` и `userName` переразмещены (семантика сохранена: `text` — текст отзыва, `userName` — имя автора, `nullable: false`)
- Коммуникации (Отзывы): обновлены описания перечислений и булевых полей (типографика в `matchingSize`, `isAbleSupplierFeedbackValuation`) без изменения значений/типов

### Changed (2026.02.14)
- Самовывоз: в методе закрепления IMEI за сборочным заданием расширены допустимые статусы задания для добавления IMEI — теперь `confirm` и `prepare` (было только `confirm`); уточнено, что для предмета «Смартфоны» (`subjectId: 515`) указание IMEI обязательно (добавлено в описание списка доступных метаданных).
- Продвижение: для методов получения списков активных/неактивных поисковых кластеров и статистики по кластерам с детализацией по дням добавлены лимиты запросов (соответственно 5 rps, интервал 200 мс, всплеск 10; и 10 rpm, интервал 6 сек, всплеск 20).
- Аналитика: для отчётов «Воронка продаж» и связанных отчётов/таблиц (в т.ч. по поисковым запросам и остаткам) добавлено уточнение, что данные обновляются 1 раз в час; дополнено описание задержек появления данных и правила атрибуции выкупов/отмен/возвратов к дате заказа, с рекомендацией сверять финальные итоги через financial reports.
- Аналитика: в CSV-описании и моделях данных переопределена семантика `cancelCount`/`cancelSum` — теперь это «отменили и вернули» (включая динамики и блок `wbClub.*`); обновлены соответствующие описания в перечислениях полей сортировки/выбора метрик.
- Аналитика: уточнено описание поля `balanceSum` — «сумма остатков на складах на текущий день, шт.» (ранее без привязки ко дню и единицам).

### Changed (2026.02.13)
- Продвижение → Поисковые кластеры: добавлен POST `/adv/v0/normquery/list` — получение списков активных и неактивных поисковых кластеров (только кластеры с ≥100 показов); запрос `items[]` (max 100) с `advertId`, `nmId`, ответ `normQueries.active[]`/`normQueries.excluded[]` (оба nullable).
- Продвижение → Статистика: добавлен POST `/adv/v1/normquery/stats` — статистика по поисковым кластерам за период с детализацией по дням; запрос `from`, `to` (date) + `items[]` (max 100) с `advertId`, `nmId`, ответ `dailyStats[]` с `date` и метриками (`views`, `clicks`, `atbs`, `orders`, `ctr`, `cpc`, `cpm`, `avgPos`, `shks`, `spend`, `normQuery`).
- Продвижение → Статистика поисковых кластеров (существующий метод): уточнено описание — «метод формирует статистику…» вместо «возвращает статистику…».
- Продвижение → Статистика: в схеме статистики по поисковым кластерам добавлены поля `shks` (кол-во заказанных товаров, шт.) и `spend` (затраты на продвижение в кластере).

### Changed (2026.02.12)
- Orders FBS: поле `scanPrice` (number, uint32) помечено как `nullable: true` — теперь может возвращаться `null` до фактической приёмки заказа.

### Changed (2026.02.11)
- Продвижение / Кампании: удалены устаревшие методы получения информации о кампаниях `/adv/v1/promotion/adverts` (POST) и `/adv/v0/auction/adverts` (GET) (ранее помечены deprecated)
- Продвижение / Создание кампаний: удалён устаревший конфиг-метод `/adv/v0/config` (GET)
- Продвижение / Создание кампаний: метод минимальных ставок перенесён и актуализирован — вместо `/adv/v0/bids/min` теперь `/api/advert/v1/bids/min` (POST); уточнено, что значения ставок в копейках; добавлены лимиты: 20 запросов/мин (интервал 3 сек, всплеск 5)
- Продвижение / Управление кампаниями: удалён устаревший метод изменения ставок `/adv/v0/bids` (PATCH)
- Продвижение / Управление кампаниями: удалён устаревший `/adv/v0/auction/bids` (PATCH); актуальный метод — `/api/advert/v1/bids` (PATCH) без deprecated, изменено поле ставки `bid` → `bid_kopecks` (в запросе и ответе), добавлено описание placement (`combined` для unified; `search`/`recommendations` для manual) и лимит: 5 запросов/сек (200 мс, всплеск 5)
- Продвижение / Управление кампаниями: метод изменения списка товаров `/adv/v0/auction/nms` (PATCH) переведён из тега «Параметры кампаний» в «Управление кампаниями» (без изменения пути/логики)
- Продвижение / Параметры кампаний: полностью удалён раздел/тег «Параметры кампаний» и связанные устаревшие методы (фиксированные фразы, минус-фразы, управление nm для unified): `/adv/v1/search/set-plus` (GET/POST), `/adv/v1/search/set-excluded` (POST), `/adv/v1/auto/set-excluded` (POST), `/adv/v1/auto/getnmtoadd` (GET), `/adv/v1/auto/updatenm` (POST)
- Продвижение / Статистика: удалён deprecated-метод `/adv/v2/fullstats` (POST); актуальный `/adv/v3/fullstats` (GET) с лимитом 3 запроса/мин (интервал 20 сек, всплеск 1)
- Продвижение / Статистика: удалены устаревшие методы статистики по фразам/кластерам и ключевым словам: `/adv/v2/auto/stat-words` (GET), `/adv/v1/stat/words` (GET), `/adv/v0/stats/keywords` (GET)
- Продвижение / Схемы: удалены неиспользуемые схемы/примеры, связанные с удалёнными v0/v1 методами (в т.ч. `GetAuctionAdverts`, `V0GetConfigCategoriesResponse`, `V0AdvertMultibid*`, `ResponseInfoAdvertType8` и примеры ошибок для удалённых эндпоинтов)

### Changed (2026.02.07)
- Аналитика
  - Схема `ProductOrdersTextRes`: удалено поле `currency` (и исключено из `required`), теперь валюта не возвращается на уровне объекта ответа
  - CSV-ответы отчётов: в примерах добавлен/восстановлен столбец `Currency` (значение `RUB`) в строках `SalesFunnel*`, `SearchReport*` — ранее встречались строки без валюты

- Отчёты (Основные отчёты)
  - Обновлено описание метода получения заказов: вместо ссылки на метод «Продажи» указано получение продаж через «детализации к отчётам реализации» (`/api/v5/supplier/reportDetailByPeriod`)
  - В описание отчёта добавлено уточнение: в ответах могут отсутствовать заказы без подтверждённой оплаты (отложенные платежи/рассрочка) даже при наличии этих заказов в детализациях к отчётам реализации

### Changed (2026.02.06)
- Аналитика: во все CSV-отчёты добавлено поле валюты — в «Воронке продаж» добавлена колонка `currency`, в отчёте по поиску по артикулам WB добавлена колонка `Currency`, в отчёте по текстам поисковых запросов добавлена колонка `Currency`, в отчёте по истории остатков добавлена колонка `Currency` (обновлены примеры CSV).
- Аналитика: в ответы табличных методов добавлено обязательное поле `currency` (schema `Currency`, пример `RUB`): `TableResponse` (required), `TableDetailsResponse` (required), `TableProductResponse` (required), `ProductSearchTextsResponse` (required), `ProductOrdersTextResponse` (required), `TableGroupsResponse` (required), `TableSizeResponse` (required), `TableShippingOfficeResponse` (required), а также в `ProductHistoryResponse` и `GroupedHistoryResponse` (required на уровне элемента массива).

### Changed (2026.02.04)
- Orders DBS: сокращены единицы времени в таблице rate-лимитов (`1 минута` → `1 мин`, `200 миллисекунд` → `200 мс`).

### Changed (2026.01.31)
- Сборочные задания DBS: добавлен новый readonly-метод `POST /api/marketplace/v3/dbs/orders/b2b/info` для получения B2B-данных покупателя по ID сборочных заданий (ИНН, КПП, наименование организации); лимит: 300 запросов/мин, интервал 200 мс, всплеск 20
- Сборочные задания DBS: изменён путь метода закрепления ГТД — `POST /api/marketplace/v3/dbs/meta/customs-declaration` → `POST /api/marketplace/v3/dbs/orders/meta/customs-declaration` (старый путь фактически удалён/заменён)
- Сборочные задания DBS: для метода ГТД обновлено описание допустимого статуса сборочного задания: `delivery` → `deliver`
- Сборочные задания DBS: для методов закрепления метаданных (в т.ч. ГТД) обновлены лимиты — было 20 запросов/мин (интервал 3 сек, всплеск 500), стало 500 запросов/мин (интервал 120 мс, всплеск 20)
- Сборочные задания DBS: добавлены схемы ответов для B2B-информации `api.B2bClientInfoResponses`, `api.B2bClientInfoResponse`, `api.B2bClientInfo` (batch-результаты по `orderId` с `isError`, `errors` и `data`)

### Changed (2026.01.30)
- Orders FBS: Уточнена логика добавления сборочных заданий в пустую поставку — допускаются задания любого типа (кроссбордер/не кроссбордер), тип поставки фиксируется по первому добавленному заданию (`crossBorderType`), далее можно добавлять только задания того же типа.
- Orders FBS: Добавлено поле `crossBorderType` (int32, enum `0|1`) для сущностей сборочного задания (не nullable) — признак кроссбордера.
- Orders FBS: Добавлено поле `crossBorderType` (int32, enum `0|1`, nullable) для сущности поставки — тип поставки (возможен `null`, если тип отсутствует).
- Communications: Для query-параметров фильтрации по наличию ответа/обработанности добавлены явные значения по умолчанию `default: true` (ранее только в описании).
- Communications: В примере ответа удалено поле `size` из объекта товара.
- Communications: Уточнены часовые пояса для полей дат `dt` и `dt_update` — теперь явно указано `UTC+3`.
- Communications: Для параметров пагинации `limit` и `offset` добавлены явные `default` (50 и 0 соответственно); описание больше не содержит текст “по умолчанию …”.
- Reports: Уточнено ожидаемое максимальное количество строк в выгрузке при `flag=0` — “примерно 80000” вместо “примерно 100000”.
- Finances: Расширен enum `report_type`: добавлены значения `3` и `4` (отчёты для уведомления о выкупе для Грузии); обновлено описание типов отчёта.

### Changed (2026.01.29)
- Все API: сокращены единицы измерения времени в таблицах rate-лимитов (минута → мин, секунда → сек, миллисекунд → мс) — изменения без влияния на функциональность

### Changed (2026.01.28)
- Products: в примерах запросов для выгрузки карточек (/content/v2/get/cards/list) и карточек из корзины (/content/v2/get/cards/trash) добавлена поддержка сортировки `"sort":{"ascending":true}` для инкрементальной выгрузки (получение только новых/обновлённых или недавно перемещённых в корзину по сохранённому `cursor.updatedAt|trashedAt` + `cursor.nmID`)
- Products: ужесточён rate limit для одного из методов (таблица лимитов в описании): было 50 запросов/мин (интервал 1200 мс), стало 10 запросов/мин (интервал 6 секунд), всплеск без изменений (2); запрос с HTTP 409 по-прежнему считается как 10 запросов
- Products: изменены примеры текстов ошибок в схемах ответов (например, `Response403`/`responseContentError`): `errorText`/`additionalErrors` теперь на английском (“Access denied”, “Error text”) вместо русского
- Orders FBS: в ответе со стикерами изменён тип полей `partA` и `partB` со `string` на `integer` (примеры значений также переведены в числовой формат)
- Communications: поле `statusID` помечено как `deprecated` и будет отключено 10 февраля (ссылка на release notes id=469)
- Reports: удалён (фактически выведен из спецификации) deprecated endpoint `GET /api/v1/analytics/warehouse-measurements` (отчёты “Занижение габаритов упаковки”)
- Reports: в моделях возвратов убран формат `date-time` у полей `completedDt`, `expiredDt`, `readyToReturnDt` (остались строками без явного формата)

### Changed (2026.01.27)
- Общие: для ответов с ошибками 401 (Не авторизован) и 429 (Слишком много запросов) изменён `Content-Type` с `application/json` на `application/problem+json`.
- Products: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Orders DBW: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Orders DBS: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- In-store pickup: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Orders FBW: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Promotion: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Communications: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Tariffs: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Analytics: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Reports: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.
- Finances: для ответов с ошибками 401 и 429 изменён `Content-Type` с `application/json` на `application/problem+json`.

### Changed (2026.01.24)
- Products: уточнено описание `charcType=4` в методе «Характеристики предмета» — теперь явно указано, что число может быть целым или с десятичной дробью
- Products: обновлены ссылки в описании поля «Значения характеристики» (в нескольких местах) — вместо упоминания «Характеристики предмета» текстом добавлена явная ссылка на `GET /content/v2/object/charcs/{subjectId}`
- Products: правки форматирования/типографики в описаниях (`"charcType":1/4` — добавлены пробелы вокруг тире); функциональных изменений API нет

### Changed (2026.01.22)
- Поставки FBS: удалён устаревший endpoint `GET /api/v3/supplies/{supplyId}/orders` (получение сборочных заданий в поставке)
- Поставки FBS: удалена схема `SupplyOrder`, использовавшаяся в ответе `GET /api/v3/supplies/{supplyId}/orders`
- Отчёты (Отчёты об удержаниях): удалён устаревший endpoint `GET /api/v1/analytics/incorrect-attachments` (подмена товара); вместе с ним удалён response `SuccessIncorrectProductsResponse` и пример ошибки `IncorrectDateFrom`
- Отчёты (Отчёты об удержаниях): удалён устаревший endpoint `GET /api/v1/analytics/characteristics-change` (смена характеристик); вместе с ним удалён response `SuccessCharacteristicsTaskResponse`

### Changed (2026.01.21)
- Products: поле `x-category` изменено с массива на строку для эндпоинтов получения карточек и списка карточек в корзине.
- Orders DBS: обновлены rate limits для эндпоинта передачи данных СГ.
- Finances: добавлены поля `uuid_promocode` (ID промокода) и `sale_price_promocode_discount_prc` (скидка за промокод, %).

### Changed (2026.01.20)
- Orders DBS: значительно снижены rate limits для эндпоинтов передачи/удаления статусов и метаданных (с 100 req/min до 1 req/sec); уменьшены лимиты для эндпоинтов получения статусов и метаданных (с 1000 до 500 req/min, с 300 до 150 req/min).
- Communications: поле `clientID` помечено как deprecated и будет отключено 2 февраля.

### Changed (2026.01.17)
- Products/Orders DBW/DBS: исправлено написание «Доступ запрещён» в описаниях ошибок и `AccessDenied`.
- Orders FBS: обновлены ссылки на раздел сборочных заданий и метаданные.
- In-store pickup: актуализирована ссылка на список новых сборочных заданий в описании метаданных.
- Analytics: обновлена ссылка на отчёты по поисковым запросам.

### Changed (2026.01.16)
- Orders FBS: добавлен `customsDeclaration` (номер ГТД) в метаданные, расширены допустимые ключи и добавлен новый endpoint `/api/marketplace/v3/orders/{orderId}/meta/customs-declaration`.
- Communications: в методе подсчета отзывов/вопросов убрано обещание возвращать среднюю оценку.

### Changed (2026.01.15)
- Orders DBS: эндпоинты статусов и метаданных перенесены на `/api/marketplace/v3/...` и работают пачками через `api.OrdersRequestV2`; ответы и ошибки переведены на батч-форматы (`api.OrderStatusesV2`, `api.StatusSetResponses`, `api.BatchError`).
- Reports: уточнены описания отчетов по складам/заказам/продажам (задержки обновления, предварительный характер данных, возможное отсутствие неоплаченных заказов); `priceWithDisc` теперь включает скидку WB Клуба.

### Changed (2026.01.14)
- Finances: добавлены поля скидки лояльности продавца `loyalty_id` и `loyalty_discount`.
- Products: для создания/редактирования карточек и габаритов добавлено предупреждение о синхронизации до 30 минут, когда нельзя менять остатки и цены.
