# Zoo Market — интернет-магазин зоотоваров

Проектная документация по созданию интернет-магазина сети зоомагазинов **«Зоология»**
(Дальний Восток → Центральная Россия) с развитием в платформу зооуслуг.

**Артефакты проекта**

| Файл | Что внутри |
|---|---|
| [`openapi.yaml`](openapi.yaml) | REST API, OpenAPI 3.0.3 — все модули, 21 тег, 81 операция |
| [`schema.dbml`](schema.dbml) | Модель данных в DBML (PostgreSQL) — источник ERD-диаграммы |
| [`moderation.bpmn`](moderation.bpmn) | BPMN 2.0: процесс модерации объявления о продаже животного |

---

## Содержание

1. [Паспорт проекта](#1-паспорт-проекта)
2. [Проблема и цели](#2-проблема-и-цели)
3. [Функциональные требования](#3-функциональные-требования)
4. [Нефункциональные требования](#4-нефункциональные-требования)
5. [Интеграции и внешние системы](#5-интеграции-и-внешние-системы)
6. [Дорожная карта и бюджет](#6-дорожная-карта-и-бюджет)
7. [Роли пользователей](#7-роли-пользователей)
8. [Use Case диаграмма](#8-use-case-диаграмма)
9. [Текстовые сценарии Use Case](#9-текстовые-сценарии-use-case)
10. [Sequence-диаграммы](#10-sequence-диаграммы)
11. [BPMN: модерация объявления](#11-bpmn-модерация-объявления)
12. [Модель данных (ERD)](#12-модель-данных-erd)
13. [API (OpenAPI)](#13-api-openapi)
14. [Архитектура (C4)](#14-архитектура-c4)
15. [Технологический стек](#15-технологический-стек)
16. [План работ, риски, сроки](#16-план-работ-риски-сроки)

---

## 1. Паспорт проекта

| Параметр | Значение |
|---|---|
| Заказчик | Сеть зоомагазинов «Зоология» |
| Регион старта | Дальний Восток, 5 крупных городов |
| Офлайн-точки | 20 магазинов (все — точки самовывоза) |
| Опыт онлайн-продаж | 6 месяцев через соцсети и мессенджеры |
| Клиентская база | ~1 500 человек (импорт в Excel / CSV) |
| Инвестор | Маша Собачкина — опыт вывода маркетплейсов на рынок |
| Платформа | Веб-сайт (адаптивный), в перспективе — мобильное приложение |
| Инфраструктура | Облако (собственных мощностей нет) |
| Бюджет | 15–20 млн ₽ на 2 года |
| Горизонт | 2 года до полного функционала, далее — выход в Центральную Россию |
| Начало работ | 12 октября 2026 |
| Сдача полного объёма | IV квартал 2028 |

## 2. Проблема и цели

**Проблема.** Продажи идут в соцсетях и мессенджерах: нет единого каталога и остатков,
заказы обрабатываются вручную, история покупок и бонусы живут в Excel. Сеть не может
масштабироваться на новые регионы и не использует 1 500 клиентов как актив.

**Цель.** Запустить собственный интернет-магазин, перевести онлайн-продажи в управляемую
платформу и поэтапно нарастить функционал до экосистемы: *товары → донаты → животные →
ветклиники → услуги*.

**Метрики успеха**

| Метрика | Цель на 2 года |
|---|---|
| Доля онлайн-выручки | ≥ 25% от оборота сети |
| Регистрации из существующей базы | ≥ 60% (около 900 клиентов) |
| Повторные покупки | ≥ 35% покупателей |
| Средний чек онлайн | не ниже среднего чека офлайн-точки |
| Доступность сервиса | SLA 99,9% |
| Конверсия оформления заказа | ≥ 70% от корзин с товаром |

### 2.1. Целевая аудитория

| Сегмент | Потребности | Что даём |
|---|---|---|
| **Владельцы домашних животных** | Корм и товары, запись к врачу, груминг, помощь приютам | Каталог, самовывоз/доставка, бонусы, запись, донаты |
| **Заводчики-любители** | Разместить объявление, купить товары для питомцев | Бесплатная публикация после модерации |
| **Заводчики-профи (питомники)** | Продвижение, реклама, оптовые закупки, доставка | Платные пакеты продвижения, B2B-условия, рейтинг |
| **Покупатели животных** | Найти породистое животное, проверить документы | Каталог объявлений, верификация, бронирование |
| **Ветклиники и приюты** | Партнёрство, поток клиентов, сбор помощи | Партнёрская программа, слоты, карточка приюта и подписки |

## 3. Функциональные требования

### 3.1. Модуль «Каталог и поиск»

- Иерархия категорий (корма, аксессуары, уход, игрушки, лекарства и т. д.).
- Карточка товара: цена, фото, описание, атрибуты, рейтинг.
- Теги и фильтры: категория, вид животного, тег, цена, наличие.
- Полнотекстовый поиск по названию и описанию с подсказками.
- Остатки по каждому из 20 магазинов, фильтр «есть в наличии в моём городе».
- Карта магазинов (Яндекс.Карты / 2ГИС) с часами работы и самовывозом.

### 3.2. Модуль «Заказ и получение»

- Корзина: изменение количества, проверка доступного остатка.
- Оформление заказа: самовывоз из магазина **или** курьерская доставка.
- Онлайн-оплата — единственный способ оплаты (карты, СБП через платёжный шлюз).
- Резервирование остатков в 1С на время оплаты (15 минут).
- Статусы заказа, трекинг доставки, электронный чек.
- Отмена и возврат средств.

### 3.3. Модуль «Клиент и лояльность»

- Вход и идентификация по номеру телефона (OTP-код в SMS).
- Профиль, адреса доставки, избранное.
- Бонусный счёт: накопление, списание до 30% суммы заказа, уровни лояльности.
- Уведомления: push и SMS (статусы заказа, оплата, записи, модерация).
- Настройки каналов уведомлений и рекламных рассылок.
- Рекомендательная система: сбор действий (просмотр, лайк, корзина, покупка, поиск)
  и персональная выдача товаров.

### 3.4. Модуль «Донаты»

- Каталог проверенных приютов с прогрессом сбора за месяц.
- Разовый донат в приют.
- Ежемесячная подписка: автосписание раз в месяц в выбранную дату, пауза, отмена.
- Прозрачные чеки и уведомления о каждом списании.

### 3.5. Модуль «Маркетплейс животных»

- Объявления заводчиков о продаже породистых кошек и собак.
- Карточка объявления: порода, цена, фото, документы (родословная, ветпаспорт, прививки).
- Модерация объявлений: автопроверки + ручная проверка (см. [раздел 11](#11-bpmn-модерация-объявления)).
- Бронирование животного на 24 часа.
- Платное продвижение объявлений (выделение, топ, премиум) для профессиональных заводчиков.
- Жалобы на объявления.

### 3.6. Модуль «Ветклиники и услуги»

- Каталог партнёрских ветклиник, груминг-салонов и выгульщиков.
- Прайс-лист услуг партнёра.
- Запись на свободный слот; для ветклиник — синхронизация с МИС партнёра.
- Напоминания о записи, отмена и статусы приёма.

### 3.7. Модуль «Интеграции и администрирование»

- Обмен с 1С: номенклатура, категории, цены, остатки по 20 складам, накладные, платежи.
- Журнал запусков синхронизации и её статусов.
- Дашборд метрик: заказы, выручка, средний чек, новые клиенты, очередь модерации.
- Роли и права: покупатель, заводчик, партнёр, модератор, администратор.

### 3.8. Ключевые бизнес-правила

| Правило | Значение |
|---|---|
| Резерв товара при оформлении заказа | 15 минут, затем снимается |
| Списание бонусов | не более 30% суммы заказа |
| Начисление бонусов | 3–7% в зависимости от уровня лояльности |
| Минимальная сумма доната / подписки | 100 ₽ |
| День автосписания подписки | 1–28 число месяца |
| Бронирование животного | 24 часа, затем возврат в продажу |
| Срок автопроверки объявления | до публикации — минуты, ручная проверка — SLA 4 часа |
| Срок жизни объявления | 60 дней, затем автоархивация |
| Самовывоз | бесплатно, только из магазина выбранного города |
| Курьерская доставка | в пределах города присутствия, расчёт по тарифу службы |
| Оплата | только онлайн (карта, СБП), наличные не принимаются |

## 4. Нефункциональные требования

| Категория | Требование |
|---|---|
| Доступность | SLA 99,9% (не более ~8,8 ч недоступности в год) |
| Производительность | p95 ответа API каталога ≤ 300 мс, оформление заказа ≤ 800 мс |
| Масштабируемость | Горизонтальное масштабирование API и воркеров; рост в 10× по нагрузке при выходе в ЦФО |
| Платформа | Адаптивный веб-сайт; мобильное приложение — после 2 лет |
| Инфраструктура | Облако (Yandex Cloud), managed PostgreSQL, Redis, объектное хранилище |
| Надёжность | Резервное копирование БД (PITR), RPO ≤ 15 мин, RTO ≤ 1 ч |
| Безопасность | 152-ФЗ, шифрование данных в транзите и покое, OWASP ASVS L2 |
| Платежи | Не храним данные карт; PCI DSS — на стороне платёжного шлюза |
| Наблюдаемость | Метрики (Prometheus), логи (Loki), трейсы (OpenTelemetry), алерты |
| SEO | SSR, ЧПУ, микроразметка Product/Offer, sitemap |
| Доступность интерфейса | WCAG 2.1 AA для ключевых сценариев |
| Локализация | Русский язык, цены в ₽, часовые пояса магазинов |
| Хранение данных | Заказы и платежи — 5 лет; персональные данные — до отзыва согласия |

## 5. Интеграции и внешние системы

| Система | Назначение | Протокол | Критичность |
|---|---|---|---|
| **1С** | Номенклатура, цены, остатки 20 магазинов, накладные, платежи | REST + обмен XML/JSON, батчи | Высокая |
| **Платёжный шлюз** (ЮKassa/CloudPayments) | Онлайн-оплата, рекуррентные донаты, возвраты | REST + вебхуки | Высокая |
| **Курьерская служба** (Яндекс Доставка, СДЭК) | Расчёт доставки, заявки, трекинг | REST + вебхуки | Средняя |
| **МИС ветклиник** | Слоты и статусы приёма | REST по партнёрским API | Средняя |
| **Сервис уведомлений** | SMS-коды, push, e-mail | REST | Высокая |
| **Карты** (Яндекс, 2ГИС) | Карта магазинов и партнёров, зоны доставки | JS API / REST | Низкая |
| **Приюты** | Реквизиты для перечисления донатов | Ручное ведение + сверка | Средняя |

**Схема обмена:** 1С — инициатор обновления каталога (каждые 15 минут батчем),
платформа — инициатор выгрузки заказов/накладных после оплаты. Все входящие
вебхуки проверяют подпись и идемпотентны по внешнему ID.

## 6. Дорожная карта и бюджет

### 6.1. Этапы

| Этап | Срок | Функционал | Результат |
|---|---|---|---|
| M1 | 0–3 мес. | Каталог, корзина, заказ, онлайн-оплата, самовывоз/доставка, вход по телефону | Запуск продаж |
| M2 | 3–6 мес. | Донаты (разовые и подписки), объявления животных, модерация | Первый рост среднего чека |
| M3 | 6–12 мес. | Партнёрские ветклиники, запись через МИС | Экосистема услуг |
| M4 | 12–18 мес. | Груминг и выгул, лояльность, рекомендации, продвижение объявлений | Платформа |
| M5 | 18–24 мес. | Выход в Центральную Россию, масштабирование, мобильное приложение (старт) | Масштаб |

### 6.2. Бюджет (15–20 млн ₽)

| Статья | Млн ₽ |
|---|---|
| Аналитика, дизайн, прототипы | 1,5–2,0 |
| Разработка ядра (каталог, заказы, оплата, ЛК) | 4,0–5,0 |
| Донаты и маркетплейс животных | 2,0–2,5 |
| Ветклиники и услуги | 2,5–3,0 |
| Интеграции (1С, курьеры, платежи, МИС, уведомления) | 2,0–2,5 |
| QA, нагрузочное тестирование, безопасность | 1,0–1,5 |
| Облако, лицензии, сервисы за 2 года | 1,0–1,5 |
| Резерв (25% на риски) | 1,0–2,0 |
| **Итого** | **15,0–20,0** |

## 7. Роли пользователей

| Роль | Возможности |
|---|---|
| **Гость** | Каталог, поиск, карточки товаров и объявлений, карта магазинов, партнёры |
| **Покупатель** | Заказ, оплата, бонусы, избранное, донаты, записи, бронирование животного, жалобы |
| **Заводчик** | Всё как покупатель + создание/редактирование объявлений, продвижение, работа с бронями |
| **Партнёр** | Слоты и прайс, подтверждение/завершение записей, статистика по записям |
| **Модератор** | Очередь модерации, решения по объявлениям, обработка жалоб |
| **Администратор** | Метрики, запуск/мониторинг синхронизации с 1С, справочники, роли |

## 8. Use Case диаграмма

```mermaid
flowchart TD
    subgraph Actors["Акторы"]
        direction LR
        buyer(["Покупатель"])
        breeder(["Заводчик"])
        partner(["Партнёр"])
        moderator(["Модератор"])
        admin(["Администратор"])
    end

    subgraph SYS["Zoo Market"]
        direction LR

        subgraph M1["Каталог и поиск"]
            direction TB
            uc_search(["Найти товар"])
            uc_rec(["Получить рекомендации"])
            uc_card(["Открыть карточку"])
            uc_fav(["Управлять избранным"])
            uc_map(["Найти магазин"])
        end

        subgraph M2["Заказ и получение"]
            direction TB
            uc_cart(["Собрать корзину"])
            uc_order(["Оформить заказ"])
            uc_pay(["Оплатить онлайн"])
            uc_pickup(["Забрать самовывозом"])
            uc_delivery(["Получить курьером"])
        end

        subgraph M3["Клиент и лояльность"]
            direction TB
            uc_auth(["Войти по телефону"])
            uc_loyalty(["Копить бонусы"])
            uc_notify(["Получать уведомления"])
        end

        subgraph M4["Донаты"]
            direction TB
            uc_shelter(["Выбрать приют"])
            uc_donate(["Сделать донат"])
            uc_sub(["Оформить подписку"])
        end

        subgraph M5["Маркетплейс животных"]
            direction TB
            uc_create(["Разместить объявление"])
            uc_browse_pets(["Найти животное"])
            uc_reserve(["Забронировать"])
            uc_promote(["Продвинуть"])
            uc_moderate(["Проверить объявление"])
        end

        subgraph M6["Ветклиники и услуги"]
            direction TB
            uc_vet(["Записаться в ветклинику"])
            uc_service(["Записаться на услугу"])
            uc_slots(["Выбрать слот"])
            uc_partner(["Вести расписание"])
        end

        subgraph M7["Администрирование"]
            direction TB
            uc_sync(["Синхронизация с 1С"])
            uc_metrics(["Смотреть метрики"])
        end
    end

    subgraph External["Внешние системы"]
        direction LR
        ext1c(["1С"])
        extpay(["Платёжный шлюз"])
        extdelivery(["Курьерская служба"])
        extmis(["МИС ветклиники"])
        extnotif(["Push / SMS"])
        extmaps(["Карты"])
        extfund(["Счёт приюта"])
    end

    buyer --> uc_auth
    buyer --> uc_search
    buyer --> uc_card
    buyer --> uc_order
    buyer --> uc_donate
    buyer --> uc_browse_pets
    buyer --> uc_vet
    buyer --> uc_service
    buyer --> uc_loyalty

    breeder --> uc_create
    breeder --> uc_promote
    partner --> uc_partner
    moderator --> uc_moderate
    admin --> uc_sync
    admin --> uc_metrics

    uc_search -.->|include| uc_rec
    uc_card -.->|extend| uc_fav
    uc_search -.->|extend| uc_map
    uc_order -.->|include| uc_cart
    uc_order -.->|include| uc_pay
    uc_order -.->|extend| uc_pickup
    uc_order -.->|extend| uc_delivery
    uc_shelter -.->|include| uc_donate
    uc_donate -.->|extend| uc_sub
    uc_browse_pets -.->|extend| uc_reserve
    uc_vet -.->|include| uc_slots
    uc_service -.->|include| uc_slots
    uc_create -.->|include| uc_moderate

    uc_pay --> extpay
    uc_sub --> extpay
    uc_sub --> extfund
    uc_delivery --> extdelivery
    uc_vet --> extmis
    uc_sync --> ext1c
    uc_auth --> extnotif
    uc_notify --> extnotif
    uc_map --> extmaps

    classDef actor fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#111111
    classDef usecase fill:#e3f2fd,stroke:#1565c0,stroke-width:1px,color:#111111
    classDef ext fill:#fff8e1,stroke:#ef6c00,stroke-width:1.5px,color:#111111

    class buyer,breeder,partner,moderator,admin actor
    class uc_search,uc_rec,uc_card,uc_fav,uc_map,uc_cart,uc_order,uc_pay,uc_pickup,uc_delivery usecase
    class uc_auth,uc_loyalty,uc_notify,uc_shelter,uc_donate,uc_sub usecase
    class uc_create,uc_browse_pets,uc_reserve,uc_promote,uc_moderate usecase
    class uc_vet,uc_service,uc_slots,uc_partner,uc_sync,uc_metrics usecase
    class ext1c,extpay,extdelivery,extmis,extnotif,extmaps,extfund ext
```

**Акторы**

- **Покупатель** — основной актор: покупка товаров, донаты, запись на услуги.
- **Заводчик** — публикует и продвигает объявления о продаже животных.
- **Партнёр** — ведёт расписание и получает записи (ветклиника, груминг, выгул).
- **Модератор** — контролирует качество объявлений и жалобы.
- **Администратор** — управляет каталогом, интеграцией с 1С и метриками.
- **Внешние системы** — 1С, платёжный шлюз, курьеры, МИС, сервис уведомлений,
  карты, счёт приюта.

**Ключевые связи**

- `include` — обязательное поведение: заказ всегда включает корзину и оплату.
- `extend` — необязательное: самовывоз/доставка, подписка на донат, бронирование,
  избранное, рекомендации.
- Заказ, донат и продвижение объявлений идут через платёжный шлюз; каталог,
  остатки и накладные — через 1С.

## 9. Текстовые сценарии Use Case

### UC-01. Оформление и онлайн-оплата заказа

| | |
|---|---|
| **Основной актор** | Покупатель |
| **Второстепенные акторы** | 1С, платёжный шлюз, курьерская служба, сервис Push/SMS |
| **Предусловия** | Покупатель авторизован по номеру телефона; в корзине есть товар; выбран город |
| **Постусловия** | Заказ оплачен, остатки списаны в 1С, создана доставка или самовывоз, отправлено уведомление |

**Основной сценарий**

1. Покупатель открывает корзину и нажимает «Оформить заказ».
2. Система показывает варианты получения и рассчитывает стоимость доставки.
3. Покупатель выбирает способ получения, интервал доставки или магазин самовывоза.
4. Покупатель применяет бонусы (система проверяет лимит 30% от суммы).
5. Система отправляет в 1С запрос на проверку и резервирование остатков.
6. 1С подтверждает резерв; система создаёт заказ со статусом `awaiting_payment`
   и платёжную сессию, возвращает ссылку на оплату.
7. Покупатель оплачивает картой или через СБП на стороне платёжного шлюза.
8. Шлюз присылает вебхук `payment.succeeded`; система проверяет подпись и идемпотентность.
9. Система переводит заказ в `paid`, подтверждает списание в 1С, создаёт заявку
   в курьерской службе (для доставки) и отправляет push/SMS с чеком и номером заказа.
10. Покупатель видит экран успешного заказа и статус доставки в личном кабинете.

**Альтернативы и исключения**

- **5а. Товара не хватает.** 1С отклоняет резерв → ответ `409 OUT_OF_STOCK` с перечнем
  позиций; система предлагает уменьшить количество или выбрать другой магазин.
- **7а. Покупатель не оплатил за 15 минут.** Резерв снимается, заказ переходит в `cancelled`,
  приходит push «Заказ отменён».
- **7б. Банк отклонил платёж.** Заказ остаётся в `awaiting_payment`, покупателю
  предлагается другой способ оплаты; резерв сохраняется до истечения тайм-аута.
- **8а. Вебхук не пришёл.** Планировщик каждые 5 минут сверяет статусы в шлюзе
  и доводит заказ до актуального состояния.

### UC-02. Ежемесячная подписка на донат в приют

| | |
|---|---|
| **Основной актор** | Покупатель |
| **Второстепенные акторы** | Платёжный шлюз, счёт приюта, сервис Push/SMS |
| **Предусловия** | Покупатель авторизован; приют есть в каталоге и проверен (`is_verified = true`) |
| **Постусловия** | Подписка активна, карта привязана, первое пожертвование перечислено приюту |

**Основной сценарий**

1. Покупатель открывает раздел «Помощь приютам» и выбирает приют.
2. Указывает сумму (не менее 100 ₽) и день месяца для списания (1–28).
3. Система создаёт подписку в статусе `pending` и рекуррентный платёж в шлюзе.
4. Покупатель привязывает карту и подтверждает первое списание и согласие на автоплатежи.
5. Шлюз возвращает `paymentToken`; система сохраняет токен, переводит подписку в `active`
   и перечисляет сумму на счёт приюта.
6. Покупатель получает push/SMS с чеком и датой следующего списания.
7. В назначенный день планировщик инициирует автосписание по токену и повторяет
   перевод приюту.

**Альтернативы и исключения**

- **7а. Недостаточно средств.** Повторные попытки раз в сутки в течение 3 дней;
  покупатель получает напоминание. После третьей неудачи подписка → `paused`.
- **7б. Покупатель отменяет подписку.** Статус → `cancelled`, токен автосписания отзывается,
  дальнейшие списания невозможны.
- **5а. Платёж прошёл, а перевод приюту — нет.** Операция попадает в очередь повторной
  сверки; администратор видит расхождение в отчёте.

### UC-03. Запись в партнёрскую ветклинику

| | |
|---|---|
| **Основной актор** | Покупатель |
| **Второстепенные акторы** | МИС ветклиники, сервис Push/SMS, платёжный шлюз (если услуга платная) |
| **Предусловия** | Покупатель авторизован; у партнёра включена онлайн-запись; есть свободные слоты |
| **Постусловия** | Запись создана в системе и в МИС партнёра, покупатель уведомлён |

**Основной сценарий**

1. Покупатель открывает карточку ветклиники и выбирает услугу.
2. Система запрашивает у МИС свободные слоты на выбранную дату.
3. Покупатель выбирает слот, указывает кличку питомца и контактный телефон.
4. Система создаёт запись со статусом `booked` и отправляет её в МИС партнёра.
5. МИС подтверждает запись и возвращает `externalAppointmentId`.
6. Система переводит запись в `confirmed` и отправляет push/SMS с адресом и временем.
7. За день до приёма отправляется напоминание.

**Альтернативы и исключения**

- **3а. Слот уже заняли.** МИС возвращает конфликт → `409 SLOT_TAKEN`,
  система обновляет список слотов и предлагает выбрать другой.
- **4а. МИС недоступна.** Ответ `503 PARTNER_UNAVAILABLE`; запись не создаётся,
  покупателю предлагается повторить попытку или позвонить в клинику.
- **6а. Покупатель отменяет запись.** Статус → `cancelled`, в МИС уходит запрос
  на отмену, слот освобождается.
- **6б. Приём не состоялся.** МИС присылает вебхук `no_show`, система уведомляет
  покупателя и партнёра.

### UC-04. Размещение и модерация объявления о продаже животного

| | |
|---|---|
| **Основной актор** | Заводчик |
| **Второстепенные акторы** | Модератор, сервис Push/SMS |
| **Предусловия** | Пользователь авторизован; роль `breeder`; профиль питомника заполнен |
| **Постусловия** | Объявление опубликовано и доступно в каталоге либо отклонено с причиной |

**Основной сценарий**

1. Заводчик заполняет карточку: вид, порода, цена, описание, город, фото, документы.
2. Система проверяет обязательные поля и отправляет объявление на модерацию
   (статус `pending_moderation`).
3. Автопроверки: чёрный список пользователей, стоп-слова, нейросетевая проверка фото.
4. Если нарушений нет и риск низкий — объявление публикуется автоматически.
5. Иначе объявление попадает в очередь модератора.
6. Модератор проверяет фото, описание и ветпаспорт, принимает решение.
7. При одобрении объявление получает статус `active` и уведомление уходит заводчику.
8. При отклонении или доработке заводчик получает причину и может исправить объявление.

**Альтернативы и исключения**

- **3а. Найдены нарушения.** Автоотказ с причиной, объявление получает `auto_rejected`;
  заводчик может исправить и отправить повторно.
- **7а. На объявление пожаловались.** Жалоба попадает в очередь модерации;
  при подтверждении объявление снимается с публикации.
- **8а. Объявление не забронировали за 60 дней.** Оно автоматически архивируется.

## 10. Sequence-диаграммы

### 10.1. Оформление заказа и онлайн-оплата

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель
    participant Web as Веб-сайт
    participant API as Backend API
    participant OneC as 1С
    participant Pay as Платёжный шлюз
    participant Delivery as Курьерская служба
    participant Notif as Push / SMS

    Buyer->>Web: Оформляет заказ, выбирает получение и бонусы
    Web->>API: POST /orders + Idempotency-Key
    API->>API: Пересчёт суммы, проверка лимита бонусов
    API->>OneC: Проверить и зарезервировать остатки

    alt Остатков достаточно
        OneC-->>API: Резерв подтверждён (15 минут)
        API->>Pay: Создать платёжную сессию
        Pay-->>API: paymentUrl
        API-->>Web: 201 OrderCreated
        Web-->>Buyer: Редирект на страницу оплаты

        Buyer->>Pay: Подтверждает оплату картой / СБП
        Pay-->>API: Webhook payment.succeeded

        par После успешной оплаты
            API->>OneC: Подтвердить списание резерва
            API->>Delivery: Создать заявку на доставку
            Delivery-->>API: Трек-номер и ETA
            API->>Notif: Чек и номер заказа
            Notif-->>Buyer: Push / SMS «Заказ оплачен»
            API->>API: Начислить бонусы
        end

        API-->>Web: Статус заказа paid
        Web-->>Buyer: Экран успешного заказа
    else Не хватает товара
        OneC-->>API: Отказ в резерве
        API-->>Web: 409 OUT_OF_STOCK + список позиций
        Web-->>Buyer: Предлагает изменить корзину
    end
```

### 10.2. Подписка на ежемесячный донат

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель
    participant Web as Веб-сайт
    participant API as Backend API
    participant Pay as Платёжный шлюз
    participant Fund as Счёт приюта
    participant Notif as Push / SMS

    Buyer->>Web: Выбирает приют, сумму и день списания
    Web->>API: POST /donations/subscriptions
    API->>Pay: Создать рекуррентный платёж
    Pay-->>Web: Форма привязки карты
    Buyer->>Pay: Подтверждает карту и согласие на автоплатежи
    Pay-->>API: Webhook + paymentToken
    API->>API: Сохранить токен, подписка active
    API->>Fund: Перечислить первое пожертвование
    Fund-->>API: Подтверждение зачисления
    API->>Notif: Чек и дата следующего списания
    Notif-->>Buyer: Push / SMS

    Note over API,Pay: В день списания (планировщик)
    API->>Pay: Автосписание по paymentToken
    alt Оплата прошла
        Pay-->>API: recurring.succeeded
        API->>Fund: Перевод в приют
        API->>Notif: Чек за месяц
    else Недостаточно средств
        Pay-->>API: recurring.failed
        API->>Notif: Напоминание и повтор через сутки
    end
```

### 10.3. Запись в ветклинику через МИС партнёра

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель
    participant Web as Веб-сайт
    participant API as Backend API
    participant MIS as МИС ветклиники
    participant Notif as Push / SMS

    Buyer->>Web: Открывает ветклинику и услугу
    Web->>API: GET /partners/{id}/slots?date=...
    API->>MIS: Запрос свободных слотов
    MIS-->>API: Список слотов
    API-->>Web: Слоты
    Web-->>Buyer: Показывает свободное время

    Buyer->>Web: Выбирает слот, питомца и телефон
    Web->>API: POST /appointments
    API->>MIS: Создать запись

    alt Слот свободен
        MIS-->>API: externalAppointmentId, confirmed
        API->>API: Статус confirmed
        API->>Notif: Подтверждение записи
        Notif-->>Buyer: Push / SMS с адресом и временем
        API-->>Web: 201 Appointment
    else Слот занят
        MIS-->>API: Ошибка SLOT_TAKEN
        API-->>Web: 409 + обновлённые слоты
    else МИС недоступна
        API-->>Web: 503 PARTNER_UNAVAILABLE
    end
```

### 10.4. Модерация объявления о продаже животного

```mermaid
sequenceDiagram
    autonumber
    actor Breeder as Заводчик
    participant Web as Веб-сайт
    participant API as Backend API
    participant Mod as Очередь модерации
    actor Moderator as Модератор
    participant Notif as Push / SMS

    Breeder->>Web: Заполняет карточку и отправляет объявление
    Web->>API: POST /listings
    API->>API: Валидация полей, статус pending_moderation
    API->>API: Автопроверки: чёрный список, стоп-слова, фото
    alt Риск низкий
        API->>API: Публикация active
        API->>Notif: Объявление опубликовано
        Notif-->>Breeder: Push / SMS
    else Нужна ручная проверка
        API->>Mod: Задача с SLA 4 часа
        Moderator->>API: GET /moderation/listings
        API-->>Moderator: Карточка и результаты проверок
        Moderator->>API: POST /moderation/listings/{id}/decision
        alt Одобрено
            API->>API: Статус active
            API->>Notif: Уведомление об публикации
        else Отклонено или на доработку
            API->>API: Статус rejected / needs_review
            API->>Notif: Причина отказа
        end
        Notif-->>Breeder: Push / SMS с решением
    end
```

## 11. BPMN: модерация объявления

Полная BPMN 2.0-схема — в файле [`moderation.bpmn`](moderation.bpmn) (открывается в
[bpmn.io](https://demo.bpmn.io) или Camunda Modeler). Ниже — та же логика в читаемом виде.

```mermaid
flowchart TB
    subgraph L1["Дорожка: Заводчик"]
        Start(["Объявление отправлено"])
        Submit["Отправить на модерацию"]
        Fix["Доработать по замечаниям"]
    end

    subgraph L2["Дорожка: Система Zoo Market"]
        CheckUser["Проверить пользователя<br/>(чёрный список)"]
        CheckContent["Проверить поля<br/>и стоп-слова"]
        CheckPhotos["Автопроверка фото<br/>нейросетью"]
        GwAuto{"Нарушения<br/>найдены?"}
        AutoReject["Автоотказ<br/>с причиной"]
        GwManual{"Нужна ручная<br/>проверка?"}
        Publish["Опубликовать<br/>и уведомить"]
        EndOk(["Объявление<br/>опубликовано"])
        EndNo(["Объявление<br/>отклонено"])
    end

    subgraph L3["Дорожка: Модератор"]
        Review["Ручная проверка:<br/>фото, описание, ветпаспорт"]
        GwDecision{"Решение<br/>модератора"}
    end

    Start --> Submit --> CheckUser --> CheckContent --> CheckPhotos --> GwAuto
    GwAuto -->|Да| AutoReject --> EndNo
    GwAuto -->|Нет| GwManual
    GwManual -->|Да, высокий риск| Review --> GwDecision
    GwManual -->|Нет, низкий риск| Publish
    GwDecision -->|Одобрить| Publish
    GwDecision -->|Отклонить| EndNo
    GwDecision -->|На доработку| Fix
    Fix --> Submit
    Publish --> EndOk

    classDef event fill:#d5f5e3,stroke:#1e8449,color:#111111
    classDef task fill:#d6eaf8,stroke:#1f618d,color:#111111
    classDef gateway fill:#fdebd0,stroke:#b9770e,color:#111111

    class Start,EndOk,EndNo event
    class Submit,Fix,CheckUser,CheckContent,CheckPhotos,AutoReject,Review,Publish task
    class GwAuto,GwManual,GwDecision gateway
```

**Ключевые условия процесса**

- SLA ручной проверки — 4 часа с момента постановки в очередь.
- Автопубликация — только при низком риске и успешных автопроверках.
- Отказ всегда сопровождается причиной; доработка возвращает объявление на шаг отправки.
- Все переходы фиксируются в `listing_moderation` (кто, когда, какое решение).

## 12. Модель данных (ERD)

Полная модель в DBML: [`schema.dbml`](schema.dbml). Ниже — логическая ERD.

```mermaid
erDiagram
    USERS ||--o{ USER_ADDRESSES : "имеет адреса"
    USERS ||--o{ USER_EVENTS : "генерирует события"
    USERS ||--|| CARTS : "владеет корзиной"
    CARTS ||--o{ CART_ITEMS : "содержит"
    PRODUCTS ||--o{ CART_ITEMS : "добавляется"
    USERS ||--o{ FAVORITES : "сохраняет"
    PRODUCTS ||--o{ FAVORITES : "попадает в избранное"
    CATEGORIES ||--o{ PRODUCTS : "группирует"
    CATEGORIES ||--o{ CATEGORIES : "родитель"
    PRODUCTS ||--o{ STORE_STOCK : "хранится"
    STORES ||--o{ STORE_STOCK : "имеет остаток"
    USERS ||--o{ ORDERS : "оформляет"
    STORES ||--o{ ORDERS : "точка выдачи"
    USER_ADDRESSES ||--o{ ORDERS : "адрес доставки"
    ORDERS ||--|{ ORDER_ITEMS : "состоит из"
    PRODUCTS ||--o{ ORDER_ITEMS : "заказан"
    ORDERS ||--o{ PAYMENTS : "оплачивается"
    ORDERS ||--o| SHIPMENTS : "доставляется"
    USERS ||--|| LOYALTY_ACCOUNTS : "имеет счёт"
    LOYALTY_ACCOUNTS ||--o{ LOYALTY_TRANSACTIONS : "история бонусов"
    ORDERS ||--o{ LOYALTY_TRANSACTIONS : "начисление/списание"
    USERS ||--o{ DONATIONS : "жертвует"
    SHELTERS ||--o{ DONATIONS : "получает"
    USERS ||--o{ DONATION_SUBSCRIPTIONS : "подписан"
    SHELTERS ||--o{ DONATION_SUBSCRIPTIONS : "получает регулярно"
    USERS ||--o| BREEDER_PROFILES : "профиль заводчика"
    BREEDER_PROFILES ||--o{ PET_LISTINGS : "публикует"
    PET_LISTINGS ||--o{ LISTING_MODERATION : "проверяется"
    PET_LISTINGS ||--o{ LISTING_REPORTS : "жалобы"
    USERS ||--o{ LISTING_REPORTS : "жалуется"
    PARTNERS ||--o{ PARTNER_SERVICES : "оказывает"
    PARTNERS ||--o{ APPOINTMENTS : "принимает"
    PARTNER_SERVICES ||--o{ APPOINTMENTS : "выбрана"
    USERS ||--o{ APPOINTMENTS : "записывается"
    USERS ||--o{ NOTIFICATIONS : "получает"

    USERS {
        uuid id PK
        varchar phone UK "номер телефона — логин"
        varchar full_name
        varchar email UK
        varchar role "buyer / breeder / partner / moderator / admin"
        boolean is_blocked
        timestamptz created_at
    }

    USER_ADDRESSES {
        uuid id PK
        uuid user_id FK
        varchar city
        varchar street
        varchar house
        varchar apartment
        boolean is_default
    }

    USER_EVENTS {
        bigint id PK
        uuid user_id FK "NULL для гостя"
        varchar event_type "view / favorite / purchase"
        varchar entity_type
        uuid entity_id
        timestamptz created_at
    }

    STORES {
        uuid id PK
        varchar name
        varchar city
        varchar address
        numeric latitude
        numeric longitude
        varchar external_1c_id UK
    }

    CATEGORIES {
        uuid id PK
        uuid parent_id FK
        varchar name
        varchar slug UK
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        varchar external_1c_id UK
        varchar name
        numeric price
        varchar animal_type
        numeric rating
        boolean is_active
    }

    STORE_STOCK {
        uuid product_id PK
        uuid store_id PK
        integer quantity
        integer reserved_quantity
    }

    FAVORITES {
        uuid user_id PK
        uuid product_id PK
        timestamptz created_at
    }

    CARTS {
        uuid id PK
        uuid user_id FK
        timestamptz updated_at
    }

    CART_ITEMS {
        uuid id PK
        uuid cart_id FK
        uuid product_id FK
        integer quantity
    }

    ORDERS {
        uuid id PK
        varchar number UK
        uuid user_id FK
        uuid store_id FK
        uuid address_id FK
        varchar status "created / paid / delivering / completed / cancelled"
        varchar delivery_type "pickup / courier"
        numeric total
        integer bonus_points_used
        timestamptz created_at
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        varchar product_name "снимок на момент заказа"
        integer quantity
        numeric unit_price
    }

    PAYMENTS {
        uuid id PK
        uuid order_id FK
        varchar provider
        varchar external_id UK
        numeric amount
        varchar status
        varchar payment_token "для рекуррентов"
        timestamptz paid_at
    }

    SHIPMENTS {
        uuid id PK
        uuid order_id FK
        varchar provider
        varchar external_id
        varchar status
        varchar courier_phone
        integer eta_minutes
    }

    LOYALTY_ACCOUNTS {
        uuid id PK
        uuid user_id FK
        integer balance
        varchar level "basic / silver / gold / platinum"
        numeric cashback_percent
    }

    LOYALTY_TRANSACTIONS {
        uuid id PK
        uuid account_id FK
        uuid order_id FK
        varchar type "accrual / redemption / expiration"
        integer points
        timestamptz created_at
    }

    SHELTERS {
        uuid id PK
        varchar name
        varchar city
        varchar bank_details
        boolean is_verified
    }

    DONATIONS {
        uuid id PK
        uuid user_id FK
        uuid shelter_id FK
        numeric amount
        varchar status
        timestamptz paid_at
    }

    DONATION_SUBSCRIPTIONS {
        uuid id PK
        uuid user_id FK
        uuid shelter_id FK
        numeric monthly_amount
        smallint billing_day "1..28"
        varchar status "pending / active / paused / cancelled"
        date next_billing_date
    }

    BREEDER_PROFILES {
        uuid id PK
        uuid user_id FK
        varchar display_name
        varchar city
        boolean is_verified
        numeric rating
    }

    PET_LISTINGS {
        uuid id PK
        uuid breeder_id FK
        varchar status
        varchar species "cat / dog"
        varchar breed
        numeric price
        varchar city
        boolean has_vet_passport
        jsonb photos
        boolean is_promoted
        timestamptz reserved_until
    }

    LISTING_MODERATION {
        uuid id PK
        uuid listing_id FK
        varchar status
        jsonb checks "результаты автопроверок"
        varchar decision "approve / reject / request_changes"
        uuid moderator_id FK
        timestamptz sla_deadline
        timestamptz decided_at
    }

    LISTING_REPORTS {
        uuid id PK
        uuid listing_id FK
        uuid reporter_id FK
        varchar reason
        varchar status
        timestamptz created_at
    }

    PARTNERS {
        uuid id PK
        varchar name
        varchar type "vet_clinic / grooming / walking"
        varchar city
        varchar address
        numeric rating
        boolean online_booking
    }

    PARTNER_SERVICES {
        uuid id PK
        uuid partner_id FK
        varchar name
        integer duration_minutes
        numeric price
    }

    APPOINTMENTS {
        uuid id PK
        uuid user_id FK
        uuid partner_id FK
        uuid service_id FK
        timestamptz start_at
        varchar status
        varchar external_appointment_id
        numeric price
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        varchar type
        varchar title
        varchar channel "push / sms / email"
        boolean is_read
        timestamptz created_at
    }

    SYNC_RUNS {
        uuid id PK
        varchar type "products / stock / invoices / payments"
        varchar status
        integer processed
        integer errors
        timestamptz started_at
    }
```

**Ключевые проектные решения**

- **Идентификация по телефону** — `users.phone` уникален и является логином; e-mail необязателен.
- **Остатки по магазинам** — отдельная таблица `store_stock` (20 складов), остаток
  и резерв разделены; синхронизация с 1С идёт по `external_1c_id`.
- **Деньги** — `numeric(10,2)`, снимок цены в `order_items` защищает историю заказов.
- **Донаты** — разовые и подписки разведены; платежи привязаны к `payments` и хранят токен.
- **Модерация** — история проверок в `listing_moderation`, жалобы отдельно в `listing_reports`.
- **Рекомендации** — события пишутся в `user_events` (append-only), не блокируют заказы.

## 13. API (OpenAPI)

Спецификация: [`openapi.yaml`](openapi.yaml) — **OpenAPI 3.0.3**, проходит
`openapi-spec-validator`. Авторизация — JWT (Bearer), полученный после OTP-входа;
интеграционные вызовы 1С — по `X-Service-Key`.

**Соглашения**

- Базовый URL: `https://api.zoomarket.ru/v1`, песочница — `sandbox-api`.
- Формат ошибок: `{ code, message, details? }`, коды — `OUT_OF_STOCK`, `SLOT_TAKEN` и т. д.
- Пагинация: `page` / `pageSize` (1–100), ответ `{ items, total, page, pageSize }`.
- Создание заказов и донатов требует `Idempotency-Key`.
- Деньги — числа с двумя знаками, ID — UUID, время — ISO 8601 с часовым поясом.

**Сводка по модулям**

| Модуль | Эндпоинты |
|---|---|
| Auth | `POST /auth/otp/request`, `/auth/otp/verify`, `/auth/refresh`, `/auth/logout` |
| Profile | `GET/PATCH/DELETE /me`, `/me/addresses`, `/me/favorites` |
| Catalog | `GET /categories`, `/products`, `/products/{productId}`, `/products/{productId}/availability` |
| Stores | `GET /stores`, `/stores/{storeId}` |
| Cart | `GET/DELETE /cart`, `POST /cart/items`, `PATCH/DELETE /cart/items/{itemId}` |
| Orders | `GET/POST /orders`, `GET /orders/{orderId}`, `POST /orders/{orderId}/cancel` |
| Payments | `GET /payments/{paymentId}`, `GET /orders/{orderId}/receipt` |
| Delivery | `POST /delivery/quote`, `GET /orders/{orderId}/tracking` |
| Loyalty | `GET /loyalty/account`, `/loyalty/transactions`, `POST /loyalty/preview` |
| Recommendations | `GET /recommendations`, `POST /events` |
| Shelters | `GET /shelters`, `/shelters/{shelterId}` |
| Donations | `GET/POST /donations`, `GET/POST /donations/subscriptions`, `GET/PATCH/DELETE /donations/subscriptions/{subscriptionId}` |
| Listings | `GET/POST /listings`, `GET/PATCH/DELETE /listings/{listingId}`, `/reserve`, `/promote`, `/report` |
| Moderation | `GET /moderation/listings`, `POST /moderation/listings/{listingId}/decision` |
| Partners | `GET /partners`, `/partners/{partnerId}`, `/partners/{partnerId}/services`, `/partners/{partnerId}/slots` |
| Appointments | `GET/POST /appointments`, `GET/DELETE /appointments/{appointmentId}` |
| Search | `GET /search` |
| Notifications | `GET /notifications`, `GET/PATCH /notifications/settings`, `POST /notifications/read` |
| Admin | `GET /admin/metrics`, `GET /admin/sync-runs` |
| Integrations1C | `POST /integrations/1c/products`, `/stock`, `/invoices`, `/payments`, `GET /integrations/1c/orders/{orderId}`, `/health` |
| Webhooks | `POST /webhooks/payments/{provider}`, `/delivery/{provider}`, `/partner-mis/{provider}` |

**Трассировка «требование → реализация»**

| Требование | Use Case | API | Таблицы |
|---|---|---|---|
| Продажа товаров | UC-01 | `/products`, `/cart`, `/orders` | `products`, `store_stock`, `orders` |
| Онлайн-оплата | UC-01 | `/orders`, `/webhooks/payments` | `payments` |
| Самовывоз / доставка | UC-01 | `/delivery/quote`, `/orders/{orderId}/tracking` | `stores`, `shipments` |
| Донаты в приюты | UC-02 | `/donations`, `/donations/subscriptions` | `shelters`, `donations`, `donation_subscriptions` |
| Продажа животных | UC-04 | `/listings` | `pet_listings`, `breeder_profiles` |
| Модерация объявлений | UC-04 | `/moderation/listings` | `listing_moderation` |
| Запись в ветклинику | UC-03 | `/partners/{partnerId}/slots`, `/appointments` | `partners`, `appointments` |
| Услуги для животных | UC-03 | `/partners/{partnerId}/services`, `/appointments` | `partner_services` |
| Лояльность | — | `/loyalty/*` | `loyalty_accounts`, `loyalty_transactions` |
| Рекомендации | — | `/recommendations`, `/events` | `user_events` |
| Вход по телефону | — | `/auth/otp/*` | `users` |
| Интеграция с 1С | — | `/integrations/1c/*` | `products`, `store_stock`, `sync_runs` |

## 14. Архитектура (C4)

### 14.1. C4 Level 1 — контекст системы

```mermaid
flowchart TB
    buyer(["Покупатель"])
    breeder(["Заводчик"])
    partner(["Партнёр: ветклиника / груминг"])
    moderator(["Модератор"])
    admin(["Администратор"])

    zoo["Zoo Market<br/>[Software System]<br/>Веб-магазин и платформа зооуслуг"]

    onec["1С<br/>[External]<br/>Остатки и цены 20 магазинов"]
    pay["Платёжный шлюз<br/>[External]<br/>Оплата и автосписания"]
    courier["Курьерская служба<br/>[External]<br/>Доставка и трекинг"]
    mis["МИС ветклиник<br/>[External]<br/>Слоты и записи"]
    notify["Сервис Push / SMS<br/>[External]<br/>Коды и уведомления"]
    maps["Карты<br/>[External]<br/>Яндекс, 2ГИС"]

    buyer -->|HTTPS| zoo
    breeder -->|HTTPS| zoo
    partner -->|HTTPS| zoo
    moderator -->|HTTPS| zoo
    admin -->|HTTPS| zoo

    zoo -->|REST / XML| onec
    zoo -->|REST + Webhooks| pay
    zoo -->|REST| courier
    zoo -->|REST| mis
    zoo -->|REST| notify
    zoo -->|JS API| maps

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,rx:8,ry:8
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff,rx:8,ry:8
    classDef ext fill:#8d8d8d,stroke:#6b6b6b,color:#ffffff,rx:6,ry:6

    class buyer,breeder,partner,moderator,admin person
    class zoo system
    class onec,pay,courier,mis,notify,maps ext
```

### 14.2. C4 Level 2 — контейнеры

```mermaid
flowchart TB
    buyer(["Покупатель / Заводчик / Партнёр"])
    staff(["Модератор / Администратор"])

    subgraph Cloud["Yandex Cloud — Zoo Market"]
        web["Web Frontend<br/>[Container: Next.js 14]<br/>SSR-каталог, ЛК, оплата"]
        adminUI["Admin Panel<br/>[Container: Next.js]<br/>Модерация, метрики, 1С"]
        api["Backend API<br/>[Container: NestJS / Node.js]<br/>Каталог, заказы, лояльность, записи"]
        worker["Background Worker<br/>[Container: BullMQ]<br/>1С-синхронизация, автодонаты, модерация"]
        db[("PostgreSQL 16<br/>[Database]<br/>Основные данные")]
        redis[("Redis<br/>[Cache / Queue]<br/>Кэш, OTP, очереди")]
        s3[("Object Storage<br/>[S3]<br/>Фото товаров и объявлений")]
        search[("OpenSearch<br/>[Search]<br/>Индекс каталога и объявлений")]
    end

    onec["1С"]
    pay["Платёжный шлюз"]
    courier["Курьерская служба"]
    mis["МИС ветклиник"]
    notify["Push / SMS"]

    buyer -->|HTTPS| web
    staff -->|HTTPS| adminUI
    web -->|JSON / HTTPS| api
    adminUI -->|JSON / HTTPS| api

    api -->|SQL| db
    api -->|RESP| redis
    api -->|S3 API| s3
    api -->|HTTP| search
    worker -->|SQL| db
    worker -->|Очереди| redis

    api -->|REST + Webhooks| pay
    api -->|REST| courier
    api -->|REST| mis
    worker -->|REST / XML| onec
    worker -->|REST| notify
    worker -->|S3 API| s3

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,rx:8,ry:8
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff,rx:6,ry:6
    classDef store fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef ext fill:#8d8d8d,stroke:#6b6b6b,color:#ffffff,rx:6,ry:6

    class buyer,staff person
    class web,adminUI,api,worker container
    class db,redis,s3,search store
    class onec,pay,courier,mis,notify ext
```

**Пояснения к архитектуре**

- **Модульный монолит** на старте (быстрее и дешевле), с границами модулей по домену:
  `catalog`, `orders`, `payments`, `loyalty`, `donations`, `listings`, `appointments`.
  При росте нагрузки тяжёлые модули (каталог, модерация) выносятся в отдельные сервисы.
- **Фоновые задачи** — синхронизация с 1С, автодонаты, автоархивация объявлений,
  пересчёт рекомендаций; ретраи и dead-letter queue в BullMQ.
- **Внешние интеграции** изолированы адаптерами: смена платёжного шлюза или курьера
  не затрагивает бизнес-логику.
- **Кэш** — каталог и слоты партнёров, чтобы выдерживать пики; OTP-коды только в Redis.
- **Файлы** — фото товаров и животных в объектном хранилище, в БД только URL.
- **Наблюдаемость** — health-check интеграций (`/integrations/1c/health`), алерты
  на ошибки вебхуков и рост очереди модерации.

## 15. Технологический стек

| Слой | Технологии | Обоснование |
|---|---|---|
| Frontend | Next.js 14 (React, TypeScript), Tailwind | SSR для SEO, быстрый каталог и карточки |
| Backend | NestJS (Node.js, TypeScript) | Модульная структура, общий язык с фронтендом |
| БД | PostgreSQL 16 | Транзакции заказов и платежей, надёжность |
| Кэш и очереди | Redis + BullMQ | OTP, кэш каталога, фоновые задачи |
| Поиск | OpenSearch | Полнотекстовый поиск и фасеты |
| Файлы | Yandex Object Storage + CDN | Фото товаров и объявлений |
| Инфраструктура | Yandex Cloud, Managed Kubernetes, Terraform | Облако, масштабируемость, IaC |
| CI/CD | GitLab CI, Docker | Автотесты, сборка, деплой |
| Платежи | ЮKassa / CloudPayments | Онлайн-оплата и рекурренты без хранения карт |
| Мониторинг | Prometheus, Grafana, Loki, Sentry | Метрики, логи, ошибки |
| Тесты | Jest, Playwright, k6 | Юнит, e2e, нагрузочные |

## 16. План работ, риски, сроки

### 16.1. Основные работы

| Этап | Работы | Длительность |
|---|---|---|
| Аналитика и дизайн | Требования, прототипы, дизайн-система, схема данных | 6 недель |
| Ядро | Каталог, корзина, заказы, оплата, ЛК, админка | 12 недель |
| Интеграции | 1С, платёжный шлюз, курьеры, уведомления | 8 недель (параллельно) |
| M2-функционал | Донаты, объявления животных, модерация | 10 недель |
| M3-функционал | Ветклиники, слоты, МИС-интеграция | 10 недель |
| M4-функционал | Услуги, лояльность, рекомендации, продвижение | 10 недель |
| Подготовка к масштабированию | Нагрузочные тесты, оптимизация, ЦФО | 8 недель |

### 16.2. Риски

| Риск | Вероятность | Влияние | Меры |
|---|---|---|---|
| Нестабильный обмен с 1С | Средняя | Высокое | Батчи, ретраи, журнал `sync_runs`, сверка остатков |
| Остатки расходятся с офлайном | Высокая | Среднее | Резерв при заказе, регулярная сверка, ручная корректировка |
| Мошенничество в объявлениях о животных | Средняя | Высокое | Модерация, автопроверки, жалобы, верификация заводчиков |
| Недоступность платёжного шлюза | Низкая | Высокое | Второй провайдер, повторная оплата, сверка статусов |
| Рост нагрузки при выходе в ЦФО | Средняя | Среднее | Горизонтальное масштабирование, кэш, нагрузочные тесты |
| Утечка персональных данных | Низкая | Критическое | 152-ФЗ, шифрование, аудит доступов, минимизация данных |
| Выход за бюджет | Средняя | Высокое | Резерв 25%, поэтапная приёмка по этапам M1–M5 |

### 16.3. Сроки

| Веха | Дата |
|---|---|
| Старт проекта | 12 октября 2026 |
| Первый релиз (продажи) | Январь 2027 |
| Полное покрытие функционала | IV квартал 2028 |
| Выход в Центральную Россию | IV квартал 2028 — I квартал 2029 |

**Критерии приёмки этапа**

1. Все сценарии этапа покрыты e2e-тестами и пройдены на стенде.
2. Контракты API соответствуют `openapi.yaml` (проверка в CI).
3. Нагрузочный профиль этапа выдержан, p95 в норме.
4. Интеграции работают с реальными тестовыми контурами 1С и платёжного шлюза.
5. Документация и инструкции для поддержки обновлены.
