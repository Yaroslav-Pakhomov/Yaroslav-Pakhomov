# Привет, я Ярослав Пахомов 👋

**PHP Backend Developer / Laravel Developer**

Более 5 лет занимаюсь коммерческой PHP-разработкой.

Основная специализация — backend-разработка на Laravel: REST API, PostgreSQL, Redis, очереди, проектирование бизнес-логики и оптимизация производительности.

В коммерческих проектах занимаюсь разработкой и развитием backend-систем, проектированием БД и API, оптимизацией SQL, кешированием, асинхронной обработкой задач, production support и code review.

---

## Основной стек

**Backend**

`PHP` · `Laravel` · `Yii2` · `REST API`

**Databases & Cache**

`PostgreSQL` · `MySQL` · `MariaDB` · `Redis`

**Architecture & Engineering**

`OOP` · `SOLID` · `Service Layer` · `DDD principles` · `Database Transactions` · `Queue / Background Jobs`

**Testing & Quality**

`PHPUnit` · `Feature Tests` · `PHPStan / Larastan` · `Laravel Pint` · `Rector`

**Infrastructure**

`Docker` · `Laravel Sail` · `Linux` · `Nginx` · `GitHub Actions`

**Frontend**

`Vue 3` · `Inertia.js` · `JavaScript` · `TailwindCSS`

---

# Featured Project

## [LedgerPay](https://github.com/Yaroslav-Pakhomov/ledgerpay-platform)

Учебный портфельный проект · Fintech backend · серверная часть

**Стек:** Laravel 13 · PHP 8.5 · PostgreSQL · Redis · Horizon · Sanctum · Docker (Laravel Sail) · Vue 3 · Inertia · Git · GitHub Actions

**Суть:** backend для счетов и **денежных транзакций** (пополнение, списание, перевод). REST API фиксирует заявку и ставит операцию в очередь; фоновый обработчик в **одной транзакции БД** меняет остатки, пишет **неизменяемый журнал проводок** и меняет статус. Консистентность и повтор запросов — в приоритете; промышленное ядро банка это не имитирует, зато показывает осознанный дизайн (ADR, тесты в репозитории).

**Деньги и надёжность:** идемпотентность (`Idempotency-Key`, ответы 201/200) · пессимистические блокировки (`lockForUpdate`) · **фиксированный порядок блокировки** счетов при переводах · суммы в минимальных единицах (без float) · **конкурентный доступ** (отдельные сценарии в тестах) · журнал аудита · детали ошибок в JSON (Problem Details) · сквозной **идентификатор запроса** (`X-Request-Id`)

**Асинхронность и интеграции:** очереди Redis, **Laravel Horizon** · **раздельные очереди по счёту** (параллельно разные счета, упорядоченно — один) · **паттерн outbox** (события в той же транзакции, что и данные) · **сверка** остатков с журналом · снимки баланса · приём внешних событий (**inbox**); в локальной среде опционально **Kafka**

**Эксплуатация и качество:** проверки готовности (live/ready) и диагностика · **Prometheus** (метрики) · **OpenTelemetry** / распределённая трассировка (Jaeger локально) · **OpenAPI** · **PHPUnit** (функциональные и сценарии конкурентности) · **PHPStan (Larastan)** · Rector · Laravel Pint · непрерывная интеграция · **служебная панель** Vue 3 + Inertia (транзакции, журнал, аудит, сверка, outbox/inbox, метрики)

🔗 Репозиторий: [github.com/Yaroslav-Pakhomov/ledgerpay-platform](https://github.com/Yaroslav-Pakhomov/ledgerpay-platform)

---

# Другие проекты

## [Laravel / Vue E-commerce](https://github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-store)

Интернет-магазин на Laravel + Vue + Inertia.

Реализованы:

* каталог товаров;
* административная панель;
* CRUD;
* связи Eloquent;
* поиск;
* пагинация;
* работа с изображениями;
* корзина;
* оформление заказов.

**Stack:** `Laravel` · `Vue` · `Inertia` · `MySQL` · `Docker`

🔗 **Repository:** [github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-store](https://github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-store)

---

## [Laravel / Vue Chirps](https://github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-chirps)

SPA-приложение с авторизацией и CRUD объявлений.

Реализованы:

* авторизация;
* CRUD объявлений;
* Laravel Breeze;
* SPA-интерфейс;
* интеграция Laravel + Vue через Inertia;
* Docker-окружение.

**Stack:** `Laravel` · `Vue` · `Inertia` · `Laravel Breeze` · `TailwindCSS` · `Docker`

🔗 **Repository:** [github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-chirps](https://github.com/Yaroslav-Pakhomov/docker-mysql-laravel-vue-spa-chirps)

---

# Дополнительный опыт

Работал с:

`Drupal 9` · `RabbitMQ` · `ClickHouse` · `PhpSpreadsheet` · `Go`

---

# Сейчас интересуюсь

* проектированием backend-архитектуры;
* производительностью PostgreSQL;
* конкурентным доступом к данным;
* очередями и асинхронной обработкой;
* архитектурой API;
* качеством и тестируемостью PHP-кода.
