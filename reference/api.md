# Горздрав СПб — справочник эндпоинтов

Образцы ответов **сняты живьём** (датировка образцов — реальные данные API на
момент проверки). Обёртка ответа у v2-эндпоинтов одинаковая (исключение — раздел ContentIndex
ниже); `result` — полезная нагрузка, тип зависит от эндпоинта:

```text
{ "result": <нагрузка>, "success": true, "errorCode": 0, "message": null, "stackTrace": null }
```

Полезная нагрузка лежит в `result`. При ошибке `success: false`, `result` может
отсутствовать, а HTTP-статус остаётся **200**. `requestId` приезжает **только в
ошибках**: в успешном ответе ключи `result, success, errorCode, message,
stackTrace` (у `GET /schedule/lpu/{lpuId}/availability` даже `result`
отсутствует) — проверено живьём. Храни `requestId`, пока инцидент не разобран:
по нему техподдержка портала ищет инцидент; человеку называй по запросу.

```bash
BASE=https://gorzdrav.spb.ru/_api/api/v2
H='User-Agent: gorzdrav-spb-bot'
```

**Токен сессии.** Сервер выдаёт токен заголовком `token` каждого ответа; клиент
хранит последнее значение и шлёт его заголовком `token` в следующих запросах.
Для read-эндпоинтов этого файла токен не обязателен (проверено живьём); для
операций с ПДн и записью — держи его всегда, как делает портал.

**Где про запись.** Всё, что трогает персональные данные
(`oms/attachment/lpus?polisN=`, `patient/search`, `appointment/create`,
`appointment/cancel`, `patient/update`, `GET /appointments`) — в
[write-api.md](write-api.md), вместе с предупреждением пользователю и
подтверждениями. Здесь — только чтение справочников и расписаний.

---

## GET /shared/districts

Районы города. 18 элементов.

```bash
curl -s -H "$H" "$BASE/shared/districts"
```

```json
{
  "result": [
    { "id": "1", "name": "Адмиралтейский", "okato": 40262 },
    { "id": "2", "name": "Василеостровский", "okato": 40263 },
    { "id": "3", "name": "Выборгский", "okato": 40265 },
    { "id": "4", "name": "Калининский", "okato": 40273 },
    { "id": "5", "name": "Кировский", "okato": 40276 },
    { "id": "6", "name": "Колпинский", "okato": 40277 },
    { "id": "7", "name": "Красногвардейский", "okato": 40278 },
    { "id": "8", "name": "Красносельский", "okato": 40279 },
    { "id": "9", "name": "Кронштадтский", "okato": 40280 },
    { "id": "10", "name": "Курортный", "okato": 40281 },
    { "id": "11", "name": "Московский", "okato": 40284 },
    { "id": "12", "name": "Невский", "okato": 40285 },
    { "id": "13", "name": "Петроградский", "okato": 40288 },
    { "id": "14", "name": "Петродворцовый", "okato": 40290 },
    { "id": "15", "name": "Приморский", "okato": 40270 },
    { "id": "16", "name": "Пушкинский", "okato": 40294 },
    { "id": "17", "name": "Фрунзенский", "okato": 40296 },
    { "id": "18", "name": "Центральный", "okato": 40298 }
  ],
  "success": true, "errorCode": 0, "message": null, "stackTrace": null
}
```

В элементе `shared/lpus` поля `district`/`districtId` приходят числом (7), но в
URL района подставляется строка; `district/0`, `district/19` и несуществующий
`district/999` → `result: []`, `success: true` (проверено живьём).

---

## GET /shared/lpus

Все медучреждения города. **≈586 элементов, большой ответ (~610 КБ)** — сохраняй
в файл и фильтруй локально, а не грепай по потоку.

```bash
curl -s -H "$H" "$BASE/shared/lpus" > lpus.json
```

Элемент (полный набор полей, живой пример):

```json
{
  "id": 30,
  "description": "Медиалог",
  "district": 7,
  "districtId": 7,
  "districtName": "Красногвардейский",
  "isActive": true,
  "lpuFullName": "СПб ГБУЗ \"Городская поликлиника №120\"",
  "lpuShortName": "ГП №120",
  "lpuType": "Поликлиника",
  "oid": null,
  "partOf": null,
  "headOrganization": "6fe640a9-d34b-4a50-8216-95eb8dfaa09a",
  "organization": "0b22a9e0-b71a-a46f-c3a6-9ef6d67e7b0b",
  "address": "195426, Санкт-Петербург, ул. Ленская, д. 4, к. 1, лит. А",
  "phone": "(812) 574-25-69",
  "email": "p120@zdrav.spb.ru",
  "longitude": "30.4822",
  "latitude": "59.9414",
  "covidVaccination": true,
  "inDepthExamination": true,
  "subdivision": null,
  "covidVaccinationTicketCount": null,
  "covidVaccinationTicketReceiveTime": null
}
```

Заметки:
- `description` — коммерческое/доп. название, может не совпадать с `lpuShortName`
  (в примере: `Медиалог` при `lpuShortName: ГП №120`).
- `partOf` — id головной организации, если это филиал/подразделение.
- Живой ответ от 30.09.2026: 586 записей с `id`, `latitude` у 524, телефон
  пустой у одной, `email` пустой у двух, `partOf` заполнен у одной. Поля
  `latitude`/`phone`/`email` всё же проверяй на `null`.
- Опечатки `latitide` и пустых `{}` в живом ответе нет (0 вхождений) — это артефакты
  примеров из вики. Но собирать координаты через `x.get('latitude') or
  x.get('latitide')` всё равно безопасно.
- `lpuType` — см. таблицу типов в SKILL.md.

Фильтр по адресу/району/типу: сохрани ответ в `lpus.json` и разбирай его сам —
оставляй записи, у которых есть непустой `id`, нужный `lpuType` и нужное
`districtName` (или подстрока в `address`), и печатай `id`, `lpuShortName`,
`address` (про пустые `{}` в примерах вики — см. заметку выше).

---

## GET /shared/district/{districtId}/lpus

ЛПУ одного района. Тот же формат элемента, что выше.

```bash
curl -s -H "$H" "$BASE/shared/district/10/lpus"
```

---

## GET /shared/lpu/{lpuId}

Одно медучреждение. `result` — объект (не список).

```bash
curl -s -H "$H" "$BASE/shared/lpu/30"
```

Несуществующий id → HTTP 200:

```json
{ "success": false, "errorCode": 49,
  "message": "Запрашиваемая медицинская организация не найдена",
  "requestId": "2227a5a3-cd41-4cfa-8951-b6fc47198f.." }
```

---

## GET /oms/attachment/lpus?polisN= ⚠️ ПДн — только сводка

Это эндпоинт с персональными данными: номер полиса уходит на сервер Горздрава.
curl-рецепт, поведение при неверном полисе, `errorCode: 8` с живым текстом и
правила — целиком в [write-api.md](write-api.md), раздел 1. Здесь только суть:
`result` — список прикреплённых поликлиник в форме `shared/lpus`; `patientId`
всё равно получается через `patient/search` по ФИО и дате рождения. Полис в
ответах человеку показывай четырьмя последними цифрами. Набор полей успешного
ответа живьём не проверялся ⚠️.

---

## GET /schedule/lpu/{lpuId}/specialties

Специальности, по которым в этом ЛПУ есть приём. У взрослой поликлиники обычно
10–40 позиций.

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/specialties"
```

```json
{
  "result": [
    { "id": "981", "ferId": "30", "name": "Врач хирург",
      "countFreeParticipant": 0, "countFreeTicket": 0,
      "lastDate": null, "nearestDate": null },
    { "id": "990", "ferId": "27", "name": "Врач общей практики (семейный врач)",
      "countFreeParticipant": 20, "countFreeTicket": 20,
      "lastDate": "2026-09-03T18:30:00", "nearestDate": "2026-09-02T08:00:00" },
    { "id": "1015", "ferId": "32", "name": "Врач инфекционист",
      "countFreeParticipant": 20, "countFreeTicket": 20,
      "lastDate": null, "nearestDate": "2026-09-11T13:00:00" }
  ],
  "success": true, "errorCode": 0, "message": null, "stackTrace": null
}
```

| поле | смысл |
|---|---|
| `id` | id специальности, **уникален в пределах ЛПУ** |
| `ferId` | id из федерального/общего справочника — устойчив между ЛПУ |
| `countFreeParticipant` | свободные места для записи |
| `countFreeTicket` | свободные номерки |
| `nearestDate` | ближайшая дата приёма (не обязательно свободная) |
| `lastDate` | последняя дата расписания, часто `null` |

**`id` ≠ глобальный.** «Врач хирург» (`ferId: 30`): `981` в ЛПУ 30, `2093` в
ЛПУ 8, `92134172` (имя `Хирургия`) в ЛПУ 1. Всегда получай список для своего ЛПУ.

Нет специальностей → HTTP 200, `errorCode: 37`.
Несуществующее ЛПУ → HTTP 200, `errorCode: 610`.

---

## GET /schedule/lpu/{lpuId}/availability ⚠️ недокументированный

Недокументированный эндпоинт, который дёргает сам портал (в потоке отмены
записи):

```bash
curl -sS -H "$H" "$BASE/schedule/lpu/226/availability"
```

```json
{ "success": true, "errorCode": 0, "message": null, "stackTrace": null }
```

`result` отсутствует. Проверено живьём 30.09.2026 на ЛПУ 30, 226 и 1248 — все три
отвечают именно так, 200 и пустой успех. Назначение и параметры по-прежнему
неизвестны: по имени похоже на флаг «вообще ведётся ли запись в этом ЛПУ», но
отличить это от «эндпоинт-заглушки» нельзя. **Не используй его как источник
свободных слотов** — источник правды остаётся
`/schedule/lpu/{lpuId}/doctor/{doctorId}/appointments`.

---

## GET /schedule/lpu/{lpuId}/speciality/{specialityId}/doctors

Врачи специальности. Обрати внимание: в URL **`speciality`** (не `specialty`), а
в списке специальностей — **`specialties`**. Не перепутай → получишь `errorCode: 1`.

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/speciality/990/doctors"
```

```json
{
  "result": [
    { "id": "548", "name": "Иванов Иван Иванович (32 участок)",
      "freeParticipantCount": 20, "freeTicketCount": 20,
      "nearestDate": "2026-09-02T08:00:00", "lastDate": null,
      "ariaNumber": null, "ariaType": null, "comment": null,
      "lastName": null, "firstName": null, "middleName": null },
    { "id": "578", "name": "Петрова Мария Сергеевна",
      "freeParticipantCount": 0, "freeTicketCount": 0,
      "nearestDate": null, "lastDate": null,
      "ariaNumber": null, "ariaType": null, "comment": null,
      "lastName": null, "firstName": null, "middleName": null }
  ],
  "success": true, "errorCode": 0, "message": null, "stackTrace": null
}
```

| поле | смысл |
|---|---|
| `freeParticipantCount` | свободные места для записи — главный индикатор |
| `freeTicketCount` | свободные номерки |
| `nearestDate` | ближайшее время, когда врач на работе; **≠ ближайший свободный приём** |
| `comment` | причина отсутствия: «Учеба, повышение квалификации», «Командировки служебные» |
| `ariaNumber` | номер участка/отделения (иногда в этом поле что угодно, вплоть до текста) |
| `lastName/firstName/middleName` | в выдаче обычно `null` — имя только в `name` |

Нет врачей → HTTP 200, `errorCode: 38`. Неверный `specialityId` → `errorCode: 1`
«Внутренняя ошибка сервиса».

Сортировка по наличию мест: сортируй `result` по убыванию
`freeParticipantCount` (при равных — по `freeTicketCount`). Внутренняя выборка
врачей опирается на `freeParticipantCount`, `freeTicketCount`, `id`, `name`,
`nearestDate`, но человеку выдаёшь это в человеческом виде (см. «Как отдавать
результат человеку» в SKILL.md) — имена полей API и `id` не показываешь. Не верь
`freeParticipantCount: 0` как отказу — сверяйся с `appointments`.

---

## GET /schedule/lpu/{lpuId}/doctor/{doctorId}/appointments

**Единственный источник правды о свободных слотах.** Плоский список.

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/doctor/548/appointments"
```

```json
{
  "result": [
    { "id": "2026-09-02T08:00:00|548",
      "visitStart": "2026-09-02T08:00:00", "visitEnd": "2026-09-02T08:15:00",
      "address": null, "number": null, "room": null },
    { "id": "2026-09-02T09:45:00|548",
      "visitStart": "2026-09-02T09:45:00", "visitEnd": "2026-09-02T10:00:00",
      "address": null, "number": null, "room": "132" }
  ],
  "success": true, "errorCode": 0, "message": null, "stackTrace": null
}
```

**Формат `id` слота зависит от МИС конкретной поликлиники** — это и есть
`appointmentId`, который портал передаёт при записи. Обход разных типов ЛПУ
живыми запросами 30.09.2026 дал пять видов; шестой встречается только в вики ⚠️:

| вид | пример | где подтверждено |
|---|---|---|
| `<visitStart>\|<doctorId>` | `2026-10-06T09:15:00\|548` | ЛПУ 30, живьём |
| `<doctorId>_<дата>_<время>_<кабинет>` | `1509_2026-10-09_17:20:00_105` | ЛПУ 226, живьём |
| компактная метка времени + id врача | `20261006102000003103` | ЛПУ 27, 150, 321, 1248, живьём |
| просто число | `16847779` | ЛПУ 1, 6, 8, 173, 330, 336, живьём |
| `дд.мм.гггг;чч:мм;<вещественное>` | `30.09.2026;12:12;1320.715` | ЛПУ 45, живьём |
| `<doctorId>_<дата>_<время>` | `738_2023-04-11_09:30:00` | только вики egorantonov ⚠️ |

Разделители — `|`, `_`, `;`, точка или их отсутствие. Отсюда два правила:
**никогда не генерируй `appointmentId` сам** и не разбирай его по разделителям —
бери строго `id` из `appointments` этого ЛПУ и этого врача. Поля `room`,
`number`, `address` из слота переезжают в тело `appointment/create`: `room` и
`address` — как есть, а в теле это поле зовётся `num` (откуда портал берёт
значение — живьём не проверено ⚠️).

Нет талонов → HTTP 200:

```json
{ "success": false, "errorCode": 39,
  "message": "В медицинской организации закончились свободные талоны для записи к выбранному врачу..." }
```

Ближайший свободный слот: сортируй `result` по `visitStart` (строки ISO
сравниваются лексикографически корректно) и бери первые 5; показывай
`visitStart` как `дд.мм чч:мм` и `room` («каб. ?», если `null`). Дня недели в
ответах нет ни в одном из проверенных живьём эндпоинтов (`specialties`,
`doctors`, `timetable`, `appointments`) — взять его «по памяти» значит выдумать;
если он реально нужен, только системным `date` (рецепт и таблица — в SKILL.md).
При `errorCode: 39` это не ошибка сервиса, а «свободных нет».

---

## GET /schedule/lpu/{lpuId}/doctor/{doctorId}/timetable

Расписание по дням, сгруппированное: каждый элемент — приёмный день со вложенным
списком слотов.

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/doctor/548/timetable"
```

```json
{
  "result": [
    { "appointments": [], "denyCause": null, "recordableDay": false,
      "visitStart": "2026-08-31T14:00:00", "visitEnd": "2026-08-31T19:00:00",
      "notAvailableReasonCode": null, "notAvailableReasonText": null },
    { "appointments": [ { "id": "2026-09-02T08:05:00|548", "visitStart": "2026-09-02T08:05:00", "visitEnd": "2026-09-02T08:20:00", "address": null, "number": null, "room": "132" } ],
      "denyCause": "Свободен", "recordableDay": true,
      "visitStart": "2026-09-02T08:05:00", "visitEnd": "2026-09-02T13:20:00",
      "notAvailableReasonCode": null, "notAvailableReasonText": null }
  ],
  "success": true, "errorCode": 0, "message": null, "stackTrace": null
}
```

`recordableDay: true` + непустой `appointments` = день доступен для записи.
В вики `denyCause` описан как «Занят / Свободен»; вживую встречается и `null` —
полагайся на `recordableDay` и на длину `appointments`.

---

## Формат ссылки на портал

```
https://gorzdrav.spb.ru/service-free-schedule#<URL-кодированный JSON-массив>
```

Фрагмент после `#` распаковывается в:

```json
[{"district":"7"},{"lpu":"30"},{"speciality":"990"},{"schedule":"548"},{"doctor":"548"}]
```

`schedule` и `doctor` совпадают (= id врача). Ссылка ведёт в сервис «Свободное
расписание»; подставляется она так:

```js
const PORTAL = 'https://gorzdrav.spb.ru/service-free-schedule';

// фрагмент = JSON-массив ОДНОКЛЮЧЕВЫХ объектов, значения всегда строки
function portalLink({ district, lpu, speciality, doctor }) {
  const pairs = { district, lpu, speciality, schedule: doctor, doctor };
  const frag = Object.entries(pairs)
    .filter(([, v]) => v !== null && v !== undefined && v !== '')   // пустое не шлём
    .map(([k, v]) => ({ [k]: String(v) }));                         // числа → строки
  return `${PORTAL}#${encodeURIComponent(JSON.stringify(frag))}`;
}

// обратная сторона: прислали ссылку → достали параметры
function parsePortalLink(href) {
  const raw = decodeURIComponent(href.slice(href.indexOf('#') + 1));
  return Object.assign({}, ...JSON.parse(raw));   // [{a:1},{b:2}] → {a:1, b:2}
}

portalLink({ district: 7, lpu: 30, speciality: 990, doctor: 548 });
// → …/service-free-schedule#%5B%7B%22district%22%3A%227%22%7D%2C%7B%22lpu%22%3A%2230%22%7D%2C…
portalLink({ lpu: 30, speciality: 990 });                 // можно и неполный набор
parsePortalLink(portalLink({ lpu: 30 })).lpu;             // '30' — строка
```

Та же ссылка в `curl` — `echo` с уже закодированным шаблоном. Не совсем тот же
байт в байт: `:` и `,` оставлены голыми (вариант портала, читается так же), но
структура и значения идентичны:

```bash
d=7; l=30; s=990; doc=548
echo "https://gorzdrav.spb.ru/service-free-schedule#%5B%7B%22district%22:%22$d%22%7D,%7B%22lpu%22:%22$l%22%7D,%7B%22speciality%22:%22$s%22%7D,%7B%22schedule%22:%22$doc%22%7D,%7B%22doctor%22:%22$doc%22%7D%5D"
```

### Percent-encoding: что и почему кодируется

Кодируются байты UTF-8: каждый байт → `%` + два hex-разряда. `Иванов` — это
`%D0%98%D0%B2%D0%B0%D0%BD%D0%BE%D0%B2`; регистр hex не важен (`%d0%98` = `%D0%98`).

| знак | `encodeURIComponent` | `encodeURI` | зачем |
|---|---|---|---|
| `[ { } " ]` | `%5B %7B %7D %22 %5D` | кодирует | ломают разбор URL |
| `: ,` | `%3A %2C` | **остаётся голым** | портал понимает оба варианта |
| пробел | `%20` | `%20` | не `+` |
| кириллица | `%XX` по байтам UTF-8 | то же | кодируется байтами, как выше |
| `# ? & =` внутри значения | `%23 %3F %26 %3D` | не кодирует | обрезали бы ссылку/параметр |

Отсюда простая привычка: **для хэша ссылки — `encodeURIComponent`, для query —
тоже `encodeURIComponent`** (в `curl` — `-G --data-urlencode`). `encodeURI` для
хэша даёт ровно тот вариант с «голыми» `:` и `,`, который шлёт портал, — он тоже
работает, но `encodeURIComponent` надёжнее: он кодирует и `#`, и `?`, и `&`
внутри значений, а `encodeURI` их оставляет.

Две ловушки проверены живьём (30.09.2026, синтетические данные), третья — нет:

* **Сырая кириллица в query** — `lastName=Тест` без кодирования: ответ
  **HTTP 400 с пустым телом**. Разобрать нечего: ни `success`, ни `errorCode` —
  сервер отверг сам запрос до приложения.
* **Двойная кодировка** — `lastName=%25D0%25A2%25D0%25B5…` вместо
  `lastName=%D0%A2%D0%B5…`: сервер видит фамилию «%D0%A2%D0%B5…», не находит её и
  отвечает штатным `errorCode: 620` («карточка не найдена»), будто она просто
  чужая. Отдельной ошибки про кодировку не будет — при явном «человек точно
  наблюдается» сверяй, не закодировано ли значение дважды (`%25` в параметре —
  верный признак).
* **`+` вместо `%20`** — так кодируют формы (`URLSearchParams`, `quote_plus`).
  Портал такое не проверял ⚠️: держи `%20`, его даёт и `encodeURIComponent`,
  и `--data-urlencode`.

### Что живьём не подтвердилось ⚠️

Что здесь проверено, а что нет: ссылка действительно открывается в сервис
«Свободное расписание» — это проверено в браузере. А вот автоподстановку
фильтров по хэшу подтвердить не удалось: страница осталась на
шаге 1 «Выбор медорганизации» со списком районов. Поэтому ссылку отдаём как
адрес сервиса с параметрами и не обещаем человеку, что там всё уже выбрано.

---

## GET /api/ContentIndex/ServiceInfo/service-free-schedule/description

Текст-описание сервиса «Свободное расписание» с портала. **Другая обёртка**: не
`result`, а `content`/`title`.

```bash
curl -sS -H "$H" 'https://gorzdrav.spb.ru/api/ContentIndex/ServiceInfo/service-free-schedule/description'
```

```json
{ "success": true,
  "content": "<p>Вы можете записаться на прием к врачу в медицинские организации...\r\n</p>",
  "title": "description", "imageUrl": "/Content/default.png",
  "childNodes": [], "isOpen": false }
```

Полезно, когда человек спрашивает «как вообще работает запись на портале» —
отвечать по живому тексту портала, а не по памяти.

---

## CORS: свой клиент прямо из браузера

**Зачем этот раздел.** CORS — запрет браузера, а не сервера: страница с одного
адреса не может прочитать ответ от другого, пока сервер явно не разрешит. Для
`curl`, Python, агентских скриптов CORS не существует вообще — он работает только
когда запрос идёт из вкладки браузера. Раздел нужен в одном случае: человек
просит собрать ему свою страничку-монитор или просмотрщик расписаний, и надо
понять, нужен ли для этого бэкенд/прокси. Ответ — не нужен: портал разрешает
браузерные запросы с любого адреса.

Проверено живьём 30.09.2026.

Обычный `GET` с `Origin: http://localhost:8080` приносит:

```
access-control-allow-origin: http://localhost:8080
access-control-allow-credentials: true
access-control-expose-headers: token,scheduleId
```

`OPTIONS`-preflight на `POST /appointment/create` с `Origin: null` отвечает
`204` и отражает запрошенные метод и заголовки:

```
access-control-allow-origin: null
access-control-allow-methods: POST
access-control-allow-headers: token,content-type
access-control-allow-credentials: true
```

Что из этого следует для своего клиента:

* `Origin` отражается любой, включая `null` — то есть работает и страница,
  открытая с диска (`file://`), и `localhost`, и любой хостинг.
* `token` и `scheduleId` явно отданы на чтение из JS — сессия на голом
  `fetch()` живёт: `resp.headers.get('token')` вернёт значение, его же шлём в
  заголовке следующего запроса.
* Preflight пропускает `token` и `content-type`, значит `POST` с JSON и токеном
  проходит без «костылей» вроде `mode: 'no-cors'` (он всё равно не помог бы
  прочитать ответ) и без прокси-сервера.

```js
// один файл index.html, открыт двойным щелчком — и всё работает
let token = null;
async function api(path, opts = {}) {
  const r = await fetch(`https://gorzdrav.spb.ru/_api/api/v2${path}`, {
    ...opts,
    headers: { token: token ?? '', 'content-type': 'application/json',
               ...(opts.headers ?? {}) },
  });
  const t = r.headers.get('token');          // expose-headers это разрешает
  if (t) token = t;                          // держим значение из последнего ответа
  return r.json();                           // success/errorCode смотрим в теле
}
```

Две оговорки:

* `access-control-allow-credentials: true` при эхо-отражении любого `Origin` — свойство
  портала, а не твоя уязвимость, но из этого следует правило: своей публичной
  странице нельзя разрешать слать запросы с чужими куками и ПДн через параметры
  ссылки. Свой клиент держим локально (`file://`/`localhost`), ПДн в URL страницы
  не светим — см. раздел про персональные данные.
* Браузерные запросы не освобождают от вежливости к городскому API: интервалы и
  лимиты из SKILL.md действуют и здесь.

---

## Устаревшее наследие (справочно)

До v2 у портала был SOA-сервис `https://api.gorzdrav.spb.ru/Service/HubService.svc`
(WSDL/XSD — по данным вики egorantonov ⚠️). Новые клиенты им не пользуются — все
данные выше берутся из `/_api/api/v2`.

---

## Карта errorCode (сводно)

Ошибка приходит как **HTTP 200** с `success: false`; смотри `errorCode` и
`message`, а не HTTP-статус. `requestId` сохраняй, пока инцидент не разобран; в
ответе человеку — по запросу (см. «Как отдавать результат человеку» в SKILL.md).

| errorCode | смысл | что делать |
|---|---|---|
| 0 | успех | — |
| 1 | внутренняя ошибка сервиса (в т.ч. неверный `specialityId`) | проверить url/`id`, не ретраить вслепую |
| 8 | не удалось получить прикрепление по полису ОМС (живьём, на `oms/attachment/lpus`) | номер полиса неверный или данные не сошлись: «проверь номер полиса», дальше не гадать |
| 37 | нет специальностей для записи | штатно: «в этом ЛПУ нет записи онлайн» |
| 38 | нет врачей выбранной специальности | штатно: «врачей нет, обратись в регистратуру» |
| 39 | нет свободных талонов | штатно: «свободных нет, попробуй позже» |
| 49 | «запрашиваемая медицинская организация не найдена» (живьём, на `shared/lpu/{id}`) | несуществующий `lpuId`: сверь id |
| 602 | медорганизация не ответила | временный сбой ЛПУ, отложить |
| 603 | истекло время ожидания ответа ЛПУ | временный сбой ЛПУ, отложить |
| 610 | «не смогли получить данные о выбранной медорганизации» (живьём, на `schedule/lpu/{id}/specialties`) | при верном `lpuId` — временный сбой, отложить; при неверном — навсегда: сверь id |
| 615 | внутренняя ошибка сервиса | **ретраить, 1–2 раза с паузой**; где сыплется — в write-api.md |
| 616 | ошибка МИС медорганизации | временный сбой ЛПУ, отложить |
| 620 | карточка пациента не найдена в этой медорганизации (живьём, на `patient/search`) | пациент тут не наблюдался: предложи другую ЛПУ или путь по полису; текст ошибки прямо советует проверить прикреплённость |
| 645 | не найдено расписание медресурса | слот/врач исчезли, перезапросить список |
| 660 | «что-то пошло не так, попробуйте записаться позже» | ретраить позже |
| 751 | уже есть активная запись к аналогичному специалисту/врачу/должности | **не сбой**: показать существующую запись (write-api.md, шаг 5), предложить отменить |

Ретраибельное множество: `37, 38, 39, 602, 603, 615, 616, 660` + не-JSON ответ и
HTTP-ошибки. В разовом запросе `37–39` — просто «пусто»; ретраить их имеет смысл
только в мониторинге, где талон может появиться. `751` и `1` — не ретраить.
У эндпоинтов-списков `result` при `success: true` — массив; если вместо массива
прилетело что-то другое (бывает), трактовай как пустой список, а не как падение.
Для эндпоинтов, где `result` по документации объект или строка (см. выше), это
правило не про них.

---

## Эндпоинты с персональными данными — см. write-api.md

Они существуют, работают и нужны для записи, но каждый трогает ПДн и/или меняет
реальную запись к врачу. Правила, предупреждение пользователю, тела и живые
образцы — в [write-api.md](write-api.md).

| эндпоинт | что трогает |
|---|---|
| `GET /oms/attachment/lpus?polisN=` | номер полиса ОМС → список прикреплённых ЛПУ |
| `GET /patient/search` | ФИО + дата рождения + `lpuId` → id медкарты |
| `POST /appointment/create` | создаёт реальную запись от имени пациента |
| `GET /appointments?lpuId=&patientId=` | список записей пациента |
| `POST /appointment/cancel` | отменяет реальную запись |
| `POST /patient/update` | телефон пациента в медкарте ЛПУ |

Коротко о правилах (детали — в write-api.md): предупреждение о передаче ПДн **до**
вопроса о полисе/ФИО — с названными получателями (провайдер модели агента, эта
машина, портал); явное согласие; запись только по просьбе владельца и его
данными; маскирование полиса и ФИО в ответах; эхо-подтверждение перед `create` и
`cancel`; контроль через `GET /appointments` после записи.

---

## Источник

- Вики-описание API и клиент с записью по полису ОМС:
  <https://github.com/egorantonov/gorzdrav> (wiki
  «SPB-Gorzdrav-API-Documentation», веб-клиент
  <https://egorantonov.github.io/gorzdrav/>).
- Клиент мониторинга и автозаписи (Telegram-бот, Python/requests/pydantic):
  <https://github.com/cucumberian/gorzdrav_spb_checkbot>
  — оттуда же User-Agent, разбор ссылки `/service-free-schedule#`, карта
  `errorCode` и наблюдение про `freeParticipantCount` ≠ `appointments`.
- Read-эндпоинты и их образцы пересняты живьём с `gorzdrav.spb.ru`; всё, что
  взято из документации/чужого кода и живьём не проверялось, помечено ⚠️.
