# wildberries-sdk (npm)

Единый npm-пакет с клиентами Wildberries по всем спецификациям.

📖 **Документация:** <https://eslazarev.github.io/wildberries-sdk/> — справочник по всем операциям API с примерами вызова.

📡 **Изменения API в Telegram:** [@wildberries_api_radar](https://t.me/wildberries_api_radar) — пост о каждом обновлении спецификаций Wildberries: новые методы, лимиты, удаления.

[![Спроси DeepWiki об этом репо](https://raw.githubusercontent.com/eslazarev/wildberries-sdk/main/.github/images/deepwiki-badge.svg)](https://deepwiki.com/eslazarev/wildberries-sdk)

## Безопасность

SDK выпускается с security-first процессом:

- статический анализ кода CodeQL
- оценка по OpenSSF Scorecard
- сканирование секретов TruffleHog (verified-режим)
- аудит зависимостей Python (pip-audit)
- npm audit
- Composer audit
- Cargo audit
- проверка уязвимостей Go (govulncheck)
- в опубликованных пакетах нет захардкоженных API-токенов

[![CodeQL](https://github.com/eslazarev/wildberries-sdk/actions/workflows/codeql.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/codeql.yml)
[![Scorecard](https://github.com/eslazarev/wildberries-sdk/actions/workflows/scorecard.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/scorecard.yml)
[![Secrets](https://github.com/eslazarev/wildberries-sdk/actions/workflows/secrets.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/secrets.yml)
[![Dependency Audit](https://github.com/eslazarev/wildberries-sdk/actions/workflows/dependency-audit.yml/badge.svg)](https://github.com/eslazarev/wildberries-sdk/actions/workflows/dependency-audit.yml)
[![Socket Badge](https://badge.socket.dev/npm/package/wildberries-sdk/latest)](https://socket.dev/npm/package/wildberries-sdk)

## Установка

```bash
npm install wildberries-sdk
```

## Пример (communications)

```ts
import { Configuration, DefaultApi } from "wildberries-sdk/communications";

async function main() {
  const config = new Configuration({
    basePath: "https://feedbacks-api.wildberries.ru",
    apiKey: "YOUR_TOKEN",
  });

  const api = new DefaultApi(config);
  const response = await api.getV1Feedbacks({
    isAnswered: true,
    take: 100,
    skip: 0,
  });

  console.log(response);
}

main().catch(console.error);
```

## Частота релизов

[на сайте документации](https://eslazarev.github.io/wildberries-sdk/releases/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/eslazarev/wildberries-sdk/main/.github/images/release-cadence-ru-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/eslazarev/wildberries-sdk/main/.github/images/release-cadence-ru-light.svg">
  <img src="https://raw.githubusercontent.com/eslazarev/wildberries-sdk/main/.github/images/release-cadence-ru-light.svg" alt="Календарь релизов за последний год">
</picture>

<!-- NPM_METHODS_LIST_START -->
## Методы API

### general (`general`)
- `general.APIApi.getV1Notifications` — Получить уведомления портала продавцов
- `general.APIApi.getV2News` — Получить новости портала продавцов
- `general.DefaultApi.deleteV1User` — Удалить пользователя
- `general.DefaultApi.getV1Rating` — Получить рейтинг продавца
- `general.DefaultApi.getV1SellerInfo` — Получить информацию о продавце
- `general.DefaultApi.getV1Subscriptions` — Получить информацию о подписке Джем
- `general.DefaultApi.getV1TariffConstructorOptions` — Получить информацию об опциях Конструктора тарифов
- `general.DefaultApi.getV1Users` — Получить список активных или приглашённых пользователей продавца
- `general.DefaultApi.postV1Invite` — Создать приглашение для нового пользователя
- `general.DefaultApi.putV1UsersAccess` — Изменить права доступа пользователей
- `general.WBAPIApi.getPing` — Проверка подключения

### items (`items`)
- `items.DefaultApi.deleteV2TagId` — Удаление ярлыка
- `items.DefaultApi.deleteV3StocksWarehouseId` — Удалить остатки товаров
- `items.DefaultApi.deleteV3WarehousesWarehouseId` — Удалить склад продавца
- `items.DefaultApi.getV1Brands` — Бренды
- `items.DefaultApi.getV2BufferGoodsTask` — Детализация необработанной загрузки
- `items.DefaultApi.getV2BufferTasks` — Состояние необработанной загрузки
- `items.DefaultApi.getV2CardsLimits` — Лимиты карточек товаров
- `items.DefaultApi.getV2DirectoryColors` — Цвет
- `items.DefaultApi.getV2DirectoryCountries` — Страна производства
- `items.DefaultApi.getV2DirectoryKinds` — Пол
- `items.DefaultApi.getV2DirectoryOkpd` — Код ОКПД2 предмета
- `items.DefaultApi.getV2DirectoryOkpdAll` — Список кодов ОКПД2
- `items.DefaultApi.getV2DirectorySeasons` — Сезон
- `items.DefaultApi.getV2DirectoryTnved` — Код ТН ВЭД предмета
- `items.DefaultApi.getV2DirectoryTnvedAll` — Список кодов ТН ВЭД
- `items.DefaultApi.getV2DirectoryVat` — Ставка НДС
- `items.DefaultApi.getV2HistoryGoodsTask` — Детализация обработанной загрузки
- `items.DefaultApi.getV2HistoryTasks` — Состояние обработанной загрузки
- `items.DefaultApi.getV2ListGoodsFilter` — Получить товары с ценами
- `items.DefaultApi.getV2ListGoodsSizeNm` — Получить размеры товара с ценами
- `items.DefaultApi.getV2ObjectAll` — Список предметов
- `items.DefaultApi.getV2ObjectCharcsSubjectId` — Характеристики предмета
- `items.DefaultApi.getV2ObjectParentAll` — Родительские категории товаров
- `items.DefaultApi.getV2QuarantineGoods` — Получить товары в карантине
- `items.DefaultApi.getV2Tags` — Список ярлыков
- `items.DefaultApi.getV3DbwWarehousesWarehouseIdContacts` — Список контактов
- `items.DefaultApi.getV3MediaTaskIdStatus` — Проверить статус загрузки медиафайлов
- `items.DefaultApi.getV3Offices` — Получить список складов WB
- `items.DefaultApi.getV3Warehouses` — Получить список складов продавца
- `items.DefaultApi.patchV2TagId` — Изменение ярлыка
- `items.DefaultApi.postV1RecommendationsList` — Список рекомендаций в карточках товаров
- `items.DefaultApi.postV1RecommendationsSet` — Установить рекомендации для товаров
- `items.DefaultApi.postV1UploadTaskB2bWholesale` — Установить оптовые скидки для B2B-продаж
- `items.DefaultApi.postV2Barcodes` — Генерация баркодов
- `items.DefaultApi.postV2CardsDeleteTrash` — Перенос карточек товаров в корзину
- `items.DefaultApi.postV2CardsErrorList` — Список несозданных карточек товаров с ошибками
- `items.DefaultApi.postV2CardsMoveNm` — Объединение и разъединение карточек товаров
- `items.DefaultApi.postV2CardsRecover` — Восстановление карточек товаров из корзины
- `items.DefaultApi.postV2CardsUpdate` — Редактирование карточек товаров
- `items.DefaultApi.postV2CardsUpload` — Создание карточек товаров
- `items.DefaultApi.postV2CardsUploadAdd` — Создание карточек товаров с присоединением
- `items.DefaultApi.postV2GetCardsList` — Список карточек товаров
- `items.DefaultApi.postV2GetCardsTrash` — Список карточек товаров в корзине
- `items.DefaultApi.postV2ListGoodsFilter` — Получить товары с ценами по артикулам
- `items.DefaultApi.postV2Tag` — Создание ярлыка
- `items.DefaultApi.postV2TagNomenclatureLink` — Управление ярлыками в карточке товара
- `items.DefaultApi.postV2UploadTask` — Установить цены и скидки
- `items.DefaultApi.postV2UploadTaskClubDiscount` — Установить скидки WB Клуба
- `items.DefaultApi.postV2UploadTaskSize` — Установить цены для размеров
- `items.DefaultApi.postV3MediaFile` — Загрузить медиафайл
- `items.DefaultApi.postV3MediaSave` — Загрузить медиафайлы по ссылкам
- `items.DefaultApi.postV3StocksWarehouseId` — Получить остатки товаров
- `items.DefaultApi.postV3Warehouses` — Создать склад продавца
- `items.DefaultApi.putV3DbwWarehousesWarehouseIdContacts` — Обновить список контактов
- `items.DefaultApi.putV3StocksWarehouseId` — Обновить остатки товаров
- `items.DefaultApi.putV3WarehousesWarehouseId` — Обновить склад продавца

### orders_fbs (`orders_fbs`)
- `orders_fbs.DefaultApi.getV3FbsSettingsAutoreturns` — Получить настройки автовозврата продавца
- `orders_fbs.DefaultApi.getV3FbsSettingsAutoreturnsSubcategoriesRestricted` — Получить предметы, которые не хранятся на складах WB
- `orders_fbs.DefaultApi.patchV3FbsSettingsAutoreturns` — Обновить настройки автовозврата продавца
- `orders_fbs.DefaultApi.patchV3FbsSettingsAutoreturnsItems` — Обновить настройки автовозврата товаров
- `orders_fbs.DefaultApi.postV3FbsSettingsAutoreturnsItems` — Получить настройки автовозврата товаров
- `orders_fbs.FBSApi.deleteV3OrdersOrderIdMeta` — Удалить идентификаторы маркировки сборочного задания
- `orders_fbs.FBSApi.deleteV3PassesPassId` — Удалить пропуск
- `orders_fbs.FBSApi.deleteV3SuppliesSupplyId` — Удалить поставку
- `orders_fbs.FBSApi.deleteV3SuppliesSupplyIdTrbx` — Удалить грузоместа из поставки
- `orders_fbs.FBSApi.getV3FbsOrdersArchive` — Получить список архивных сборочных заданий
- `orders_fbs.FBSApi.getV3FbsSuppliesSupplyIdShippingPoints` — Получить список пунктов отгрузки поставки
- `orders_fbs.FBSApi.getV3Orders` — Получить информацию о сборочных заданиях
- `orders_fbs.FBSApi.getV3OrdersNew` — Получить список новых сборочных заданий
- `orders_fbs.FBSApi.getV3Passes` — Получить список пропусков
- `orders_fbs.FBSApi.getV3PassesOffices` — Получить список складов, для которых требуется пропуск
- `orders_fbs.FBSApi.getV3Supplies` — Получить список поставок
- `orders_fbs.FBSApi.getV3SuppliesOrdersReshipment` — Получить все сборочные задания для повторной отгрузки
- `orders_fbs.FBSApi.getV3SuppliesSupplyId` — Получить информацию о поставке
- `orders_fbs.FBSApi.getV3SuppliesSupplyIdBarcode` — Получить QR-код поставки
- `orders_fbs.FBSApi.getV3SuppliesSupplyIdOrderIds` — Получить ID сборочных заданий поставки
- `orders_fbs.FBSApi.getV3SuppliesSupplyIdTrbx` — Получить список грузомест поставки
- `orders_fbs.FBSApi.patchV3FbsSuppliesShippingMethod` — Установить параметры отгрузки поставок
- `orders_fbs.FBSApi.patchV3FbsSuppliesSupplyIdOrdersTransfer` — Перевести сборочные задания из доставки на сборку
- `orders_fbs.FBSApi.patchV3FbsSuppliesWaybill` — Установить ID ЭТрН поставок
- `orders_fbs.FBSApi.patchV3OrdersOrderIdCancel` — Отменить сборочное задание
- `orders_fbs.FBSApi.patchV3SuppliesSupplyIdDeliver` — Передать поставку в доставку
- `orders_fbs.FBSApi.patchV3SuppliesSupplyIdOrders` — Добавить сборочные задания к поставке
- `orders_fbs.FBSApi.postV3FbsSuppliesWaybillStatus` — Получить статусы обработки ЭТрН поставок
- `orders_fbs.FBSApi.postV3OrdersClient` — Заказы с информацией по клиенту
- `orders_fbs.FBSApi.postV3OrdersMeta` — Получить идентификаторы маркировки сборочных заданий
- `orders_fbs.FBSApi.postV3OrdersStatus` — Получить статусы сборочных заданий
- `orders_fbs.FBSApi.postV3OrdersStatusHistory` — История статусов для сборочных заданий трансграничных поставок
- `orders_fbs.FBSApi.postV3OrdersStickers` — Получить стикеры сборочных заданий
- `orders_fbs.FBSApi.postV3OrdersStickersCrossBorder` — Получить стикеры сборочных заданий трансграничных поставок
- `orders_fbs.FBSApi.postV3Passes` — Создать пропуск
- `orders_fbs.FBSApi.postV3Supplies` — Создать новую поставку
- `orders_fbs.FBSApi.postV3SuppliesSupplyIdTrbx` — Добавить грузоместа к поставке
- `orders_fbs.FBSApi.postV3SuppliesSupplyIdTrbxStickers` — Получить стикеры грузомест поставки
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaCustomsDeclaration` — Закрепить номер ДТ за сборочным заданием
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaExpiration` — Закрепить за сборочным заданием срок годности товара
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaGtin` — Закрепить GTIN за сборочным заданием
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaImei` — Закрепить IMEI за сборочным заданием
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaSgtin` — Закрепить код маркировки Честного знака за сборочным заданием
- `orders_fbs.FBSApi.putV3OrdersOrderIdMetaUin` — Закрепить УИН за сборочным заданием
- `orders_fbs.FBSApi.putV3PassesPassId` — Обновить пропуск

### orders_dbw (`orders_dbw`)
- `orders_dbw.DBWApi.getV3DbwOrders` — Получить информацию о завершенных сборочных заданиях
- `orders_dbw.DBWApi.getV3DbwOrdersNew` — Получить список новых сборочных заданий
- `orders_dbw.DBWApi.patchV3DbwOrdersOrderIdCancel` — Отменить сборочное задание
- `orders_dbw.DBWApi.patchV3DbwOrdersOrderIdConfirm` — Перевести на сборку
- `orders_dbw.DBWApi.postV3DbwOrdersClient` — Информация о покупателе
- `orders_dbw.DBWApi.postV3DbwOrdersCourier` — Информация о курьере
- `orders_dbw.DBWApi.postV3DbwOrdersDeliveryDate` — Получить дату и время доставки
- `orders_dbw.DBWApi.postV3DbwOrdersMetaDelete` — Удалить идентификаторы маркировки сборочных заданий
- `orders_dbw.DBWApi.postV3DbwOrdersMetaDetails` — Получить идентификаторы маркировки сборочных заданий
- `orders_dbw.DBWApi.postV3DbwOrdersMetaSgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями
- `orders_dbw.DBWApi.postV3DbwOrdersStatus` — Получить статусы сборочных заданий
- `orders_dbw.DBWApi.postV3DbwOrdersStatusCancel` — Отменить сборочные задания
- `orders_dbw.DBWApi.postV3DbwOrdersStatusConfirm` — Перевести сборочные задания на сборку
- `orders_dbw.DBWApi.postV3DbwOrdersStatusDeliver` — Перевести сборочные задания в доставку
- `orders_dbw.DBWApi.postV3DbwOrdersStickers` — Получить стикеры сборочных заданий
- `orders_dbw.DBWApi.putV3DbwOrdersOrderIdMetaGtin` — Закрепить GTIN за сборочным заданием
- `orders_dbw.DBWApi.putV3DbwOrdersOrderIdMetaImei` — Закрепить IMEI за сборочным заданием
- `orders_dbw.DBWApi.putV3DbwOrdersOrderIdMetaUin` — Закрепить УИН за сборочным заданием

### dbs (`dbs`)
- `dbs.DBSApi.getV3DbsOrders` — Получить информацию о завершенных сборочных заданиях
- `dbs.DBSApi.getV3DbsOrdersNew` — Получить список новых сборочных заданий
- `dbs.DBSApi.postV3DbsGroupsInfo` — Получить информацию о платной доставке
- `dbs.DBSApi.postV3DbsOrdersB2bInfo` — Информация о покупателе B2B
- `dbs.DBSApi.postV3DbsOrdersClient` — Информация о покупателе
- `dbs.DBSApi.postV3DbsOrdersDeliveryDate` — Получить дату и время доставки
- `dbs.DBSApi.postV3DbsOrdersFinalPrice` — Получить цены продавца и суммы к оплате
- `dbs.DBSApi.postV3DbsOrdersMetaCustomsDeclaration` — Закрепить номера ДТ за сборочными заданиями
- `dbs.DBSApi.postV3DbsOrdersMetaDelete` — Удалить идентификаторы маркировки сборочных заданий
- `dbs.DBSApi.postV3DbsOrdersMetaDetails` — Получить идентификаторы маркировки сборочных заданий
- `dbs.DBSApi.postV3DbsOrdersMetaGtin` — Закрепить GTIN за сборочными заданиями
- `dbs.DBSApi.postV3DbsOrdersMetaImei` — Закрепить IMEI за сборочными заданиями
- `dbs.DBSApi.postV3DbsOrdersMetaSgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями
- `dbs.DBSApi.postV3DbsOrdersMetaUin` — Закрепить УИН за сборочными заданиями
- `dbs.DBSApi.postV3DbsOrdersStatusCancel` — Отменить сборочные задания
- `dbs.DBSApi.postV3DbsOrdersStatusConfirm` — Перевести сборочные задания на сборку
- `dbs.DBSApi.postV3DbsOrdersStatusDeliver` — Перевести сборочные задания в доставку
- `dbs.DBSApi.postV3DbsOrdersStatusInfo` — Получить статусы сборочных заданий
- `dbs.DBSApi.postV3DbsOrdersStatusReceive` — Сообщить о получении заказов
- `dbs.DBSApi.postV3DbsOrdersStatusReject` — Сообщить об отказе от заказов
- `dbs.DBSApi.postV3DbsOrdersStickers` — Получить стикеры для сборочных заданий с доставкой в ПВЗ

### in_store_pickup (`in_store_pickup`)
- `in_store_pickup.DefaultApi.getV3ClickCollectOrders` — Получить информацию о завершённых сборочных заданиях
- `in_store_pickup.DefaultApi.getV3ClickCollectOrdersNew` — Получить список новых сборочных заданий
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersClient` — Информация о покупателе
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersClientIdentity` — Проверить, что заказ принадлежит покупателю
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersFinalPrice` — Получить цены продавца и суммы к оплате
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaCustomsDeclaration` — Закрепить номера ДТ за сборочными заданиями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaDelete` — Удалить идентификаторы маркировки сборочных заданий
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaDetails` — Получить идентификаторы маркировки сборочных заданий
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaGtin` — Закрепить GTIN за сборочными заданиями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaImei` — Закрепить IMEI за сборочными заданиями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaSgtin` — Закрепить коды маркировки Честного знака за сборочными заданиями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersMetaUin` — Закрепить УИН за сборочными заданиями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusCancel` — Отменить сборочные задания
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusConfirm` — Перевести сборочные задания на сборку
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusInfo` — Получить статусы сборочных заданий
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusPrepare` — Сообщить, что сборочные задания готовы к выдаче
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusReceive` — Сообщить, что заказы приняты покупателями
- `in_store_pickup.DefaultApi.postV3ClickCollectOrdersStatusReject` — Сообщить об отказе от заказов

### orders_fbw (`orders_fbw`)
- `orders_fbw.DefaultApi.deleteV1DraftsDraftId` — Удалить черновик
- `orders_fbw.DefaultApi.deleteV1DraftsDraftIdItems` — Удалить товары из черновика
- `orders_fbw.DefaultApi.getV1Drafts` — Список черновиков
- `orders_fbw.DefaultApi.getV1DraftsDraftIdItems` — Список товаров в черновике
- `orders_fbw.DefaultApi.getV1SuppliesId` — Детали поставки
- `orders_fbw.DefaultApi.getV1SuppliesIdGoods` — Товары поставки
- `orders_fbw.DefaultApi.getV1SuppliesIdPackage` — Упаковка поставки
- `orders_fbw.DefaultApi.getV1SuppliesSupplyIdDiscrepanciesQuantity` — Расхождения в поставке
- `orders_fbw.DefaultApi.getV1TransitTariffs` — Транзитные направления
- `orders_fbw.DefaultApi.getV1Warehouses` — Список складов
- `orders_fbw.DefaultApi.postV1AcceptanceOptions` — Опции приёмки
- `orders_fbw.DefaultApi.postV1Drafts` — Создать черновик
- `orders_fbw.DefaultApi.postV1DraftsDraftIdItems` — Добавить товары в черновик
- `orders_fbw.DefaultApi.postV1Supplies` — Список поставок

### promotion (`promotion`)
- `promotion.DefaultApi.deleteV0NormqueryBids` — Удалить ставки поисковых кластеров
- `promotion.DefaultApi.getV0Autobid` — Получить настройки автобиддера
- `promotion.DefaultApi.getV0BidsRecommendations` — Рекомендуемые ставки для карточек товаров и поисковых кластеров
- `promotion.DefaultApi.getV0DailyLimits` — Получить настройки дневных лимитов кампаний
- `promotion.DefaultApi.getV0Delete` — Удаление кампании
- `promotion.DefaultApi.getV0Pause` — Пауза кампании
- `promotion.DefaultApi.getV0Positions` — Позиции карточек товаров в поисковой выдаче
- `promotion.DefaultApi.getV0Start` — Запуск кампании
- `promotion.DefaultApi.getV0Stop` — Завершение кампании
- `promotion.DefaultApi.getV1Advert` — Информация о медиакампании
- `promotion.DefaultApi.getV1Adverts` — Список медиакампаний
- `promotion.DefaultApi.getV1Balance` — Баланс
- `promotion.DefaultApi.getV1CalendarPromotions` — Список акций
- `promotion.DefaultApi.getV1CalendarPromotionsDetails` — Детальная информация об акциях
- `promotion.DefaultApi.getV1CalendarPromotionsNomenclatures` — Список товаров для участия в акции
- `promotion.DefaultApi.getV1Config` — Конфигурационные значения продвижения
- `promotion.DefaultApi.getV1Count` — Количество медиакампаний
- `promotion.DefaultApi.getV1Payments` — Получение истории пополнений счёта
- `promotion.DefaultApi.getV1PromotionCount` — Списки кампаний
- `promotion.DefaultApi.getV1SupplierSubjects` — Предметы для кампаний
- `promotion.DefaultApi.getV1Upd` — Получение истории затрат
- `promotion.DefaultApi.getV2Adverts` — Информация о кампаниях
- `promotion.DefaultApi.getV3Adverts` — Информация о кампаниях
- `promotion.DefaultApi.getV3Fullstats` — Статистика кампаний
- `promotion.DefaultApi.getV4Fullstats` — Плоская статистика кампаний
- `promotion.DefaultApi.patchV0AuctionNms` — Изменение списка карточек товаров в кампаниях
- `promotion.DefaultApi.patchV1Bids` — Изменение ставок в кампаниях
- `promotion.DefaultApi.postV0NormqueryBids` — Установить ставки для поисковых кластеров
- `promotion.DefaultApi.postV0NormqueryGetBids` — Список ставок поисковых кластеров
- `promotion.DefaultApi.postV0NormqueryGetMinus` — Список минус-фраз кампаний
- `promotion.DefaultApi.postV0NormqueryList` — Списки активных и неактивных поисковых кластеров
- `promotion.DefaultApi.postV0NormquerySetMinus` — Установка и удаление минус-фраз
- `promotion.DefaultApi.postV0NormqueryStats` — Статистика поисковых кластеров
- `promotion.DefaultApi.postV0Rename` — Переименование кампании
- `promotion.DefaultApi.postV1BidsMin` — Минимальные ставки для карточек товаров
- `promotion.DefaultApi.postV1BudgetDeposit` — Пополнение бюджета кампании
- `promotion.DefaultApi.postV1CalendarPromotionsUpload` — Добавить товар в акцию
- `promotion.DefaultApi.postV1MediaCampaignsStats` — Статистика медиакампаний
- `promotion.DefaultApi.postV1MediaCreativesStats` — Статистика креативов медиакампаний
- `promotion.DefaultApi.postV1MediaGroupsStats` — Статистика групп объявлений
- `promotion.DefaultApi.postV1NormqueryBids` — Установить ставки для поисковых кластеров в валюте профиля продавца
- `promotion.DefaultApi.postV1NormqueryStats` — Статистика по поисковым кластерам с детализацией по дням
- `promotion.DefaultApi.postV1Stats` — Статистика медиакампаний
- `promotion.DefaultApi.postV2Budget` — Остатки бюджетов кампаний
- `promotion.DefaultApi.postV2SeacatSaveAd` — Создать кампанию
- `promotion.DefaultApi.postV2SupplierNms` — Карточки товаров для кампаний
- `promotion.DefaultApi.putV0AuctionPlacements` — Изменение мест размещения в кампаниях с ручной ставкой
- `promotion.DefaultApi.putV0Autobid` — Управление автобиддером
- `promotion.DefaultApi.putV0DailyLimits` — Настройка дневных лимитов кампаний

### communications (`communications`)
- `communications.DefaultApi.deleteV1Pins` — Открепить отзывы
- `communications.DefaultApi.getV1Claims` — Заявки покупателей на возврат
- `communications.DefaultApi.getV1Feedback` — Получить отзыв по ID
- `communications.DefaultApi.getV1Feedbacks` — Список отзывов
- `communications.DefaultApi.getV1FeedbacksArchive` — Список архивных отзывов
- `communications.DefaultApi.getV1FeedbacksCount` — Количество отзывов
- `communications.DefaultApi.getV1FeedbacksCountUnanswered` — Необработанные отзывы
- `communications.DefaultApi.getV1NewFeedbacksQuestions` — Непросмотренные отзывы и вопросы
- `communications.DefaultApi.getV1Pins` — Список закреплённых и откреплённых отзывов
- `communications.DefaultApi.getV1PinsCount` — Количество закреплённых и откреплённых отзывов
- `communications.DefaultApi.getV1PinsLimits` — Лимиты закреплённых отзывов
- `communications.DefaultApi.getV1Question` — Получить вопрос по ID
- `communications.DefaultApi.getV1Questions` — Список вопросов
- `communications.DefaultApi.getV1QuestionsCount` — Количество вопросов
- `communications.DefaultApi.getV1QuestionsCountUnanswered` — Неотвеченные вопросы
- `communications.DefaultApi.getV1SellerChats` — Список чатов
- `communications.DefaultApi.getV1SellerDownloadId` — Получить файл из сообщения
- `communications.DefaultApi.getV1SellerEvents` — События чатов
- `communications.DefaultApi.patchV1Claim` — Ответ на заявку покупателя
- `communications.DefaultApi.patchV1FeedbacksAnswer` — Отредактировать ответ на отзыв
- `communications.DefaultApi.patchV1Questions` — Работа с вопросами
- `communications.DefaultApi.postV1FeedbacksAnswer` — Ответить на отзыв
- `communications.DefaultApi.postV1FeedbacksOrderReturn` — Возврат товара по ID отзыва
- `communications.DefaultApi.postV1Pins` — Закрепить отзывы
- `communications.DefaultApi.postV1SellerMessage` — Отправить сообщение

### rates (`rates`)
- `rates.DefaultApi.getV1AcceptanceCoefficients` — Тарифы на поставку
- `rates.DefaultApi.getV1TariffsBox` — Тарифы для коробов
- `rates.DefaultApi.getV1TariffsCommission` — Комиссия по категориям товаров
- `rates.DefaultApi.getV1TariffsPallet` — Тарифы для монопаллет
- `rates.DefaultApi.getV1TariffsReturn` — Тарифы на возврат

### analytics (`analytics`)
- `analytics.CSVApi.getV2NmReportDownloads` — Получить список отчётов
- `analytics.CSVApi.getV2NmReportDownloadsFileDownloadId` — Получить отчёт
- `analytics.CSVApi.postV2NmReportDownloads` — Создать отчёт
- `analytics.CSVApi.postV2NmReportDownloadsRetry` — Сгенерировать отчёт повторно
- `analytics.DefaultApi.postV1OrderFeed` — Получить отчёт
- `analytics.DefaultApi.postV1StocksReportSellerWarehouses` — Остатки на складах продавца
- `analytics.DefaultApi.postV1StocksReportWbWarehouses` — Остатки на складах WB
- `analytics.DefaultApi.postV2ItemRating` — Получить отчёт
- `analytics.DefaultApi.postV2SearchReportProductOrders` — Заказы и позиции по поисковым запросам товара
- `analytics.DefaultApi.postV2SearchReportProductSearchTexts` — Поисковые запросы по товару
- `analytics.DefaultApi.postV2SearchReportReport` — Основная страница
- `analytics.DefaultApi.postV2SearchReportTableDetails` — Пагинация по товарам в группе
- `analytics.DefaultApi.postV2SearchReportTableGroups` — Пагинация по группам
- `analytics.DefaultApi.postV2StocksReportOffices` — Данные по складам
- `analytics.DefaultApi.postV2StocksReportProductsGroups` — Данные по группам
- `analytics.DefaultApi.postV2StocksReportProductsProducts` — Данные по товарам
- `analytics.DefaultApi.postV2StocksReportProductsSizes` — Данные по размерам
- `analytics.DefaultApi.postV3SalesFunnelGroupedHistory` — Статистика групп карточек товаров по дням
- `analytics.DefaultApi.postV3SalesFunnelProducts` — Статистика карточек товаров за период
- `analytics.DefaultApi.postV3SalesFunnelProductsHistory` — Статистика карточек товаров по дням

### reports (`reports`)
- `reports.CApi.postV1AnalyticsExciseReport` — Получить отчёт
- `reports.DefaultApi.getV1AcceptanceReport` — Создать отчёт
- `reports.DefaultApi.getV1AcceptanceReportTasksTaskIdDownload` — Получить отчёт
- `reports.DefaultApi.getV1AcceptanceReportTasksTaskIdStatus` — Проверить статус
- `reports.DefaultApi.getV1AnalyticsAntifraudDetails` — Самовыкупы
- `reports.DefaultApi.getV1AnalyticsBannedProducsBlocked` — Получить отчёт
- `reports.DefaultApi.getV1AnalyticsBrandShare` — Получить отчёт
- `reports.DefaultApi.getV1AnalyticsBrandShareBrands` — Бренды продавца
- `reports.DefaultApi.getV1AnalyticsBrandShareParentSubjects` — Родительские категории бренда
- `reports.DefaultApi.getV1AnalyticsGoodsLabeling` — Маркировка товара
- `reports.DefaultApi.getV1Deductions` — Подмены и неверные вложения
- `reports.DefaultApi.getV1ItemReturns` — Получить отчёт
- `reports.DefaultApi.getV1MeasurementPenalties` — Удержания за занижение габаритов упаковки
- `reports.DefaultApi.getV1PaidStorage` — Создать отчёт
- `reports.DefaultApi.getV1PaidStorageTasksTaskIdDownload` — Получить отчёт
- `reports.DefaultApi.getV1PaidStorageTasksTaskIdStatus` — Проверить статус
- `reports.DefaultApi.getV1SupplierOrders` — Заказы
- `reports.DefaultApi.getV1SupplierSales` — Продажи
- `reports.DefaultApi.getV1WarehouseMeasurements` — Замеры склада
- `reports.DefaultApi.getV1WarehouseRemains` — Создать отчёт
- `reports.DefaultApi.getV1WarehouseRemainsTasksTaskIdDownload` — Получить отчёт
- `reports.DefaultApi.getV1WarehouseRemainsTasksTaskIdStatus` — Проверить статус

### finances (`finances`)
- `finances.DefaultApi.getV1AccountBalance` — Получить баланс продавца
- `finances.DefaultApi.getV1DocumentsCategories` — Категории документов
- `finances.DefaultApi.getV1DocumentsDownload` — Получить документ
- `finances.DefaultApi.getV1DocumentsList` — Список документов
- `finances.DefaultApi.postV1AcquiringDetailed` — Детализации к отчётам об издержках на приём платежей за период
- `finances.DefaultApi.postV1AcquiringDetailedReportId` — Детализации к отчётам об издержках на приём платежей по ID отчётов
- `finances.DefaultApi.postV1AcquiringList` — Список отчётов об издержках на приём платежей
- `finances.DefaultApi.postV1DocumentsDownloadAll` — Получить документы
- `finances.DefaultApi.postV1SalesReportsDetailed` — Детализации к отчётам реализации за период
- `finances.DefaultApi.postV1SalesReportsDetailedReportId` — Детализации к отчётам реализации по ID отчётов
- `finances.DefaultApi.postV1SalesReportsList` — Список отчётов реализации
<!-- NPM_METHODS_LIST_END -->
