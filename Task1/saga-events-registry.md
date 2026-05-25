# Реестр событий Saga-хореографии оформления заказа

| Этап | Тип события | Название |
| --- | --- | --- |
| Создание заказа | domain | OrderCreated |
| Успешное резервирование товара | domain | InventoryReserved |
| Ошибка резервирования | failure | InventoryReservationFailed |
| Успешная оплата | domain | PaymentSucceeded |
| Ошибка оплаты | failure | PaymentFailed |
| Заказ оплачен | domain | OrderPaid |
| Создание заявки на доставку | domain | DeliveryRequested |
| Ошибка доставки | failure | DeliveryFailed |
| Уведомление продавца | domain | SellerNotified |
| Снятие резерва товара | compensation | InventoryReleased |
| Возврат средств | compensation | RefundSucceeded |
| Отмена заказа | compensation | OrderCancelled |
