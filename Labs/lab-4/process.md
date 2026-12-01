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

1. **Дискретний скінченний життєвий цикл сутності `Order`:** У концептуальній ER-моделі ([`Labs/lab-1/model.mmd`](../lab-1/model.mmd)) та вимогах EARS ([`Labs/lab-2/requirements.md`](../lab-2/requirements.md)) замовлення має чіткий атрибут стану `Order.status` (`pending` $\rightarrow$ `confirmed` $\rightarrow$ `processing` $\rightarrow$ `shipped` $\rightarrow$ `delivered`), доповнений статусами доставки `Shipment.delivery_status` (`dispatched` $\rightarrow$ `in_transit` $\rightarrow$ `delivered`). Машина станів формально гарантує, що у будь-який момент часу замовлення перебуває рівно в одному визначеному стані (або в явній паралельній підготовці всередині `processing`).
2. **Подієва та повідомленнєва природа переходів:** Переходи між станами ініціюються зовнішніми й внутрішніми подіями — HTTP-запитом покупця `submitOrder`, результатом перевірки залишку в транзакції `REPEATABLE_READ`, командою менеджера книгарні `StoreManager`, синхронною відповіддю або таймаутом `CarrierService` (`3000 мс`), а також криптографічно підписаними webhook-повідомленнями (`TLS 1.3 + HMAC-SHA256`).
3. **Нативна підтримка розгалужень і паралелізму:** Синтаксис `stateDiagram-v2` нативно підтримує умовні вузли вибору `<<choice>>` (перевірка складських залишків і визначення клубної знижки 15%), а також синхронні паралельні секції `<<fork>>` / `<<join>>` (одночасна фізична комплектація книг на складі та підготовка даних доставки).
4. **Пряме узгодження з контрактами `NFR-02`, `NFR-03` та `NFR-04`:** Стани й зворотні переходи дають змогу явно зафіксувати інваріанти відмовостійкості (повернення до `ReadyToShip` у статусі `processing` без створення фантомного `Shipment` при таймауті `CarrierService`) та безпеки (блокування зміни стану і відповідь `HTTP 401` при невалідному підписі вебхука).

*(Примітка щодо меж першої ітерації: вимоги `REQ-08` щодо push-сповіщень на `Customer.email` / `Customer.phone` та `REQ-09` щодо скасування замовлення зі статусом `cancelled` зафіксовані в [`Labs/lab-2/requirements.md`](../lab-2/requirements.md) та [`Labs/lab-4/spec.md`](./spec.md) як Out of Scope першої ітерації, тому в діаграмі станів першої ітерації не моделюються).*

---

## 2. Діаграма машини станів (`Order` Lifecycle)

Вихідний файл діаграми: [`Labs/lab-4/model.mmd`](./model.mmd)  
Графічний рендер діаграми: [`Labs/lab-4/diagram.png`](./diagram.png)

![Діаграма машини станів життєвого циклу замовлення](./diagram.png)

```mermaid
stateDiagram-v2
    direction TB

    state "Оформлення замовлення (Order.status = pending)" as Pending
    state StockCheck <<choice>>
    state "Замовлення відхилено (відкат транзакції)" as Rejected
    state PricingChoice <<choice>>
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

    [*] --> Pending : Прийом submitOrder від Customer або ClubMember
    Pending --> StockCheck : Перевірка Book.stock_quantity у транзакції REPEATABLE_READ

    StockCheck --> Rejected : [stock_quantity менше quantity] Запис auditRejectedOrder та rollbackTransaction
    Rejected --> [*] : Система надсилає Customer або ClubMember HTTP 422 InsufficientStockException

    StockCheck --> PricingChoice : [stock_quantity достатньо] Списання Book.stock_quantity
    PricingChoice --> Confirmed : [club_member_status = true] Клубна знижка 15% у unit_price та commitTransaction
    PricingChoice --> Confirmed : [club_member_status = false] Базова ціна Book.price у unit_price та commitTransaction

    Confirmed --> PrepFork : Система надсилає Customer або ClubMember HTTP 201 Created і передає наряд StoreManager

    PrepFork --> PickingBooks : StoreManager отримує наряд і комплектує книги зі складу
    PrepFork --> PreparingShipmentData : Система готує delivery_address і параметри carrier

    PickingBooks --> PrepJoin : StoreManager підтверджує готовність пакунка
    PreparingShipmentData --> PrepJoin : Супровідні документи сформовано

    PrepJoin --> ReadyToShip : Синхронізація підготовки (Order.status = processing)

    ReadyToShip --> AwaitingCarrier : StoreManager ініціює відправку, система надсилає CarrierService запит registerShipment
    AwaitingCarrier --> Shipped : Отримання відповіді CarrierService (tracking_number), створення Shipment (dispatched), повідомлення StoreManager
    AwaitingCarrier --> ReadyToShip : Таймаут CarrierService понад 3000 мс, збереження status = processing без Shipment, помилка шлюзу StoreManager до 3500 мс

    Shipped --> Shipped : Невалідний підпис HMAC-SHA256 у webhook, відповідь HTTP 401 без зміни БД
    Shipped --> InTransit : Прийом валідного webhook CarrierService (TLS 1.3, HMAC-SHA256) зі статусом in_transit
    Shipped --> Delivered : Прийом валідного webhook CarrierService (TLS 1.3, HMAC-SHA256) зі статусом delivered

    InTransit --> InTransit : Невалідний підпис HMAC-SHA256 або повторний статус, HTTP 401 або без зміни стану
    InTransit --> Delivered : Прийом валідного webhook CarrierService (TLS 1.3, HMAC-SHA256) зі статусом delivered

    Delivered --> [*] : Customer або ClubMember переглядає фінальний статус delivered у кабінеті
```

---

## 3. Опис станів, умовних розгалужень та паралельних гілок

### 3.1. Стани життєвого циклу замовлення

| Ідентифікатор стану | Прив'язка до ER (`Order.status` / `Shipment.delivery_status`) | Призначення та інваріанти стану |
| :--- | :--- | :--- |
| **`[*]` (Початковий)** | До створення `Order` | Точка входу в процес: покупець (`Customer` або `ClubMember`) ініціює запит оформлення замовлення `submitOrder`. |
| **`Pending`** | `Order.status = 'pending'` | Відкриття БД-транзакції з рівнем ізоляції `REPEATABLE_READ` (`NFR-02`), песимістичне блокування записів `Book` (`findByIdForUpdate`) та зчитування профілю покупця `Customer.club_member_status`. |
| **`Rejected`** | Транзакцію відкочено (запис `Order` у стан `confirmed` не переводиться) | Негативний стан завершення при браку товару (`REQ-02`). Виконується аудит спроби (`auditRejectedOrder`), `rollbackTransaction()` зі збереженням вихідного `Book.stock_quantity` та формуванням `HTTP 422`. |
| **`Confirmed`** | `Order.status = 'confirmed'` | Усі позиції `OrderItem` збережені з імутабельною історичною ціною `unit_price` (`REQ-07`), `Book.stock_quantity` списано, транзакцію зафіксовано (`commitTransaction`), покупцеві надіслано `HTTP 201 Created`. |
| **`PickingBooks`** | `Order.status = 'processing'` | Гілка фізичної комплектації книг на складі книгарні менеджером `StoreManager` згідно зі списком `OrderItem`. |
| **`PreparingShipmentData`** | `Order.status = 'processing'` | Паралельна гілка підготовки логістичних параметрів відправлення (`Shipment.delivery_address`, вибір `Shipment.carrier`) і супровідних документів. |
| **`ReadyToShip`** | `Order.status = 'processing'` | Стан готовності скомплектованого замовлення до реєстрації у зовнішнього перевізника (`UC-05`). Також слугує точкою безпечного повернення після таймауту `CarrierService` (`NFR-03`) без створення пошкодженого запису `Shipment`. |
| **`AwaitingCarrier`** | `Order.status = 'processing'` | Стан очікування синхронної HTTP-відповіді від `CarrierService` на запит `registerShipment` із жорстким обмеженням часу очікування `3000 мс` (`NFR-03`). |
| **`Shipped`** | `Order.status = 'shipped'`, `Shipment.delivery_status = 'dispatched'` | Запис `Shipment` створено з валідним `tracking_number` та часом `shipped_at`; посилку зареєстровано у перевізника і передано до відправлення (`REQ-05`). |
| **`InTransit`** | `Order.status = 'shipped'`, `Shipment.delivery_status = 'in_transit'` | Посилка перебуває в дорозі; проміжні події логістики синхронізовано через валідний webhook від `CarrierService` (`UC-06`, `NFR-04`). |
| **`Delivered`** | `Order.status = 'delivered'`, `Shipment.delivery_status = 'delivered'` | Фінальне вручення посилки підтверджене верифікованим webhook від `CarrierService` (`REQ-06`); покупець бачить завершений статус замовлення. |
| **`[*]` (Кінцевий)** | Термінальне завершення (`Rejected` або `Delivered`) | Завершення життєвого циклу замовлення: або відмова при нестачі книг (`HTTP 422`), або успішне отримання посилки покупцем (`delivered`). |

---

### 3.2. Умовні розгалуження (`<<choice>>`)

1. **`StockCheck` (`<<choice>>`) — Перевірка достатності складських залишків (`UC-03`, `REQ-02`, `NFR-02`):**
   * **Гілка `[stock_quantity < quantity]`:** Спрацьовує, якщо хоча б для однієї позиції замовлення запитана кількість перевищує залишок на складі. Блокування рядків знімається (`releaseRowLock`), фіксується аудит `auditRejectedOrder`, виконується `rollbackTransaction()` і перехід у `Rejected`.
   * **Гілка `[stock_quantity >= quantity]`:** Усі позиції наявні; виконується списання `Book.stock_quantity` у межах транзакції `REPEATABLE_READ` і перехід до розрахунку тарифу `PricingChoice`.

2. **`PricingChoice` (`<<choice>>`) — Застосування клубної ціни або базового прайсу (`UC-04`, `REQ-03`, `REQ-04`, `REQ-07`):**
   * **Гілка `[club_member_status = true]`:** Для члена клубу (`ClubMember`) розраховується знижка 15% (`unit_price = Book.price * 0.85`), фіксується в `OrderItem.unit_price`, виконується `commitTransaction()` та перехід у `Confirmed`.
   * **Гілка `[club_member_status = false]`:** Для звичайного покупця (`Customer`) у `OrderItem.unit_price` фіксується базова каталожна ціна `Book.price`, виконується `commitTransaction()` та перехід у `Confirmed`.

---

### 3.3. Паралельні гілки (`<<fork>>` / `<<join>>`)

Секція паралельного виконання моделює роботу всередині статусу `Order.status = 'processing'` одразу після підтвердження замовлення:

* **`PrepFork` (`<<fork>>`):** Після того як система надсилає покупцю `HTTP 201 Created` і передає наряд на виконання, процес розгалужується на два незалежні потоки:
  1. **`PickingBooks`:** Фізичний збір і пакування примірників книг на складі актором `StoreManager`.
  2. **`PreparingShipmentData`:** Підготовка системних даних доставки (`delivery_address`, вибір `carrier`: `nova_poshta | ukrposhta | courier`) та супровідних документів.
* **`PrepJoin` (`<<join>>`):** Бар'єр синхронізації гарантує, що перехід до стану `ReadyToShip` і подальша реєстрація відправлення в `CarrierService` не відбудуться доти, доки не завершаться **обидві** гілки — і фізична комплектація пакунка, і формування даних відправки.

---

## 4. Таблиця повідомлень та реакцій системи

Таблиця описує всі повідомлення між системою онлайн-книгарні, користувачами (`Customer` / `ClubMember`, `StoreManager`) і зовнішнім сервісом `CarrierService`, включно з обробкою успішних відповідей та таймаутів / відсутності відповіді.

| № | Відправник | Отримувач | Вміст повідомлення | Реакція на відповідь | Реакція на відсутність відповіді / таймаут |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | `Customer` / `ClubMember` | Система (`OrderController`) | `submitOrder(customerId, items: [{bookId, quantity}])` — запит оформлення замовлення | Валідація залишків у транзакції `REPEATABLE_READ`, розрахунок `unit_price` та повернення `HTTP 201` або `HTTP 422` | За відсутності запиту замовлення не створюється; при обриві мережі до `commitTransaction` транзакція автоматично відкочується без зміни `Book.stock_quantity` (`NFR-02`) |
| **2** | Система (`OrderController`) | `Customer` / `ClubMember` | `HTTP 201 Created` (`Order.id`, `status = confirmed`, `unit_price`) або `HTTP 422` (`InsufficientStockException`) | При `201` покупець очікує відправку; при `422` бачить доступний залишок і змінює кошик (`REQ-02`) | При втраті відповіді клієнтом стан у БД вже консистентний (`confirmed` або відсутність замовлення), тож оновлення сторінки відображає коректний результат |
| **3** | Система | `StoreManager` | Наряд на комплектацію підтвердженого замовлення (`Order.id`, позиції `OrderItem`, `quantity`) | Менеджер запускає гілку `PickingBooks`, збирає пакунок і підтверджує готовність у `PrepJoin` | Замовлення залишається в черзі (`confirmed` / `processing`) до взяття в роботу менеджером без деградації даних |
| **4** | `StoreManager` | Система | Команда реєстрації відправлення із вибором `Shipment.carrier` та `Shipment.delivery_address` | Система формує вихідний API-виклик `registerShipment` до `CarrierService` та переходить у `AwaitingCarrier` | Замовлення залишається у стані `ReadyToShip` (`Order.status = processing`) в очікуванні команди менеджера |
| **5** | Система | `CarrierService` | `registerShipment(orderId, carrier, delivery_address)` — запит генерації ТТН (`UC-05`, `REQ-05`) | За відповіді `<= 3000 мс` із `tracking_number` створюється `Shipment` (`dispatched`, `shipped_at`), `Order.status` стає `shipped` | При відсутності відповіді `> 3000 мс` (`NFR-03`) з'єднання переривається, `Shipment` не створюється, `Order.status` лишається `processing` (`ReadyToShip`) |
| **6** | Система | `StoreManager` | Підтвердження створення ТТН (`tracking_number`) або помилка шлюзу (`Gateway Timeout`) | При успіху менеджер передає посилку перевізнику; при помилці шлюзу повторює спробу реєстрації | Згідно з `NFR-03`, система гарантує відповідь про помилку шлюзу менеджеру за `<= 3500 мс`, не блокуючи інтерфейс і не залишаючи фантомних записів |
| **7** | `CarrierService` | Система | Webhook через `HTTPS TLS 1.3` із заголовком `HMAC-SHA256`, `tracking_number`, `delivery_status` (`in_transit` / `delivered`) | При валідному підписі оновлюється `Shipment.delivery_status`, при `delivered` `Order.status` стає `delivered`, відповідь `HTTP 200`; при невалідному підписі — `HTTP 401` без змін БД (`NFR-04`) | За відсутності або затримки webhook замовлення залишається у стані `Shipped` або `InTransit` без передчасного закриття до приходу валідного підтвердження |
| **8** | `Customer` / `ClubMember` | Система (`UC-06`) | Запит перегляду статусу замовлення і трекінгу в особистому кабінеті (pull-модель) | Система повертає актуальні `Order.status`, `Shipment.carrier`, `tracking_number` та `delivery_status` | У разі тимчасової недоступності запиту стан замовлення в БД не змінюється; покупець може повторити перегляд пізніше |

---

## 5. Таблиця наскрізної узгодженості (Lab 4 ↔ Lab 3 ↔ Lab 2 ↔ Lab 1)

Таблиця демонструє повну трасованість елементів машини станів (Лабораторна робота №4) із діаграмами послідовності (Лабораторна робота №3), прецедентами/вимогами/NFR (Лабораторна робота №2) та сутностями/атрибутами ER-моделі (Лабораторна робота №1).

| Елемент State Machine (Lab 4) | Діаграма послідовності та операції (Lab 3) | Use Cases, EARS та NFR (Lab 2) | Сутності та атрибути ER-моделі (Lab 1) |
| :--- | :--- | :--- | :--- |
| *Передумова процесу* (вибір книг до `submitOrder`) | Передається у `submitOrder(customerId, items)` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-01`, `REQ-01`, `NFR-01`, `US-01` (Сценарій 1 Gherkin) | `Book` (`id`, `isbn`, `title`, `publication_year`, `price`, `stock_quantity`), `Author` (`id`, `full_name`, `bio`) |
| `[*] --> Pending` та перевірка `StockCheck <<choice>>` | `submitOrder()`, `placeOrder()`, `CustomerRepository.findById()`, `beginTransaction(REPEATABLE_READ)`, `BookRepository.findByIdForUpdate()` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `UC-03`, `REQ-02`, `REQ-03`, `NFR-02`, `US-02` | `Customer` (`id`, `club_member_status`), `Book` (`id`, `stock_quantity`), `Order` (`id`, `customer_id`, `order_date`, `status`), `OrderItem` (`book_id`, `quantity`) |
| `StockCheck --> Rejected --> [*]` | `recordStockDeficit()`, `BookRepository.releaseRowLock()`, `OrderRepository.auditRejectedOrder()`, `rollbackTransaction()`, `HTTP 422 InsufficientStockException` (`scenario-2`) | `UC-02`, `UC-03`, `REQ-02`, `NFR-02`, `US-02` (Сценарій 3 Gherkin) | `Book` (`id`, `stock_quantity`), `OrderItem` (`quantity`), `Order` (`status` — перехід у `confirmed` заблоковано) |
| `StockCheck --> PricingChoice <<choice>> --> Confirmed` | `BookRepository.updateStockQuantity()`, `calculateClubPrice()` (`0.85`) або `assignStandardPrice()`, `saveOrder()`, `saveOrderItem()`, `updateOrderStatus("confirmed")`, `commitTransaction()`, `updateBookPrice()`, `findOrderItemsByOrderId()`, `HTTP 201` (`scenario-1`, `scenario-3`) | `UC-02`, `UC-03`, `UC-04`, `REQ-03`, `REQ-04`, `REQ-07`, `NFR-02`, `US-02`, `US-03` (Сценарії 2, 4 Gherkin) | `Customer` (`id`, `club_member_status`), `Book` (`id`, `price`, `stock_quantity`), `Order` (`id`, `customer_id`, `order_date`, `status = confirmed`), `OrderItem` (`id`, `order_id`, `book_id`, `quantity`, `unit_price`) |
| `Confirmed --> PrepFork --> PickingBooks / PreparingShipmentData --> PrepJoin --> ReadyToShip` | Подальша логістична обробка підтвердженого `Order` після повернення `HTTP 201` (`OrderService` / `OrderRepository`) | `UC-05`, `REQ-05`, `US-04` (передумова Сценарію 5 Gherkin: `Order.status = "processing"`) | `Order` (`id`, `status = processing`), `OrderItem` (`order_id`, `book_id`, `quantity`), `Shipment` (`carrier`, `delivery_address`) |
| `ReadyToShip <--> AwaitingCarrier` (успіх та таймаут `3000 мс`) | Наступний сервісний етап після `UC-02` (зовнішній виклик `CarrierService.registerShipment`) | `UC-05`, `REQ-05`, `NFR-03`, `US-04` (Сценарій 5 Gherkin) | `Order` (`id`, `status = processing`), `Shipment` (`id`, `order_id`, `carrier`, `delivery_address`) |
| `AwaitingCarrier --> Shipped` | Фіксація запису відправлення та перехід статусу замовлення у `shipped` | `UC-05`, `REQ-05`, `US-04` (Сценарій 5 Gherkin) | `Order` (`id`, `status = shipped`), `Shipment` (`id`, `order_id`, `carrier`, `tracking_number`, `delivery_address`, `shipped_at`, `delivery_status = dispatched`) |
| `Shipped --> InTransit --> Delivered --> [*]` (+ відхилення `HTTP 401` при невалідному `HMAC-SHA256`) | Читання та оновлення стану `Order` через сервісний шар (pull-перегляд клієнтом і webhook-синхронізація) | `UC-05`, `UC-06`, `REQ-06`, `REQ-07`, `NFR-04`, `US-04`, `US-05` (Сценарій 6 Gherkin) | `Order` (`id`, `status = delivered`), `OrderItem` (`unit_price`), `Shipment` (`id`, `order_id`, `carrier`, `tracking_number`, `delivery_status = in_transit / delivered`), `Customer` (`id`, `full_name`) |
| *Out of Scope (2-га ітерація)* | За межами поточних діаграм Lab 3 (заплановано для наступного релізу) | `REQ-08` (Email/SMS при `shipped`), `REQ-09` (скасування з `pending` у `cancelled`) | `Customer` (`email`, `phone`, `created_at`), `Order` (`status = cancelled`), `Book` (`stock_quantity`) |
