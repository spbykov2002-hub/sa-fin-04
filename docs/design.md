# FIN-04. Как работает сервис

[Задача на прототип](task.md) · [Как принимаем работу](acceptance.md)

## C1. Контекст FinFlow

FinFlow собирает данные по анкете, запрашивает оценку и хранит предварительное решение. Скоринг остаётся в кредитном конвейере. В прототипе вместо внешних вызовов используем заранее подготовленные ответы.

```mermaid
flowchart LR
classDef sys fill:#FFE86D,stroke:#A28E26,color:#574900
classDef ext fill:#DDDDD8,stroke:#8A8A7E,color:#434339
classDef outer fill:#FFB575,stroke:#CC7830,color:#542700
client([Клиент]):::ext
operator([Оператор]):::ext
ff[<b>FinFlow</b><br/>сервис предрешения, новое]:::sys
profile[Профиль клиента]:::ext
kyc[KYC]:::ext
bki[БКИ, внешний]:::outer
conv[Кредитный конвейер<br/>скоринг, правила, полная заявка]:::ext
ops[Операторская система]:::ext
notif[Сервис уведомлений]:::ext
dwh[DWH / аналитика]:::ext
client -->|sync REST + polling: анкета, согласие, статус| ff
ff -->|sync REST: данные для предзаполнения| profile
ff -->|sync REST 10 с: статус KYC| kyc
ff -->|sync REST 10 с + async callback: кредитная история| bki
ff -->|sync REST: скоринг и правила, полная заявка| conv
ff -->|async очередь: требует проверки| ops
ops -->|async callback: решение оператора| ff
operator -->|разбор спорных| ops
ff -->|async команда: решение готово| notif
ff -->|async события + batch: воронка, журнал| dwh
```

| Данные | Кто за них отвечает |
|---|---|
| ФИО, дата рождения, телефон и документ | Сервис профиля. Если он недоступен, клиент вводит данные вручную. |
| Доход, сумма, срок и согласие | Клиент указывает их в анкете. FinFlow хранит значения, версию согласия и время подтверждения. |
| Подтверждение личности | Система идентификации (KYC). Расхождение с профилем видит оператор. |
| Кредитная история | БКИ. Для каждого нового расчёта запрашиваем свежий отчёт. |
| Оценка, условия, причина отказа и срок | Команда рисков задаёт правила. Конвейер возвращает результат и версию правил. |
| Черновик полной заявки | Конвейер создаёт его по номеру расчёта. FinFlow хранит ссылку. |

## C2. Вариант A с оркестратором

```mermaid
flowchart LR
classDef sys fill:#FFE86D,stroke:#A28E26,color:#574900
classDef ext fill:#DDDDD8,stroke:#8A8A7E,color:#434339
classDef outer fill:#FFB575,stroke:#CC7830,color:#542700
client([Клиент]):::ext
subgraph finflow [FinFlow]
app[Мобильное приложение]:::sys
api[API / BFF]:::sys
svc[<b>Сервис предрешения</b><br/>оркестратор, статусы]:::sys
inbox[Inbox интеграций<br/>дедуп, отсев устаревших]:::sys
worker[Retry / Expiry worker]:::sys
db[(БД предрешений)]:::sys
end
profile[Профиль]:::ext
kyc[KYC]:::ext
bki[БКИ]:::outer
conv[Кредитный конвейер]:::ext
ops[Операторская система]:::ext
notif[Уведомления]:::ext
dwh[DWH]:::ext
client --> app
app -->|REST, polling 3 с| api
api -->|sync REST| svc
svc -->|sync REST 10 с| profile
svc -->|sync REST 10 с| kyc
svc -->|sync REST 10 с| bki
bki -->|async callback| inbox
ops -->|async callback| inbox
inbox -->|применить событие| svc
svc -->|sync REST| conv
svc -->|async очередь| ops
svc -->|async команда| notif
svc --> db
inbox --> db
worker -->|повтор, истечение| svc
db -->|batch раз в сутки| dwh
```

Для показа мобильное приложение заменяет веб-страница. API, сервис предрешения, обработчик входящих событий (Inbox) и фоновый обработчик работают в одном процессе. Отправку в операторскую систему и push-уведомления имитируем локально. Выгрузка в DWH в прототип не входит.

## От анкеты до черновика

Сервис предрешения принимает анкету, параллельно запрашивает KYC и БКИ и передаёт данные в конвейер, когда оба ответа получены. Запросы, которые не успели завершиться, повторяет фоновый обработчик. Отдельная очередь сообщений для показа не нужна.

```mermaid
sequenceDiagram
autonumber
actor C as Клиент
participant App as Приложение + BFF
participant S as Сервис предрешения
participant IN as Inbox
participant P as Профиль
participant K as KYC
participant B as БКИ
participant CC as Кредитный конвейер
participant O as Операторская система
C->>App: открыть предложение
App->>S: GetPrefill(client_id, product_code) [sync REST]
S->>P: GetProfile(client_id) [sync REST]
P-->>S: ФИО, дата рождения, телефон, документ, obtained_at
S-->>App: предзаполненная анкета
C->>App: доход, сумма, срок, согласие на запрос в БКИ
App->>S: CreatePreapproval(client_id, product_code, amount, term, income, consent) [sync REST, Idempotency-Key]
S->>S: проверить одно активное предрешение, создать application_id, статус Создано, записать consent
S-->>App: application_id, Создано
par параллельно, таймаут 10 с на источник
S->>K: GetKycStatus(application_id, client_id) [sync REST 10 с]
K-->>S: kyc_status, checked_at
and запрос кредитной истории
S->>B: GetCreditHistory(application_id, документ, consent_id) [sync REST 10 с]
B-->>S: report_id, report, report_ts
end
S->>S: записать data_item и source_request
S->>CC: Evaluate(application_id, анкета, kyc_status, bki_report) [sync REST]
CC-->>S: score, result, диапазоны суммы, ставки и платежа, rules_version
alt предодобрено
S->>S: статус Предодобрено, expires_at, запись в decision_log
App->>S: GetStatus(application_id) [polling 3 с]
S-->>App: диапазон условий, expires_at
App-->>C: диапазон и текст о предварительности
C->>App: перейти в полную заявку
App->>S: StartFullApplication(application_id)
S->>S: Проверить владельца, статус и срок действия
alt Переход разрешён
S->>CC: CreateApplication(application_id, поля + source + obtained_at) [sync REST]
CC-->>S: application_ref
S-->>App: открыть черновик полной заявки
else Срок истёк
S-->>App: Срок предварительного решения истёк
end
else предварительный отказ
S->>S: статус Предварительный отказ, decline_category, retry_after
S-->>App: категория причины, когда повторить
else спорный кейс, ручная обработка
S->>S: статус Требует проверки
S->>O: ReviewRequested(application_id, снимок данных, reason) [async очередь]
S-->>App: Проверяем вручную
O->>IN: ReviewCompleted(event_id, application_id, result, decided_at) [async callback]
IN->>S: Применить только новое событие по открытой проверке в статусе «Требует проверки»
end
```

Пока карточка открыта, приложение проверяет статус каждые 3 секунды. После получения результата или через 30 секунд опрос прекращается. Если расчёт задержался или попал к оператору, после его завершения во входящих появляется одно уведомление. При повторном открытии карточка сразу запрашивает текущий статус.

## Таймаут БКИ, поздний ответ и истечение срока

```mermaid
sequenceDiagram
autonumber
actor C as Клиент
participant App as Приложение + BFF
participant S as Сервис предрешения
participant IN as Inbox
participant B as БКИ
participant CC as Кредитный конвейер
participant W as Retry worker
participant N as Уведомления
S->>S: source_request TIMEOUT, статус На расчёте, это не отказ
S-->>App: Проверка занимает больше времени. Сообщим результат позже [ответ на polling]
W->>S: RetrySource(application_id, BKI, attempt_no) [по расписанию, без новой заявки]
S->>B: GetCreditHistory(application_id) [sync REST, повтор]
B->>IN: BkiReport(event_id, application_id, request_id, report, report_ts) [async callback]
IN->>IN: ключ source + event_id уже есть = DUPLICATE, report_ts не позже учтённого = STALE
alt новое событие
IN->>S: Передать отчёт для проверки статуса
alt Статус Создано или На расчёте
S->>S: Сохранить отчёт и проверить полноту данных
opt Все данные получены
S->>CC: Evaluate(application_id) [sync REST]
CC-->>S: result
S->>S: Повторно проверить статус и версию данных
opt Статус и версия допускают запись
S->>S: Записать решение и срок действия
S->>N: SendNotification(client_id, application_id, решение готово) [async команда]
N-->>C: push
end
end
else Статус изменился
S->>S: Пропустить ответ и записать причину в журнал
end
else дубль или устаревшее
IN->>IN: отбросить, discard_reason в журнал
end
Note over W,S: Истечение срока
W->>S: Expire(application_id), когда серверное время достигло expires_at
S->>S: Сменить статус Предодобрено на Истекло
```

## Правила обработки

**Отправка анкеты.** Сервер проверяет отдельное согласие на запрос в БКИ. Общее согласие на обработку данных не подходит. Без отдельного согласия возвращаем 422 «Подтвердите согласие на запрос в БКИ». Анкету не сохраняем, источники не вызываем.

Номер расчёта `application_id` связывает анкету, запросы к источникам, решение и черновик. Повторная отправка с тем же `Idempotency-Key` от того же клиента возвращает прежний номер. Даже с новым ключом у клиента может быть только один активный расчёт по продукту. Пока идёт проверка или действует предодобрение, показываем существующую карточку. Проверку и создание записи выполняем в одной транзакции.

**Поздний ответ (callback).** В одной транзакции проверяем ответ и сохраняем его, если он подходит.

1. Находим запрос по `application_id`, источнику и `request_id`. Неизвестный ответ пропускаем.
2. Проверяем **текущий статус**. Ответы KYC и БКИ принимаем только в статусах «Создано» и «На расчёте». Ответ оператора — только в статусе «Требует проверки» и по открытой проверке. После выдачи решения позднее событие ничего не меняет.
3. Если пара `(источник, event_id)` уже встречалась, это дубль. Если время формирования события `source_ts` не позже последнего принятого от того же источника по этой анкете, пропускаем событие как устаревшее. Для каждого пропуска записываем причину в журнал.
4. При наличии всех обязательных данных запускаем одну оценку для текущей версии анкеты и ответов. Перед записью результата снова проверяем статус и версию данных. Если за время оценки данные изменились, используем только результат по новой версии.

**Переход к полной заявке.** Сервер проверяет владельца, статус «Предодобрено» и условие `now < expires_at`. Время берём на сервере. Для каждого поля храним источник и время получения. Устаревшие данные перепроверяем до переноса. При повторном переходе возвращаем тот же черновик по `application_id`.

## Модель данных

В центре схемы — `application`. Один расчёт может включать несколько попыток обращения к источнику, но только одно решение. `preapproval_id` используется внутри таблицы решений. Между системами передаём `application_id`.

```mermaid
erDiagram
application {
UUID application_id PK
UUID client_id "внешний ключ Профиля"
VARCHAR product_code
NUMERIC requested_amount
SMALLINT requested_term_months
NUMERIC declared_income
VARCHAR status "статус из глоссария"
VARCHAR conveyor_application_ref
TIMESTAMP created_at
TIMESTAMP updated_at
}
consent {
UUID consent_id PK
UUID application_id FK
VARCHAR consent_type
VARCHAR text_version
TIMESTAMP granted_at
}
preapproval {
UUID preapproval_id PK
UUID application_id FK, UK
VARCHAR result
NUMERIC amount_min
NUMERIC amount_max
NUMERIC rate_min
NUMERIC rate_max
NUMERIC payment_min
NUMERIC payment_max
VARCHAR decline_category
TIMESTAMP retry_after
VARCHAR rules_version
TIMESTAMP issued_at
TIMESTAMP expires_at
}
source_request {
UUID request_id PK
UUID application_id FK
VARCHAR source
SMALLINT attempt_no
VARCHAR status
TIMESTAMP sent_at
TIMESTAMP responded_at
INTEGER latency_ms
}
source_event {
VARCHAR source PK
VARCHAR event_id PK
UUID application_id FK
UUID request_id FK
TIMESTAMP source_ts
TIMESTAMP received_at
VARCHAR outcome "APPLIED, DUPLICATE, STALE"
VARCHAR payload_hash
}
data_item {
UUID data_item_id PK
UUID application_id FK
VARCHAR field_name
VARCHAR value_masked
VARCHAR source
VARCHAR event_source FK
VARCHAR event_id FK
TIMESTAMP obtained_at
TIMESTAMP valid_until
}
decision_log {
BIGINT log_id PK
UUID application_id FK
VARCHAR event_type
VARCHAR status_from
VARCHAR status_to
VARCHAR rules_version
JSONB input_snapshot
TIMESTAMP created_at
}
manual_review {
UUID review_id PK
UUID application_id FK
VARCHAR reason
VARCHAR ops_ticket_ref
VARCHAR status
TIMESTAMP created_at
TIMESTAMP resolved_at
}
notification_attempt {
UUID notification_id PK
UUID application_id FK
VARCHAR template
VARCHAR channel
VARCHAR status
TIMESTAMP sent_at
}
application ||--|{ consent : "дает"
application ||--o| preapproval : "получает"
application ||--o{ source_request : "запрашивает"
application ||--o{ source_event : "получает события"
source_request |o--o{ source_event : "ответ на"
application ||--o{ data_item : "собирает"
source_event |o--o{ data_item : "источник поля"
application ||--o{ decision_log : "журнал"
application ||--o| manual_review : "ручная проверка"
application ||--o{ notification_attempt : "уведомления"
```

В SQLite храним UUID и JSON в текстовом виде. В примерах A-1042 и C-01 — короткие обозначения идентификаторов. Для каждой попытки создаём отдельный `request_id`, сохраняя общий `application_id`. Поздний ответ связываем с той попыткой, на которую он пришёл. Повторную доставку уже сохранённого события отмечаем в журнале без второй строки в `source_event`.

## Вход и права

На старте выбираем один из четырёх демо-аккаунтов. Гостевого входа нет. Сервер проверяет права по сессии при каждом запросе, в том числе по прямой ссылке.

| Аккаунт | Что доступно | Попытка открыть черновик Анны |
|---|---|---|
| Анна, C-01 | Свои расчёты | Форма открывается, пока действует предодобрение |
| Борис, C-02 | Свои расчёты | 403 «Нет доступа». Данные Анны скрыты |
| Оператор, OP-01 | Очередь проверок, статус, срок и данные на момент расчёта | 403 «Действие доступно только клиенту» |
| Поддержка, SUP-01 | Журнал с номерами запросов и причинами сбоев без данных анкеты | 403 «Действие доступно только клиенту» |

## Запуск

Один ноутбук, браузер, локальный сервер на localhost и SQLite. Доступ нужен 17–23 декабря с 10:00 до 19:00 МСК. Для показа закладываем четыре одновременные сессии. Если каждая запрашивает статус раз в 3 секунды, за 30 секунд получим 4 × 10 = 40 запросов, в среднем 1,33 запроса в секунду без учёта нажатий.

При первом запуске создаём демо-аккаунты. После перезапуска сохраняются анкеты и согласия, запросы и события источников, решения с версией правил, очередь проверок, уведомления, черновики и журнал. Фоновый обработчик продолжает незавершённые попытки. Для показа нужны сброс данных, перевод серверных часов и выбор режима БКИ по [сценариям приёмки](acceptance.md).

## Если БКИ не отвечает

Через 10 секунд без ответа сервер ставит статус «На расчёте». При опросе раз в 3 секунды Анна увидит сообщение на 12-й секунде. Анкета и согласие сохраняются. Повторное нажатие открывает текущий расчёт.

В прототипе допускаем **две повторные попытки** по тому же `application_id` через 30 секунд после каждого из первых двух таймаутов. Если отчёт получен, отменяем оставшиеся повторы. При таймауте KYC или конвейера так же повторяем только пропущенный вызов. После третьего таймаута передаём запрос оператору. Без отчёта предодобрение запрещено. Передачу и возврат результата имитируем. В режиме «Без ответа» показ заканчивается на очереди оператора. Для имитации успешной ручной проверки нужны недостающие данные и оценка конвейера.

На каждый таймаут записываем время, источник, длительность, номер попытки и `application_id`. ФИО, телефон, документ и сам отчёт в технический журнал не попадают. При **трёх таймаутах БКИ за последние пять минут** поддержка видит «БКИ не отвечает». Считаем все попытки по всем анкетам в интервале `(now − 5 минут, now]`. Когда их меньше трёх, предупреждение исчезает.

## Где теряем время

Цель пилота — выдать решение за 3 минуты хотя бы по 90% анкет. Считаем от приёма анкеты до записи предодобрения или предварительного отказа. Если через 3 минуты решения ещё нет, запрос вышел за срок.

Для завершённых расчётов смотрим p90 — время, за которое завершились 90% из них. Чтобы найти причину задержки, сравниваем отметки времени по одному `application_id`.

- **Внешние системы.** По KYC, БКИ и конвейеру отдельно измеряем время до ответа, долю таймаутов и задержку поздних ответов. Время параллельных вызовов не складываем.
- **FinFlow.** Измеряем ожидание задачи в очереди, паузу между последним обязательным ответом и вызовом конвейера, время записи результата. Если источники отвечают как обычно, а паузы растут, проверяем фоновый обработчик и блокировки базы.
