# Лог промптів AI-агента (Lab 5)

## Промпт 1: Початкова генерація UML Component Diagram та архітектурної документації
Прочитай вхідну специфікацію `Labs/lab-5/spec.md`, модель даних `Labs/lab-1/model.mmd`, вимоги та NFR у `Labs/lab-2/requirements.md`, діаграми послідовності у `Labs/lab-3/interactions.md` та машину станів у `Labs/lab-4/process.md`.

ВАЖЛИВО: НЕ генеруй файли зображень (`.png`/`.svg`) і НЕ запускай `mermaid-cli` — рендер `Labs/lab-5/diagram.png` буде створено окремо.

Створи два текстові артефакти:
1. `Labs/lab-5/model.mmd` — UML Component Diagram у синтаксисі `Mermaid` (`flowchart TB`):
   - Чітка межа системи (`subgraph SystemBoundary`) із 5 внутрішніми шарами: UI (`CustomerWebApp`, `ManagerAdminPortal`), API/Backend (`CatalogController`, `OrderController`, `ShipmentController`, `CarrierWebhookController`), Services (`CatalogService`, `OrderService`, `ShipmentService`), Data Access (`BookRepository`, `CustomerRepository`, `OrderRepository`, `ShipmentRepository`) та Database (`BookstoreDB`).
   - Зовнішні системи за межею системи (`CarrierService`, а також опціонально позначений як майбутній/Out of Scope `NotificationGateway` під `REQ-08`).
   - Явні `provided`-інтерфейси (вузли `«interface»`) та залежності `required` / `provides` між шарами і зовнішнім API.
   - Використовуй лапки `«...»` замість HTML-дужок `<<...>>`, щоб парсер Mermaid не вирізав стереотипи при рендерингу.
2. `Labs/lab-5/architecture.md` — документація компонентної архітектури з:
   - Вбудованим блоком `mermaid` (ідентичним `model.mmd`) і відносним посиланням `./diagram.png`.
   - Каталогом компонентів, таблицею `provided` / `required`-інтерфейсів і протоколів взаємодії (REST, SQL `REPEATABLE_READ`, HTTPS `TLS 1.3 + HMAC-SHA256`, таймаут `3000 мс`).
   - Матрицею наскрізного трасування: `Component (Lab 5) ↔ State Machine (Lab 4) ↔ Sequence Diagrams (Lab 3) ↔ UC / EARS / NFR (Lab 2) ↔ ER-модель (Lab 1)`.

   ## Промпт 2: Усунення розбіжностей за результатами аудиту (адаптер CarrierApiClient, ISP для ShipmentController і повна трасованість Lab 1–4)
Онови виключно текстові файли `Labs/lab-5/model.mmd` та `Labs/lab-5/architecture.md` відповідно до уточненої специфікації `Labs/lab-5/spec.md`.
ВАЖЛИВО: НЕ генеруй файли зображень (`.png`/`.svg`) і НЕ запускай `mermaid-cli` — рендер `Labs/lab-5/diagram.png` буде створено окремо.

Виконай такі зміни:
1. **Розділи `IShipmentAPI` за принципом ISP та додай зв'язок `ManagerAdminPortal` з `IOrderAPI`:**
   - У `APILayer` заміни єдиний `IShipmentAPI` на два рольові інтерфейси, які надає `ShipmentController`:
     * `ITrackingAPI` (`search/getTracking`, `UC-06`) — використовує `CustomerWebApp`.
     * `IFulfillmentAPI` (`registerShipment, confirmPacking, getSlaAlerts`, `UC-05`) — використовує `ManagerAdminPortal`.
   - Додай залежність `ManagerAdminPortal -. "«requires»<br/>REST (Наряд на комплектацію, PickingBooks)" .-> IOrderAPI`, щоб відобразити отримання списку підтверджених `Order` і `OrderItem` менеджером із Лаби 4.
2. **Винеси інтеграцію з `CarrierService` у компонент-адаптер `CarrierApiClient` (4-й шар):**
   - Перейменуй 4-й шар на `4. Шар доступу до даних та адаптерів (Data Access & Integration Layer)`.
   - Додай у 4-й шар інтерфейс `ICarrierGateway` (`registerShipment`) і компонент `CarrierApiClient`, де `ICarrierGateway -- "«provides»" --- CarrierApiClient`.
   - Заміни пряму залежність `ShipmentService -> ICarrierLogisticsAPI` на `ShipmentService -. "«requires»" .-> ICarrierGateway` та `CarrierApiClient -. "«requires»<br/>HTTPS REST (Timeout 3000 мс, NFR-03)" .-> ICarrierLogisticsAPI`.
   - Для майбутнього `NotificationGateway` (`REQ-08`, Out of Scope) покажи пунктирну заплановану залежність `ShipmentService -. "«future / Out of Scope»<br/>REQ-08 (2-га ітерація)" .-> INotificationAPI`.
3. **Уточни сутності Лаби 1, підписи операцій і вхідний вебхук у `model.mmd`:**
   - У `BookRepository` явно вкажи доменні сутності: `BookRepository<br/>(Book, Author)`.
   - У `BookstoreDB` перелічи всі 6 таблиць 3NF: `BookstoreDB<br/>(PostgreSQL 3NF: Customer, Author, Book, Order, OrderItem, Shipment)`.
   - На ключових інтерфейсах коротко зазнач операції з Лаб 3–4: `ICatalogAPI (searchBooks)`, `IOrderAPI (submitOrder, getOrdersForPicking)`, `ICarrierWebhookAPI (onDeliveryWebhook)`.
   - На стрілці від `CarrierService` до `ICarrierWebhookAPI` замість `«requires»` використай точний підпис `«webhook / calls»<br/>HTTPS TLS 1.3 + HMAC-SHA256 (NFR-04)`.
4. **Синхронізуй `Labs/lab-5/architecture.md`:**
   - Онови вбудований блок `mermaid`, каталог компонентів (додай `CarrierApiClient`), таблицю контрактів інтерфейсів (розділені `ITrackingAPI`, `IFulfillmentAPI`, внутрішній `ICarrierGateway`) та матрицю наскрізного трасування (розділ 5).