# Специфікація архітектури (Component Diagram): Онлайн-книгарня «Клуб читачів»

## 1. Намір
Спроєктувати компонентну модель архітектури системи онлайн-книгарні «Клуб читачів», яка об'єднує всі артефакти попередніх етапів моделювання: ER-модель даних 3NF (Завдання 1), вимоги EARS/NFR та Use Cases (Завдання 2), діаграми послідовності (Завдання 3) та машину станів виконання замовлення (Завдання 4).

## 2. Межа системи та архітектурні модулі (In Scope)
Усі внутрішні компоненти розташовуються всередині чіткої межі системи **«Online Bookstore System (Клуб читачів)»** та розподілені за 5 шарами:

1. **UI-шар (Клієнтські інтерфейси):**
   * `CustomerWebApp` — вебінтерфейс покупця (`Customer`) та члена клубу (`ClubMember`) для пошуку книг (`UC-01`), оформлення замовлень (`UC-02..UC-04`) і перегляду статусу доставки (`UC-06`).
   * `ManagerAdminPortal` — адміністративний портал менеджера книгарні (`StoreManager`) для обробки комплектації, реєстрації ТТН (`UC-05`) та моніторингу SLA-затримок доставки.
2. **API / Backend Controllers (Вхідний шар):**
   * `CatalogController` — REST API пошуку та перегляду каталогу книг і авторів (`UC-01`, `NFR-01`).
   * `OrderController` — REST API оформлення замовлень (`submitOrder`, `HTTP 201 Created`, `HTTP 422 Unprocessable Entity` — із Завдання 3).
   * `ShipmentController` — REST API для менеджера (реєстрація відправлення) та клієнтського pull-трекінгу (`UC-05`, `UC-06`).
   * `CarrierWebhookController` — вхідний HTTP-ендпоінт для прийому webhook-подій про зміну статусу доставки від `CarrierService` (`NFR-04`).
3. **Шар бізнес-сервісів (Application / Domain Services):**
   * `CatalogService` — пошук і фільтрація каталогу за `Book.title` та `Author.full_name`.
   * `OrderService` — оркестрація оформлення замовлення в транзакції `REPEATABLE_READ` (`NFR-02`), списання залишків, розрахунок клубної знижки 15% та фіксація імутабельної `OrderItem.unit_price` (`REQ-07`, із Завдання 3).
   * `ShipmentService` — координація реєстрації відправлення з таймаутом `3000 мс` (`NFR-03`), оновлення `Shipment.delivery_status` та автозакриття `Order.status = 'delivered'` (`REQ-06`).
4. **Шар доступу до даних (Data Access / Repositories):**
   * `BookRepository` — доступ до `Book` та `Author`, песимістичне блокування `findByIdForUpdate` і списання залишків (`Labs/lab-3`).
   * `CustomerRepository` — доступ до сутності `Customer` та статусу `club_member_status` (`Labs/lab-3`).
   * `OrderRepository` — збереження `Order` і `OrderItem`, аудит відмов `auditRejectedOrder` (`Labs/lab-3`).
   * `ShipmentRepository` — збереження та оновлення сутності `Shipment`.
5. **Шар збереження даних (Database):**
   * `BookstoreDB` (`PostgreSQL`) — реляційна база даних у 3NF, що реалізує 6 сутностей ER-моделі Завдання 1 (`Customer`, `Author`, `Book`, `Order`, `OrderItem`, `Shipment`).

## 3. Зовнішні інтеграції (поза межею системи)
* **`CarrierService` (External Logistics API — In Scope):** зовнішній API поштових операторів (`nova_poshta | ukrposhta | courier`), якому система надсилає запит `registerShipment` (таймаут `3000 мс`, `NFR-03`) і від якого приймає підписані вебхуки (`TLS 1.3 + HMAC-SHA256`, `NFR-04`).
* **`NotificationGateway` (External Email/SMS Gateway — Out of Scope першої ітерації):** зовнішній шлюз сповіщень на `Customer.email` і `Customer.phone`, зарезервований під непокриту вимогу `REQ-08` (Завдання 2) для другої ітерації.

## 4. Критерії прийняття (Acceptance Criteria)
- [ ] Побудовано UML Component Diagram у декларативному синтаксисі Mermaid (`Labs/lab-5/model.mmd`) та її графічний рендер (`Labs/lab-5/diagram.png`).
- [ ] Чітко відокремлено межу системи (`System Boundary`) від зовнішніх інтеграцій і користувачів, а внутрішні компоненти згруповано за шарами (UI, API, Services, Data Access, Database).
- [ ] Для ключових компонентів визначено `provided`-інтерфейси та `required`-залежності (`«provides»` / `«requires»` або інтерфейсні контракти).
- [ ] Кожен компонент і залежність протрасовано до попередніх моделей (Завдання 1–4) у файлі `Labs/lab-5/architecture.md`.