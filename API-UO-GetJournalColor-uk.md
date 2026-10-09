# UO.GetJournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.

## Точний синтаксис

```text
UO.GetJournalColor(index:Integer) -> String
```

## Параметри

- `index` — Обов'язковий Integer — поточний індекс: 0 означає новий рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

## Повертає

String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

## Поведінка

- Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.
- Сімейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Мілісекундна мітка – адаптація до Now() цього runtime.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. JournalColor

Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис. У цій стадії викликаються `JournalColor`. Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними. Сімейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Мілісекундна мітка – адаптація до Now() цього runtime.

```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `JournalColor`.

#### 2. JournalColor

Метод `JournalColor` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `JournalColor`.

Підсумок зовнішньої команди: String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.


## Приклади

### Поле нового запису

```vb
# Поле нового запису
#
# Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

SUB Main()
    # 0 - індекс нового рядка. Перевіряється наявність буфера.
    # String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

    # 0 - індекс нового рядка. Перевіряється наявність буфера.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - індекс нового рядка. Перевіряється наявність буфера.
- String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

### Поле попереднього запису

```vb
# Поле попереднього запису
#
# Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

SUB Main()
    # 1 – попередній рядок, не serial=1.
    # Вибраний пошуком запис GetFoundedText/Line* не змінюється.

    # 1 – попередній рядок, не serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalColor(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1 – попередній рядок, не serial=1.
- Вибраний пошуком запис GetFoundedText/Line* не змінюється.

### Зберегти значення перед наступною дією

```vb
# Зберегти значення перед наступною дією
#
# Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

SUB Main()
    # value копіює поле на момент дзвінка. Очікування не оновлює змінну.
    # Щоб знову прочитати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

    # value копіює поле на момент дзвінка. Очікування не оновлює змінну.
    VAR value = UO.GetJournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- value копіює поле на момент дзвінка. Очікування не оновлює змінну.
- Щоб знову прочитати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

---

[ru](API-UO-GetJournalColor) · [en](API-UO-GetJournalColor-en) · [uk](API-UO-GetJournalColor-uk) · [de](API-UO-GetJournalColor-de) · [fr](API-UO-GetJournalColor-fr) · [it](API-UO-GetJournalColor-it) · [es](API-UO-GetJournalColor-es) · [zh-tw](API-UO-GetJournalColor-zh-tw) · [ja](API-UO-GetJournalColor-ja) · [ko](API-UO-GetJournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
