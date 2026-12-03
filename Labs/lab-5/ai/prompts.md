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