# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить найближчого завантаженого mobile з одним із заданих graphic тіла. Застосовується для пошуку певного виду істоти. Предмети в скрині чи землі ця команда не шукає: їм потрібні FindType/FindList.

## Точний синтаксис

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Параметри

- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `type` — Graphic тіла mobile, не serial і не graphic предмета. Число 0..65534 або hex-рядок, наприклад 0x003B. Декілька значень об'єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна змішати плоский масив та окремі аргументи. Порядок значень пріоритет не задає. Нечислові токени виключаються; повністю хибна маска не знаходить нічого. Вкладені масиви є числами і ігноруються як помилкові елементи; багатовимірні маски не підтримуються.
- `type2` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type3` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type4` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type5` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type6` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type7` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type8` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type9` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type10` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type11` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type12` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type13` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type14` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type15` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type16` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type17` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type18` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type19` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type20` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type21` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type22` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type23` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type24` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type25` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type26` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type27` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type28` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type29` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type30` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `type31` — Додаткова необов'язкова маска type; ті ж форми, що у type. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.

## Повертає

Integer — serial обраного mobile або 0, якщо потрібного немає. Це ID, а не graphic/type, кількість знайдених об'єктів або TRUE/FALSE: використовуйте IF found <> 0 THEN, не found = TRUE. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

## Поведінка

- Пошук читає лише mobiles, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не запитує віддалені об'єкти у сервера.
- Відстань — геометрична max(abs(dx), abs(dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles із aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Не змінює FindItem, FindCount або GetFoundItems. Ці поля можуть містити результати попередньої команди: використовуйте безпосередньо повернутий ID.
- Від 2 до 32 аргументів: distance і 31 маски type. Плоский масив дозволяє передати більше значень. Кожне наступне значення після type ще body/type, не hue або notoriety.
- У цій команді немає фільтра Z, notoriety, раси гравця або класу одягу. Self НЕ виключається: якщо власний graphic входить у маску і self не в Ignore, можна отримати свій serial на відстані 0.
- Вибирає найближчого; однакова відстань дозволяється меншим serial. -1/any/0xFFFF/порожня маска без конкретних типів дають 0: команда вимагає хоча б один явний type. Поряд із конкретними type wildcard ігнорується.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. RegisterCompactSearchApi

Реєструє точну кількість аргументів та імена параметрів.

Параметри не перетворюються на параметри іншої команди зі схожою назвою.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Готує маску та обмеження запиту.

Повертає перший відповідний serial або Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Перетворює скаляри та елементи плоскої маски у безліч цілих чисел.

Повністю хибна маска отримує маркер відсутності збігів; вкладений масив не перетворюється на 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Розгортає окремі плоскі маски на один масив значень.

Не будує пари body/hue; кількість аргументів обмежена реєстрацією.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Повертає serial завантажених віддалених mobiles, включаючи self.

FindAnyType перевіряє Ignore, радіус та graphic, потім сортує по відстані та serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

Приклади показують готові процедури та повні функції користувача; внутрішні C#-методи окремо із BASIC не викликаються.


## Приклади

### Зберегти найближчу істоту потрібного вигляду

```vb
SUB Main()
    # Замініть 0x003B на graphic тіла створення свого сервера.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x003B - body, не ID. Повернення creature - ID конкретного знайденого mobile. Команда не перевіряє Z, здоров'я чи агресивність.

### Масив видів та додатковий вигляд

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Захист від власного ID, якщо маску потім змінять.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- bodies та окремий 0x000C об'єднані. Якщо знайдено self, цей приклад просто пропустить дію; він шукає наступного кандидата. Для виключення self у запиті використовуйте відповідний фільтр GetMobiles.

### Повернути відстань до найближчого виду

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 тут вигаданий помічником, а не є поверненням FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Пояснення параметрів і виконання:**

- body - graphic, radius - межа пошуку X/Y. Помічник повертає відстань або код -1; сама UO.FindAnyType повертає serial чи 0.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
