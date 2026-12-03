# Архітектура програмного забезпечення (Component Diagram): Онлайн-книгарня «Клуб читачів»

**Проєкт:** Онлайн-книгарня «Клуб читачів» (`Online Bookstore System`)  
**Лабораторна робота:** №5  
**Документ:** `Labs/lab-5/architecture.md`  
**Вхідні артефакти:**
* Специфікація компонентної архітектури: [`Labs/lab-5/spec.md`](./spec.md)
* Концептуальна модель даних (ER, 3NF): [`Labs/lab-1/model.mmd`](../lab-1/model.mmd)
* Вимоги EARS, NFR, User Stories та Gherkin: [`Labs/lab-2/requirements.md`](../lab-2/requirements.md)
* Діаграми послідовності (Sequence Diagrams): [`Labs/lab-3/interactions.md`](../lab-3/interactions.md)
* Машина станів виконання замовлення (State Machine): [`Labs/lab-4/process.md`](../lab-4/process.md)

---

## 1. Архітектурний контекст та межа системи (`System Boundary`)

Компонентна архітектура системи онлайн-книгарні «Клуб читачів» спроєктована за **п'ятишаровим принципом (5-Tier Layered Architecture)** із дотриманням принципів **ISP (Interface Segregation Principle)** на межі API та **Anti-Corruption Layer (ACL)** для ізоляції зовнішніх логістичних протоколів:

1. **Усередині межі системи (`SystemBoundary`):**
   * **1. UI-шар (Presentation Layer):** `CustomerWebApp`, `ManagerAdminPortal`.
   * **2. API / Backend Controllers (Вхідний шар):** `CatalogController`, `OrderController`, `ShipmentController` (надає розділені за ролями інтерфейси `ITrackingAPI` та `IFulfillmentAPI`), `CarrierWebhookController`.
   * **3. Шар бізнес-сервісів (Application / Domain Services):** `CatalogService`, `OrderService`, `ShipmentService`.
   * **4. Шар доступу до даних та зовнішніх адаптерів (Data Access & Integration Layer):** `BookRepository`, `CustomerRepository`, `OrderRepository`, `ShipmentRepository`, а також інтеграційний адаптер `CarrierApiClient` (`provides: ICarrierGateway`).
   * **5. Шар збереження даних (Database Layer):** `BookstoreDB` (`PostgreSQL`, 3NF із 6 таблицями: `Customer`, `Author`, `Book`, `Order`, `OrderItem`, `Shipment`).
2. **За межею системи (Зовнішні актори та інтеграції):**
   * **Користувачі (`Actors`):** `Customer` / `ClubMember` та `StoreManager`.
   * **Активна зовнішня інтеграція (In Scope):** `CarrierService` (зовнішній API логістичних операторів `nova_poshta | ukrposhta | courier`).
   * **Зарезервована інтеграція (Out of Scope 1-ї ітерації):** `NotificationGateway` — запланований для 2-ї ітерації шлюз Email/SMS-сповіщень на `Customer.email` і `Customer.phone` під непокриту вимогу `REQ-08` (у 1-й ітерації клієнт отримує статус через pull-модель у `UC-06`; вимога `REQ-09` щодо скасування замовлення зі статусом `cancelled` також залишається в беклозі 2-ї ітерації).

---

## 2. Діаграма компонентів (`UML Component Diagram`)

Вихідний файл діаграми: [`Labs/lab-5/model.mmd`](./model.mmd)  
Графічний рендер діаграми: [`Labs/lab-5/diagram.png`](./diagram.png)

![Діаграма компонентів архітектури](./diagram.png)

```mermaid
flowchart TB
    %% Стилі вузлів діаграми компонентів
    classDef actorNode fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,rx:6px,ry:6px;
    classDef uiComponent fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,rx:4px,ry:4px;
    classDef apiComponent fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,rx:4px,ry:4px;
    classDef serviceComponent fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,rx:4px,ry:4px;
    classDef repoComponent fill:#fff8e1,stroke:#f9a825,stroke-width:2px,rx:4px,ry:4px;
    classDef adapterComponent fill:#e0f2f1,stroke:#00695c,stroke-width:2px,rx:4px,ry:4px;
    classDef dbComponent fill:#fce4ec,stroke:#c2185b,stroke-width:2px;
    classDef interfaceNode fill:#ffffff,stroke:#455a64,stroke-width:1.5px;
    classDef externalNode fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,rx:4px,ry:4px;
    classDef futureNode fill:#f5f5f5,stroke:#757575,stroke-width:1.5px,stroke-dasharray: 5 5;

    %% Зовнішні користувачі (Actors)
    subgraph Actors ["Користувачі системи (External Actors)"]
        direction LR
        Customer["«actor»<br/>Customer / ClubMember<br/>(Покупець / Член клубу)"]:::actorNode
        StoreManager["«actor»<br/>StoreManager<br/>(Менеджер книгарні)"]:::actorNode
    end

    %% Межа системи онлайн-книгарні
    subgraph SystemBoundary ["Online Bookstore System «Клуб читачів» (System Boundary)"]
        direction TB

        %% 1. UI-шар
        subgraph UILayer ["1. UI-шар (Presentation Layer)"]
            direction LR
            CustomerWebApp["«component»<br/>CustomerWebApp<br/>(Пошук, кошик, замовлення, трекінг)"]:::uiComponent
            ManagerAdminPortal["«component»<br/>ManagerAdminPortal<br/>(Комплектація, реєстрація ТТН, SLA)"]:::uiComponent
        end

        %% 2. API / Backend Controllers
        subgraph APILayer ["2. API / Backend Controllers (Вхідний шар)"]
            direction TB
            ICatalogAPI(["«interface»<br/>ICatalogAPI<br/>(searchBooks)"]):::interfaceNode
            IOrderAPI(["«interface»<br/>IOrderAPI<br/>(submitOrder, getOrdersForPicking)"]):::interfaceNode
            ITrackingAPI(["«interface»<br/>ITrackingAPI<br/>(search/getTracking)"]):::interfaceNode
            IFulfillmentAPI(["«interface»<br/>IFulfillmentAPI<br/>(registerShipment, confirmPacking, getSlaAlerts)"]):::interfaceNode
            ICarrierWebhookAPI(["«interface»<br/>ICarrierWebhookAPI<br/>(onDeliveryWebhook)"]):::interfaceNode

            CatalogController["«component»<br/>CatalogController"]:::apiComponent
            OrderController["«component»<br/>OrderController"]:::apiComponent
            ShipmentController["«component»<br/>ShipmentController"]:::apiComponent
            CarrierWebhookController["«component»<br/>CarrierWebhookController"]:::apiComponent

            ICatalogAPI -- "«provides»" --- CatalogController
            IOrderAPI -- "«provides»" --- OrderController
            ITrackingAPI -- "«provides»" --- ShipmentController
            IFulfillmentAPI -- "«provides»" --- ShipmentController
            ICarrierWebhookAPI -- "«provides»" --- CarrierWebhookController
        end

        %% 3. Шар бізнес-сервісів
        subgraph ServiceLayer ["3. Шар бізнес-сервісів (Application / Domain Services)"]
            direction TB
            ICatalogService(["«interface»<br/>ICatalogService"]):::interfaceNode
            IOrderService(["«interface»<br/>IOrderService"]):::interfaceNode
            IShipmentService(["«interface»<br/>IShipmentService"]):::interfaceNode

            CatalogService["«component»<br/>CatalogService"]:::serviceComponent
            OrderService["«component»<br/>OrderService"]:::serviceComponent
            ShipmentService["«component»<br/>ShipmentService"]:::serviceComponent

            ICatalogService -- "«provides»" --- CatalogService
            IOrderService -- "«provides»" --- OrderService
            IShipmentService -- "«provides»" --- ShipmentService
        end

        %% 4. Шар доступу до даних та адаптерів
        subgraph DataAccessLayer ["4. Шар доступу до даних та адаптерів (Data Access & Integration Layer)"]
            direction TB
            IBookRepository(["«interface»<br/>IBookRepository"]):::interfaceNode
            ICustomerRepository(["«interface»<br/>ICustomerRepository"]):::interfaceNode
            IOrderRepository(["«interface»<br/>IOrderRepository"]):::interfaceNode
            IShipmentRepository(["«interface»<br/>IShipmentRepository"]):::interfaceNode
            ICarrierGateway(["«interface»<br/>ICarrierGateway<br/>(registerShipment)"]):::interfaceNode

            BookRepository["«component»<br/>BookRepository<br/>(Book, Author)"]:::repoComponent
            CustomerRepository["«component»<br/>CustomerRepository<br/>(Customer)"]:::repoComponent
            OrderRepository["«component»<br/>OrderRepository<br/>(Order, OrderItem)"]:::repoComponent
            ShipmentRepository["«component»<br/>ShipmentRepository<br/>(Shipment)"]:::repoComponent
            CarrierApiClient["«component»<br/>CarrierApiClient<br/>(ACL Adapter, Timeout 3000 мс)"]:::adapterComponent

            IBookRepository -- "«provides»" --- BookRepository
            ICustomerRepository -- "«provides»" --- CustomerRepository
            IOrderRepository -- "«provides»" --- OrderRepository
            IShipmentRepository -- "«provides»" --- ShipmentRepository
            ICarrierGateway -- "«provides»" --- CarrierApiClient
        end

        %% 5. Шар збереження даних
        subgraph DatabaseLayer ["5. Шар збереження даних (Database Layer)"]
            direction TB
            IPersistenceSQL(["«interface»<br/>IPersistenceSQL"]):::interfaceNode
            BookstoreDB[("«database»<br/>BookstoreDB<br/>(PostgreSQL 3NF: Customer, Author, Book, Order, OrderItem, Shipment)")]:::dbComponent

            IPersistenceSQL -- "«provides»" --- BookstoreDB
        end
    end

    %% Зовнішні системи за межею системи
    subgraph ExternalSystems ["Зовнішні інтеграції (External Systems)"]
        direction TB
        ICarrierLogisticsAPI(["«interface»<br/>ICarrierLogisticsAPI<br/>(registerShipment)"]):::interfaceNode
        CarrierService["«external system»<br/>CarrierService<br/>(nova_poshta | ukrposhta | courier)"]:::externalNode

        INotificationAPI(["«interface»<br/>INotificationAPI (REQ-08)"]):::futureNode
        NotificationGateway["«external system»<br/>NotificationGateway<br/>(Out of Scope: 2-га ітерація)"]:::futureNode

        ICarrierLogisticsAPI -- "«provides»" --- CarrierService
        INotificationAPI -- "«provides»" --- NotificationGateway
    end

    %% Взаємодія користувачів з UI-шаром
    Customer -. "HTTPS / Browser" .-> CustomerWebApp
    StoreManager -. "HTTPS / Browser" .-> ManagerAdminPortal

    %% Залежності UI -> API (Required, згідно з ISP)
    CustomerWebApp -. "«requires»<br/>REST (p95 ≤ 200 мс, NFR-01)" .-> ICatalogAPI
    CustomerWebApp -. "«requires»<br/>REST (HTTP 201 / 422)" .-> IOrderAPI
    CustomerWebApp -. "«requires»<br/>REST (Pull-трекінг UC-06)" .-> ITrackingAPI
    ManagerAdminPortal -. "«requires»<br/>REST (Наряд на комплектацію, PickingBooks)" .-> IOrderAPI
    ManagerAdminPortal -. "«requires»<br/>REST (Реєстрація ТТН, SLA, UC-05)" .-> IFulfillmentAPI

    %% Залежності API -> Services (Required)
    CatalogController -. "«requires»" .-> ICatalogService
    OrderController -. "«requires»" .-> IOrderService
    ShipmentController -. "«requires»" .-> IShipmentService
    CarrierWebhookController -. "«requires»<br/>(після HMAC-SHA256, NFR-04)" .-> IShipmentService

    %% Залежності Services -> Repositories & Integration Adapters (Required)
    CatalogService -. "«requires»" .-> IBookRepository
    OrderService -. "«requires»" .-> ICustomerRepository
    OrderService -. "«requires»<br/>REPEATABLE_READ + FOR UPDATE" .-> IBookRepository
    OrderService -. "«requires»<br/>REPEATABLE_READ" .-> IOrderRepository
    ShipmentService -. "«requires»" .-> IOrderRepository
    ShipmentService -. "«requires»" .-> IShipmentRepository
    ShipmentService -. "«requires»" .-> ICarrierGateway

    %% Залежності Repositories -> Database (Required)
    BookRepository -. "«requires»<br/>SQL (SELECT FOR UPDATE)" .-> IPersistenceSQL
    CustomerRepository -. "«requires»<br/>SQL" .-> IPersistenceSQL
    OrderRepository -. "«requires»<br/>SQL (REPEATABLE_READ)" .-> IPersistenceSQL
    ShipmentRepository -. "«requires»<br/>SQL" .-> IPersistenceSQL

    %% Зовнішня інтеграція через CarrierApiClient та майбутній NotificationGateway
    CarrierApiClient -. "«requires»<br/>HTTPS REST (Timeout 3000 мс, NFR-03)" .-> ICarrierLogisticsAPI
    CarrierService -. "«webhook / calls»<br/>HTTPS TLS 1.3 + HMAC-SHA256 (NFR-04)" .-> ICarrierWebhookAPI
    ShipmentService -. "«future / Out of Scope»<br/>REQ-08 (2-га ітерація)" .-> INotificationAPI
```

---

## 3. Каталог компонентів

### 3.1. Внутрішні компоненти системи (`SystemBoundary`)

| Шар архітектури | Компонент | Стереотип | Відповідальність та ключові операції | Задіяні сутності ER (Lab 1) | Вимоги та NFR (Lab 2) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. UI-шар** | `CustomerWebApp` | `«component»` | Вебінтерфейс покупця (`Customer`) та члена клубу (`ClubMember`): пошук і фільтрація книг (`UC-01` через `ICatalogAPI`), оформлення замовлення (`UC-02`..`UC-04` через `IOrderAPI`), pull-трекінг статусу замовлення і ТТН (`UC-06` через `ITrackingAPI`). | `Book`, `Author`, `Customer`, `Order`, `OrderItem`, `Shipment` | `REQ-01`..`REQ-04`, `REQ-07`, `NFR-01` |
| **1. UI-шар** | `ManagerAdminPortal` | `«component»` | Адміністративний портал менеджера книгарні (`StoreManager`): отримання наряду на комплектацію підтверджених `Order` та `OrderItem` (`PickingBooks` через `IOrderAPI`), підтвердження пакування, реєстрація ТТН (`UC-05`) та моніторинг SLA-сповіщень про затримку вебхуків (через `IFulfillmentAPI`). | `Order`, `OrderItem`, `Shipment` | `REQ-05`, `NFR-03` |
| **2. API / Backend** | `CatalogController` | `«component»` | Вхідний REST-контролер каталогу (`provides: ICatalogAPI`): операція `searchBooks` за `Book.title` та `Author.full_name`, серіалізація DTO відповіді у рамках цільової затримки `NFR-01`. | `Book`, `Author` | `REQ-01`, `NFR-01` |
| **2. API / Backend** | `OrderController` | `«component»` | Вхідний REST-контролер замовлень (`provides: IOrderAPI`): обробка `submitOrder(customerId, items)` (`HTTP 201 Created` / `HTTP 422 Unprocessable Entity` при `InsufficientStockException`) та `getOrdersForPicking` для видачі черги підтверджених замовлень менеджеру (`PrepFork` / `PickingBooks`). | `Order`, `OrderItem`, `Customer` | `REQ-02`..`REQ-04`, `REQ-07`, `NFR-02` |
| **2. API / Backend** | `ShipmentController` | `«component»` | REST-контролер доставок із рольовим розділенням за ISP: надає публічний `ITrackingAPI` (`search/getTracking`, `UC-06`) для покупця та адміністративний `IFulfillmentAPI` (`registerShipment`, `confirmPacking`, `getSlaAlerts`, `UC-05`) для `StoreManager` із гарантією відповіді `≤ 3500 мс` (`NFR-03`). | `Shipment`, `Order` | `REQ-05`, `REQ-06`, `NFR-03` |
| **2. API / Backend** | `CarrierWebhookController` | `«component»` | Захищений вхідний HTTP-ендпоінт (`provides: ICarrierWebhookAPI`, операція `onDeliveryWebhook`) для прийому вебхуків від `CarrierService` (`TLS 1.3`): обов'язкова перевірка підпису `HMAC-SHA256`, повернення `HTTP 401 Unauthorized` без модифікації БД при невалідному підписі або `HTTP 200 OK` при валідному чи ідемпотентному повторному запиті. | `Shipment`, `Order` | `REQ-06`, `NFR-04` |
| **3. Бізнес-сервіси** | `CatalogService` | `«component»` | Бізнес-логіка пошуку та агрегації книг із пов'язаними авторами без надмірних блокувань для дотримання `p95 ≤ 200 мс` при `500 RPS`. | `Book`, `Author` | `REQ-01`, `NFR-01` |
| **3. Бізнес-сервіси** | `OrderService` | `«component»` | Оркестратор оформлення замовлення (`placeOrder`) та вибірки нарядів комплектації: явне керування БД-транзакцією `beginTransaction(REPEATABLE_READ)`, `commitTransaction`, `rollbackTransaction`; перевірка `stock_quantity >= quantity` (`recordStockDeficit`), розрахунок тарифу (`calculateClubPrice` 15% або `assignStandardPrice`), збереження `Order` (`pending` → `confirmed`) та імутабельної `OrderItem.unit_price`. | `Customer`, `Book`, `Order`, `OrderItem` | `REQ-02`..`REQ-04`, `REQ-07`, `NFR-02` |
| **3. Бізнес-сервіси** | `ShipmentService` | `«component»` | Доменний оркестратор логістики (`processing` → `shipped` → `delivered`): підготовка `delivery_address` і `carrier`, делегування виклику перевізника в `ICarrierGateway` без прямої залежності від зовнішнього HTTP-протоколу, ідемпотентна обробка вебхуків, SLA-контроль затримок та автозакриття `Order.status = 'delivered'` (`REQ-06`). Зарезервований під майбутню інтеграцію `INotificationAPI` (`REQ-08`). | `Order`, `Shipment` | `REQ-05`, `REQ-06`, `NFR-03`, `NFR-04` |
| **4. Data Access & Integration** | `BookRepository` | `«component»` | Репозиторій каталогу та складу (`Book`, `Author`): пошук книг/авторів, песимістичне блокування рядків `findByIdForUpdate` (`SELECT ... FOR UPDATE`), списання залишків `updateStockQuantity`, зняття блокування `releaseRowLock`, читання/оновлення ціни `getCurrentPrice` / `updateBookPrice`. | `Book`, `Author` | `REQ-01`..`REQ-03`, `REQ-07`, `NFR-01`, `NFR-02` |
| **4. Data Access & Integration** | `CustomerRepository` | `«component»` | Репозиторій клієнтів (`Customer`): вибірка профілю `findById(customerId)` для перевірки `club_member_status` (`UC-04`) та доступу до контактних атрибутів (`email`, `phone` у 2-й ітерації). | `Customer` | `REQ-03`, `REQ-04`, `REQ-08` *(2-га іт.)* |
| **4. Data Access & Integration** | `OrderRepository` | `«component»` | Репозиторій замовлень (`Order`, `OrderItem`): `saveOrder`, `saveOrderItem`, `updateOrderStatus` (`pending` → `confirmed` → `processing` → `shipped` → `delivered`), аудит відмов `auditRejectedOrder`, перевірка імутабельності `findOrderItemsByOrderId`, вибірка підтверджених замовлень на комплектацію. | `Order`, `OrderItem` | `REQ-02`, `REQ-03`, `REQ-05`..`REQ-07`, `NFR-02` |
| **4. Data Access & Integration** | `ShipmentRepository` | `«component»` | Репозиторій відправлень (`Shipment`): створення запису `Shipment` після отримання `tracking_number`, оновлення `delivery_status` і вибірка даних трекінгу за `order_id` або `tracking_number`. | `Shipment` | `REQ-05`, `REQ-06`, `NFR-03`, `NFR-04` |
| **4. Data Access & Integration** | `CarrierApiClient` | `«component»` | Адаптер зовнішньої інтеграції (Anti-Corruption Layer, `provides: ICarrierGateway`, `requires: ICarrierLogisticsAPI`): інкапсулює HTTP/REST-клієнт до `CarrierService` (`nova_poshta | ukrposhta | courier`), мапінг DTO та жорсткий таймаут `3000 мс` (`NFR-03`), запобігаючи створенню фантомного `Shipment` при збої. | `Shipment` *(дані передачі)* | `REQ-05`, `NFR-03` |
| **5. Database** | `BookstoreDB` | `«database»` | Реляційна СКБД `PostgreSQL`, що реалізує нормалізовану схему 3NF із 6 таблиць (`Customer`, `Author`, `Book`, `Order`, `OrderItem`, `Shipment`), підтримує рівень ізоляції `REPEATABLE READ`, блокування `FOR UPDATE` та посилальну цілісність PK/FK. | `Customer`, `Author`, `Book`, `Order`, `OrderItem`, `Shipment` | `REQ-01`..`REQ-07`, `NFR-01`, `NFR-02` |

### 3.2. Зовнішні системи та актори (поза межею системи)

| Категорія | Елемент | Стереотип | Роль у взаємодії | Статус в ітерації |
| :--- | :--- | :--- | :--- | :--- |
| **Зовнішній сервіс** | `CarrierService` | `«external system»` | Зовнішній API поштових операторів (`nova_poshta`, `ukrposhta`, `courier`). Надає `ICarrierLogisticsAPI` (`registerShipment`) для `CarrierApiClient` (таймаут `3000 мс`) та надсилає асинхронні вебхуки на `ICarrierWebhookAPI` (`onDeliveryWebhook`) про зміну `delivery_status` (`in_transit`, `delivered`) через `HTTPS TLS 1.3 + HMAC-SHA256`. | **In Scope** (1-ша ітерація) |
| **Зовнішній сервіс** | `NotificationGateway` | `«external system»` | Зовнішній Email/SMS-шлюз (`provides: INotificationAPI`) для розсилки трек-номерів на `Customer.email` і `Customer.phone` при переході в `Order.status = 'shipped'`. | **Out of Scope** (Зарезервовано під `REQ-08` для 2-ї ітерації) |
| **Актор** | `Customer` / `ClubMember` | `«actor»` | Кінцеві покупці книгарні (`ClubMember` успадковує `Customer` із `club_member_status = true`). Працюють із системою через `CustomerWebApp`. | **In Scope** (1-ша ітерація) |
| **Актор** | `StoreManager` | `«actor»` | Внутрішній працівник книгарні, який бере замовлення на комплектацію, підтверджує пакування, реєструє ТТН і обробляє SLA-сповіщення через `ManagerAdminPortal`. | **In Scope** (1-ша ітерація) |

---

## 4. Контракти інтерфейсів (`provided` / `required`) та протоколи взаємодії

| Інтерфейс (`«interface»`) | Постачальник (`«provides»`) | Споживач (`«requires»` / виклик) | Контракт / Основні операції | Протокол та технічні обмеження (NFR) |
| :--- | :--- | :--- | :--- | :--- |
| **`ICatalogAPI`** | `CatalogController` | `CustomerWebApp` | `searchBooks` — пошук та фільтрація книг за `Book.title` й `Author.full_name` (`UC-01`) | **HTTPS / REST JSON**; час відгуку `p95 ≤ 200 мс` при навантаженні до `500 RPS` (`NFR-01`) |
| **`IOrderAPI`** | `OrderController` | `CustomerWebApp`, `ManagerAdminPortal` | `submitOrder(customerId, items)` (`UC-02`..`UC-04`), `getOrdersForPicking()` (черги підтверджених `Order` і `OrderItem` для `PickingBooks`) | **HTTPS / REST JSON**; `HTTP 201 Created` або `HTTP 422 Unprocessable Entity` (брак залишку, `REQ-02`) |
| **`ITrackingAPI`** *(ISP)* | `ShipmentController` | `CustomerWebApp` | `search/getTracking` — клієнтський pull-трекінг статусу `Order.status`, `carrier`, `tracking_number`, `delivery_status` (`UC-06`) | **HTTPS / REST JSON**; неблокуюче читання без зміни життєвого циклу замовлення |
| **`IFulfillmentAPI`** *(ISP)* | `ShipmentController` | `ManagerAdminPortal` | `registerShipment`, `confirmPacking`, `getSlaAlerts` — підтвердження пакування, реєстрація ТТН (`UC-05`) та моніторинг SLA-затримок вебхуків | **HTTPS / REST JSON**; загальний час відповіді менеджерові при збої шлюзу `≤ 3500 мс` (`NFR-03`) |
| **`ICarrierWebhookAPI`** | `CarrierWebhookController` | `CarrierService` (`«webhook / calls»`) | `onDeliveryWebhook` — прийом подій `delivery_status` (`in_transit`, `delivered`) | **HTTPS (TLS 1.3) + HMAC-SHA256** (`NFR-04`); `HTTP 401` при невалідному підписі (без змін БД), `HTTP 200` при валідному / повторному ідемпотентному запиті |
| **`ICatalogService`** | `CatalogService` | `CatalogController` | Пошук книг та агрегація даних авторів | Внутрішній виклик сервісу (In-Process / Domain Call), оптимізований під `NFR-01` |
| **`IOrderService`** | `OrderService` | `OrderController` | `placeOrder(customerId, items)`, `calculateClubPrice()`, `assignStandardPrice()`, вибірка нарядів комплектації | Внутрішній виклик сервісу; керує межами транзакції `REPEATABLE_READ` (`NFR-02`) |
| **`IShipmentService`** | `ShipmentService` | `ShipmentController`, `CarrierWebhookController` | Підтвердження комплектації, координація реєстрації ТТН через `ICarrierGateway`, обробка вебхуків, автозакриття (`delivered`), SLA-перевірка | Внутрішній виклик сервісу; викликається `CarrierWebhookController` виключно після верифікації `HMAC-SHA256` (`NFR-04`) |
| **`IBookRepository`** | `BookRepository` | `CatalogService`, `OrderService` | Пошук каталогу (`Book`, `Author`), `findByIdForUpdate(bookId)`, `updateStockQuantity()`, `releaseRowLock()`, `getCurrentPrice()`, `updateBookPrice()` | Внутрішній контракт репозиторію; для оформлення замовлень — у транзакції `REPEATABLE_READ` з `SELECT ... FOR UPDATE` (`NFR-02`) |
| **`ICustomerRepository`** | `CustomerRepository` | `OrderService` | `findById(customerId)` (отримання `club_member_status` для `UC-04`) | Внутрішній контракт репозиторію |
| **`IOrderRepository`** | `OrderRepository` | `OrderService`, `ShipmentService` | `saveOrder()`, `saveOrderItem()`, `updateOrderStatus()`, `auditRejectedOrder()`, `findOrderItemsByOrderId()`, вибірка замовлень для комплектації | Внутрішній контракт репозиторію; виконання запису в транзакції `REPEATABLE_READ` (`NFR-02`, `REQ-07`) |
| **`IShipmentRepository`** | `ShipmentRepository` | `ShipmentService` | Створення `Shipment` (`dispatched`), оновлення `delivery_status` (`in_transit`, `delivered`), читання трекінгу | Внутрішній контракт репозиторію; відсутність фантомних записів при таймауті `CarrierService` (`NFR-03`) |
| **`ICarrierGateway`** *(ACL)* | `CarrierApiClient` | `ShipmentService` | `registerShipment(orderId, carrier, delivery_address)` → `tracking_number` або помилка таймауту | Внутрішній контракт адаптера (ізолює доменний шар від HTTP-деталей перевізника) |
| **`IPersistenceSQL`** | `BookstoreDB` | `BookRepository`, `CustomerRepository`, `OrderRepository`, `ShipmentRepository` | Виконання параметризованих SQL-запитів, блокувань рядків і фіксації/відкату транзакцій | **SQL (PostgreSQL Wire Protocol)**; рівень ізоляції `REPEATABLE_READ`, песимістичне блокування `SELECT ... FOR UPDATE` (`NFR-02`) |
| **`ICarrierLogisticsAPI`** | `CarrierService` | `CarrierApiClient` | `registerShipment(orderId, carrier, delivery_address)` → `tracking_number` | **HTTPS REST JSON**; жорсткий **HTTP/TCP таймаут `3000 мс`** (`NFR-03`); при перевищенні таймауту `Shipment` не створюється, `Order.status` лишається `'processing'` |
| **`INotificationAPI`** *(Future)* | `NotificationGateway` | `ShipmentService` *(«future / Out of Scope»)* | Надсилання Email/SMS із `Shipment.tracking_number` та `carrier` на `Customer.email` і `Customer.phone` | Зарезервовано під `REQ-08` (**Out of Scope 1-ї ітерації**, 2-га ітерація) |

---

## 5. Матриця наскрізного трасування (Lab 5 ↔ Lab 4 ↔ Lab 3 ↔ Lab 2 ↔ Lab 1)

Таблиця забезпечує двостороннє трасування кожного архітектурного компонента (Лабораторна робота №5) через стани й переходи (Лабораторна робота №4), операції діаграм послідовності (Лабораторна робота №3), прецеденти, EARS-вимоги й NFR (Лабораторна робота №2) до сутностей та атрибутів 3NF ER-моделі (Лабораторна робота №1).

| Компонент та інтерфейс (Lab 5) | Елементи State Machine (Lab 4) | Діаграма послідовності та операції (Lab 3) | Use Cases, EARS та NFR (Lab 2) | Сутності та атрибути ER (Lab 1) |
| :--- | :--- | :--- | :--- | :--- |
| **`CustomerWebApp`** → `ICatalogAPI` (`searchBooks`) → **`CatalogController`** → `ICatalogService` → **`CatalogService`** → `IBookRepository` → **`BookRepository`** `(Book, Author)` → **`BookstoreDB`** | *Передумова процесу* (вибір книг покупцем до `submitOrder`) | Підготовка параметрів `{bookId, quantity}` для `submitOrder` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-01`, `REQ-01`, `NFR-01` (`p95 ≤ 200 мс`, `500 RPS`), `US-01`, Gherkin Сценарій 1 | `Book` (`id`, `isbn`, `title`, `publication_year`, `price`, `stock_quantity`), `Author` (`id`, `full_name`, `bio`) |
| **`CustomerWebApp`** → `IOrderAPI` (`submitOrder`) → **`OrderController`** → `IOrderService` → **`OrderService`** | `[*] --> ValidatingOrder`, `Rejected --> [*]`, `Confirmed --> PrepFork` (`HTTP 201` / `HTTP 422`) | `submitOrder(customerId, items)`, `placeOrder()`, `beginTransaction(REPEATABLE_READ)`, `commitTransaction()`, `rollbackTransaction()`, `HTTP 201 Created`, `HTTP 422` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `UC-03`, `UC-04`, `REQ-02`, `REQ-03`, `REQ-04`, `REQ-07`, `NFR-02`, `US-02`, `US-03`, Gherkin Сценарії 2, 3, 4 | `Order` (`id`, `customer_id`, `order_date`, `status`), `OrderItem` (`id`, `order_id`, `book_id`, `quantity`, `unit_price`) |
| **`CustomerRepository`** `(Customer)` (`ICustomerRepository`) → **`BookstoreDB`** | `ValidatingOrder --> StockCheck --> PricingChoice` (вибір тарифу за `club_member_status`) | `CustomerRepository.findById(customerId)` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `UC-04` (`«extend»`), `REQ-03`, `REQ-04`, `US-02`, `US-03`, Gherkin Сценарій 4 | `Customer` (`id`, `email`, `phone`, `full_name`, `club_member_status`, `created_at`) |
| **`BookRepository`** `(Book, Author)` (`IBookRepository`) → **`BookstoreDB`** | `ValidatingOrder --> StockCheck` (`[stock < quantity]` → `Rejected`; `[stock ≥ quantity]` → `PricingChoice`) | `findByIdForUpdate()`, `updateStockQuantity()`, `releaseRowLock()`, `updateBookPrice()`, `getCurrentPrice()` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `UC-03` (`«include»`), `REQ-02`, `REQ-03`, `REQ-07`, `NFR-02`, `US-02`, Gherkin Сценарії 2, 3, 4 | `Book` (`id`, `price`, `stock_quantity`), `Author` (`id`, `full_name`) |
| **`OrderRepository`** `(Order, OrderItem)` (`IOrderRepository`) → **`BookstoreDB`** | `StockCheck --> Rejected` (`auditRejectedOrder`), `PricingChoice --> Pending --> Confirmed` | `saveOrder(pending)`, `saveOrderItem(unit_price)`, `updateOrderStatus(confirmed)`, `auditRejectedOrder()`, `findOrderItemsByOrderId()` (`scenario-1`, `scenario-2`, `scenario-3`) | `UC-02`, `REQ-02`, `REQ-03`, `REQ-07`, `NFR-02`, `US-02`, `US-03`, Gherkin Сценарії 2, 3, 4 | `Order` (`id`, `customer_id`, `order_date`, `status`), `OrderItem` (`id`, `order_id`, `book_id`, `quantity`, `unit_price`) |
| **`ManagerAdminPortal`** → `IOrderAPI` (`getOrdersForPicking`) → **`OrderController`** → **`OrderService`** → **`OrderRepository`** | `Confirmed --> PrepFork --> PickingBooks` (отримання наряду на комплектацію) | Вибірка підтверджених замовлень після завершення `UC-02` (`HTTP 201`) без очікування клієнта | `UC-05` (передумова комплектації), `US-04` | `Order` (`id`, `status = confirmed / processing`), `OrderItem` (`order_id`, `book_id`, `quantity`) |
| **`ManagerAdminPortal`** → `IFulfillmentAPI` (`registerShipment, confirmPacking, getSlaAlerts`) → **`ShipmentController`** → `IShipmentService` → **`ShipmentService`** → `ICarrierGateway` → **`CarrierApiClient`** → `ICarrierLogisticsAPI` → **`CarrierService`** | `PickingBooks / PreparingShipmentData --> PrepJoin --> ReadyToShip <--> AwaitingCarrier --> Shipped` | Наступний етап життєвого циклу після `UC-02`: `registerShipment` із таймаутом `3000 мс` через адаптер `CarrierApiClient` та повернення в `ReadyToShip` при збої | `UC-05`, `REQ-05`, `NFR-03` (таймаут `3000 мс`, відповідь `≤ 3500 мс`), `US-04`, Gherkin Сценарій 5 | `Order` (`id`, `status = processing / shipped`), `Shipment` (`id`, `order_id`, `carrier`, `tracking_number`, `delivery_address`, `shipped_at`, `delivery_status = dispatched`) |
| **`CarrierService`** → (`«webhook / calls»`) → `ICarrierWebhookAPI` (`onDeliveryWebhook`) → **`CarrierWebhookController`** → `IShipmentService` → **`ShipmentService`** → **`ShipmentRepository`** `(Shipment)`, **`OrderRepository`** `(Order, OrderItem)` → **`BookstoreDB`** | `Shipped` / `InTransit` (самопереходи `HTTP 401`, ідемпотентний `HTTP 200`, SLA-ескалація) → `Delivered --> [*]` | Обробка асинхронних webhook-подій перевізника та автозакриття замовлення в сервісному шарі (поза межами `UC-02` у Lab 3) | `UC-05`, `UC-06`, `REQ-06`, `NFR-04` (`TLS 1.3 + HMAC-SHA256`), `US-04`, `US-05`, Gherkin Сценарій 6 | `Shipment` (`id`, `order_id`, `tracking_number`, `delivery_status = in_transit / delivered`), `Order` (`id`, `status = delivered`) |
| **`CustomerWebApp`** → `ITrackingAPI` (`search/getTracking`) → **`ShipmentController`** → **`ShipmentService`** → **`ShipmentRepository`**, **`OrderRepository`** | Неблокуючий самоперехід pull-трекінгу в `Shipped` / `InTransit` (`UC-06`) | Читання актуального стану доставки без зміни життєвого циклу замовлення | `UC-06`, `REQ-07`, `US-05` | `Order` (`id`, `status`), `OrderItem` (`unit_price`), `Shipment` (`carrier`, `tracking_number`, `delivery_status`) |
| **`ShipmentService`** → (`«future / Out of Scope»`) → `INotificationAPI` → **`NotificationGateway`** *(Out of Scope)* | *Out of Scope (2-га ітерація)* | За межами поточних діаграм Lab 3 (заплановано для 2-ї ітерації) | `REQ-08` (Email/SMS при `shipped`), `REQ-09` (клієнтське скасування `pending` → `cancelled`) | `Customer` (`email`, `phone`), `Shipment` (`tracking_number`, `carrier`), `Order` (`status = cancelled`), `Book` (`stock_quantity`) |
