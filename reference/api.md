# Горздрав СПб — справочник эндпоинтов

Образцы ответов **сняты живьём** (датировка образцов — реальные данные API на
момент проверки). Обёртка ответа везде одинаковая:

```json
{ "result": ..., "success": true, "errorCode": 0, "message": null, "stackTrace": null }
```

Полезная нагрузка лежит в `result`. При ошибке `success: false`, `result` может
отсутствовать, а HTTP-статус остаётся **200**.

```bash
BASE=https://gorzdrav.spb.ru/_api/api/v2
H='User-Agent: gorzdrav-spb-bot'
```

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

`districtId` — строка. `district/0` и `district/19+` → `result: []`, `success: true`.

---

## GET /shared/lpus

Все медучреждения города. **≈582 элемента, большой ответ (~600 КБ)** — сохраняй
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
- Живой ответ на проверку: 582 записи, у всех есть `id`, `latitude` у 523,
  телефон отсутствует у одной. Поля `latitude`/`phone` всё же проверяй на `null`.
- В **примерах вики** попадались пустые `{}` и опечатка `latitide` вместо
  `latitude`. Живой ответ этого не содержал — но на всякий случай читай
  координаторы через `x.get('latitude') or x.get('latitide')`.
- `lpuType` — см. таблицу типов в SKILL.md.

Фильтр по адресу/району/типу:

```bash
python3 -c "
import json
d=json.load(open('lpus.json'))
for x in d['result']:
    if not x.get('id'): continue
    if x.get('lpuType')=='Детская поликлиника' and 'Калинин' in (x.get('districtName') or ''):
        print(x['id'], '|', x['lpuShortName'], '|', x['address'])
"
```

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

## GET /schedule/lpu/{lpuId}/speciality/{specialtyId}/doctors

Врачи специальности. Обрати внимание: в URL **`speciality`** (одна `t`), а в
`specialties` — **`specialties`**. Не перепутай → получишь `errorCode: 1`.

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

Нет врачей → HTTP 200, `errorCode: 38`. Неверный `specialtyId` → `errorCode: 1`
«Внутренняя ошибка сервиса».

Сортировка по наличию мест:

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/speciality/990/doctors" | python3 -c "
import json,sys
d=json.load(sys.stdin)
if not d.get('success'): print('ERR', d.get('errorCode'), d.get('message')); raise SystemExit
for x in sorted(d['result'], key=lambda v: -(v.get('freeParticipantCount') or 0)):
    print(x['freeParticipantCount'], x['freeTicketCount'], x['id'], x['name'], x.get('nearestDate'))
"
```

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

`id` слота = `"<visitStart>|<doctorId>"` — это и есть `appointmentId`, который
портал передаёт при записи. **Не генерируй его сам и не вызывай запись.**

Нет талонов → HTTP 200:

```json
{ "success": false, "errorCode": 39,
  "message": "В медицинской организации закончились свободные талоны для записи к выбранному врачу..." }
```

Ближайший свободный слот:

```bash
curl -s -H "$H" "$BASE/schedule/lpu/30/doctor/548/appointments" | python3 -c "
import json,sys
d=json.load(sys.stdin)
if not d.get('success'):
    print('Свободных нет' if d.get('errorCode')==39 else f'ERR {d.get(\"errorCode\")} {d.get(\"message\")}')
    raise SystemExit
res=sorted(d['result'], key=lambda v: v['visitStart'])
print('всего слотов:', len(res))
for x in res[:5]:
    print(x['visitStart'].replace('T',' ')[:16], '| каб.', x.get('room') or '?')
"
```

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
    { "appointments": [ { "id": "2026-09-02T08:00:00|548", "visitStart": "...", "visitEnd": "...", "address": null, "number": null, "room": "132" } ],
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
https://gorzdrav.spb.ru/service-free-schedule#<URL-encoded JSON array>
```

Фрагмент после `#` распаковывается в:

```json
[{"district":"7"},{"lpu":"30"},{"speciality":"990"},{"schedule":"548"},{"doctor":"548"}]
```

`schedule` и `doctor` совпадают (= id врача). Сгенерировать:

```bash
d=7; l=30; s=990; doc=548
echo "https://gorzdrav.spb.ru/service-free-schedule#%5B%7B%22district%22:%22$d%22%7D,%7B%22lpu%22:%22$l%22%7D,%7B%22speciality%22:%22$s%22%7D,%7B%22schedule%22:%22$doc%22%7D,%7B%22doctor%22:%22$doc%22%7D%5D"
```

Распарсить присланную ссылку:

```bash
python3 -c "
import json,sys
from urllib.parse import unquote
u=sys.argv[1]
frag=unquote(u.split('#',1)[1])
d={}
for x in json.loads(frag): d.update(x)
print(d)  # {'district':'7','lpu':'30','speciality':'990','schedule':'548','doctor':'548'}
" "$URL"
```

---

## Только для справки — НЕ ВЫЗЫВАТЬ

Задокументированы в вики, но трогать их **нельзя**: они оперируют персональными
данными и создают/удаляют реальную запись к врачу.

| эндпоинт | почему закрыт |
|---|---|
| `GET /oms/attachment/lpus?polisN=` | номер полиса ОМС |
| `GET /patient/search` | ФИО + дата рождения + лпуId → id медкарты |
| `POST /appointment/create` | запись реального человека (есiaId, ФИО, birthdate) |
| `GET /appointments?lpuId=&patientId=` | история записей пациента |
| `POST /appointment/cancel` | отмена реальной записи |

Если пользователь явно просит записать/отменить — объясни, что это делается
через сайт `gorzdrav.spb.ru` с авторизацией через ЕСИА, и дай ссылку из раздела
выше. Не подставляй чужие ПДн в HTTP-запросы.

---

## Источник

- Вики-описание API: <https://github.com/egorantonov/gorzdrav/wiki/SPB-Gorzdrav-API-Documentation>
- Клиент-реализация (Telegram-бот, Python/requests/pydantic):
  <https://github.com/cucumberian/gorzdrav_spb_checkbot>
  — оттуда же взяты User-Agent, разбор ссылки `/service-free-schedule#`,
  карта `errorCode` и наблюдение про `freeParticipantCount` ≠ `appointments`.
- Все образцы ответов выше пересняты живьём с `api`-хостов `gorzdrav.spb.ru`.
