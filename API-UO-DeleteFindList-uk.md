# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі визначення, які відповідають зазначеним префіксам list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.

## Точний синтаксис

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Параметри

- `list` — Ім'я набору правил, наприклад, "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не контейнер serial і не масив знайдених предметів.
- `type` — Graphic/type предмета чи body mobile, а чи не його serial. Зазвичай Integer 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type під час пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками. Для видалення порівнюється текст поля; пропуск видаляє всі записи імені.
- `color` — Hue предмет/тіло, не RGB. Integer 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку. Для видалення це буквальне поле не wildcard: -1 видаляє тільки записи з явно збереженим -1. Пропуск color видаляє всі записи list/type незалежно від hue.

## Повертає

Unit: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на TRUE/1. Стан визначення можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

## Поведінка

- Визначення перебувають у стані цього скриптового runtime. Самостійний інший runtime має власний набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал 0x0EED зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- DeleteFindList(list,type,-1) не видаляє двопараметричний запис AddFindList(list,type): вона не має третього поля. Дублікати, що збіглися, видаляються всі; неіснуючий збіг нічого не змінює.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteLegacyManualAlias

У галузі deletefindlist викликає RemoveAll для групи AddFindList.

Не торкається результатів останнього пошуку.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Розбиває збережений запис з | і порівнює стільки перших полів, скільки передано аргументів.

Порівняння рядків без урахування регістру; числові уявлення не нормалізуються.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Видаляються правила, а чи не знайдені об'єкти; для переміщення предметів потрібен окремий дзвінок.


## Приклади

### Виключити всі забарвлення одного типу

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # У loot залишається 0x0F7A; пошук на ім'я все ще допустимо.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Два аргументи видаляють обидві записи золота: будь-який hue, і hue 0x0044.

### Прибрати лише один hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Видаляємо лише правило hue 0x0044, залишаємо правило hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Три аргументи: colors, золото graphic, конкретний hue. Залишається лише hue 0. В інших наборах такий graphic не видаляється.

### Видалити набір повністю та створити заміну

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # Більше не викликаємо FindList("old"): це вже невідоме ім'я.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Один аргумент видаляє всі записи old. Якщо правила задаються рядком "0x0190", видаляйте таким же рядком або видаліть набір на ім'я.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
