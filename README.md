# QA-портфолио: Анна Ванчина

QA-инженер (ручное тестирование веб-приложений, REST API, проверка событий и данных).

Стек: Postman, Swagger/OpenAPI, Chrome DevTools, Kafka, Kibana (KQL), PostgreSQL (DBeaver), Python, pytest, Git.

Контакты: [Telegram @VanchinaAnna](https://t.me/VanchinaAnna) · [HH](https://hh.ru/resume/bbe02195ff0d1464210039ed1f444b5a6e4c77) · annavanchina@yandex.ru

## Посмотреть за 1 минуту

| Что посмотреть | Где лежит |
| --- | --- |
| E2E микросервисов и Kafka: расхождение баланса банка и отчётности | [microservices-case-study](microservices-case-study/README.md) |
| Пример баг-репорта (LINKA) | [bug-report-232.png](linka/bug-report-232.png) |
| Проверка PostgreSQL по багу #232 | [linka/README.md](linka/README.md) · [db-pack-share-jobs-232.png](linka/db-pack-share-jobs-232.png) |
| Коллекция API-тестов в Postman (LINKA) | [linka/postman](linka/postman/README.md) |
| Тест-дизайн: таблица принятия решений | [decision-table-registration.png](linka/decision-table-registration.png) |
| Автотесты API: 30 автотестов (12 по пользователям + 18 по наборам) | [yandex_api_stand_tests](https://github.com/AnnaVanchina27/yandex_api_stand_tests) |

## Проекты

### 1. Микросервисы и Kafka (E2E)
Сквозное тестирование event-driven учебного микросервисного стенда: UI, `person-service`, `bank-service`, `job-service`, `reporting-service`, обмен событиями через Apache Kafka.

- Запросы из UI и Postman, трассировка сообщений в UI for Apache Kafka по ключу.
- High / Critical: после двух выплат зарплаты `bank-service` показывает баланс `170000.00`, а `reporting-service` — `85000.00`.
- High: `HTTP 504` при выпуске карты и дубликат событий `bank.card.created`.

[Подробнее о проекте](microservices-case-study/README.md)

### 2. LINKA (Яндекс Мастерская)
Командный проект на реальном продукте для НКО: веб-редактор наборов карточек для дефектологов и его REST API.

- Координация тестирования QA-команды из 12 человек, согласование спорных вопросов с PM и разработчиками.
- Более 400 проверок (API и интерфейс), кросс-ревью проверок коллег, 14 баг-репортов в GitHub Issues.
- Документация на основе OpenAPI и кода фронтенда, сквозной сценарий API в Postman, проверки хранения данных в PostgreSQL.
- Артефакты в папке `linka/`: тест-дизайн (КЭ, ГЗ, таблицы принятия решений), коллекции Postman с прогонами через Runner, баг-репорты с локализацией через DevTools.
- Проект завершён: итоговый QA-отчёт сдан PM, выполнен ретест багов и частичный регресс основного пользовательского сценария.

[Подробнее о проекте](linka/README.md) · [Коллекции Postman](linka/postman/README.md)

<img src="linka/linka-team-feedback.png" alt="Отзыв команды LINKA о координации тестирования" width="520" />

### 3. Яндекс Самокат (дипломный проект)
Тестирование веб-приложения и REST API сервиса доставки: 130 тест-кейсов, 23 баг-репорта, локализация дубля записи в БД при PUT-запросе.

- Артефакты в папке `samokat/`: чек-лист, таблица КЭ/ГЗ, баг-репорты, коллекция Postman.
- Отдельный репозиторий с API-автотестами на `pytest` и SQL-запросами: [yandex_samokat_api_project](https://github.com/AnnaVanchina27/yandex_samokat_api_project).

[Подробнее о проекте](samokat/README.md)

### 4. API-автотесты (Python, pytest)
**30 автотестов** (12 по пользователям + 18 по наборам) в репозитории [yandex_api_stand_tests](https://github.com/AnnaVanchina27/yandex_api_stand_tests): позитивные и негативные проверки REST API, граничные значения и сверка ответа с данными стенда.
