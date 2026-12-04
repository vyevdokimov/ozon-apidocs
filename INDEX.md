# Индекс эндпоинтов Ozon

Сгенерировано автоматически; руками не править. Актуальные снапшоты — в `swagger/`,
разбор изменений — в `changelog/`, новости для разработчиков — в `news/`.

## seller API

### Ozon Доставка

| Метод | Путь | operationId |
|---|---|---|
| POST | `/v1/cancel-reason/list` | [CancelReasonList](endpoints/seller-cancelreasonapi/CancelReasonList.md) |
| POST | `/v1/cancel-reason/list-by-order` | [CancelReasonListByOrder](endpoints/seller-cancelreasonapi/CancelReasonListByOrder.md) |
| POST | `/v1/cancel-reason/list-by-posting` | [CancelReasonAPI_CancelReasonListByPosting](endpoints/seller-cancelreasonapi/CancelReasonAPI_CancelReasonListByPosting.md) |
| POST | `/v1/delivery/check` ⚠️ | [DeliveryCheck](endpoints/seller-deliveryapi/DeliveryCheck.md) |
| POST | `/v1/delivery/map` | [DeliveryMap](endpoints/seller-deliveryapi/DeliveryMap.md) |
| POST | `/v1/delivery/point/info` | [DeliveryPointInfo](endpoints/seller-deliveryapi/DeliveryPointInfo.md) |
| POST | `/v1/delivery/point/list` | [DeliveryAPI_DeliveryPointList](endpoints/seller-deliveryapi/DeliveryAPI_DeliveryPointList.md) |
| POST | `/v1/order/cancel` | [OrderAPI_OrderCancel](endpoints/seller-orderapi/OrderAPI_OrderCancel.md) |
| POST | `/v1/order/cancel/check` | [OrderAPI_OrderCancelCheck](endpoints/seller-orderapi/OrderAPI_OrderCancelCheck.md) |
| POST | `/v1/order/cancel/status` | [OrderAPI_OrderCancelStatus](endpoints/seller-orderapi/OrderAPI_OrderCancelStatus.md) |
| POST | `/v1/order/code/get` | [OrderAPI_OrderCodeGet](endpoints/seller-orderapi/OrderAPI_OrderCodeGet.md) |
| POST | `/v1/posting/cancel` | [PostingAPI_PostingCancel](endpoints/seller-fbopostingapi/PostingAPI_PostingCancel.md) |
| POST | `/v1/posting/cancel/status` | [PostingAPI_PostingCancelStatus](endpoints/seller-fbopostingapi/PostingAPI_PostingCancelStatus.md) |
| POST | `/v1/posting/marks` | [PostingAPI_PostingMarks](endpoints/seller-fbopostingapi/PostingAPI_PostingMarks.md) |
| POST | `/v2/delivery/checkout` | [DeliveryCheckout](endpoints/seller-deliveryapi/DeliveryCheckout.md) |
| POST | `/v2/order/create` | [OrderAPI_OrderCreate](endpoints/seller-orderapi/OrderAPI_OrderCreate.md) |

### Premium-методы

| Метод | Путь | operationId |
|---|---|---|
| POST | `/v1/analytics/data` | [AnalyticsAPI_AnalyticsGetData](endpoints/seller-premium/AnalyticsAPI_AnalyticsGetData.md) |
| POST | `/v1/analytics/product-queries` | [AnalyticsAPI_AnalyticsProductQueries](endpoints/seller-premium/AnalyticsAPI_AnalyticsProductQueries.md) |
| POST | `/v1/analytics/product-queries/details` | [AnalyticsAPI_AnalyticsProductQueriesDetails](endpoints/seller-premium/AnalyticsAPI_AnalyticsProductQueriesDetails.md) |
| POST | `/v1/chat/send/message` | [ChatAPI_ChatSendMessage](endpoints/seller-premium/ChatAPI_ChatSendMessage.md) |
| POST | `/v1/chat/start` | [ChatAPI_ChatStart](endpoints/seller-premium/ChatAPI_ChatStart.md) |
| POST | `/v1/finance/realization/by-day` | [FinanceAPI_GetRealizationByDayReportV1](endpoints/seller-premium/FinanceAPI_GetRealizationByDayReportV1.md) |
| POST | `/v1/product/prices/details` | [ProductPricesDetails](endpoints/seller-premium/ProductPricesDetails.md) |
| POST | `/v1/search-queries/text` | [SearchQueriesAPI_SearchQueriesText](endpoints/seller-premium/SearchQueriesAPI_SearchQueriesText.md) |
| POST | `/v1/search-queries/top` | [SearchQueriesAPI_SearchQueriesTop](endpoints/seller-premium/SearchQueriesAPI_SearchQueriesTop.md) |
| POST | `/v2/chat/read` | [ChatAPI_ChatReadV2](endpoints/seller-premium/ChatAPI_ChatReadV2.md) |

### Базовые методы

| Метод | Путь | operationId |
|---|---|---|
| GET | `/v1/actions` | [Promos](endpoints/seller-promos/Promos.md) |
| POST | `/v1/actions/candidates` ⚠️ | [PromosCandidates](endpoints/seller-promos/PromosCandidates.md) |
| POST | `/v1/actions/discounts-task/approve` | [promos_task_approve](endpoints/seller-promos/promos_task_approve.md) |
| POST | `/v1/actions/discounts-task/decline` | [promos_task_decline](endpoints/seller-promos/promos_task_decline.md) |
| POST | `/v1/actions/discounts-task/list` | [promos_task_list](endpoints/seller-promos/promos_task_list.md) |
| POST | `/v1/actions/products` ⚠️ | [PromosProducts](endpoints/seller-promos/PromosProducts.md) |
| POST | `/v1/actions/products/activate` ⚠️ | [PromosProductsActivate](endpoints/seller-promos/PromosProductsActivate.md) |
| POST | `/v1/actions/products/deactivate` ⚠️ | [PromosProductsDeactivate](endpoints/seller-promos/PromosProductsDeactivate.md) |
| POST | `/v1/actions/products/update` | [ActionsProductsUpdate](endpoints/seller-promos/ActionsProductsUpdate.md) |
| POST | `/v1/analytics/stocks` | [AnalyticsAPI_AnalyticsStocks](endpoints/seller-analyticsapi/AnalyticsAPI_AnalyticsStocks.md) |
| POST | `/v1/analytics/turnover/stocks` | [AnalyticsAPI_StocksTurnover](endpoints/seller-analyticsapi/AnalyticsAPI_StocksTurnover.md) |
| POST | `/v1/assembly/carriage/posting/list` | [AssemblyCarriagePostingList](endpoints/seller-deliveryfbs/AssemblyCarriagePostingList.md) |
| POST | `/v1/assembly/carriage/product/list` | [AssemblyCarriageProductList](endpoints/seller-deliveryfbs/AssemblyCarriageProductList.md) |
| POST | `/v1/assembly/fbs/posting/list` | [AssemblyFbsPostingList](endpoints/seller-deliveryfbs/AssemblyFbsPostingList.md) |
| POST | `/v1/assembly/fbs/product/list` | [AssemblyFbsProductList](endpoints/seller-deliveryfbs/AssemblyFbsProductList.md) |
| POST | `/v1/barcode/add` | [add-barcode](endpoints/seller-barcodeapi/add-barcode.md) |
| POST | `/v1/barcode/delete` | [BarcodeDelete](endpoints/seller-barcodeapi/BarcodeDelete.md) |
| POST | `/v1/barcode/generate` | [generate-barcode](endpoints/seller-barcodeapi/generate-barcode.md) |
| POST | `/v1/brand/company-certification/list` | [BrandAPI_BrandCompanyCertificationList](endpoints/seller-brandapi/BrandAPI_BrandCompanyCertificationList.md) |
| POST | `/v1/cargoes-label/create` | [CargoesAPI_CargoesLabelCreate](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesLabelCreate.md) |
| POST | `/v1/cargoes-label/get` | [CargoesAPI_CargoesLabelGet](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesLabelGet.md) |
| POST | `/v1/cargoes/create` | [CargoesAPI_CargoesCreate](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesCreate.md) |
| POST | `/v1/cargoes/delete` | [CargoesAPI_CargoesDelete](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesDelete.md) |
| POST | `/v1/cargoes/delete/status` | [CargoesAPI_CargoesDeleteStatus](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesDeleteStatus.md) |
| POST | `/v1/cargoes/get` | [CargoesGet](endpoints/seller-fbosupplyrequest/CargoesGet.md) |
| POST | `/v1/cargoes/label/transport-by-order/create` | [CargoesLabelTransportByOrderCreate](endpoints/seller-fbotransport/CargoesLabelTransportByOrderCreate.md) |
| POST | `/v1/cargoes/label/transport-by-order/status` | [CargoesLabelTransportByOrderStatus](endpoints/seller-fbotransport/CargoesLabelTransportByOrderStatus.md) |
| POST | `/v1/cargoes/label/transport/create` | [CargoesLabelTransportCreate](endpoints/seller-fbotransport/CargoesLabelTransportCreate.md) |
| POST | `/v1/cargoes/label/transport/status` | [CargoesLabelTransportStatus](endpoints/seller-fbotransport/CargoesLabelTransportStatus.md) |
| POST | `/v1/cargoes/rules/get` | [CargoesAPI_CargoesRulesGet](endpoints/seller-fbosupplyrequest/CargoesAPI_CargoesRulesGet.md) |
| POST | `/v1/cargoes/supplies/get` | [CargoesSuppliesGet](endpoints/seller-fbotransport/CargoesSuppliesGet.md) |
| POST | `/v1/cargoes/transport/activate` | [CargoesTransportActivate](endpoints/seller-fbotransport/CargoesTransportActivate.md) |
| POST | `/v1/cargoes/transport/activate/status` | [CargoesTransportActivateStatus](endpoints/seller-fbotransport/CargoesTransportActivateStatus.md) |
| POST | `/v1/cargoes/transport/bind` | [CargoesTransportBind](endpoints/seller-fbotransport/CargoesTransportBind.md) |
| POST | `/v1/cargoes/transport/bind/status` | [CargoesTransportBindStatus](endpoints/seller-fbotransport/CargoesTransportBindStatus.md) |
| POST | `/v1/cargoes/transport/create` | [CargoesTransportCreate](endpoints/seller-fbotransport/CargoesTransportCreate.md) |
| POST | `/v1/cargoes/transport/create/status` | [CargoesTransportCreateStatus](endpoints/seller-fbotransport/CargoesTransportCreateStatus.md) |
| POST | `/v1/carriage/act-discrepancy/pdf` | [CarriageActDiscrepancyPDF](endpoints/seller-deliveryfbs/CarriageActDiscrepancyPDF.md) |
| POST | `/v1/carriage/approve` | [CarriageAPI_CarriageApprove](endpoints/seller-deliveryfbs/CarriageAPI_CarriageApprove.md) |
| POST | `/v1/carriage/cancel` | [CarriageAPI_CarriageCancel](endpoints/seller-deliveryfbs/CarriageAPI_CarriageCancel.md) |
| POST | `/v1/carriage/courier-contact/get` | [CarriageCourierContactGet](endpoints/seller-deliveryfbs/CarriageCourierContactGet.md) |
| POST | `/v1/carriage/courier-contact/set` | [CarriageCourierContactSet](endpoints/seller-deliveryfbs/CarriageCourierContactSet.md) |
| POST | `/v1/carriage/create` | [CarriageAPI_CarriageCreate](endpoints/seller-deliveryfbs/CarriageAPI_CarriageCreate.md) |
| POST | `/v1/carriage/delivery/list` | [CarriageAPI_CarriageDeliveryList](endpoints/seller-deliveryfbs/CarriageAPI_CarriageDeliveryList.md) |
| POST | `/v1/carriage/ettn/status` | [CarriageEttnStatus](endpoints/seller-deliveryfbs/CarriageEttnStatus.md) |
| POST | `/v1/carriage/get` | [CarriageGet](endpoints/seller-deliveryfbs/CarriageGet.md) |
| POST | `/v1/carriage/pass/create` | [carriagePassCreate](endpoints/seller-pass/carriagePassCreate.md) |
| POST | `/v1/carriage/pass/delete` | [carriagePassDelete](endpoints/seller-pass/carriagePassDelete.md) |
| POST | `/v1/carriage/pass/update` | [carriagePassUpdate](endpoints/seller-pass/carriagePassUpdate.md) |
| POST | `/v1/carriage/set-postings` | [CarriageAPI_SetPostings](endpoints/seller-deliveryfbs/CarriageAPI_SetPostings.md) |
| POST | `/v1/chat/send/file` | [ChatAPI_ChatSendFile](endpoints/seller-chatapi/ChatAPI_ChatSendFile.md) |
| POST | `/v1/cluster/list` | [SupplyDraftAPI_DraftClusterList](endpoints/seller-fbosupplyrequest/SupplyDraftAPI_DraftClusterList.md) |
| POST | `/v1/delivery-method/list` | [WarehouseAPI_DeliveryMethodList](endpoints/seller-warehouseapi/WarehouseAPI_DeliveryMethodList.md) |
| POST | `/v1/delivery-method/return/settings/get` | [GetDeliveryMethodReturnSettingsV1](endpoints/seller-warehouseapi/GetDeliveryMethodReturnSettingsV1.md) |
| POST | `/v1/description-category/attribute` | [DescriptionCategoryAPI_GetAttributes](endpoints/seller-categoryapi/DescriptionCategoryAPI_GetAttributes.md) |
| POST | `/v1/description-category/attribute/values` | [DescriptionCategoryAPI_GetAttributeValues](endpoints/seller-categoryapi/DescriptionCategoryAPI_GetAttributeValues.md) |
| POST | `/v1/description-category/attribute/values/search` | [DescriptionCategoryAPI_SearchAttributeValues](endpoints/seller-categoryapi/DescriptionCategoryAPI_SearchAttributeValues.md) |
| POST | `/v1/description-category/tree` | [DescriptionCategoryAPI_GetTree](endpoints/seller-categoryapi/DescriptionCategoryAPI_GetTree.md) |
| POST | `/v1/draft/crossdock/create` | [DraftCrossdockCreate](endpoints/seller-fbosupplyrequest/DraftCrossdockCreate.md) |
| POST | `/v1/draft/direct/create` | [DraftDirectCreate](endpoints/seller-fbosupplyrequest/DraftDirectCreate.md) |
| POST | `/v1/draft/multi-cluster/create` | [DraftMultiClusterCreate](endpoints/seller-fbosupplyrequest/DraftMultiClusterCreate.md) |
| POST | `/v1/fbs/posting/product/exemplar/update` | [PostingAPI_FbsPostingProductExemplarUpdate](endpoints/seller-fbs-rfbsmarks/PostingAPI_FbsPostingProductExemplarUpdate.md) |
| POST | `/v1/finance/balance` | [GetFinanceBalanceV1](endpoints/seller-reportapi/GetFinanceBalanceV1.md) |
| POST | `/v1/finance/cash-flow-statement/list` ⚠️ | [FinanceAPI_FinanceCashFlowStatementList](endpoints/seller-reportapi/FinanceAPI_FinanceCashFlowStatementList.md) |
| POST | `/v1/finance/compensation` | [ReportAPI_GetCompensationReport](endpoints/seller-financeapi/ReportAPI_GetCompensationReport.md) |
| POST | `/v1/finance/decompensation` | [ReportAPI_GetDecompensationReport](endpoints/seller-financeapi/ReportAPI_GetDecompensationReport.md) |
| POST | `/v1/finance/document-b2b-sales` | [ReportAPI_CreateDocumentB2BSalesReport](endpoints/seller-financeapi/ReportAPI_CreateDocumentB2BSalesReport.md) |
| POST | `/v1/finance/document-b2b-sales/json` | [ReportAPI_CreateDocumentB2BSalesJSONReport](endpoints/seller-financeapi/ReportAPI_CreateDocumentB2BSalesJSONReport.md) |
| POST | `/v1/finance/mutual-settlement` | [ReportAPI_CreateMutualSettlementReport](endpoints/seller-financeapi/ReportAPI_CreateMutualSettlementReport.md) |
| POST | `/v1/finance/products/buyout` | [GetFinanceProductsBuyout](endpoints/seller-financeapi/GetFinanceProductsBuyout.md) |
| POST | `/v1/finance/realization/posting` ⚠️ | [FinanceAPI_GetRealizationReportV1](endpoints/seller-financeapi/FinanceAPI_GetRealizationReportV1.md) |
| POST | `/v1/invoice/delete` | [invoice_delete](endpoints/seller-supplierapi/invoice_delete.md) |
| POST | `/v1/invoice/file/upload` | [invoice_upload](endpoints/seller-supplierapi/invoice_upload.md) |
| POST | `/v1/notification/check` | [CheckNotification](endpoints/seller-notification/CheckNotification.md) |
| POST | `/v1/notification/delete` | [DeleteNotification](endpoints/seller-notification/DeleteNotification.md) |
| POST | `/v1/notification/enable` | [EnableNotification](endpoints/seller-notification/EnableNotification.md) |
| POST | `/v1/notification/list` | [NotificationList](endpoints/seller-notification/NotificationList.md) |
| POST | `/v1/notification/push-type/list` | [GetNotificationPushTypeList](endpoints/seller-notification/GetNotificationPushTypeList.md) |
| POST | `/v1/notification/set` | [SetNotification](endpoints/seller-notification/SetNotification.md) |
| POST | `/v1/notification/update` | [UpdateNotification](endpoints/seller-notification/UpdateNotification.md) |
| POST | `/v1/pass/list` | [PassList](endpoints/seller-pass/PassList.md) |
| POST | `/v1/polygon/bind` | [PolygonAPI_BindPolygon](endpoints/seller-polygonapi/PolygonAPI_BindPolygon.md) |
| POST | `/v1/polygon/create` | [PolygonAPI_CreatePolygon](endpoints/seller-polygonapi/PolygonAPI_CreatePolygon.md) |
| POST | `/v1/polygon/delete` | [PolygonDelete](endpoints/seller-polygonapi/PolygonDelete.md) |
| POST | `/v1/polygon/list` | [PolygonList](endpoints/seller-polygonapi/PolygonList.md) |
| POST | `/v1/polygon/time/coordinates/update` | [PolygonTimeCoordinatesUpdate](endpoints/seller-polygonapi/PolygonTimeCoordinatesUpdate.md) |
| POST | `/v1/polygon/time/set` | [PolygonTimeSet](endpoints/seller-polygonapi/PolygonTimeSet.md) |
| POST | `/v1/posting/carriage-available/list` | [PostingAPI_GetCarriageAvailableList](endpoints/seller-deliveryfbs/PostingAPI_GetCarriageAvailableList.md) |
| POST | `/v1/posting/cutoff/set` ⚠️ | [PostingAPI_SetPostingCutoff](endpoints/seller-deliveryrfbs/PostingAPI_SetPostingCutoff.md) |
| POST | `/v1/posting/digital/codes/upload` | [UploadPostingCodes](endpoints/seller-digital/UploadPostingCodes.md) |
| POST | `/v1/posting/digital/list` ⚠️ | [ListPostingCodes](endpoints/seller-digital/ListPostingCodes.md) |
| POST | `/v1/posting/fbo/cancel-reason/list` | [PostingAPI_GetPostingFboCancelReasonList](endpoints/seller-fbo/PostingAPI_GetPostingFboCancelReasonList.md) |
| POST | `/v1/posting/fbs/cancel-reason` | [PostingAPI_GetPostingFbsCancelReasonV1](endpoints/seller-fbs/PostingAPI_GetPostingFbsCancelReasonV1.md) |
| POST | `/v1/posting/fbs/package-label/create` ⚠️ | [PostingAPI_CreateLabelBatch](endpoints/seller-fbs/PostingAPI_CreateLabelBatch.md) |
| POST | `/v1/posting/fbs/package-label/get` ⚠️ | [PostingAPI_GetLabelBatch](endpoints/seller-fbs/PostingAPI_GetLabelBatch.md) |
| POST | `/v1/posting/fbs/pick-up-code/verify` | [PostingAPI_PostingFBSPickupCodeVerify](endpoints/seller-fbs/PostingAPI_PostingFBSPickupCodeVerify.md) |
| POST | `/v1/posting/fbs/product/traceable/attribute` | [PostingFbsProductTraceableAttribute](endpoints/seller-deliveryfbs/PostingFbsProductTraceableAttribute.md) |
| POST | `/v1/posting/fbs/restrictions` | [PostingAPI_GetRestrictions](endpoints/seller-fbs/PostingAPI_GetRestrictions.md) |
| POST | `/v1/posting/fbs/split` | [FbsSplit](endpoints/seller-deliveryfbs/FbsSplit.md) |
| POST | `/v1/posting/fbs/timeslot/change-restrictions` | [PostingAPI_PostingTimeslotChangeRestrictions](endpoints/seller-deliveryrfbs/PostingAPI_PostingTimeslotChangeRestrictions.md) |
| POST | `/v1/posting/fbs/timeslot/set` | [PostingAPI_SetPostingTimeslot](endpoints/seller-deliveryrfbs/PostingAPI_SetPostingTimeslot.md) |
| POST | `/v1/posting/fbs/traceable/split` | [PostingFbsTraceableSplit](endpoints/seller-deliveryfbs/PostingFbsTraceableSplit.md) |
| POST | `/v1/posting/global/etgb` | [PostingAPI_GetEtgb](endpoints/seller-fbs/PostingAPI_GetEtgb.md) |
| POST | `/v1/posting/unpaid-legal/product/list` | [PostingAPI_UnpaidLegalProductList](endpoints/seller-fbs/PostingAPI_UnpaidLegalProductList.md) |
| POST | `/v1/pricing-strategy/competitors/list` | [pricing_competitors](endpoints/seller-pricingstrategyapi/pricing_competitors.md) |
| POST | `/v1/pricing-strategy/create` | [pricing_create](endpoints/seller-pricingstrategyapi/pricing_create.md) |
| POST | `/v1/pricing-strategy/delete` | [pricing_delete](endpoints/seller-pricingstrategyapi/pricing_delete.md) |
| POST | `/v1/pricing-strategy/info` | [pricing_info](endpoints/seller-pricingstrategyapi/pricing_info.md) |
| POST | `/v1/pricing-strategy/list` | [pricing_list](endpoints/seller-pricingstrategyapi/pricing_list.md) |
| POST | `/v1/pricing-strategy/product/info` | [pricing_items-info](endpoints/seller-pricingstrategyapi/pricing_items-info.md) |
| POST | `/v1/pricing-strategy/products/add` | [pricing_items-add](endpoints/seller-pricingstrategyapi/pricing_items-add.md) |
| POST | `/v1/pricing-strategy/products/delete` | [pricing_items-delete](endpoints/seller-pricingstrategyapi/pricing_items-delete.md) |
| POST | `/v1/pricing-strategy/products/list` | [pricing_items-list](endpoints/seller-pricingstrategyapi/pricing_items-list.md) |
| POST | `/v1/pricing-strategy/status` | [pricing_status](endpoints/seller-pricingstrategyapi/pricing_status.md) |
| POST | `/v1/pricing-strategy/strategy-ids-by-product-ids` | [pricing_ids](endpoints/seller-pricingstrategyapi/pricing_ids.md) |
| POST | `/v1/pricing-strategy/update` | [pricing_update](endpoints/seller-pricingstrategyapi/pricing_update.md) |
| POST | `/v1/product/action/timer/status` | [ProductAPI_ActionTimerStatus](endpoints/seller-prices-stocksapi/ProductAPI_ActionTimerStatus.md) |
| POST | `/v1/product/action/timer/update` | [ProductAPI_ActionTimerUpdate](endpoints/seller-prices-stocksapi/ProductAPI_ActionTimerUpdate.md) |
| POST | `/v1/product/archive` | [ProductAPI_ProductArchive](endpoints/seller-productapi/ProductAPI_ProductArchive.md) |
| POST | `/v1/product/attributes/update` | [ProductAPI_ProductUpdateAttributes](endpoints/seller-productapi/ProductAPI_ProductUpdateAttributes.md) |
| GET | `/v1/product/certificate/accordance-types` | [ProductAPI_ProductCertificateAccordanceTypes](endpoints/seller-certificationapi/ProductAPI_ProductCertificateAccordanceTypes.md) |
| POST | `/v1/product/certificate/bind` | [ProductAPI_ProductCertificateBind](endpoints/seller-certificationapi/ProductAPI_ProductCertificateBind.md) |
| POST | `/v1/product/certificate/create` ⚠️ | [ProductAPI_ProductCertificateCreate](endpoints/seller-certificationapi/ProductAPI_ProductCertificateCreate.md) |
| POST | `/v1/product/certificate/delete` | [CertificateDelete](endpoints/seller-certificationapi/CertificateDelete.md) |
| POST | `/v1/product/certificate/info` | [CertificateInfo](endpoints/seller-certificationapi/CertificateInfo.md) |
| POST | `/v1/product/certificate/list` | [CertificateList](endpoints/seller-certificationapi/CertificateList.md) |
| POST | `/v1/product/certificate/product_status/list` | [ProductStatusList](endpoints/seller-certificationapi/ProductStatusList.md) |
| POST | `/v1/product/certificate/products/list` ⚠️ | [CertificateProductsList](endpoints/seller-certificationapi/CertificateProductsList.md) |
| POST | `/v1/product/certificate/rejection_reasons/list` | [RejectionReasonsList](endpoints/seller-certificationapi/RejectionReasonsList.md) |
| POST | `/v1/product/certificate/status/list` | [CertificateStatusList](endpoints/seller-certificationapi/CertificateStatusList.md) |
| GET | `/v1/product/certificate/types` | [ProductAPI_ProductCertificateTypes](endpoints/seller-certificationapi/ProductAPI_ProductCertificateTypes.md) |
| POST | `/v1/product/certificate/unbind` | [CertificateUnbind](endpoints/seller-certificationapi/CertificateUnbind.md) |
| POST | `/v1/product/certification/list` | [ProductAPI_V1ProductCertificationList](endpoints/seller-certificationapi/ProductAPI_V1ProductCertificationList.md) |
| POST | `/v1/product/digital/stocks/import` | [DigitalProductAPI_StocksImport](endpoints/seller-digital/DigitalProductAPI_StocksImport.md) |
| POST | `/v1/product/import-by-sku` | [ProductAPI_ImportProductsBySKU](endpoints/seller-productapi/ProductAPI_ImportProductsBySKU.md) |
| POST | `/v1/product/import/info` | [ProductAPI_GetImportProductsInfo](endpoints/seller-productapi/ProductAPI_GetImportProductsInfo.md) |
| POST | `/v1/product/import/prices` | [ProductAPI_ImportProductsPrices](endpoints/seller-prices-stocksapi/ProductAPI_ImportProductsPrices.md) |
| POST | `/v1/product/info/description` | [ProductAPI_GetProductInfoDescription](endpoints/seller-productapi/ProductAPI_GetProductInfoDescription.md) |
| POST | `/v1/product/info/discounted` | [ProductAPI_GetProductInfoDiscounted](endpoints/seller-prices-stocksapi/ProductAPI_GetProductInfoDiscounted.md) |
| POST | `/v1/product/info/stocks-by-warehouse/fbo` | [GetProductInfoStocksByWarehouseFbo](endpoints/seller-prices-stocksapi/GetProductInfoStocksByWarehouseFbo.md) |
| POST | `/v1/product/info/stocks-by-warehouse/fbs` | [ProductAPI_ProductStocksByWarehouseFbs](endpoints/seller-prices-stocksapi/ProductAPI_ProductStocksByWarehouseFbs.md) |
| POST | `/v1/product/info/subscription` | [ProductAPI_GetProductInfoSubscription](endpoints/seller-productapi/ProductAPI_GetProductInfoSubscription.md) |
| POST | `/v1/product/info/warehouse/stocks` | [ProductInfoWarehouseStocks](endpoints/seller-prices-stocksapi/ProductInfoWarehouseStocks.md) |
| POST | `/v1/product/info/wrong-volume` | [ProductAPI_ProductInfoWrongVolume](endpoints/seller-productapi/ProductAPI_ProductInfoWrongVolume.md) |
| POST | `/v1/product/pictures/import` ⚠️ | [ProductAPI_ProductImportPictures](endpoints/seller-productapi/ProductAPI_ProductImportPictures.md) |
| POST | `/v1/product/placement-zone/info` | [ProductAPI_GetProductPlacementZoneInfo](endpoints/seller-categoryapi/ProductAPI_GetProductPlacementZoneInfo.md) |
| POST | `/v1/product/rating-by-sku` | [ProductAPI_GetProductRatingBySku](endpoints/seller-productapi/ProductAPI_GetProductRatingBySku.md) |
| POST | `/v1/product/related-sku/get` | [ProductAPI_ProductGetRelatedSKU](endpoints/seller-productapi/ProductAPI_ProductGetRelatedSKU.md) |
| POST | `/v1/product/unarchive` | [ProductAPI_ProductUnarchive](endpoints/seller-productapi/ProductAPI_ProductUnarchive.md) |
| POST | `/v1/product/update/discount` | [ProductAPI_ProductUpdateDiscount](endpoints/seller-prices-stocksapi/ProductAPI_ProductUpdateDiscount.md) |
| POST | `/v1/product/update/offer-id` | [ProductAPI_ProductUpdateOfferID](endpoints/seller-productapi/ProductAPI_ProductUpdateOfferID.md) |
| POST | `/v1/question/answer/create` | [QuestionAnswer_Create](endpoints/seller-questions-answers/QuestionAnswer_Create.md) |
| POST | `/v1/question/answer/delete` | [QuestionAnswer_Delete](endpoints/seller-questions-answers/QuestionAnswer_Delete.md) |
| POST | `/v1/question/answer/list` | [QuestionAnswer_List](endpoints/seller-questions-answers/QuestionAnswer_List.md) |
| POST | `/v1/question/change-status` | [Question_ChangeStatus](endpoints/seller-questions-answers/Question_ChangeStatus.md) |
| POST | `/v1/question/count` | [Question_Count](endpoints/seller-questions-answers/Question_Count.md) |
| POST | `/v1/question/info` | [Question_Info](endpoints/seller-questions-answers/Question_Info.md) |
| POST | `/v1/question/list` | [Question_List](endpoints/seller-questions-answers/Question_List.md) |
| POST | `/v1/question/top-sku` | [Question_TopSku](endpoints/seller-questions-answers/Question_TopSku.md) |
| POST | `/v1/rating/history` | [RatingAPI_RatingHistoryV1](endpoints/seller-sellerrating/RatingAPI_RatingHistoryV1.md) |
| POST | `/v1/rating/index/fbs/info` | [RatingAPI_GetFBSRatingIndexInfoV1](endpoints/seller-sellerrating/RatingAPI_GetFBSRatingIndexInfoV1.md) |
| POST | `/v1/rating/index/fbs/posting/list` | [RatingAPI_ListFBSRatingIndexPostingsV1](endpoints/seller-sellerrating/RatingAPI_ListFBSRatingIndexPostingsV1.md) |
| POST | `/v1/rating/summary` | [RatingAPI_RatingSummaryV1](endpoints/seller-sellerrating/RatingAPI_RatingSummaryV1.md) |
| POST | `/v1/receipts/get` | [GetReceipt](endpoints/seller-receipt/GetReceipt.md) |
| POST | `/v1/receipts/seller/list` | [ReceiptsSellerList](endpoints/seller-receipt/ReceiptsSellerList.md) |
| POST | `/v1/receipts/upload` | [UploadReceipt](endpoints/seller-receipt/UploadReceipt.md) |
| POST | `/v1/report/discounted/create` | [ReportAPI_CreateDiscountedReport](endpoints/seller-reportapi/ReportAPI_CreateDiscountedReport.md) |
| POST | `/v1/report/info` | [ReportAPI_ReportInfo](endpoints/seller-reportapi/ReportAPI_ReportInfo.md) |
| POST | `/v1/report/list` | [ReportAPI_ReportList](endpoints/seller-reportapi/ReportAPI_ReportList.md) |
| POST | `/v1/report/marked-products-sales/create` | [CreateCompanyMarkedProductsSalesReport](endpoints/seller-reportapi/CreateCompanyMarkedProductsSalesReport.md) |
| POST | `/v1/report/placement/by-products/create` | [CreatePlacementByProductsReport](endpoints/seller-reportapi/CreatePlacementByProductsReport.md) |
| POST | `/v1/report/placement/by-supplies/create` | [CreatePlacementBySuppliesReport](endpoints/seller-reportapi/CreatePlacementBySuppliesReport.md) |
| POST | `/v1/report/postings/create` | [ReportAPI_CreateCompanyPostingsReport](endpoints/seller-reportapi/ReportAPI_CreateCompanyPostingsReport.md) |
| POST | `/v1/report/products/create` | [ReportAPI_CreateCompanyProductsReport](endpoints/seller-reportapi/ReportAPI_CreateCompanyProductsReport.md) |
| POST | `/v1/report/realization/posting/create` ⚠️ | [CreateCompanyFinanceRealizationPostingReport](endpoints/seller-reportapi/CreateCompanyFinanceRealizationPostingReport.md) |
| POST | `/v1/report/warehouse/stock` | [ReportAPI_CreateStockByWarehouseReport](endpoints/seller-reportapi/ReportAPI_CreateStockByWarehouseReport.md) |
| POST | `/v1/return/giveout/barcode` | [ReturnAPI_GiveoutGetBarcode](endpoints/seller-returnapi/ReturnAPI_GiveoutGetBarcode.md) |
| POST | `/v1/return/giveout/barcode-reset` | [ReturnAPI_GiveoutBarcodeReset](endpoints/seller-returnapi/ReturnAPI_GiveoutBarcodeReset.md) |
| POST | `/v1/return/giveout/get-pdf` | [ReturnAPI_GiveoutGetPDF](endpoints/seller-returnapi/ReturnAPI_GiveoutGetPDF.md) |
| POST | `/v1/return/giveout/get-png` | [ReturnAPI_GiveoutGetPNG](endpoints/seller-returnapi/ReturnAPI_GiveoutGetPNG.md) |
| POST | `/v1/return/giveout/info` | [ReturnAPI_GiveoutInfo](endpoints/seller-returnapi/ReturnAPI_GiveoutInfo.md) |
| POST | `/v1/return/giveout/is-enabled` | [ReturnAPI_GiveoutIsEnabled](endpoints/seller-returnapi/ReturnAPI_GiveoutIsEnabled.md) |
| POST | `/v1/return/giveout/list` | [ReturnAPI_GiveoutList](endpoints/seller-returnapi/ReturnAPI_GiveoutList.md) |
| POST | `/v1/return/pass/create` | [returnPassCreate](endpoints/seller-pass/returnPassCreate.md) |
| POST | `/v1/return/pass/delete` | [returnPassDelete](endpoints/seller-pass/returnPassDelete.md) |
| POST | `/v1/return/pass/update` | [returnPassUpdate](endpoints/seller-pass/returnPassUpdate.md) |
| POST | `/v1/returns/company/fbs/info` | [returnsCompanyFBSInfo](endpoints/seller-returnapi/returnsCompanyFBSInfo.md) |
| POST | `/v1/returns/list` | [returnsList](endpoints/seller-returnsapi/returnsList.md) |
| POST | `/v1/returns/rfbs/action/set` | [ReturnsAPI_ReturnsRfbsActionSet](endpoints/seller-rfbsreturnsapi/ReturnsAPI_ReturnsRfbsActionSet.md) |
| POST | `/v1/returns/settings/utilization/history` | [UtilizationHistory](endpoints/seller-returnsapi/UtilizationHistory.md) |
| POST | `/v1/returns/settings/utilization/info` | [UtilizationInfo](endpoints/seller-returnsapi/UtilizationInfo.md) |
| POST | `/v1/returns/settings/utilization/update` | [UtilizationUpdate](endpoints/seller-returnsapi/UtilizationUpdate.md) |
| POST | `/v1/review/change-status` ⚠️ | [ReviewAPI_ReviewChangeStatus](endpoints/seller-reviewapi/ReviewAPI_ReviewChangeStatus.md) |
| POST | `/v1/review/comment/create` | [ReviewAPI_CommentCreate](endpoints/seller-reviewapi/ReviewAPI_CommentCreate.md) |
| POST | `/v1/review/comment/delete` ⚠️ | [ReviewAPI_CommentDelete](endpoints/seller-reviewapi/ReviewAPI_CommentDelete.md) |
| POST | `/v1/review/comment/list` | [ReviewAPI_CommentList](endpoints/seller-reviewapi/ReviewAPI_CommentList.md) |
| POST | `/v1/review/count` ⚠️ | [ReviewAPI_ReviewCount](endpoints/seller-reviewapi/ReviewAPI_ReviewCount.md) |
| POST | `/v1/review/info` ⚠️ | [ReviewAPI_ReviewInfo](endpoints/seller-reviewapi/ReviewAPI_ReviewInfo.md) |
| POST | `/v1/review/list` ⚠️ | [ReviewAPI_ReviewList](endpoints/seller-reviewapi/ReviewAPI_ReviewList.md) |
| POST | `/v1/roles` | [AccessAPI_RolesByToken](endpoints/seller-apikey/AccessAPI_RolesByToken.md) |
| POST | `/v1/seller/info` | [SellerAPI_SellerInfo](endpoints/seller-sellerinfo/SellerAPI_SellerInfo.md) |
| POST | `/v1/seller/ozon-logistics/info` | [SellerAPI_SellerOzonLogisticsInfo](endpoints/seller-sellerinfo/SellerAPI_SellerOzonLogisticsInfo.md) |
| GET | `/v1/supplier/available_warehouses` | [SupplierAPI_SupplierAvailableWarehouses](endpoints/seller-fbo/SupplierAPI_SupplierAvailableWarehouses.md) |
| POST | `/v1/supply-order/act/accept` | [SupplyOrderActAccept](endpoints/seller-supplyorderapi/SupplyOrderActAccept.md) |
| POST | `/v1/supply-order/act/accept/status` | [SupplyOrderActAcceptStatus](endpoints/seller-supplyorderapi/SupplyOrderActAcceptStatus.md) |
| POST | `/v1/supply-order/act/product/get` | [SupplyOrderActProductGet](endpoints/seller-supplyorderapi/SupplyOrderActProductGet.md) |
| POST | `/v1/supply-order/act/summary/get` | [SupplyOrderActSummaryGet](endpoints/seller-supplyorderapi/SupplyOrderActSummaryGet.md) |
| POST | `/v1/supply-order/bundle` | [SupplyOrderBundle](endpoints/seller-fbo/SupplyOrderBundle.md) |
| POST | `/v1/supply-order/cancel` | [SupplyOrderAPI_SupplyOrderCancel](endpoints/seller-fbosupplyrequest/SupplyOrderAPI_SupplyOrderCancel.md) |
| POST | `/v1/supply-order/cancel/status` | [SupplyOrderAPI_SupplyOrderCancelStatus](endpoints/seller-fbosupplyrequest/SupplyOrderAPI_SupplyOrderCancelStatus.md) |
| POST | `/v1/supply-order/content/update` | [SupplyOrderAPI_SupplyOrderContentUpdate](endpoints/seller-fbosupplyrequest/SupplyOrderAPI_SupplyOrderContentUpdate.md) |
| POST | `/v1/supply-order/content/update/status` | [SupplyOrderAPI_SupplyOrderContentUpdateStatus](endpoints/seller-fbosupplyrequest/SupplyOrderAPI_SupplyOrderContentUpdateStatus.md) |
| POST | `/v1/supply-order/content/update/validation` | [SupplyOrderContentUpdateValidation](endpoints/seller-fbosupplyrequest/SupplyOrderContentUpdateValidation.md) |
| POST | `/v1/supply-order/details` | [SupplyOrderAPI_SupplyOrderDetails](endpoints/seller-fbo/SupplyOrderAPI_SupplyOrderDetails.md) |
| POST | `/v1/supply-order/pass/create` | [SupplyOrderAPI_SupplyOrderPassCreate](endpoints/seller-fbo/SupplyOrderAPI_SupplyOrderPassCreate.md) |
| POST | `/v1/supply-order/pass/status` | [SupplyOrderAPI_SupplyOrderPassStatus](endpoints/seller-fbo/SupplyOrderAPI_SupplyOrderPassStatus.md) |
| POST | `/v1/supply-order/status/counter` | [SupplyOrderAPI_SupplyOrderStatusCounter](endpoints/seller-fbo/SupplyOrderAPI_SupplyOrderStatusCounter.md) |
| POST | `/v1/supply-order/timeslot/get` | [SupplyOrderAPI_GetSupplyOrderTimeslots](endpoints/seller-fbo/SupplyOrderAPI_GetSupplyOrderTimeslots.md) |
| POST | `/v1/supply-order/timeslot/status` | [SupplyOrderAPI_GetSupplyOrderTimeslotStatus](endpoints/seller-fbo/SupplyOrderAPI_GetSupplyOrderTimeslotStatus.md) |
| POST | `/v1/supply-order/timeslot/update` | [SupplyOrderAPI_UpdateSupplyOrderTimeslot](endpoints/seller-fbo/SupplyOrderAPI_UpdateSupplyOrderTimeslot.md) |
| POST | `/v1/warehouse/archive` | [ArchiveWarehouseFBS](endpoints/seller-warehouseapi/ArchiveWarehouseFBS.md) |
| POST | `/v1/warehouse/erfbs/aggregator/create` | [WarehouseERFBSAggregatorCreate](endpoints/seller-rfbswarehousesetup/WarehouseERFBSAggregatorCreate.md) |
| POST | `/v1/warehouse/erfbs/aggregator/delivery-method/update` | [WarehouseERFBSAggregatorDeliveryMethodUpdate](endpoints/seller-rfbswarehousesetup/WarehouseERFBSAggregatorDeliveryMethodUpdate.md) |
| POST | `/v1/warehouse/erfbs/non-integrated/create` | [WarehouseERFBSNonIntegratedCreate](endpoints/seller-rfbswarehousesetup/WarehouseERFBSNonIntegratedCreate.md) |
| POST | `/v1/warehouse/erfbs/non-integrated/delivery-method/update` | [WarehouseERFBSNonIntegratedDeliveryMethodUpdate](endpoints/seller-rfbswarehousesetup/WarehouseERFBSNonIntegratedDeliveryMethodUpdate.md) |
| POST | `/v1/warehouse/erfbs/update` | [WarehouseERFBSUpdate](endpoints/seller-rfbswarehousesetup/WarehouseERFBSUpdate.md) |
| POST | `/v1/warehouse/fbo/list` | [SupplyDraftAPI_DraftGetWarehouseFboList](endpoints/seller-fbosupplyrequest/SupplyDraftAPI_DraftGetWarehouseFboList.md) |
| POST | `/v1/warehouse/fbo/seller/list` | [WarehouseFboSellerList](endpoints/seller-fbosupplyrequest/WarehouseFboSellerList.md) |
| POST | `/v1/warehouse/fbs/create` | [WarehouseAPI_CreateWarehouseFBS](endpoints/seller-fbswarehousesetup/WarehouseAPI_CreateWarehouseFBS.md) |
| POST | `/v1/warehouse/fbs/create/drop-off/list` | [WarehouseAPI_ListDropOffPointsForCreateFBSWarehouse](endpoints/seller-fbswarehousesetup/WarehouseAPI_ListDropOffPointsForCreateFBSWarehouse.md) |
| POST | `/v1/warehouse/fbs/create/drop-off/timeslot/list` | [WarehouseFbsCreateDropOffTimeslotList](endpoints/seller-fbswarehousesetup/WarehouseFbsCreateDropOffTimeslotList.md) |
| POST | `/v1/warehouse/fbs/create/pick-up/timeslot/list` | [WarehouseFbsCreatePickUpTimeslotList](endpoints/seller-fbswarehousesetup/WarehouseFbsCreatePickUpTimeslotList.md) |
| POST | `/v1/warehouse/fbs/create/return-point/list` | [WarehouseFBSCreateReturnPointList](endpoints/seller-fbswarehousesetup/WarehouseFBSCreateReturnPointList.md) |
| POST | `/v1/warehouse/fbs/first-mile/update` | [UpdateWarehouseFBSFirstMile](endpoints/seller-fbswarehousesetup/UpdateWarehouseFBSFirstMile.md) |
| POST | `/v1/warehouse/fbs/pickup/courier/cancel` | [WarehouseFbsPickUpCourierCancel](endpoints/seller-fbswarehousesetup/WarehouseFbsPickUpCourierCancel.md) |
| POST | `/v1/warehouse/fbs/pickup/courier/create` | [WarehouseFbsPickUpCourierCreate](endpoints/seller-fbswarehousesetup/WarehouseFbsPickUpCourierCreate.md) |
| POST | `/v1/warehouse/fbs/pickup/history/list` | [WarehouseFbsPickUpHistoryList](endpoints/seller-fbswarehousesetup/WarehouseFbsPickUpHistoryList.md) |
| POST | `/v1/warehouse/fbs/pickup/planning/list` | [WarehouseFbsPickUpPlanningList](endpoints/seller-fbswarehousesetup/WarehouseFbsPickUpPlanningList.md) |
| POST | `/v1/warehouse/fbs/return-mile/check` | [WarehouseFbsReturnMileCheck](endpoints/seller-fbswarehousesetup/WarehouseFbsReturnMileCheck.md) |
| POST | `/v1/warehouse/fbs/return-mile/info` | [WarehouseFBSReturnMileInfo](endpoints/seller-fbswarehousesetup/WarehouseFBSReturnMileInfo.md) |
| POST | `/v1/warehouse/fbs/update` | [UpdateWarehouseFBS](endpoints/seller-fbswarehousesetup/UpdateWarehouseFBS.md) |
| POST | `/v1/warehouse/fbs/update/drop-off/list` | [WarehouseAPI_ListDropOffPointsForUpdateFBSWarehouse](endpoints/seller-fbswarehousesetup/WarehouseAPI_ListDropOffPointsForUpdateFBSWarehouse.md) |
| POST | `/v1/warehouse/fbs/update/drop-off/timeslot/list` | [WarehouseFbsUpdateDropOffTimeslotList](endpoints/seller-fbswarehousesetup/WarehouseFbsUpdateDropOffTimeslotList.md) |
| POST | `/v1/warehouse/fbs/update/pick-up/timeslot/list` | [WarehouseFbsUpdatePickUpTimeslotList](endpoints/seller-fbswarehousesetup/WarehouseFbsUpdatePickUpTimeslotList.md) |
| POST | `/v1/warehouse/fbs/update/return-point/list` | [WarehouseFBSUpdateReturnPointList](endpoints/seller-fbswarehousesetup/WarehouseFBSUpdateReturnPointList.md) |
| POST | `/v1/warehouse/invalid-products/get` | [WarehouseInvalidProductsGet](endpoints/seller-warehouseapi/WarehouseInvalidProductsGet.md) |
| POST | `/v1/warehouse/list` | [WarehouseAPI_WarehouseList](endpoints/seller-warehouseapi/WarehouseAPI_WarehouseList.md) |
| POST | `/v1/warehouse/operation/status` | [GetWarehouseFBSOperationStatus](endpoints/seller-warehouseapi/GetWarehouseFBSOperationStatus.md) |
| POST | `/v1/warehouse/ozon/list` | [WarehouseOZONList](endpoints/seller-fbowarehouse/WarehouseOZONList.md) |
| POST | `/v1/warehouse/rfbs/pause` | [WarehouseRfbsPause](endpoints/seller-rfbswarehousesetup/WarehouseRfbsPause.md) |
| POST | `/v1/warehouse/rfbs/unpause` | [WarehouseRfbsUnpause](endpoints/seller-rfbswarehousesetup/WarehouseRfbsUnpause.md) |
| POST | `/v1/warehouse/unarchive` | [UnarchiveWarehouseFBS](endpoints/seller-warehouseapi/UnarchiveWarehouseFBS.md) |
| POST | `/v1/warehouse/warehouses-with-invalid-products` | [WarehouseWithInvalidProducts](endpoints/seller-warehouseapi/WarehouseWithInvalidProducts.md) |
| POST | `/v2/actions/auto-add/products/candidates` | [ActionsAutoAddProductsCandidatesV2](endpoints/seller-promos/ActionsAutoAddProductsCandidatesV2.md) |
| POST | `/v2/actions/auto-add/products/delete` | [ActionsAutoAddProductsDeleteV2](endpoints/seller-promos/ActionsAutoAddProductsDeleteV2.md) |
| POST | `/v2/actions/auto-add/products/list` | [ActionsAutoAddProductsListV2](endpoints/seller-promos/ActionsAutoAddProductsListV2.md) |
| POST | `/v2/actions/auto-add/products/update` | [ActionsAutoAddProductsUpdateV2](endpoints/seller-promos/ActionsAutoAddProductsUpdateV2.md) |
| POST | `/v2/actions/candidates` | [ActionsCandidates](endpoints/seller-promos/ActionsCandidates.md) |
| POST | `/v2/actions/products` | [ActionsProducts](endpoints/seller-promos/ActionsProducts.md) |
| POST | `/v2/actions/products/deactivate` | [ActionsProductsDeactivate](endpoints/seller-promos/ActionsProductsDeactivate.md) |
| POST | `/v2/analytics/stock_on_warehouses` ⚠️ | [AnalyticsAPI_AnalyticsGetStockOnWarehousesV2](endpoints/seller-analyticsapi/AnalyticsAPI_AnalyticsGetStockOnWarehousesV2.md) |
| POST | `/v2/cargoes/create/info` | [CargoesCreateInfoV2](endpoints/seller-fbosupplyrequest/CargoesCreateInfoV2.md) |
| POST | `/v2/cargoes/delete` | [CargoesDeleteV2](endpoints/seller-fbosupplyrequest/CargoesDeleteV2.md) |
| POST | `/v2/cargoes/delete/status` | [CargoesDeleteStatusV2](endpoints/seller-fbosupplyrequest/CargoesDeleteStatusV2.md) |
| POST | `/v2/cargoes/get` | [CargoesGetV2](endpoints/seller-fbosupplyrequest/CargoesGetV2.md) |
| POST | `/v2/carriage/delivery/list` | [CarriageAPI_CarriageDeliveryListV2](endpoints/seller-deliveryfbs/CarriageAPI_CarriageDeliveryListV2.md) |
| POST | `/v2/cluster/list` | [DraftClusterList](endpoints/seller-fbosupplyrequest/DraftClusterList.md) |
| POST | `/v2/conditional-cancellation/approve` | [CancellationAPI_ConditionalCancellationApproveV2](endpoints/seller-cancellationapi/CancellationAPI_ConditionalCancellationApproveV2.md) |
| POST | `/v2/conditional-cancellation/list` | [CancellationAPI_GetConditionalCancellationListV2](endpoints/seller-cancellationapi/CancellationAPI_GetConditionalCancellationListV2.md) |
| POST | `/v2/conditional-cancellation/reject` | [CancellationAPI_ConditionalCancellationRejectV2](endpoints/seller-cancellationapi/CancellationAPI_ConditionalCancellationRejectV2.md) |
| POST | `/v2/delivery-method/list` | [WarehouseAPI_DeliveryMethodListV2](endpoints/seller-warehouseapi/WarehouseAPI_DeliveryMethodListV2.md) |
| POST | `/v2/draft/create/info` | [DraftCreateInfo](endpoints/seller-fbosupplyrequest/DraftCreateInfo.md) |
| POST | `/v2/draft/supply/create` | [DraftSupplyCreate](endpoints/seller-fbosupplyrequest/DraftSupplyCreate.md) |
| POST | `/v2/draft/supply/create/status` | [DraftSupplyCreateStatus](endpoints/seller-fbosupplyrequest/DraftSupplyCreateStatus.md) |
| POST | `/v2/draft/timeslot/info` | [DraftTimeslotInfo](endpoints/seller-fbosupplyrequest/DraftTimeslotInfo.md) |
| POST | `/v2/fbs/posting/delivered` | [PostingAPI_FbsPostingDelivered](endpoints/seller-deliveryrfbs/PostingAPI_FbsPostingDelivered.md) |
| POST | `/v2/fbs/posting/delivering` | [PostingAPI_FbsPostingDelivering](endpoints/seller-deliveryrfbs/PostingAPI_FbsPostingDelivering.md) |
| POST | `/v2/fbs/posting/last-mile` | [PostingAPI_FbsPostingLastMile](endpoints/seller-deliveryrfbs/PostingAPI_FbsPostingLastMile.md) |
| POST | `/v2/fbs/posting/tracking-number/set` | [PostingAPI_FbsPostingTrackingNumberSet](endpoints/seller-deliveryrfbs/PostingAPI_FbsPostingTrackingNumberSet.md) |
| POST | `/v2/finance/realization` ⚠️ | [FinanceAPI_GetRealizationReportV2](endpoints/seller-financeapi/FinanceAPI_GetRealizationReportV2.md) |
| POST | `/v2/invoice/create-or-update` | [InvoiceAPI_InvoiceCreateOrUpdateV2](endpoints/seller-supplierapi/InvoiceAPI_InvoiceCreateOrUpdateV2.md) |
| POST | `/v2/invoice/get` | [invoice_getV2](endpoints/seller-supplierapi/invoice_getV2.md) |
| POST | `/v2/polygon/bind` | [PolygonBind](endpoints/seller-polygonapi/PolygonBind.md) |
| POST | `/v2/posting/fbo/get` | [PostingAPI_GetFboPosting](endpoints/seller-fbo/PostingAPI_GetFboPosting.md) |
| POST | `/v2/posting/fbo/list` ⚠️ | [PostingAPI_GetFboPostingList](endpoints/seller-fbo/PostingAPI_GetFboPostingList.md) |
| POST | `/v2/posting/fbs/act/check-status` | [PostingAPI_PostingFBSActCheckStatus](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSActCheckStatus.md) |
| POST | `/v2/posting/fbs/act/create` | [PostingAPI_PostingFBSActCreate](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSActCreate.md) |
| POST | `/v2/posting/fbs/act/get-barcode` | [PostingAPI_PostingFBSGetBarcode](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSGetBarcode.md) |
| POST | `/v2/posting/fbs/act/get-barcode/text` | [PostingAPI_PostingFBSGetBarcodeText](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSGetBarcodeText.md) |
| POST | `/v2/posting/fbs/act/get-container-labels` | [PostingAPI_PostingFBSActGetContainerLabels](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSActGetContainerLabels.md) |
| POST | `/v2/posting/fbs/act/get-pdf` | [PostingAPI_PostingFBSGetAct](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSGetAct.md) |
| POST | `/v2/posting/fbs/act/get-postings` | [PostingAPI_ActPostingList](endpoints/seller-deliveryfbs/PostingAPI_ActPostingList.md) |
| POST | `/v2/posting/fbs/act/list` | [PostingAPI_FbsActList](endpoints/seller-deliveryfbs/PostingAPI_FbsActList.md) |
| POST | `/v2/posting/fbs/arbitration` | [PostingAPI_MoveFbsPostingToArbitration](endpoints/seller-fbs/PostingAPI_MoveFbsPostingToArbitration.md) |
| POST | `/v2/posting/fbs/awaiting-delivery` | [PostingAPI_MoveFbsPostingToAwaitingDelivery](endpoints/seller-fbs/PostingAPI_MoveFbsPostingToAwaitingDelivery.md) |
| POST | `/v2/posting/fbs/cancel` | [PostingAPI_CancelFbsPosting](endpoints/seller-fbs/PostingAPI_CancelFbsPosting.md) |
| POST | `/v2/posting/fbs/cancel-reason/list` | [PostingAPI_GetPostingFbsCancelReasonList](endpoints/seller-fbs/PostingAPI_GetPostingFbsCancelReasonList.md) |
| POST | `/v2/posting/fbs/digital/act/check-status` ⚠️ | [PostingAPI_PostingFBSDigitalActCheckStatus](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSDigitalActCheckStatus.md) |
| POST | `/v2/posting/fbs/digital/act/get-pdf` ⚠️ | [PostingAPI_PostingFBSGetDigitalAct](endpoints/seller-deliveryfbs/PostingAPI_PostingFBSGetDigitalAct.md) |
| POST | `/v2/posting/fbs/get-by-barcode` | [PostingAPI_GetFbsPostingByBarcode](endpoints/seller-fbs/PostingAPI_GetFbsPostingByBarcode.md) |
| POST | `/v2/posting/fbs/package-label` | [PostingAPI_PostingFBSPackageLabel](endpoints/seller-fbs/PostingAPI_PostingFBSPackageLabel.md) |
| POST | `/v2/posting/fbs/package-label/create` ⚠️ | [PostingAPI_CreateLabelBatchV2](endpoints/seller-fbs/PostingAPI_CreateLabelBatchV2.md) |
| POST | `/v2/posting/fbs/package-label/get` | [PostingFbsPackageLabelGet](endpoints/seller-fbs/PostingFbsPackageLabelGet.md) |
| POST | `/v2/posting/fbs/product/cancel` | [PostingAPI_CancelFbsPostingProduct](endpoints/seller-fbs/PostingAPI_CancelFbsPostingProduct.md) |
| POST | `/v2/posting/fbs/product/country/list` | [PostingAPI_ListCountryProductFbsPostingV2](endpoints/seller-fbs/PostingAPI_ListCountryProductFbsPostingV2.md) |
| POST | `/v2/posting/fbs/product/country/set` | [PostingAPI_SetCountryProductFbsPostingV2](endpoints/seller-fbs/PostingAPI_SetCountryProductFbsPostingV2.md) |
| GET | `/v2/product/certificate/accordance-types/list` | [CertificateAccordanceTypes](endpoints/seller-certificationapi/CertificateAccordanceTypes.md) |
| POST | `/v2/product/certificate/create` | [ProductCertificateCreate](endpoints/seller-certificationapi/ProductCertificateCreate.md) |
| POST | `/v2/product/certificate/products/list` | [ProductCertificateProductsListV2](endpoints/seller-certificationapi/ProductCertificateProductsListV2.md) |
| POST | `/v2/product/certification/list` | [ProductAPI_ProductCertificationList](endpoints/seller-certificationapi/ProductAPI_ProductCertificationList.md) |
| POST | `/v2/product/certification/options` | [ProductCertificateOptions](endpoints/seller-certificationapi/ProductCertificateOptions.md) |
| POST | `/v2/product/certification/params` | [ProductCertificateParams](endpoints/seller-certificationapi/ProductCertificateParams.md) |
| POST | `/v2/product/info/stocks-by-warehouse/fbs` | [ProductAPI_GetProductInfoStocksByWarehouseFbsV2](endpoints/seller-prices-stocksapi/ProductAPI_GetProductInfoStocksByWarehouseFbsV2.md) |
| POST | `/v2/product/pictures/import` | [ProductImportPicturesV2](endpoints/seller-productapi/ProductImportPicturesV2.md) |
| POST | `/v2/product/pictures/info` | [ProductAPI_ProductInfoPicturesV2](endpoints/seller-productapi/ProductAPI_ProductInfoPicturesV2.md) |
| POST | `/v2/products/delete` | [ProductAPI_DeleteProducts](endpoints/seller-productapi/ProductAPI_DeleteProducts.md) |
| POST | `/v2/products/stocks` | [ProductAPI_ProductsStocksV2](endpoints/seller-prices-stocksapi/ProductAPI_ProductsStocksV2.md) |
| POST | `/v2/report/returns/create` | [ReportAPI_ReportReturnsCreate](endpoints/seller-reportapi/ReportAPI_ReportReturnsCreate.md) |
| POST | `/v2/returns/rfbs/get` | [RFBSReturnsAPI_ReturnsRfbsGetV2](endpoints/seller-rfbsreturnsapi/RFBSReturnsAPI_ReturnsRfbsGetV2.md) |
| POST | `/v2/returns/rfbs/list` | [RFBSReturnsAPI_ReturnsRfbsListV2](endpoints/seller-rfbsreturnsapi/RFBSReturnsAPI_ReturnsRfbsListV2.md) |
| POST | `/v2/review/change-status` | [ReviewChangeStatusV2](endpoints/seller-reviewapi/ReviewChangeStatusV2.md) |
| POST | `/v2/review/comment/delete` | [ReviewCommentDeleteV2](endpoints/seller-reviewapi/ReviewCommentDeleteV2.md) |
| POST | `/v2/review/count` | [ReviewCountV2](endpoints/seller-reviewapi/ReviewCountV2.md) |
| POST | `/v2/review/info` | [ReviewInfoV2](endpoints/seller-reviewapi/ReviewInfoV2.md) |
| POST | `/v2/review/list` | [ReviewListV2](endpoints/seller-reviewapi/ReviewListV2.md) |
| POST | `/v2/supply-order/timeslot/list` | [SupplyOrderTimeslotList](endpoints/seller-fbo/SupplyOrderTimeslotList.md) |
| POST | `/v2/warehouse/list` | [WarehouseListV2](endpoints/seller-warehouseapi/WarehouseListV2.md) |
| POST | `/v3/chat/history` | [ChatAPI_ChatHistoryV3](endpoints/seller-chatapi/ChatAPI_ChatHistoryV3.md) |
| POST | `/v3/chat/list` | [ChatAPI_ChatListV3](endpoints/seller-chatapi/ChatAPI_ChatListV3.md) |
| POST | `/v3/finance/transaction/list` | [FinanceAPI_FinanceTransactionListV3](endpoints/seller-financeapi/FinanceAPI_FinanceTransactionListV3.md) |
| POST | `/v3/finance/transaction/totals` | [FinanceAPI_FinanceTransactionTotalV3](endpoints/seller-financeapi/FinanceAPI_FinanceTransactionTotalV3.md) |
| POST | `/v3/posting/fbo/list` | [PostingFboList](endpoints/seller-fbo/PostingFboList.md) |
| POST | `/v3/posting/fbs/get` | [PostingAPI_GetFbsPostingV3](endpoints/seller-fbs/PostingAPI_GetFbsPostingV3.md) |
| POST | `/v3/posting/fbs/list` ⚠️ | [PostingAPI_GetFbsPostingListV3](endpoints/seller-fbs/PostingAPI_GetFbsPostingListV3.md) |
| POST | `/v3/posting/fbs/package-label/create` | [PostingFbsPackageLabelCreate](endpoints/seller-fbs/PostingFbsPackageLabelCreate.md) |
| POST | `/v3/posting/fbs/unfulfilled/list` ⚠️ | [PostingAPI_GetFbsPostingUnfulfilledList](endpoints/seller-fbs/PostingAPI_GetFbsPostingUnfulfilledList.md) |
| POST | `/v3/posting/multiboxqty/set` | [PostingAPI_PostingMultiBoxQtySetV3](endpoints/seller-fbs/PostingAPI_PostingMultiBoxQtySetV3.md) |
| POST | `/v3/product/import` | [ProductAPI_ImportProductsV3](endpoints/seller-productapi/ProductAPI_ImportProductsV3.md) |
| POST | `/v3/product/info/list` | [ProductAPI_GetProductInfoList](endpoints/seller-productapi/ProductAPI_GetProductInfoList.md) |
| POST | `/v3/product/list` | [ProductAPI_GetProductList](endpoints/seller-productapi/ProductAPI_GetProductList.md) |
| POST | `/v3/supply-order/get` | [SupplyOrderGet](endpoints/seller-fbo/SupplyOrderGet.md) |
| POST | `/v3/supply-order/list` | [SupplyOrderList](endpoints/seller-fbo/SupplyOrderList.md) |
| POST | `/v4/posting/fbs/list` | [PostingFbsList](endpoints/seller-fbs/PostingFbsList.md) |
| POST | `/v4/posting/fbs/ship` | [PostingAPI_ShipFbsPostingV4](endpoints/seller-fbs-rfbsmarks/PostingAPI_ShipFbsPostingV4.md) |
| POST | `/v4/posting/fbs/ship/package` | [PostingAPI_ShipFbsPostingPackage](endpoints/seller-fbs-rfbsmarks/PostingAPI_ShipFbsPostingPackage.md) |
| POST | `/v4/posting/fbs/unfulfilled/list` | [PostingFbsUnfulfilledList](endpoints/seller-fbs/PostingFbsUnfulfilledList.md) |
| POST | `/v4/product/info/attributes` | [ProductAPI_GetProductAttributesV4](endpoints/seller-productapi/ProductAPI_GetProductAttributesV4.md) |
| POST | `/v4/product/info/limit` | [ProductAPI_GetUploadQuota](endpoints/seller-productapi/ProductAPI_GetUploadQuota.md) |
| POST | `/v4/product/info/stocks` | [ProductAPI_GetProductInfoStocks](endpoints/seller-prices-stocksapi/ProductAPI_GetProductInfoStocks.md) |
| POST | `/v5/fbs/posting/product/exemplar/status` | [PostingAPI_FbsPostingProductExemplarStatusV5](endpoints/seller-fbs-rfbsmarks/PostingAPI_FbsPostingProductExemplarStatusV5.md) |
| POST | `/v5/fbs/posting/product/exemplar/validate` | [PostingAPI_FbsPostingProductExemplarValidateV5](endpoints/seller-fbs-rfbsmarks/PostingAPI_FbsPostingProductExemplarValidateV5.md) |
| POST | `/v5/product/info/prices` | [ProductAPI_GetProductInfoPrices](endpoints/seller-prices-stocksapi/ProductAPI_GetProductInfoPrices.md) |
| POST | `/v6/fbs/posting/product/exemplar/create-or-get` | [PostingAPI_FbsPostingProductExemplarCreateOrGetV6](endpoints/seller-fbs-rfbsmarks/PostingAPI_FbsPostingProductExemplarCreateOrGetV6.md) |
| POST | `/v6/fbs/posting/product/exemplar/set` | [PostingAPI_FbsPostingProductExemplarSetV6](endpoints/seller-fbs-rfbsmarks/PostingAPI_FbsPostingProductExemplarSetV6.md) |

### Бета-методы

| Метод | Путь | operationId |
|---|---|---|
| POST | `/v1/actions/auto-add/products/candidates` ⚠️ | [ActionsAutoAddProductsCandidates](endpoints/seller-promosbeta/ActionsAutoAddProductsCandidates.md) |
| POST | `/v1/actions/auto-add/products/delete` ⚠️ | [ActionsAutoAddProductsDelete](endpoints/seller-promosbeta/ActionsAutoAddProductsDelete.md) |
| POST | `/v1/actions/auto-add/products/list` ⚠️ | [ActionsAutoAddProductsList](endpoints/seller-promosbeta/ActionsAutoAddProductsList.md) |
| POST | `/v1/actions/auto-add/products/update` ⚠️ | [ActionsAutoAddProductsUpdate](endpoints/seller-promosbeta/ActionsAutoAddProductsUpdate.md) |
| POST | `/v1/analytics/category/comparison` | [AnalyticsCategoryComparison](endpoints/seller-betamethod/AnalyticsCategoryComparison.md) |
| POST | `/v1/analytics/decommissioned-goods` | [AnalyticsDecommissionedGoods](endpoints/seller-betamethod/AnalyticsDecommissionedGoods.md) |
| POST | `/v1/analytics/local-sale/clusters-items/info` | [AnalyticsLocalSaleClustersItemsInfo](endpoints/seller-betamethod/AnalyticsLocalSaleClustersItemsInfo.md) |
| POST | `/v1/analytics/local-sale/items-clusters/info` | [AnalyticsLocalSaleItemsClustersInfo](endpoints/seller-betamethod/AnalyticsLocalSaleItemsClustersInfo.md) |
| POST | `/v1/analytics/local-sale/total` | [AnalyticsLocalSaleTotal](endpoints/seller-betamethod/AnalyticsLocalSaleTotal.md) |
| POST | `/v1/analytics/manage/stocks` | [AnalyticsAPI_ManageStocks](endpoints/seller-betamethod/AnalyticsAPI_ManageStocks.md) |
| POST | `/v1/carriage/container/approve` | [CarriageContainerApprove](endpoints/seller-carriageapi/CarriageContainerApprove.md) |
| POST | `/v1/carriage/container/cancel` | [CarriageContainerCancel](endpoints/seller-carriageapi/CarriageContainerCancel.md) |
| POST | `/v1/carriage/container/create` | [CarriageContainerCreate](endpoints/seller-carriageapi/CarriageContainerCreate.md) |
| POST | `/v1/carriage/container/document/get` | [CarriageContainerDocumentGet](endpoints/seller-carriageapi/CarriageContainerDocumentGet.md) |
| POST | `/v1/carriage/container/fill` | [CarriageContainerFill](endpoints/seller-carriageapi/CarriageContainerFill.md) |
| POST | `/v1/carriage/container/get` | [CarriageContainerGet](endpoints/seller-carriageapi/CarriageContainerGet.md) |
| POST | `/v1/carriage/container/label/get` | [CarriageContainerLabelGet](endpoints/seller-carriageapi/CarriageContainerLabelGet.md) |
| POST | `/v1/carriage/container/list` | [CarriageContainerList](endpoints/seller-carriageapi/CarriageContainerList.md) |
| POST | `/v1/carriage/container/place-into` | [CarriageContainerPlaceInto](endpoints/seller-carriageapi/CarriageContainerPlaceInto.md) |
| POST | `/v1/carriage/container/remove-from` | [CarriageContainerRemoveFrom](endpoints/seller-carriageapi/CarriageContainerRemoveFrom.md) |
| POST | `/v1/carriage/container/remove-postings` | [CarriageContainerRemovePostings](endpoints/seller-carriageapi/CarriageContainerRemovePostings.md) |
| POST | `/v1/carriage/container/status/get` | [CarriageContainerStatusGet](endpoints/seller-carriageapi/CarriageContainerStatusGet.md) |
| POST | `/v1/carriage/container/task/info` | [CarriageContainerTaskInfo](endpoints/seller-carriageapi/CarriageContainerTaskInfo.md) |
| POST | `/v1/description-category/dependent-attributes` | [DescriptionCategoryDependentAttributes](endpoints/seller-betamethod/DescriptionCategoryDependentAttributes.md) |
| POST | `/v1/description-category/dependent-attributes/values` | [DescriptionCategoryDependentAttributesValues](endpoints/seller-betamethod/DescriptionCategoryDependentAttributesValues.md) |
| POST | `/v1/fbp/act-from/create` | [FbpAPI_FbpCreateAct](endpoints/seller-deliveryfbp/FbpAPI_FbpCreateAct.md) |
| POST | `/v1/fbp/act-from/get` | [FbpAPI_FbpCheckActState](endpoints/seller-deliveryfbp/FbpAPI_FbpCheckActState.md) |
| POST | `/v1/fbp/act-to/create` | [FbpAPI_FbpCreateConsignmentNote](endpoints/seller-deliveryfbp/FbpAPI_FbpCreateConsignmentNote.md) |
| POST | `/v1/fbp/act-to/get` | [FbpAPI_FbpCheckConsignmentNoteState](endpoints/seller-deliveryfbp/FbpAPI_FbpCheckConsignmentNoteState.md) |
| POST | `/v1/fbp/archive/get` | [FbpAPI_FbpArchiveGet](endpoints/seller-deliveryfbp/FbpAPI_FbpArchiveGet.md) |
| POST | `/v1/fbp/archive/list` | [FbpAPI_FbpArchiveList](endpoints/seller-deliveryfbp/FbpAPI_FbpArchiveList.md) |
| POST | `/v1/fbp/draft/direct/create` | [FbpDraftDirectCreate](endpoints/seller-draftdirectfbp/FbpDraftDirectCreate.md) |
| POST | `/v1/fbp/draft/direct/delete` | [FbpDraftDirectDelete](endpoints/seller-draftdirectfbp/FbpDraftDirectDelete.md) |
| POST | `/v1/fbp/draft/direct/product/validate` | [FbpDraftDirectProductValidate](endpoints/seller-draftdirectfbp/FbpDraftDirectProductValidate.md) |
| POST | `/v1/fbp/draft/direct/registrate` | [FbpDraftDirectRegistrate](endpoints/seller-draftdirectfbp/FbpDraftDirectRegistrate.md) |
| POST | `/v1/fbp/draft/direct/seller-dlv/create` | [FbpDraftDirectSellerDlvCreate](endpoints/seller-draftdirectfbp/FbpDraftDirectSellerDlvCreate.md) |
| POST | `/v1/fbp/draft/direct/seller-dlv/edit` | [FbpDraftDirectSellerDlvEdit](endpoints/seller-draftdirectfbp/FbpDraftDirectSellerDlvEdit.md) |
| POST | `/v1/fbp/draft/direct/timeslot/edit` | [FbpDraftDirectTimeslotEdit](endpoints/seller-draftdirectfbp/FbpDraftDirectTimeslotEdit.md) |
| POST | `/v1/fbp/draft/direct/timeslot/get` | [FbpDraftDirectGetTimeslot](endpoints/seller-draftdirectfbp/FbpDraftDirectGetTimeslot.md) |
| POST | `/v1/fbp/draft/direct/tpl-dlv/create` | [FbpAPI_FbpDraftDirectTplDlvCreate](endpoints/seller-draftdirectfbp/FbpAPI_FbpDraftDirectTplDlvCreate.md) |
| POST | `/v1/fbp/draft/direct/tpl-dlv/edit` | [FbpAPI_FbpDraftDirectTplDlvEdit](endpoints/seller-draftdirectfbp/FbpAPI_FbpDraftDirectTplDlvEdit.md) |
| POST | `/v1/fbp/draft/drop-off/create` | [FbpDraftDropOffCreate](endpoints/seller-draftdropofffbp/FbpDraftDropOffCreate.md) |
| POST | `/v1/fbp/draft/drop-off/delete` | [FbpDraftDropOffDelete](endpoints/seller-draftdropofffbp/FbpDraftDropOffDelete.md) |
| POST | `/v1/fbp/draft/drop-off/dlv/edit` | [FbpDraftDropOffDlvEdit](endpoints/seller-draftdropofffbp/FbpDraftDropOffDlvEdit.md) |
| POST | `/v1/fbp/draft/drop-off/point/list` | [FbpDraftDropOffPointList](endpoints/seller-draftdropofffbp/FbpDraftDropOffPointList.md) |
| POST | `/v1/fbp/draft/drop-off/point/timetable` | [FbpDraftDropOffPointTimetable](endpoints/seller-draftdropofffbp/FbpDraftDropOffPointTimetable.md) |
| POST | `/v1/fbp/draft/drop-off/product/validate` | [FbpDraftDropOffProductValidate](endpoints/seller-draftdropofffbp/FbpDraftDropOffProductValidate.md) |
| POST | `/v1/fbp/draft/drop-off/province/list` | [FbpDraftDropOffProvinceList](endpoints/seller-draftdropofffbp/FbpDraftDropOffProvinceList.md) |
| POST | `/v1/fbp/draft/drop-off/registrate` | [FbpDraftDropOffRegistrate](endpoints/seller-draftdropofffbp/FbpDraftDropOffRegistrate.md) |
| POST | `/v1/fbp/draft/get` | [FbpAPI_FbpDraftGet](endpoints/seller-deliveryfbpdraft/FbpAPI_FbpDraftGet.md) |
| POST | `/v1/fbp/draft/list` | [FbpAPI_FbpDraftList](endpoints/seller-deliveryfbpdraft/FbpAPI_FbpDraftList.md) |
| POST | `/v1/fbp/draft/pick-up/create` | [FbpAPI_FbpDraftPickupCreate](endpoints/seller-draftpickupfbp/FbpAPI_FbpDraftPickupCreate.md) |
| POST | `/v1/fbp/draft/pick-up/delete` | [FbpAPI_FbpDraftPickUpDelete](endpoints/seller-draftpickupfbp/FbpAPI_FbpDraftPickUpDelete.md) |
| POST | `/v1/fbp/draft/pick-up/dlv/edit` | [FbpAPI_FbpDraftPickupDlvEdit](endpoints/seller-draftpickupfbp/FbpAPI_FbpDraftPickupDlvEdit.md) |
| POST | `/v1/fbp/draft/pick-up/product/validate` | [FbpAPI_FbpDraftPickUpProductValidate](endpoints/seller-draftpickupfbp/FbpAPI_FbpDraftPickUpProductValidate.md) |
| POST | `/v1/fbp/draft/pick-up/registrate` | [FbpDraftPickUpRegistrate](endpoints/seller-draftpickupfbp/FbpDraftPickUpRegistrate.md) |
| POST | `/v1/fbp/label/create` | [FbpAPI_FbpCreateLabel](endpoints/seller-deliveryfbp/FbpAPI_FbpCreateLabel.md) |
| POST | `/v1/fbp/label/get` | [FbpAPI_FbpGetLabel](endpoints/seller-deliveryfbp/FbpAPI_FbpGetLabel.md) |
| POST | `/v1/fbp/order/direct/cancel` | [FbpAPI_FbpOrderDirectCancel](endpoints/seller-orderdirectfbp/FbpAPI_FbpOrderDirectCancel.md) |
| POST | `/v1/fbp/order/direct/seller-dlv/edit` | [FbpAPI_FbpOrderDirectSellerDlvEdit](endpoints/seller-orderdirectfbp/FbpAPI_FbpOrderDirectSellerDlvEdit.md) |
| POST | `/v1/fbp/order/direct/timeslot/edit` | [FbpAPI_FbpEditTimeslot](endpoints/seller-orderdirectfbp/FbpAPI_FbpEditTimeslot.md) |
| POST | `/v1/fbp/order/direct/timeslot/list` | [FbpAPI_FbpAvailableTimeslotList](endpoints/seller-orderdirectfbp/FbpAPI_FbpAvailableTimeslotList.md) |
| POST | `/v1/fbp/order/direct/tpl-dlv/edit` | [FbpOrderDirectTplDlvEdit](endpoints/seller-orderdirectfbp/FbpOrderDirectTplDlvEdit.md) |
| POST | `/v1/fbp/order/drop-off/cancel` | [FbpAPI_FbpOrderDropOffCancel](endpoints/seller-orderdropofffbp/FbpAPI_FbpOrderDropOffCancel.md) |
| POST | `/v1/fbp/order/drop-off/dlv/edit` | [FbpAPI_FbpOrderDropOffDlvEdit](endpoints/seller-orderdropofffbp/FbpAPI_FbpOrderDropOffDlvEdit.md) |
| POST | `/v1/fbp/order/drop-off/timetable` | [FbpAPI_FbpOrderDropOffTimetable](endpoints/seller-orderdropofffbp/FbpAPI_FbpOrderDropOffTimetable.md) |
| POST | `/v1/fbp/order/get` | [FbpAPI_FbpOrderGet](endpoints/seller-deliveryfbp/FbpAPI_FbpOrderGet.md) |
| POST | `/v1/fbp/order/list` | [FbpAPI_FbpOrderList](endpoints/seller-deliveryfbp/FbpAPI_FbpOrderList.md) |
| POST | `/v1/fbp/order/pick-up/cancel` | [FbpAPI_FbpOrderPickUpCancel](endpoints/seller-orderpickupfbp/FbpAPI_FbpOrderPickUpCancel.md) |
| POST | `/v1/fbp/order/pick-up/dlv/edit` | [FbpAPI_FbpOrderPickUpDlvEdit](endpoints/seller-orderpickupfbp/FbpAPI_FbpOrderPickUpDlvEdit.md) |
| POST | `/v1/fbp/warehouse/list` | [FbpWarehouseList](endpoints/seller-deliveryfbpdraft/FbpWarehouseList.md) |
| POST | `/v1/finance/accrual/by-day` | [GetFinanceAccrualByDay](endpoints/seller-betamethod/GetFinanceAccrualByDay.md) |
| POST | `/v1/finance/accrual/postings` | [GetFinanceAccrualPostings](endpoints/seller-betamethod/GetFinanceAccrualPostings.md) |
| POST | `/v1/finance/accrual/types` | [GetFinanceAccrualTypes](endpoints/seller-betamethod/GetFinanceAccrualTypes.md) |
| POST | `/v1/posting/fbp/get` | [GetFbpPosting](endpoints/seller-betamethod/GetFbpPosting.md) |
| POST | `/v1/posting/fbp/list` | [PostingFbpList](endpoints/seller-deliveryfbp/PostingFbpList.md) |
| POST | `/v1/product/marking/gtin/add` | [ProductMarketingGtinAdd](endpoints/seller-productmarking/ProductMarketingGtinAdd.md) |
| POST | `/v1/product/marking/gtin/delete` | [ProductMarketingGtinDelete](endpoints/seller-productmarking/ProductMarketingGtinDelete.md) |
| POST | `/v1/product/marking/info/list` | [ProductMarketingInfoList](endpoints/seller-productmarking/ProductMarketingInfoList.md) |
| POST | `/v1/product/mismatches/list` | [ProductMismatchesList](endpoints/seller-betamethod/ProductMismatchesList.md) |
| POST | `/v1/product/stairway-discount/by-quantity/get` | [ProductAPI_GetProductStairwayDiscountByQuantity](endpoints/seller-betamethod/ProductAPI_GetProductStairwayDiscountByQuantity.md) |
| POST | `/v1/product/stairway-discount/by-quantity/set` | [ProductAPI_SetProductStairwayDiscountByQuantity](endpoints/seller-betamethod/ProductAPI_SetProductStairwayDiscountByQuantity.md) |
| POST | `/v1/product/visibility/info` | [ProductVisibilityInfo](endpoints/seller-betamethod/ProductVisibilityInfo.md) |
| POST | `/v1/product/visibility/set` | [ProductVisibilitySet](endpoints/seller-betamethod/ProductVisibilitySet.md) |
| POST | `/v1/removal/from-stock/list` | [GetSupplierReturnsSummaryReport](endpoints/seller-betamethod/GetSupplierReturnsSummaryReport.md) |
| POST | `/v1/removal/from-supply/list` | [GetSupplyReturnsSummaryReport](endpoints/seller-betamethod/GetSupplyReturnsSummaryReport.md) |
| POST | `/v1/report/finance/realization/list` | [ReportFinanceRealizationList](endpoints/seller-betamethod/ReportFinanceRealizationList.md) |
| POST | `/v1/report/finance/realization/number/create` | [CreateFinanceRealizationNumberReport](endpoints/seller-betamethod/CreateFinanceRealizationNumberReport.md) |
| POST | `/v1/report/finance/realization/number/posting/create` | [CreateFinanceRealizationNumberPostingReport](endpoints/seller-betamethod/CreateFinanceRealizationNumberPostingReport.md) |
| POST | `/v1/return/box/get-by-barcode` | [ReturnAPI_BoxGetByBarcode](endpoints/seller-betamethod/ReturnAPI_BoxGetByBarcode.md) |
| POST | `/v1/review/first-reviews-collection/planned-product/activate` | [ReviewFirstReviewsCollectionPlannedProductActivate](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionPlannedProductActivate.md) |
| POST | `/v1/review/first-reviews-collection/product/add` | [ReviewFirstReviewsCollectionProductAdd](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductAdd.md) |
| POST | `/v1/review/first-reviews-collection/product/delete` | [ReviewFirstReviewsCollectionProductDelete](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductDelete.md) |
| POST | `/v1/review/first-reviews-collection/product/list` | [ReviewFirstReviewsCollectionProductList](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductList.md) |
| POST | `/v1/review/first-reviews-collection/product/list-detailed` | [ReviewFirstReviewsCollectionProductListDetailed](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductListDetailed.md) |
| POST | `/v1/review/first-reviews-collection/product/repeat` | [ReviewFirstReviewsCollectionProductRepeat](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductRepeat.md) |
| POST | `/v1/review/first-reviews-collection/product/toggle` | [ReviewFirstReviewsCollectionProductToggle](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductToggle.md) |
| POST | `/v1/review/first-reviews-collection/product/update-target` | [ReviewFirstReviewsCollectionProductUpdateTarget](endpoints/seller-reviewapibeta/ReviewFirstReviewsCollectionProductUpdateTarget.md) |
| POST | `/v1/seller-actions/archive` | [SellerActionsArchive](endpoints/seller-selleractions/SellerActionsArchive.md) |
| POST | `/v1/seller-actions/change-activity` | [SellerActionsChangeActivity](endpoints/seller-selleractions/SellerActionsChangeActivity.md) |
| POST | `/v1/seller-actions/create/discount` | [SellerActionsCreateDiscount](endpoints/seller-selleractions/SellerActionsCreateDiscount.md) |
| POST | `/v1/seller-actions/create/discount-with-condition` | [SellerActionsCreateDiscountWithCondition](endpoints/seller-selleractions/SellerActionsCreateDiscountWithCondition.md) |
| POST | `/v1/seller-actions/create/installment` | [SellerActionsCreateInstallment](endpoints/seller-selleractions/SellerActionsCreateInstallment.md) |
| POST | `/v1/seller-actions/create/multi-level-discount` | [SellerActionsCreateMultiLevelDiscount](endpoints/seller-selleractions/SellerActionsCreateMultiLevelDiscount.md) |
| POST | `/v1/seller-actions/create/voucher` | [SellerActionsCreateVoucher](endpoints/seller-selleractions/SellerActionsCreateVoucher.md) |
| POST | `/v1/seller-actions/list` | [SellerActionsList](endpoints/seller-selleractions/SellerActionsList.md) |
| POST | `/v1/seller-actions/products/add` | [SellerActionsProductsAdd](endpoints/seller-selleractions/SellerActionsProductsAdd.md) |
| POST | `/v1/seller-actions/products/candidates` | [SellerActionsProductsCandidates](endpoints/seller-selleractions/SellerActionsProductsCandidates.md) |
| POST | `/v1/seller-actions/products/delete` | [SellerActionsProductsDelete](endpoints/seller-selleractions/SellerActionsProductsDelete.md) |
| POST | `/v1/seller-actions/products/list` | [SellerActionsProductsList](endpoints/seller-selleractions/SellerActionsProductsList.md) |
| POST | `/v1/seller-actions/update/discount` | [SellerActionsUpdateDiscount](endpoints/seller-selleractions/SellerActionsUpdateDiscount.md) |
| POST | `/v1/seller-actions/update/discount-with-condition` | [SellerActionsUpdateDiscountWithCondition](endpoints/seller-selleractions/SellerActionsUpdateDiscountWithCondition.md) |
| POST | `/v1/seller-actions/update/installment` | [SellerActionsUpdateInstallment](endpoints/seller-selleractions/SellerActionsUpdateInstallment.md) |
| POST | `/v1/seller-actions/update/multi-level-discount` | [SellerActionsUpdateMultiLevelDiscount](endpoints/seller-selleractions/SellerActionsUpdateMultiLevelDiscount.md) |
| POST | `/v1/seller-actions/update/voucher` | [SellerActionsUpdateVoucher](endpoints/seller-selleractions/SellerActionsUpdateVoucher.md) |
| POST | `/v1/seller-actions/voucher/get` | [SellerActionsVoucherGet](endpoints/seller-selleractions/SellerActionsVoucherGet.md) |
| POST | `/v1/supply-order/shipment-plan-compliance/get` | [SupplyOrderShipmentPlanComplianceGet](endpoints/seller-betamethod/SupplyOrderShipmentPlanComplianceGet.md) |
| POST | `/v1/warehouse/rfbs/return-point/list` | [WarehouseRfbsReturnPointList](endpoints/seller-betamethod/WarehouseRfbsReturnPointList.md) |
| POST | `/v2/actions/discounts-task/list` | [GetDiscountTaskListV2](endpoints/seller-betamethod/GetDiscountTaskListV2.md) |
| POST | `/v2/posting/digital/list` | [PostingDigitalList](endpoints/seller-betamethod/PostingDigitalList.md) |

## performance API

### Методы Performance API

| Метод | Путь | operationId |
|---|---|---|
| GET | `/api/client/campaign` | [ListCampaigns](endpoints/performance-campaign/ListCampaigns.md) |
| GET | `/api/client/campaign/all_sku_promo/activate` | [ActivateAllSkuPromoCampaign](endpoints/performance-search-promo/ActivateAllSkuPromoCampaign.md) |
| GET | `/api/client/campaign/all_sku_promo/deactivate` | [DeactivateAllSkuPromoCampaign](endpoints/performance-search-promo/DeactivateAllSkuPromoCampaign.md) |
| GET | `/api/client/campaign/all_sku_promo/set_bid` | [SetAllSkuPromoCampaignBid2](endpoints/performance-search-promo/SetAllSkuPromoCampaignBid2.md) |
| POST | `/api/client/campaign/cpc/v2/product` | [CreateProductCampaignCPCV2](endpoints/performance-ad/CreateProductCampaignCPCV2.md) |
| POST | `/api/client/campaign/search_promo/carrots/disable` | [ExternalCampaign_BatchDisableCarrots4](endpoints/performance-search-promo/ExternalCampaign_BatchDisableCarrots4.md) |
| POST | `/api/client/campaign/search_promo/carrots/enable` | [ExternalCampaign_BatchEnableCarrots4](endpoints/performance-search-promo/ExternalCampaign_BatchEnableCarrots4.md) |
| POST | `/api/client/campaign/search_promo/v2/bids/delete` | [ExternalCampaign_DeleteSearchPromoBidsV2](endpoints/performance-search-promo/ExternalCampaign_DeleteSearchPromoBidsV2.md) |
| POST | `/api/client/campaign/search_promo/v2/bids/set` ⚠️ | [ExternalCampaign_SetSearchPromoBidsV2](endpoints/performance-search-promo/ExternalCampaign_SetSearchPromoBidsV2.md) |
| POST | `/api/client/campaign/search_promo/v2/products` | [ExternalCampaign_ListSearchPromoProductsV2](endpoints/performance-search-promo/ExternalCampaign_ListSearchPromoProductsV2.md) |
| PATCH | `/api/client/campaign/{campaignId}` | [PatchProductCampaign](endpoints/performance-ad/PatchProductCampaign.md) |
| POST | `/api/client/campaign/{campaignId}/activate` | [ActivateCampaign](endpoints/performance-ad/ActivateCampaign.md) |
| POST | `/api/client/campaign/{campaignId}/deactivate` | [DeactivateCampaign](endpoints/performance-ad/DeactivateCampaign.md) |
| GET | `/api/client/campaign/{campaignId}/objects` | [ListCampaignObjects](endpoints/performance-campaign/ListCampaignObjects.md) |
| POST | `/api/client/campaign/{campaignId}/products` | [AddProducts](endpoints/performance-product/AddProducts.md) |
| PUT | `/api/client/campaign/{campaignId}/products` | [UpdateProducts](endpoints/performance-product/UpdateProducts.md) |
| GET | `/api/client/campaign/{campaignId}/products/bids/competitive` | [GetProductsCompetitiveBids](endpoints/performance-product/GetProductsCompetitiveBids.md) |
| POST | `/api/client/campaign/{campaignId}/products/delete` | [DeleteProducts](endpoints/performance-product/DeleteProducts.md) |
| GET | `/api/client/campaign/{campaignId}/v2/products` | [GetProductsV2](endpoints/performance-product/GetProductsV2.md) |
| GET | `/api/client/limits/list` | [GetLimitsList](endpoints/performance-campaign/GetLimitsList.md) |
| POST | `/api/client/min/sku` | [ExternalCampaign_BidBySKU](endpoints/performance-campaign/ExternalCampaign_BidBySKU.md) |
| GET | `/api/client/organisation/vendor_tag` | [GetVendorTag](endpoints/performance-vendor/GetVendorTag.md) |
| GET | `/api/client/products_with_bonuses` | [ExternalCampaign_ListProductsWithBonuses2](endpoints/performance-campaign/ExternalCampaign_ListProductsWithBonuses2.md) |
| POST | `/api/client/search_promo/bids/recommendation` ⚠️ | [ExternalCampaign_GetProductsRecommendedBids](endpoints/performance-search-promo/ExternalCampaign_GetProductsRecommendedBids.md) |
| POST | `/api/client/search_promo/get_cpo_min_bids` | [ExternalCampaign_GetCPOMinBids](endpoints/performance-search-promo/ExternalCampaign_GetCPOMinBids.md) |
| POST | `/api/client/search_promo/product/disable` | [ExternalCampaign_BatchDisableProducts](endpoints/performance-search-promo/ExternalCampaign_BatchDisableProducts.md) |
| POST | `/api/client/search_promo/product/enable` | [ExternalCampaign_BatchEnableProducts](endpoints/performance-search-promo/ExternalCampaign_BatchEnableProducts.md) |
| POST | `/api/client/statistic/orders/generate` | [SearchPromoOrdersReportSubmitRequest](endpoints/performance-statistics/SearchPromoOrdersReportSubmitRequest.md) |
| POST | `/api/client/statistic/products/generate` | [SearchPromoProductsReportSubmitRequest](endpoints/performance-statistics/SearchPromoProductsReportSubmitRequest.md) |
| POST | `/api/client/statistics` | [SubmitRequest](endpoints/performance-statistics/SubmitRequest.md) |
| GET | `/api/client/statistics/all_sku_promo/orders/generate` | [GenerateAllSkuPromoOrdersReport](endpoints/performance-statistics/GenerateAllSkuPromoOrdersReport.md) |
| GET | `/api/client/statistics/all_sku_promo/products/generate` | [GenerateAllSkuPromoProductsReport](endpoints/performance-statistics/GenerateAllSkuPromoProductsReport.md) |
| POST | `/api/client/statistics/attribution` | [AttributionSubmitRequest](endpoints/performance-statistics/AttributionSubmitRequest.md) |
| GET | `/api/client/statistics/campaign/media` | [MediaCampaignList](endpoints/performance-statistics/MediaCampaignList.md) |
| GET | `/api/client/statistics/campaign/product` | [ProductCampaignList](endpoints/performance-statistics/ProductCampaignList.md) |
| GET | `/api/client/statistics/daily` | [GetCampaignDailyStats](endpoints/performance-statistics/GetCampaignDailyStats.md) |
| GET | `/api/client/statistics/expense` | [GetCampaignExpense](endpoints/performance-statistics/GetCampaignExpense.md) |
| GET | `/api/client/statistics/externallist` | [ListReportsExternal](endpoints/performance-statistics/ListReportsExternal.md) |
| GET | `/api/client/statistics/list` | [ListReports](endpoints/performance-statistics/ListReports.md) |
| POST | `/api/client/statistics/phrases` | [ExternalStatistics_StatisticsPhrasesSubmitRequest2](endpoints/performance-statistics/ExternalStatistics_StatisticsPhrasesSubmitRequest2.md) |
| POST | `/api/client/statistics/products/sku` | [SearchPromoProductsSKUStatistics2](endpoints/performance-statistics/SearchPromoProductsSKUStatistics2.md) |
| GET | `/api/client/statistics/report` | [DownloadStatistics](endpoints/performance-statistics/DownloadStatistics.md) |
| POST | `/api/client/statistics/video` | [VideoCampaignsSubmitRequest](endpoints/performance-statistics/VideoCampaignsSubmitRequest.md) |
| GET | `/api/client/statistics/{UUID}` | [StatisticsCheck](endpoints/performance-statistics/StatisticsCheck.md) |
| POST | `/api/client/vendors/statistics` | [VendorStatisticsSubmitRequest](endpoints/performance-vendor/VendorStatisticsSubmitRequest.md) |
| GET | `/api/client/vendors/statistics/list` | [VendorStatisticsListReports](endpoints/performance-vendor/VendorStatisticsListReports.md) |
| GET | `/api/client/vendors/statistics/{UUID}` | [VendorStatisticsCheck](endpoints/performance-vendor/VendorStatisticsCheck.md) |
| POST | `/external/api/dynamic_budget` ⚠️ | [CalculateDynamicBudget](endpoints/performance-ad/CalculateDynamicBudget.md) |
