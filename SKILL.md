---
name: spb-gorzdrav
description: "Работа с публичным API Горздрава СПб (gorzdrav.spb.ru): районы, медучреждения (ЛПУ), специальности, врачи, расписание, поиск свободных талонов и слотов, генерация ссылки для записи. Только чтение, без авторизации и без персональных данных. Работает через curl на Linux/macOS/Windows. Триггеры: горздрав, gorzdrav, спб, талон, талоны, запись к врачу, свободные талоны, поликлиника, ЛПУ, расписание врача, приём врача, cityhealth, gorzdrav.spb.ru."
---

# spb-gorzdrav — API Горздрава Санкт-Петербурга

Публичный REST API портала `gorzdrav.spb.ru`. Авторизации нет, отдаёт JSON.
Скилл покрывает **только чтение**: найти поликлинику, specialty, врача, посмотреть
слоты и дать человеку ссылку для записи.

## Железные правила

1. **Только чтение.** НИКОГДА не вызывай `patient/search`, `appointment/create`,
   `appointment/cancel` и `oms/attachment/lpus?polisN=` — это операции с
   персональными данными (СНИЛС/ЕСИА, ФИО, дата рождения, полис) и с записью
   от имени реального человека. Вне рамок явной просьбы владельца не делается.
2. **Не спамь.** Между запросами к API держи паузу `sleep 1`. Не запускай
   опрос чаще, чем раз в 30 секунд, и не гоняй параллельные запросы — API
   принадлежит городскому учреждению.
3. **User-Agent обязателен.** Без нормального UA часть запросов режется.
   Используй `User-Agent: gorzdrav-spb-bot`.
4. **Проверять `success`, а не HTTP-код.** Ошибка приходит как **HTTP 200** с
   `{"success": false, "errorCode": N, "message": "..."}`.

## База

```
BASE=https://gorzdrav.spb.ru/_api/api/v2
```

Все ответы завёрнуты в обёртку:

```json
{ "result": <полезная нагрузка>, "success": true, "errorCode": 0,
  "message": null, "stackTrace": null }
```

### Цепочка навигации (главный принцип)

```
район(district) → медучреждение(lpu) → специальность(speciality) → врач(doctor) → слот(appointment)
```

**Критично:** `id` специальности **уникален в пределах ЛПУ**, а не глобален.
Один и тот же «хирург» в разных поликлиниках имеет разные id
(`981` в ЛПУ 30, `2093` в ЛПУ 8, `92134172` в ЛПУ 1). Общий справочник — поле
`ferId`. Поэтому **id специальности нельзя переносить между ЛПУ** — всегда
получай его списком для конкретного ЛПУ.

`id` района — строка `"1".."18"` (0 и 19+ → пустой список). `id` ЛПУ — число.
`id` врача — строка.

## Рецепты

### Районы

```bash
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/shared/districts'
```

```
1 Адмиралтейский   2 Василеостровский  3 Выборгский    4 Калининский
5 Кировский        6 Колпинский        7 Красногвардейский  8 Красносельский
9 Кронштадтский    10 Курортный        11 Московский   12 Невский
13 Петроградский   14 Петродворцовый   15 Приморский   16 Пушкинский
17 Фрунзенский     18 Центральный
```

### Медучреждения

```bash
# все ЛПУ города (≈580 шт.) — сохрани в файл и фильтруй локально
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/shared/lpus' > lpus.json

# ЛПУ района
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/shared/district/10/lpus'

# конкретное ЛПУ
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/shared/lpu/30'
```

Как искать ЛПУ по названию/адресу (ответ большой — сохрани и фильтруй; если
Python есть, удобно так, иначе читай файл напрямую):

```bash
# название + адрес + id ЛПУ, у которого есть свободные слоты по нужной специальности
python3 -c "
import json,sys
d=json.load(open('lpus.json'))
for x in d['result']:
    if 'Невский пр' in (x.get('address') or ''):
        print(x['id'], x['lpuShortName'], '|', x['lpuType'], '|', x['address'])
"
```

Типы ЛПУ в поле `lpuType` (всего 582): `Поликлиника` 223, `Детская поликлиника` 114,
`Женская консультация` 56, `Стоматология` 48, `Наркология` 19, `Фтизиатрия` 18,
`Дерматология и венерология` 16, `Детская стоматология` 14, `Медицинский центр` 13,
`Детская психиатрия` 13, `Психиатрия` 21, `Больница` 6, `Врачебно-физкультурный
диспансер` 5, `Онкоцентр` 5, `Гериатрия` 4, `Федеральная МО` 2, `Хоспис` 1,
`Травматология` 1, `Детская больница` 1.

### Специальности ЛПУ

```bash
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/30/specialties'
```

```json
{ "id": "990", "ferId": "27", "name": "Врач общей практики (семейный врач)",
  "countFreeParticipant": 20, "countFreeTicket": 20,
  "lastDate": "2026-09-03T18:30:00", "nearestDate": "2026-09-02T08:00:00" }
```

`id` — локальный для ЛПУ, `ferId` — из общего справочника.

### Врачи

```bash
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/30/speciality/990/doctors'
```

```json
{ "id": "548", "name": "Иванов Иван Иванович (32 участок)",
  "freeParticipantCount": 20, "freeTicketCount": 20,
  "nearestDate": "2026-09-02T08:00:00", "lastDate": null,
  "ariaNumber": null, "comment": null }
```

`name` в примерах — **плейсхолдер**: в живой выдаче там реальные ФИО врачей.
Не сохраняй их в артефактах, логах и сниппетах.

### Свободные слоты

```bash
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/30/doctor/548/appointments'
```

```json
{ "id": "2026-09-02T08:00:00|548",
  "visitStart": "2026-09-02T08:00:00", "visitEnd": "2026-09-02T08:15:00",
  "address": null, "number": null, "room": "132" }
```

### Расписание врача (приёмные часы по дням)

```bash
curl -s -H 'User-Agent: gorzdrav-spb-bot' \
  'https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/30/doctor/548/timetable'
```

```json
{ "appointments": [ ... ], "denyCause": "Свободен", "recordableDay": true,
  "visitStart": "2026-09-02T08:05:00", "visitEnd": "2026-09-02T13:20:00",
  "notAvailableReasonCode": null, "notAvailableReasonText": null }
```

`recordableDay: true` + непустой `appointments` — в этот день есть куда записаться.

## Ссылка для записи человеку

Дай пользователю готовую ссылку на портал — сам он запишется только через сайт/ЕСИА:

```
https://gorzdrav.spb.ru/service-free-schedule#%5B%7B%22district%22:%22{district}%22%7D,%7B%22lpu%22:%22{lpu}%22%7D,%7B%22speciality%22:%22{speciality}%22%7D,%7B%22schedule%22:%22{doctor}%22%7D,%7B%22doctor%22:%22{doctor}%22%7D%5D
```

Шаблон с подстановкой (`schedule` и `doctor` = id врача):

```bash
d=7; l=30; s=990; doc=548   # ГП №120, Красногвардейский р-н
echo "https://gorzdrav.spb.ru/service-free-schedule#%5B%7B%22district%22:%22$d%22%7D,%7B%22lpu%22:%22$l%22%7D,%7B%22speciality%22:%22$s%22%7D,%7B%22schedule%22:%22$doc%22%7D,%7B%22doctor%22:%22$doc%22%7D%5D"
```

Обратная сторона: если пользователь прислал такую ссылку, распарсь её —
фрагмент после `#` это URL-закодированный JSON-массив из объектов-однопарников,
в нем `district`, `lpu`, `speciality`, `schedule`, `doctor`.

```bash
python3 -c "
import json,sys;from urllib.parse import unquote
u=sys.argv[1]; frag=unquote(u.split('#',1)[1])
d={}
[ d.update(x) for x in json.loads(frag) ]
print(d)
" "$URL"
```

## Подвохи (проверено на живом API)

- **`freeTicketCount` ≠ число записей в `appointments`.** У врача может быть
  `freeParticipantCount: 0` в списке, но `appointments` вернёт несколько слотов,
  и наоборот. Итоговый ответ всегда за `appointments`.
- **`nearestDate` врача — это не ближайший свободный приём.** В коде чужого
  бота это отмечено прямо: ближайшее время, когда врач на работе. За реальным
  ближайшим слотом — в `appointments` и бери `min(visitStart)`.
  Проверено: у врача `nearestDate: 2026-09-02T00:00:00`, а первый свободный
  слот — `2026-09-02 17:52`.
- **`countFreeParticipant` / `freeParticipantCount`** — свободные *места* для
  записи. **`countFreeTicket` / `freeTicketCount`** — свободные *номерки*. Разные счётчики.
- **`lastDate`** у врача/специальности часто `null` — не полагайся на него.
- В примерах вики встречаются пустые `{}` и опечатка `latitide` — читай поля
  через `get()`, координаты с обоими ключами.
- Неверный `specialityId` → `errorCode: 1` «Внутренняя ошибка сервиса», а не 404.
- `id` врача в `appointments` закодирован в `id` слота: `"<visitStart>|<doctorId>"`.

## Ошибки

| errorCode | смысл |
|---|---|
| 0 | успех |
| 1 | внутренняя ошибка сервиса (в т.ч. неверный `specialityId`) |
| 37 | нет специальностей для записи |
| 38 | нет врачей выбранной специальности |
| 39 | нет свободных талонов (`appointments` пуст) |
| 49 | медорганизация не найдена |
| 602 | медорганизация не ответила |
| 603 | истекло время ожидания ответа медорганизации |
| 610 | не удалось получить данные о медорганизации (несуществующий `lpuId`) |
| 616 | ошибка МИС медорганизации |
| 645 | не найдено расписание медицинского ресурса |
| 660 | «что-то пошло не так, попробуйте позже» |

`37/38/39` — **штатная ситуация «нет талонов»**, а не сбой: сообщай пользователю
спокойно, «сейчас свободных нет, попробуй позже», а не «ошибка API».
`602/603/610/616` — временный сбой на стороне конкретной поликлиники: повтори
позже, не долби.

## Windows

`curl.exe` есть из коробки в Windows 10/11, **но в PowerShell 5.1 `curl` — это
алиас на `Invoke-WebRequest`**. В PowerShell всегда пиши `curl.exe`. Кавычки:
в PowerShell одинарные кавычки вокруг URL работают, в `cmd.exe` — двойные.

**Python и jq не нужны.** Скрипты ниже — только для удобства, когда JSON
большой (например `shared/lpus`, ~600 КБ). Достаточно сохранить ответ в файл
через `curl -o out.json` и прочитать его: JSON разбираешь сам. Если Python/`jq`
нет — просто читай ответ напрямую, без постобработки.

## Детали

Полная справка по эндпоинтам с живыми образцами ответов: [reference/api.md](reference/api.md)

## Источники

- API: `https://gorzdrav.spb.ru/_api/api/v2/...` (проверено живьём)
- Документация эндпоинтов: github.com/egorantonov/gorzdrav wiki «SPB-Gorzdrav-API-Documentation»
- Референс-реализация клиента (Telegram-бот мониторинга): github.com/cucumberian/gorzdrav_spb_checkbot
