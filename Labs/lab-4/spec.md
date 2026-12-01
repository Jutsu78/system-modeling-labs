# Специфікація процесу та поведінки (State Machine): Життєвий цикл виконання замовлення (`Order`)

## 1. Намір та обґрунтування вибору форми
Описати наскрізний бізнес-процес виконання замовлення в онлайн-книгарні «Клуб читачів» від моменту подання замовлення покупцем до фінального вручення посилки — однією точною нотацією без змішування форматів.

* **Обрана форма:** **Машина станів (`Mermaid stateDiagram-v2`)**.
* **Чому саме машина станів:** Ключова доменна сутність `Order` із ER-моделі (Завдання 1) має чіткий скінченний набір станів (`pending`, `confirmed`, `processing`, `shipped`, `delivered`), а переходи між ними ініціюються подіями та зовнішніми повідомленнями від покупця, менеджера книгарні й API поштового оператора `CarrierService`. На відміну від довільних блок-схем, `stateDiagram-v2` формально гарантує однозначність поточного стану замовлення, досяжність усіх станів і нативно підтримує розгалуження (`<<choice>>`) та паралельні гілки (`<<fork>>` / `<<join>>`).

## 2. Зв'язок із попередніми моделями (UC із Завдання 2 та Sequence із Завдання 3)
Процес деталізує наскрізний життєвий цикл прецедентів першої ітерації:
* **`UC-02` + `UC-03` + `UC-04` (Оформлення замовлення):** транзакційна перевірка залишків `Book.stock_quantity` (`REPEATABLE_READ`, `findByIdForUpdate`), розрахунок `OrderItem.unit_price` (базова ціна або клубна знижка 15%), створення `Order` зі статусом `pending` лише після успішної валідації залишку (`REQ-03`), перехід у `confirmed` та повернення `HTTP 201 Created` або `HTTP 422 Unprocessable Entity` (точна узгодженість із 3 Sequence-діаграмами Завдання 3).
* **`UC-05` (Реєстрація поштового відправлення та ТТН):** паралельна комплектація замовлення менеджером і підготовка даних доставки (`processing`), виклик `CarrierService.registerShipment` із таймаутом `3000 мс` (`REQ-05`, `NFR-03`).
* **`UC-06` (Відстеження статусу доставки):** прийом криптографічно підписаних webhook-подій від `CarrierService` (`TLS 1.3 + HMAC-SHA256`, `NFR-04`), обробка відсутності/затримки webhook та pull-перегляд статусу покупцем у кабінеті (`REQ-06`).

*(Вимоги `REQ-08` щодо push-сповіщень на `Customer.email` / `Customer.phone` та `REQ-09` щодо скасування замовлення зі статусом `cancelled` зафіксовані як Out of Scope першої ітерації у Завданні 2).*

## 3. Учасники (ролі) та повідомлення
* **`Customer` / `ClubMember` (Покупець / Член клубу):** надсилає `submitOrder(customerId, items)`, отримує `HTTP 201 Created` або `HTTP 422 Unprocessable Entity` (процес після `HTTP 201` продовжується без очікування відповіді покупця) та може переглядати статус доставки через pull-запит (`UC-06`).
* **`StoreManager` (Менеджер книгарні):** отримує наряд на комплектацію, комплектує книги (`PickingBooks`), ініціює реєстрацію відправлення (`registerShipment`), отримує ТТН або помилку шлюзу (`<= 3500 мс`) та реагує на SLA-ескалацію за тривалої відсутності webhook.
* **`CarrierService` (API Поштового оператора):** приймає `registerShipment(orderId, carrier, delivery_address)`, повертає `tracking_number` (або викликає таймаут `> 3000 мс`) та надсилає webhook-події (`in_transit`, `delivered`) через `HTTPS TLS 1.3 + HMAC-SHA256`.

## 4. Основні кроки, розгалуження та паралельні гілки
1. Початок (`[*]`) при отриманні `submitOrder(customerId, items)` $\rightarrow$ транзитний стан валідації `ValidatingOrder` (`beginTransaction(REPEATABLE_READ)`, `findByIdForUpdate`).
2. Розгалуження `StockCheck <<choice>>`: при `[Book.stock_quantity < OrderItem.quantity]` — `releaseRowLock`, `auditRejectedOrder`, `rollbackTransaction`, стан `Rejected`, надсилання `HTTP 422 Unprocessable Entity` та завершення (`[*]`).
3. При `[Book.stock_quantity ≥ OrderItem.quantity]` — списання `updateStockQuantity` $\rightarrow$ розгалуження `PricingChoice <<choice>>` (`[Customer.club_member_status = true]` знижка 15% або `[Customer.club_member_status = false]` базова ціна) $\rightarrow$ збереження `Pending (Order.status = pending)` (`saveOrder`, `saveOrderItem`) $\rightarrow$ `Confirmed (Order.status = confirmed)` (`updateOrderStatus`, `commitTransaction`).
4. Надсилання `HTTP 201 Created` покупцю та продовження процесу без очікування відповіді у паралельну секцію `PrepFork` / `PrepJoin` (`PickingBooks` + `PreparingShipmentData` у статусі `processing`) $\rightarrow$ `ReadyToShip`.
5. Надсилання `registerShipment` до `CarrierService` (`AwaitingCarrier`) з обробкою успішної відповіді (`Shipped`) та таймауту `> 3000 мс` (повернення в `ReadyToShip` без створення `Shipment` і помилка шлюзу менеджеру за `≤ 3500 мс`).
6. Синхронізація доставки (`Shipped` $\rightarrow$ `InTransit` $\rightarrow$ `Delivered`) із роздільною обробкою невалідного підпису (`HTTP 401`), повторного ідемпотентного webhook (`HTTP 200`), відсутності webhook за SLA (ескалація перевірки `StoreManager` / pull-перегляд клієнтом) та автоматичним завершенням процесу (`Delivered --> [*]`) без блокування на вхід покупця.

## 5. Критерії прийняття (Acceptance Criteria)
- [ ] **Єдина нотація та досяжність без «зависань»:** Побудовано одну декларативну діаграму в `Mermaid stateDiagram-v2` (`Labs/lab-4/model.mmd`) та її чіткий рендер (`Labs/lab-4/diagram.png`); усі стани досяжні, немає нескінченних очікувань, а вихід `Delivered --> [*]` не залежить від входу користувача в кабінет.
- [ ] **Точна узгодженість порядку станів із Лабою 2 (`REQ-03`) та Лабою 3 (Sequence):** До `StockCheck` використовується транзитний стан `ValidatingOrder` (без створення `Order` у БД), а `Pending (Order.status = pending)` виникає лише після успішної перевірки залишків та розрахунку `unit_price`, безпосередньо перед `Confirmed`.
- [ ] **Повне покриття повідомлень та відсутності відповіді на діаграмі:** Усі повідомлення мають явні маркери напрямку `RECV` / `SEND`, учасників `(Відправник → Отримувач)` і точні назви операцій із Лаби 3; явно показані реакція на таймаут `CarrierService > 3000 мс`, реакція на відсутність webhook (SLA-ескалація `StoreManager`), роздільна обробка `HTTP 401` vs ідемпотентного `HTTP 200`, а також продовження після `HTTP 201 Created` без очікування відповіді клієнта.
- [ ] **Формальні умови (guards) та синтаксична чистота Mermaid:** Усі умови розгалужень записані через атрибути ER-моделі (`[Book.stock_quantity < OrderItem.quantity]`, `[Book.stock_quantity ≥ OrderItem.quantity]`, `[Customer.club_member_status = true/false]`); у підписах переходів відсутні зайві двокрапки `:` та парні кутові дужки, які можуть зламати рендер.