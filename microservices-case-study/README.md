# E2E-тестирование event-driven микросервисов

Учебный микросервисный стенд: сквозная проверка сценария от создания человека и выпуска карты до трудоустройства, выплаты зарплаты и отчётности в микросервисной архитектуре с обменом событиями через Apache Kafka.

**Роль:** QA Engineer. Проверяла пользовательский сценарий в UI и REST API в Postman, сверяла ответы сервисов и трассировала сообщения в UI for Apache Kafka по ключу сообщения.

## Контекст и архитектура

Стенд состоит из веб-интерфейса и четырёх сервисов:

| Компонент | Назначение |
| --- | --- |
| UI | Сценарий запроса: создание человека, выпуск карты, трудоустройство, выплата зарплаты |
| `person-service` | Регистрация человека и публикация `person.created` |
| `bank-service` | Выпуск карты и банковский контур: баланс, кредиты, зачисления |
| `job-service` | Трудоустройство и выплаты зарплаты |
| `reporting-service` | Агрегат по человеку для отчётности: карта, баланс, зарплаты, кредиты |

Сервисы обмениваются событиями через Kafka. Запросы отправляла и из UI, и из Postman. Доставку сообщений проверяла в UI for Apache Kafka: топик, partition, offset, ключ и тело события.

![Сценарий запроса в UI и поток сервисов через Kafka Bus](screenshots/ui-microservices-flow.png)

*UI стенда: шаги сценария слева, справа поток сервисов Person, Kafka Bus, Job и Reporting.*

Типовой сквозной сценарий:

1. `POST` создание человека в `person-service`.
2. `POST /api/bank/cards` — выпуск карты и активация банковского контура.
3. Трудоустройство в `job-service`.
4. Выплата зарплаты: `POST /api/jobs/pay` или `POST /api/jobs/work`.
5. Сверка `GET /api/bank/cards/{personId}` и `GET /api/reporting/people/{personId}`.
6. Поиск событий в Kafka по ключу, равному `personId`.

## Баг 1 (High / Critical) — расхождение баланса между `bank-service` и `reporting-service`

**Тестовые данные:** `personId: 161`, `cardId: 118`.

### Шаги

1. Создан человек `161`, выпущена карта `118`.
2. Выполнены две выплаты зарплаты по `85 000.00`:
   - `POST /api/jobs/pay` в `09:15:03Z` — событие с `offset 168`, `eventId: 446ee958-997e-42a5-8779-814e4d4c1da2`, `correlationId: f53959b0-56e4-480c-9002-d1ba55a76c0b`;
   - `POST /api/jobs/work` в `09:24:57Z` — событие с `offset 171`, `eventId: 0c4e0260-80d0-4004-933c-a77adb9ec746`, `correlationId: 40c7120e-4d22-4eb5-85f3-a343057ee52f`.
3. Оба события `bank.account.credit` (`source: "job-service"`, `amount: 85000`, `reason: "salary"`) зафиксированы в Kafka: partition `0`, key `161`.
4. Сверены ответы банка и отчётности по тому же `personId`.

![Два события bank.account.credit в Kafka: offset 168 и offset 171, key 161](screenshots/kafka-ui-offsets-168-171.png)

*UI for Apache Kafka: две выплаты зарплаты по 85 000.00 для key 161, offsets 168 и 171, partition 0.*

### Фактический результат

`GET /api/bank/cards/161` возвращает `balance: 170000.00`.

![Postman: GET /api/bank/cards/161, balance 170000.00](screenshots/postman-bank-cards-161.png)

*`bank-service`: после двух выплат на карте 170 000.00.*

`GET /api/reporting/people/161` возвращает `balance: 85000.00`, `totalSalaryPaid: 85000.00`, `salaryPaymentsCount: 1`.

![Postman: GET /api/reporting/people/161, balance 85000.00](screenshots/postman-reporting-161.png)

*`reporting-service`: в агрегате учтена только одна выплата — баланс 85 000.00 и `salaryPaymentsCount: 1`.*

### Ожидаемый результат

Консистентные данные в `reporting-service`:

- `balance: 170000.00`
- `totalSalaryPaid: 170000.00`
- `salaryPaymentsCount: 2`

## Баг 2 (High) — `HTTP 504 Gateway Time-out` при выпуске карты и дубликат событий `bank.card.created`

**Тестовые данные:** `personId: 158`.

### Шаги и фактический результат

1. Запрос `POST /api/bank/cards` завершился таймаутом `60 227 ms`.
2. Клиент получил `HTTP 504 Gateway Time-out` от nginx, в UI отобразилась ошибка.
3. В топике `bank.events` (partition `0`, key `158`) появились два события `bank.card.created` менее чем за 1 мс друг от друга:
   - `offset 163`, `cardId: 116`;
   - `offset 164`, `cardId: 117`;
   - время обоих событий: `07:52:51.77Z`.

Клиент видит ошибку выпуска карты, а бэкенд успевает создать две карты и опубликовать два события.

## Что проверяла на стенде

- Сквозной сценарий UI: создание человека, выпуск карты, трудоустройство, выплата зарплаты.
- REST API в Postman: выпуск карты, баланс банка, агрегат отчётности, выплаты `pay` / `work`.
- Трассировка Kafka по ключу сообщения: тип события, `eventId`, `correlationId`, `source`, сумма и причина зачисления.
- Сверка данных между `bank-service` и `reporting-service` после двух одинаковых выплат.
- Поведение при таймауте шлюза: ответ клиенту, состояние UI и повторная публикация `bank.card.created`.
