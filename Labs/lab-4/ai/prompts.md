# Лог промптів AI-агента (Lab 4)

## Промпт 1: Початкова генерація машини станів та опису процесу життєвого циклу замовлення
Прочитай вхідну специфікацію `Labs/lab-4/spec.md`, модель даних `Labs/lab-1/model.mmd`, вимоги та NFR у `Labs/lab-2/requirements.md` і діаграми послідовності у `Labs/lab-3/interactions.md`.

ВАЖЛИВО: НЕ генеруй файли зображень (`.png`/`.svg`) і НЕ запускай `mermaid-cli` — рендер буде створено окремо.

Створи два текстові артефакти:
1. `Labs/lab-4/model.mmd` — декларативна діаграма машини станів у синтаксисі `Mermaid stateDiagram-v2` для життєвого циклу замовлення (`Order`):
   - Початковий та кінцевий стани (`[*]`), реалістичні назви станів із прив'язкою до значень `Order.status` та `Shipment.delivery_status`.
   - Щонайменше одне умовне розгалуження (`<<choice>>`) та щонайменше одна паралельна секція (`<<fork>>` / `<<join>>`).
   - Явні події надсилання та прийому повідомлень на переходах між системою, `Customer`/`ClubMember`, `StoreManager` і `CarrierService`, включно з реакцією на відповідь та на таймаут (`NFR-03`).
   - Уникай подвійних двокрапок `:` та кутових дужок `< >` всередині тексту підписів переходів, щоб Mermaid коректно рендерив діаграму.
2. `Labs/lab-4/process.md` — документація процесу з:
   - Обґрунтуванням вибору машини станів (`stateDiagram-v2`).
   - Вбудованим блоком `mermaid` із кодом `model.mmd` і відносним посиланням на `./diagram.png`.
   - Описом усіх станів, розгалужень, паралельних гілок (`fork`/`join`) і таблицею всіх повідомлень (відправник, отримувач, вміст, реакція на відповідь, реакція на відсутність відповіді).
   - Таблицею узгодженості: `State Machine (Lab 4) ↔ Sequence Diagrams (Lab 3) ↔ UC / EARS / NFR (Lab 2) ↔ ER-модель (Lab 1)`.

   ## Промпт 2: Усунення розбіжностей за результатами аудиту (узгодження Pending із Lab 3, реакція на відсутність webhook та формальні guards)
Онови виключно текстові файли `Labs/lab-4/model.mmd` та `Labs/lab-4/process.md` відповідно до уточненої специфікації `Labs/lab-4/spec.md`.
ВАЖЛИВО: НЕ генеруй файли зображень (`.png`/`.svg`) і НЕ запускай `mermaid-cli` — рендер `Labs/lab-4/diagram.png` буде створено окремо.

Виконай такі зміни:
1. **Виправ життєвий цикл стану `Pending` згідно з `REQ-03` (Lab 2) і Sequence-діаграмами (Lab 3):**
   - Заміни початковий стан до `StockCheck` на транзитний стан `ValidatingOrder` («Валідація запиту та блокування залишків у транзакції REPEATABLE_READ»). У цьому стані запис `Order` у БД ще не створено.
   - Після `StockCheck` (гілка достатнього залишку) і `PricingChoice` додай стан `Pending` («Збереження замовлення (Order.status = pending, OrderItem.unit_price)»), де виконуються `saveOrder` та `saveOrderItem`, після чого відбувається перехід `Pending --> Confirmed` (`updateOrderStatus = confirmed`, `commitTransaction`).
   - У гілці відмови `StockCheck --> Rejected` явно вкажи виклики з Lab 3: `releaseRowLock`, `auditRejectedOrder`, `rollbackTransaction` (запис `Order` не створюється) та вихід `Rejected --> [*]` із повідомленням `SEND (System → Customer/ClubMember) HTTP 422 Unprocessable Entity`.
2. **Усунь ризик «зависання» та додай явну обробку відсутності webhook у `model.mmd`:**
   - Зроби перехід `Delivered --> [*]` автоматичним завершенням життєвого циклу (`Автоматичне закриття замовлення у статусі delivered, без очікування входу клієнта`), а pull-перегляд статусу покупцем (`UC-06`) відобрази як неблокуючий самоперехід або окрему подію читання.
   - На переході `Confirmed --> PrepFork` явно зафіксуй `SEND (System → Customer/ClubMember) HTTP 201 Created, продовження без очікування відповіді клієнта, SEND (System → StoreManager) наряд на комплектацію`.
   - Розділи самоперехід у `InTransit` на два окремі атомарні переходи (без «або»): (а) невалідний підпис `HMAC-SHA256` → `SEND (System → CarrierService) HTTP 401` без змін БД; (б) повторний ідемпотентний webhook `in_transit` → `SEND (System → CarrierService) HTTP 200` без зміни стану.
   - Додай у `Shipped` та `InTransit` явний самоперехід для **відсутності webhook** (наприклад, `Таймаут очікування webhook SLA → SEND (System → StoreManager) сповіщення про затримку для ручної перевірки ТТН`), щоб на діаграмі було видно поведінку системи без відповіді від `CarrierService`.
3. **Формалізуй умови переходів (guards) та маркери повідомлень:**
   - Заміни текстові умови в `StockCheck` та `PricingChoice` на формальні: `[Book.stock_quantity < OrderItem.quantity]`, `[Book.stock_quantity ≥ OrderItem.quantity]`, `[Customer.club_member_status = true]`, `[Customer.club_member_status = false]`.
   - Уніфікуй усі підписи повідомлень у `model.mmd` через маркери `RECV (Відправник → Отримувач)` та `SEND (Відправник → Отримувач)` із точними назвами методів із Lab 3 (`submitOrder(customerId, items)`, `findByIdForUpdate`, `updateStockQuantity`, `registerShipment`). Не використовуй зайві двокрапки `:` після першої двокрапки переходу та не використовуй парні кутові дужки `<...>` всередині тексту підписів.
4. **Синхронізуй `Labs/lab-4/process.md`:**
   - Онови вбудований блок `mermaid`, таблицю станів (додай `ValidatingOrder` і перенесений `Pending`), таблицю повідомлень (додай SLA-ескалацію за відсутності webhook і продовження без очікування клієнта) та таблицю наскрізної узгодженості (розділ 5).