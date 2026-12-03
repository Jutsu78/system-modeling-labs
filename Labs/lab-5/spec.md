# Специфікація архітектури (Component Diagram): Онлайн-книгарня «Клуб читачів»

## 1. Намір
Спроєктувати компонентну модель архітектури системи онлайн-книгарні «Клуб читачів», яка об'єднує всі артефакти попередніх етапів моделювання: ER-модель даних 3NF (Завдання 1), вимоги EARS/NFR та Use Cases (Завдання 2), діаграми послідовності (Завдання 3) та машину станів виконання замовлення (Завдання 4).

## 2. Межа системи та архітектурні модулі (In Scope)
Усі внутрішні компоненти розташовуються всередині чіткої межі системи **«Online Bookstore System (Клуб читачів)»** та розподілені за 5 шарами:

1. **UI-шар (Presentation Layer):**
   * `CustomerWebApp` — вебінтерфейс покупця (`Customer`) та члена клубу (`ClubMember`) для пошуку книг (`UC-01`), оформлення замовлень (`UC-02..UC-04`) і pull-трекінгу доставки (`UC-06`).
   * `ManagerAdminPortal` — адміністративний портал менеджера книгарні (`StoreManager`) для отримання наряду на комплектацію підтверджених замовлень (`PickingBooks`), підтвердження пакування, реєстрації ТТН (`UC-05`) та обробки SLA-сповіщень про затримку вебхуків.
2. **API / Backend Controllers (Вхідний шар):**
   * `CatalogController` (`provides: ICatalogAPI`) — REST API пошуку та перегляду каталогу за `Book.title` і `Author.full_name` (`UC-01`, `NFR-01`).
   * `OrderController` (`provides: IOrderAPI`) — REST API оформлення замовлень (`submitOrder`, `HTTP 201` / `HTTP 422` — із Завдання 3) та видачі підтверджених замовлень (`Order`, `OrderItem`) на комплектацію менеджеру (`PrepFork` / `PickingBooks` із Завдання 4).
   * `ShipmentController` (`provides: ITrackingAPI`, `IFulfillmentAPI`) — розділені за ролями (ISP) REST-інтерфейси: публічний `ITrackingAPI` для клієнтського pull-трекінгу (`UC-06`) та адміністративний `IFulfillmentAPI` для `StoreManager` (комплектація, реєстрація ТТН, SLA-алерти, `UC-05`, `NFR-03`).
   * `CarrierWebhookController` (`provides: ICarrierWebhookAPI`) — захищений вхідний ендпоінт прийому вебхуків (`TLS 1.3 + HMAC-SHA256`, `HTTP 401` / `HTTP 200`, `NFR-04`).
3. **Шар бізнес-сервісів (Application / Domain Services):**
   * `CatalogService` (`provides: ICatalogService`) — бізнес-логіка пошуку книг і авторів (`p95 ≤ 200 мс` при `500 RPS`, `NFR-01`).
   * `OrderService` (`provides: IOrderService`) — оркестрація оформлення замовлення в транзакції `REPEATABLE_READ` (`NFR-02`), списання залишків, розрахунок клубної знижки 15% (`UC-04`) та фіксація імутабельної `OrderItem.unit_price` (`REQ-07`, Завдання 3).
   * `ShipmentService` (`provides: IShipmentService`) — доменна логістика (`processing` → `shipped` → `delivered`), ідемпотентна обробка вебхуків, SLA-контроль затримок та автозакриття замовлення (`REQ-05`, `REQ-06`). Не залежить напряму від зовнішнього HTTP-протоколу перевізника.
4. **Шар доступу до даних та зовнішніх адаптерів (Data Access & Integration Layer):**
   * `BookRepository` (`provides: IBookRepository`) — доступ до сутностей `Book` та `Author`, песимістичне блокування `findByIdForUpdate`, списання залишків (`Labs/lab-3`).
   * `CustomerRepository` (`provides: ICustomerRepository`) — доступ до сутності `Customer` (`club_member_status`, `Labs/lab-3`).
   * `OrderRepository` (`provides: IOrderRepository`) — збереження `Order` і `OrderItem`, аудит відмов `auditRejectedOrder` (`Labs/lab-3`).
   * `ShipmentRepository` (`provides: IShipmentRepository`) — збереження та оновлення `Shipment`.
   * `CarrierApiClient` (`provides: ICarrierGateway`, `requires: ICarrierLogisticsAPI`) — адаптер зовнішньої інтеграції (Anti-Corruption Layer), який інкапсулює HTTP-клієнт до `nova_poshta | ukrposhta | courier` та жорсткий таймаут `3000 мс` (`NFR-03`).
5. **Шар збереження даних (Database Layer):**
   * `BookstoreDB` (`PostgreSQL`, `provides: IPersistenceSQL`) — реляційна БД у 3NF з усіма 6 таблицями ER-моделі Завдання 1 (`Customer`, `Author`, `Book`, `Order`, `OrderItem`, `Shipment`).

## 3. Зовнішні інтеграції (поза межею системи)
* **`CarrierService` (External Logistics API — In Scope):** зовнішній API поштових операторів (`nova_poshta | ukrposhta | courier`), надає `ICarrierLogisticsAPI` (`registerShipment`) і надсилає асинхронні вебхуки на `ICarrierWebhookAPI` (`TLS 1.3 + HMAC-SHA256`).
* **`NotificationGateway` (External Email/SMS Gateway — Out of Scope першої ітерації):** зарезервований зовнішній шлюз сповіщень на `Customer.email` і `Customer.phone` під непокриту вимогу `REQ-08` (2-га ітерація).

## 4. Критерії прийняття (Acceptance Criteria)
- [ ] **Чітка межа системи та 5 шарів:** У `Labs/lab-5/model.mmd` усі внутрішні компоненти розміщено в `SystemBoundary`, а зовнішні актори (`Customer / ClubMember`, `StoreManager`) та інтеграції (`CarrierService`, майбутній `NotificationGateway`) — за межею системи.
- [ ] **Розділення інтерфейсів за ролями (ISP) та повна трасованість із Лабою 4:** `ShipmentController` надає окремі інтерфейси `ITrackingAPI` (для `CustomerWebApp`, `UC-06`) та `IFulfillmentAPI` (для `ManagerAdminPortal`, `UC-05` + SLA), а `ManagerAdminPortal` має доступ до `IOrderAPI` для отримання черги підтверджених замовлень на комплектацію (`PickingBooks`).
- [ ] **Ізоляція зовнішніх інтеграцій через адаптер (Anti-Corruption Layer):** Доменний `ShipmentService` звертається до зовнішнього `CarrierService` виключно через адаптер `CarrierApiClient` (`ICarrierGateway` у 4-му шарі), який інкапсулює HTTP-таймаут `3000 мс` (`NFR-03`); майбутній `NotificationGateway` чітко позначений як запланований порт розширення (`REQ-08`, Out of Scope 1-ї ітерації).
- [ ] **Повна видимість сутностей Лаби 1 та операцій Лаб 3–4 на діаграмі:** На самій діаграмі `model.mmd` явно фігурують усі 6 сутностей 3NF (включно з `Author` у `BookRepository` та переліком таблиць у `BookstoreDB`) і ключові операції інтерфейсів (`searchBooks`, `submitOrder`, `registerShipment`, `onDeliveryWebhook`).