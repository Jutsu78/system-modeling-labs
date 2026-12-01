# Специфікація процесу та поведінки (State Machine): Життєвий цикл виконання замовлення (`Order`)

**Проєкт:** Онлайн-книгарня «Клуб читачів»  
**Лабораторна робота:** №4  
**Документ:** `Labs/lab-4/process.md`  
**Вхідні артефакти:**
* Специфікація процесу та критерії прийняття: [`Labs/lab-4/spec.md`](./spec.md)
* Концептуальна модель даних (ER): [`Labs/lab-1/model.mmd`](../lab-1/model.mmd)
* Вимоги EARS, User Stories, сценарії Gherkin: [`Labs/lab-2/requirements.md`](../lab-2/requirements.md)
* Діаграми послідовності (Sequence Diagrams): [`Labs/lab-3/interactions.md`](../lab-3/interactions.md)

---

## 1. Обґрунтування вибору машини станів (`Mermaid stateDiagram-v2`)

Для моделювання наскрізного бізнес-процесу виконання замовлення в онлайн-книгарні «Клуб читачів» обрано **машину станів (`Mermaid stateDiagram-v2`)**, а не довільну блок-схему (`flowchart`) чи нотацію послідовності дій, з таких причин:

1. **Дискретний скінченний життєвий цикл сутності `Order`:** У концептуальній ER-моделі ([`Labs/lab-1/model.mmd`](../lab-1/model.mmd)) та вимогах EARS ([`Labs/lab-2/requirements.md`](../lab-2/requirements.md)) замовлення має чіткий атрибут стану `Order.status` (`pending` $\rightarrow$ `confirmed` $\rightarrow$ `processing` $\rightarrow$ `shipped` $\rightarrow$ `delivered`), доповнений статусами доставки `Shipment.delivery_status` (`dispatched` $\rightarrow$ `in_transit` $\rightarrow$ `delivered`). Машина станів формально гарантує однозначність поточного стану, досяжність усіх станів без «зависань» та точну відповідність етапу створення запису в БД (`ValidatingOrder` до запису `Order`, і `Pending` лише після валідації залишку згідно з `REQ-03` та Лабою 3).
2. **Подієва та повідомленнєва природа переходів (`RECV` / `SEND`):** Переходи між станами ініціюються зовнішніми й внутрішніми повідомленнями — запитом покупця `submitOrder(customerId, items)`, транзакційною перевіркою залишків, командою `StoreManager`, синхронною відповіддю або таймаутом `CarrierService` (`3000 мс`), криптографічно підписаними webhook-подіями (`TLS 1.3 + HMAC-SHA256`), а також SLA-ескалацією при відсутності вебхуків.
3. **Нативна підтримка розгалужень і паралелізму:** Синтаксис `stateDiagram-v2` нативно підтримує формальні умовні вузли вибору `<<choice>>` (перевірка `Book.stock_quantity` та `Customer.club_member_status`) і синхронні паралельні секції `<<fork>>` / `<<join>>` (одночасна фізична комплектація книг на складі та підготовка даних доставки).
4. **Пряме узгодження з контрактами `NFR-02`, `NFR-03` та `NFR-04`:** Машина станів явно фіксує транзакційні інваріанти (`REPEATABLE_READ` і відкат без створення `Order` при дефіциті), відмовостійкість інтеграції (повернення до `ReadyToShip` у статусі `processing` без фантомного `Shipment` при таймауті `> 3000 мс`) та роздільну обробку невалідного `HMAC-SHA256` (`HTTP 401`), повторного ідемпотентного вебхука (`HTTP 200`) і відсутності вебхука за SLA.

*(Примітка щодо меж першої ітерації: вимоги `REQ-08` щодо push-сповіщень на `Customer.email` / `Customer.phone` та `REQ-09` щодо скасування замовлення зі статусом `cancelled` зафіксовані в [`Labs/lab-2/requirements.md`](../lab-2/requirements.md) та [`Labs/lab-4/spec.md`](./spec.md) як Out of Scope першої ітерації, тому в діаграмі станів першої ітерації не моделюються).*

---

## 2. Діаграма машини станів (`Order` Lifecycle)

Вихідний файл діаграми: [`Labs/lab-4/model.mmd`](./model.mmd)  
Графічний рендер діаграми: [`Labs/lab-4/diagram.png`](./diagram.png)

![Діаграма машини станів життєвого циклу замовлення](./diagram.png)

```mermaid
stateDiagram-v2
    direction TB

    state "Валідація запиту та блокування залишків у транзакції REPEATABLE_READ" as ValidatingOrder
    state StockCheck <<choice>>
    state "Замовлення відхилено (відкат транзакції, Order не створюється)" as Rejected
    state PricingChoice <<choice>>
    state "Збереження замовлення (Order.status = pending, OrderItem.unit_price)" as Pending
    state "Замовлення підтверджено (Order.status = confirmed)" as Confirmed
    state PrepFork <<fork>>
    state "Комплектація книг на складі (Order.status = processing)" as PickingBooks
    state "Підготовка даних доставки та документів (Order.status = processing)" as PreparingShipmentData
    state PrepJoin <<join>>
    state "Готово до передачі перевізнику (Order.status = processing)" as ReadyToShip
    state "Очікування відповіді CarrierService (таймаут 3000 мс)" as AwaitingCarrier
    state "Відправлено перевізнику (Order.status = shipped, delivery_status = dispatched)" as Shipped
    state "У дорозі (Order.status = shipped, delivery_status = in_transit)" as InTransit
    state "Доставлено покупцю (Order.status = delivered, delivery_status = delivered)" as Delivered

    [*] --> ValidatingOrder : RECV (Customer/ClubMember → System) submitOrder(customerId, items)
    ValidatingOrder --> StockCheck : beginTransaction(REPEATABLE_READ), findByIdForUpdate

    StockCheck --> Rejected : [Book.stock_quantity < OrderItem.quantity] releaseRowLock, auditRejectedOrder, rollbackTransaction
    Rejected --> [*] : SEND (System → Customer/ClubMember) HTTP 422 Unprocessable Entity

    StockCheck --> PricingChoice : [Book.stock_quantity ≥ OrderItem.quantity] updateStockQuantity
    PricingChoice --> Pending : [Customer.club_member_status = true] calculateClubPrice 15%, saveOrder(pending), saveOrderItem
    PricingChoice --> Pending : [Customer.club_member_status = false] assignStandardPrice, saveOrder(pending), saveOrderItem

    Pending --> Confirmed : updateOrderStatus(confirmed), commitTransaction

    Confirmed --> PrepFork : SEND (System → Customer/ClubMember) HTTP 201 Created, продовження без очікування відповіді клієнта, SEND (System → StoreManager) наряд на комплектацію

    PrepFork --> PickingBooks : StoreManager виконує комплектацію книг на складі
    PrepFork --> PreparingShipmentData : Система готує delivery_address і параметри carrier

    PickingBooks --> PrepJoin : RECV (StoreManager → System) підтвердження готовності пакунка
    PreparingShipmentData --> PrepJoin : Супровідні документи сформовано

    PrepJoin --> ReadyToShip : Синхронізація підготовки (Order.status = processing)

    ReadyToShip --> AwaitingCarrier : RECV (StoreManager → System) команда відправки, SEND (System → CarrierService) registerShipment(orderId, carrier, delivery_address)
    AwaitingCarrier --> Shipped : RECV (CarrierService → System) tracking_number до 3000 мс, створення Shipment(dispatched), SEND (System → StoreManager) ТТН
    AwaitingCarrier --> ReadyToShip : Таймаут CarrierService понад 3000 мс (немає відповіді), статус processing без Shipment, SEND (System → StoreManager) помилка шлюзу до 3500 мс

    Shipped --> Shipped : RECV (CarrierService → System) webhook з невалідним HMAC-SHA256 → SEND (System → CarrierService) HTTP 401 без змін БД
    Shipped --> Shipped : Таймаут очікування webhook SLA (відсутність відповіді CarrierService) → SEND (System → StoreManager) сповіщення про затримку для ручної перевірки ТТН
    Shipped --> Shipped : RECV (Customer/ClubMember → System) запит трекінгу UC-06 → SEND (System → Customer/ClubMember) статус shipped і dispatched
    Shipped --> InTransit : RECV (CarrierService → System) валідний webhook in_transit (TLS 1.3, HMAC-SHA256) → SEND (System → CarrierService) HTTP 200
    Shipped --> Delivered : RECV (CarrierService → System) валідний webhook delivered (TLS 1.3, HMAC-SHA256) → SEND (System → CarrierService) HTTP 200

    InTransit --> InTransit : RECV (CarrierService → System) webhook з невалідним HMAC-SHA256 → SEND (System → CarrierService) HTTP 401 без змін БД
    InTransit --> InTransit : RECV (CarrierService → System) повторний ідемпотентний webhook in_transit → SEND (System → CarrierService) HTTP 200 без зміни стану
    InTransit --> InTransit : Таймаут очікування webhook SLA (відсутність відповіді CarrierService) → SEND (System → StoreManager) сповіщення про затримку для ручної перевірки ТТН
    InTransit --> InTransit : RECV (Customer/ClubMember → System) запит трекінгу UC-06 → SEND (System → Customer/ClubMember) статус shipped і in_transit
    InTransit --> Delivered : RECV (CarrierService → System) валідний webhook delivered (TLS 1.3, HMAC-SHA256) → SEND (System → CarrierService) HTTP 200

    Delivered --> [*] : Автоматичне закриття замовлення у статусі delivered без очікування входу клієнта
```

---

## 3. Опис станів, умовних розгалужень та паралельних гілок

### 3.1. Стани життєвого циклу замовлення

| Ідентифікатор стану | Прив'язка до ER (`Order.status` / `Shipment.delivery_status`) | Призначення та інваріанти стану |
| :--- | :--- | :--- |
| **`[*]` (Початковий)** | До створення `Order` | Точка входу в процес: система приймає `submitOrder(customerId, items)` від `Customer` або `ClubMember`. |
| **`ValidatingOrder`** | Запис `Order` у БД ще **не створено** | Транзитний стан валідації: відкриття БД-транзакції `beginTransaction(REPEATABLE_READ)` (`NFR-02`), зчитування `Customer.club_member_status` (`CustomerRepository.findById`) та песимістичне блокування рядків `Book` (`findByIdForUpdate`). |
| **`Rejected`** | Транзакцію відкочено (`Order` не створюється) | Негативний стан завершення при браку товару (`REQ-02`). Виконуються `releaseRowLock`, `auditRejectedOrder`, `rollbackTransaction` зі збереженням вихідного `Book.stock_quantity`, після чого клієнту надсилається `HTTP 422 Unprocessable Entity`. |
| **`Pending`** | `Order.status = 'pending'` | Досягається виключно після успішної перевірки залишку (`updateStockQuantity`) та розрахунку `OrderItem.unit_price` (`PricingChoice`). У цьому стані виконуються `saveOrder(status="pending")` та `saveOrderItem(unit_price)` відповідно до `REQ-03` і Лаби 3. |
| **`Confirmed`** | `Order.status = 'confirmed'` | Статус замовлення оновлено (`updateOrderStatus(confirmed)`), транзакцію зафіксовано (`commitTransaction`) з імутабельною ціною `OrderItem.unit_price` (`REQ-07`). Клієнту надсилається `HTTP 201 Created`, і процес без очікування його відповіді передає наряд `StoreManager`. |
| **`PickingBooks`** | `Order.status = 'processing'` | Паралельна гілка фізичної комплектації та пакування книг на складі менеджером `StoreManager`. |
| **`PreparingShipmentData`** | `Order.status = 'processing'` | Паралельна гілка підготовки системних даних доставки (`Shipment.delivery_address`, `Shipment.carrier`) та супровідних документів. |
| **`ReadyToShip`** | `Order.status = 'processing'` | Стан готовності скомплектованого замовлення до реєстрації у `CarrierService` (`UC-05`). Також є точкою безпечного повернення після таймауту `CarrierService > 3000 мс` (`NFR-03`) без створення пошкодженого запису `Shipment`. |
| **`AwaitingCarrier`** | `Order.status = 'processing'` | Стан очікування синхронної відповіді від `CarrierService` на `registerShipment(orderId, carrier, delivery_address)` із таймаутом `3000 мс` (`NFR-03`). |
| **`Shipped`** | `Order.status = 'shipped'`, `Shipment.delivery_status = 'dispatched'` | Запис `Shipment` створено з валідним `tracking_number` та часом `shipped_at`; ТТН передано менеджеру `StoreManager`. Підтримує перевірку підпису вебхуків (`NFR-04`), SLA-ескалацію при затримці вебхука та неблокуючий pull-перегляд трекінгу (`UC-06`). |
| **`InTransit`** | `Order.status = 'shipped'`, `Shipment.delivery_status = 'in_transit'` | Посилка перебуває в дорозі. Окремо обробляє невалідні вебхуки (`HTTP 401`), повторні ідемпотентні вебхуки `in_transit` (`HTTP 200` без зміни стану), SLA-ескалацію при відсутності вебхука та pull-перегляд трекінгу (`UC-06`). |
| **`Delivered`** | `Order.status = 'delivered'`, `Shipment.delivery_status = 'delivered'` | Фінальне вручення посилки зафіксоване за валідним webhook від `CarrierService` (`REQ-06`, `NFR-04`). |
| **`[*]` (Кінцевий)** | Термінальне завершення (`Rejected` або `Delivered`) | Для успішного потоку `Delivered --> [*]` спрацьовує автоматично після оновлення статусу на `delivered`, без очікування входу покупця в кабінет; для відмови `Rejected --> [*]` — після надсилання `HTTP 422`. |

---

### 3.2. Умовні розгалуження (`<<choice>>`)

1. **`StockCheck` (`<<choice>>`) — Перевірка достатності складських залишків (`UC-03`, `REQ-02`, `NFR-02`):**
   * **Гілка `[Book.stock_quantity < OrderItem.quantity]`:** Спрацьовує при нестачі примірників хоча б за однією позицією. Викликаються `releaseRowLock`, `auditRejectedOrder`, `rollbackTransaction`, і процес переходить у `Rejected` без створення запису `Order`.
   * **Гілка `[Book.stock_quantity ≥ OrderItem.quantity]`:** Спрацьовує при достатньому залишку; виконується списання `updateStockQuantity` у межах транзакції `REPEATABLE_READ` і перехід до вибору тарифу `PricingChoice`.

2. **`PricingChoice` (`<<choice>>`) — Визначення ціни позиції замовлення (`UC-04`, `REQ-03`, `REQ-04`, `REQ-07`):**
   * **Гілка `[Customer.club_member_status = true]`:** Для члена клубу (`ClubMember`) застосовується `calculateClubPrice` зі знижкою 15% (`OrderItem.unit_price = Book.price * 0.85`), виконуються `saveOrder(pending)` та `saveOrderItem`, після чого замовлення переходить у `Pending`.
   * **Гілка `[Customer.club_member_status = false]`:** Для звичайного покупця (`Customer`) застосовується `assignStandardPrice` (`OrderItem.unit_price = Book.price`), виконуються `saveOrder(pending)` та `saveOrderItem`, після чого замовлення переходить у `Pending`.

---

### 3.3. Паралельні гілки (`<<fork>>` / `<<join>>`)

Секція паралельного виконання моделює роботу всередині статусу `Order.status = 'processing'` одразу після підтвердження замовлення та відправки `HTTP 201 Created`:

* **`PrepFork` (`<<fork>>`):** Після того як система надсилає покупцю `HTTP 201 Created` (і продовжує роботу без очікування відповіді клієнта) та передає наряд `StoreManager`, процес розгалужується на два паралельні потоки:
  1. **`PickingBooks`:** Фізичний збір і пакування примірників книг на складі менеджером `StoreManager`.
  2. **`PreparingShipmentData`:** Підготовка даних доставки (`Shipment.delivery_address`, вибір `Shipment.carrier`: `nova_poshta | ukrposhta | courier`) та супровідних документів.
* **`PrepJoin` (`<<join>>`):** Бар'єр синхронізації гарантує, що перехід до `ReadyToShip` і виклик `CarrierService.registerShipment` відбудуться лише після завершення обох гілок (`PickingBooks` і `PreparingShipmentData`).

---

## 4. Таблиця повідомлень та реакцій системи

Усі повідомлення в системі марковано за напрямком (`RECV` — прийом системою, `SEND` — надсилання системою) із зазначенням `(Відправник → Отримувач)`, точних операцій із Лаби 3 та реакції як на відповідь, так і на її відсутність.

| № | Напрямок і учасники | Вміст повідомлення | Реакція на відповідь | Реакція на відсутність відповіді / таймаут |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `RECV (Customer/ClubMember → System)` | `submitOrder(customerId, items)` — запит оформлення замовлення | Перехід у `ValidatingOrder`, транзакційна перевірка `findByIdForUpdate` у `REPEATABLE_READ` (`NFR-02`) та повернення `HTTP 201` або `HTTP 422` | За відсутності запиту замовлення не ініціюється; при обриві до `commitTransaction` транзакція відкочується без зміни `Book.stock_quantity` |
| **2** | `SEND (System → Customer/ClubMember)` | `HTTP 422 Unprocessable Entity` (`InsufficientStockException`) при браку товару | Покупець бачить доступний залишок `Book.stock_quantity` і коригує кошик (`REQ-02`) | Оскільки `rollbackTransaction` уже виконано і `Order` не створено, втрата відповіді клієнтом не порушує консистентність БД |
| **3** | `SEND (System → Customer/ClubMember)` | `HTTP 201 Created` (`Order.id`, `status = confirmed`, `OrderItem.unit_price`) | Покупець отримує підтвердження замовлення; система **продовжує виконання в `PrepFork` без очікування відповіді клієнта** | При втраті HTTP-відповіді клієнтом замовлення вже збережено як `confirmed`, а процес без затримки переходить у комплектацію |
| **4** | `SEND (System → StoreManager)` | Наряд на комплектацію підтвердженого замовлення (`Order.id`, позиції `OrderItem`, `quantity`) | Менеджер запускає гілку `PickingBooks` у паралельній секції `PrepFork` | Замовлення залишається у черзі `Confirmed` / `PickingBooks` до взяття в роботу менеджером без втрати даних |
| **5** | `RECV (StoreManager → System)` | Підтвердження готовності пакунка та команда відправки (`Shipment.carrier`, `Shipment.delivery_address`) | Синхронізація в `PrepJoin` → `ReadyToShip` та вихідний запит `registerShipment` до `CarrierService` | За відсутності підтвердження чи команди менеджера замовлення не реєструється в перевізника й залишається в `processing` |
| **6** | `SEND (System → CarrierService)` | `registerShipment(orderId, carrier, delivery_address)` — запит генерації ТТН (`UC-05`, `REQ-05`) | При отриманні відповіді до `3000 мс` із `tracking_number` створюється `Shipment(dispatched)`, `Order.status = shipped` | При таймауті `> 3000 мс` (`NFR-03`) з'єднання переривається, `Shipment` не створюється, замовлення повертається в `ReadyToShip` (`processing`) |
| **7** | `SEND (System → StoreManager)` | ТТН (`tracking_number`) при успіху або помилка шлюзу при таймауті `CarrierService` | Менеджер друкує накладну й передає посилку перевізнику або повторює `registerShipment` після збою | Відповідь про помилку шлюзу гарантовано доставляється за `≤ 3500 мс` (`NFR-03`), не блокуючи інтерфейс менеджера |
| **8** | `RECV (CarrierService → System)` | Webhook через `HTTPS TLS 1.3` із `HMAC-SHA256`, `tracking_number`, `delivery_status` (`in_transit` / `delivered`) | Валідний підпис: оновлення `Shipment.delivery_status`, при `delivered` автозакриття `Order.status = delivered` (`SEND → HTTP 200`); повторний `in_transit`: ідемпотентний `SEND → HTTP 200` без зміни стану; невалідний підпис: `SEND → HTTP 401` без змін БД (`NFR-04`) | При **відсутності webhook понад SLA** спрацьовує таймаут очікування: система надсилає `SEND (System → StoreManager)` сповіщення про затримку для ручної перевірки ТТН, залишаючи поточний статус незмінним |
| **9** | `SEND (System → StoreManager)` | SLA-сповіщення про затримку / відсутність webhook від `CarrierService` | Менеджер вручну перевіряє статус посилки за `Shipment.tracking_number` у кабінеті перевізника | При ігноруванні чи повторному очікуванні замовлення лишається в `Shipped` або `InTransit` і може бути закрите пізніше при надходженні webhook |
| **10** | `RECV / SEND (Customer/ClubMember ↔ System)` | Pull-запит трекінгу в кабінеті (`UC-06`) та відповідь із `Order.status`, `carrier`, `tracking_number`, `delivery_status` | Неблокуючий самоперехід у `Shipped` / `InTransit` повертає поточний стан доставки без зміни стану замовлення | Якщо покупець не заходить у кабінет, життєвий цикл не блокується: фінал `Delivered --> [*]` виконується автоматично |

---

## 5. Таблиця наскрізної узгодженості (Lab 4 ↔ Lab 3 ↔ Lab 2 ↔ Lab 1)

Таблиця встановлює точну трасованість елементів машини станів (Лабораторна робота №4) із діаграмами послідовності (Лабораторна робота №3), прецедентами/вимогами/NFR (Лабораторна робота №2) та сутностями/атрибутами ER-моделі (Лабораторна робота №1).

| Елемент State Machine (Lab 4) | Діаграма послідовності та операції (Lab 3) | Use Cases, EARS та NFR (Lab 2) | Сутності та атрибути ER-моделі (Lab 1) |
| :--- | :--- | :--- | :--- |
| *Передумова процесу* (вибір книг до `submitOrder`) | Формування аргументів `submitOrder(customerId, items)` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-01`, `REQ-01`, `NFR-01`, `US-01` (Сценарій 1 Gherkin) | `Book` (`id`, `isbn`, `title`, `publication_year`, `price`, `stock_quantity`), `Author` (`id`, `full_name`, `bio`) |
| `[*] --> ValidatingOrder --> StockCheck` | `submitOrder(customerId, items)`, `placeOrder()`, `CustomerRepository.findById()`, `beginTransaction(REPEATABLE_READ)`, `BookRepository.findByIdForUpdate()` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `UC-03`, `REQ-02`, `REQ-03`, `NFR-02`, `US-02` | `Customer` (`id`, `club_member_status`), `Book` (`id`, `stock_quantity`), `OrderItem` (`book_id`, `quantity`); `Order` у БД ще **не створено** |
| `StockCheck --> Rejected --> [*]` (`[Book.stock_quantity < OrderItem.quantity]`) | `recordStockDeficit()`, `BookRepository.releaseRowLock()`, `OrderRepository.auditRejectedOrder()`, `rollbackTransaction()`, `HTTP 422 Unprocessable Entity` (`scenario-2`) | `UC-02`, `UC-03`, `REQ-02`, `NFR-02`, `US-02` (Сценарій 3 Gherkin) | `Book` (`id`, `stock_quantity`), `OrderItem` (`quantity`), `Order` (`status` — запис не створюється, перехід у `confirmed` заблоковано) |
| `StockCheck --> PricingChoice --> Pending` (`[Book.stock_quantity ≥ OrderItem.quantity]`, `[Customer.club_member_status = true / false]`) | `BookRepository.updateStockQuantity()`, `calculateClubPrice()` (`0.85`) або `assignStandardPrice()`, `OrderRepository.saveOrder(status="pending")`, `OrderRepository.saveOrderItem(unit_price)` (`scenario-1`, `scenario-3`) | `UC-02`, `UC-03`, `UC-04`, `REQ-03`, `REQ-04`, `REQ-07`, `NFR-02`, `US-02`, `US-03` (Сценарії 2, 4 Gherkin) | `Customer` (`id`, `club_member_status`), `Book` (`id`, `price`, `stock_quantity`), `Order` (`id`, `customer_id`, `order_date`, `status = pending`), `OrderItem` (`id`, `order_id`, `book_id`, `quantity`, `unit_price`) |
| `Pending --> Confirmed --> PrepFork` | `OrderRepository.updateOrderStatus(orderId, "confirmed")`, `commitTransaction()`, `updateBookPrice()` / `findOrderItemsByOrderId()` (перевірка `REQ-07`), `HTTP 201 Created` (`scenario-1`, `scenario-3`) | `UC-02`, `REQ-03`, `REQ-07`, `NFR-02`, `US-02`, `US-03` | `Order` (`id`, `status = confirmed`), `OrderItem` (`unit_price` імутабельна), `Book` (`price`) |
| `PrepFork --> PickingBooks / PreparingShipmentData --> PrepJoin --> ReadyToShip` | Наступний етап життєвого циклу після завершення `UC-02` (`HTTP 201`) без очікування клієнта | `UC-05`, `REQ-05`, `US-04` (передумова Сценарію 5 Gherkin: `Order.status = "processing"`) | `Order` (`id`, `status = processing`), `OrderItem` (`order_id`, `book_id`, `quantity`), `Shipment` (`carrier`, `delivery_address`) |
| `ReadyToShip <--> AwaitingCarrier` (`registerShipment` та таймаут `> 3000 мс`) | Зовнішня інтеграція сервісного шару після `UC-02` (`CarrierService.registerShipment`, таймаут і відсутність створення `Shipment`) | `UC-05`, `REQ-05`, `NFR-03`, `US-04` (Сценарій 5 Gherkin) | `Order` (`id`, `status = processing`), `Shipment` (`id`, `order_id`, `carrier`, `delivery_address` — не створюється при таймауті) |
| `AwaitingCarrier --> Shipped` | Створення запису відправлення і перехід `Order.status` у `shipped` | `UC-05`, `REQ-05`, `US-04` (Сценарій 5 Gherkin) | `Order` (`id`, `status = shipped`), `Shipment` (`id`, `order_id`, `carrier`, `tracking_number`, `delivery_address`, `shipped_at`, `delivery_status = dispatched`) |
| `Shipped` / `InTransit` (самопереходи `HTTP 401`, ідемпотентний `HTTP 200`, SLA-ескалація, pull-трекінг) $\rightarrow$ `Delivered --> [*]` | Обробка webhook-подій, перевірка безпеки, читання трекінгу в сервісному шарі та автофіналізація без блокування на клієнта | `UC-05`, `UC-06`, `REQ-06`, `REQ-07`, `NFR-04`, `US-04`, `US-05` (Сценарій 6 Gherkin) | `Order` (`id`, `status = delivered`), `OrderItem` (`unit_price`), `Shipment` (`id`, `order_id`, `carrier`, `tracking_number`, `delivery_status = in_transit / delivered`), `Customer` (`id`, `full_name`) |
| *Out of Scope (2-га ітерація)* | За межами поточних діаграм Lab 3 (заплановано для наступного релізу) | `REQ-08` (Email/SMS при `shipped`), `REQ-09` (скасування з `pending` у `cancelled`) | `Customer` (`email`, `phone`, `created_at`), `Order` (`status = cancelled`), `Book` (`stock_quantity`) |
