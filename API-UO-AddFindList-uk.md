# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає правило type/hue у іменований набір для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.

## Точний синтаксис

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Параметри

- `list` — Ім'я набору правил, наприклад, "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не контейнер serial і не масив знайдених предметів.
- `type` — Graphic/type предмета чи body mobile, а чи не його serial. Зазвичай Integer 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type під час пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `color` — Hue предмет/тіло, не RGB. Integer 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку.

## Повертає

Unit: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на TRUE/1. Стан визначення можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

## Поведінка

- Визначення перебувають у стані цього скриптового runtime. Самостійний інший runtime має власний набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал 0x0EED зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- Аргументи зберігаються одночасно; перевірка числового type/hue виконується за FindList. AddFindList не шукає, не переносить предмети і не додає serial до Ignore.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. RegisterLegacyManualAliases

Реєструє ім'я та допустиму кількість аргументів.

Усі форми цієї команди повертають Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

У галузі addfindlist з'єднує передані поля через | і додає запис до кінця списку.

Працює з групою AddFindList у state.LegacyLists поточного runtime; не надсилає ігрові пакети.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Приклади нижче свідчать про реальне використання визначень. Внутрішні імена C# не викликаються із BASIC.


## Приклади

### Підготувати власний набір видобутку та отримати результати

```vb
SUB BuildLoot()
    # Очищення лише нашого набору запобігає дублікатам при повторному виклику.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: завантажені об'єкти світу; 2: радіус, -1: будь-яка notoriety.
    # FALSE: спочатку золото, потім другий type; maxZ=5; Ignore діє.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0EED – золото, 0x0F7A – другий graphic набору. За інших даних сервера замініть graphics. Повна процедура BuildLoot наведена вище.
- FindCount(item) читає кількість одиниць конкретного стека; GetFoundItems містить distinct serial. Жодного перенесення цей приклад не виконує.

### Шукати тільки предмет потрібного забарвлення в рюкзаку

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Замініть type та hue на значення своєї речі.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0044 фільтрує hue; це не serial. backpack шукає прямий вміст рюкзака. AddObject зберігає вибраний об'єкт під ім'ям цього runtime.

### Типи тіл та кілька значень notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: відстань важливіша за черговість двох body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- У кожному записі відсутній color означає будь-який hue. Рядок "5|6" дозволяє два коди notoriety; цей фільтр виключає звичайні Item. Пошук не атакує та не запускає Follow.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
