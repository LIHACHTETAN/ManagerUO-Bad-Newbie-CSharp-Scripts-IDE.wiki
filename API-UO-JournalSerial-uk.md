# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.

## Точний синтаксис

```text
UO.JournalSerial(index:Integer) -> String
```

## Параметри

- `index` — Обов'язковий Integer — поточний індекс: 0 означає новий рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

## Повертає

String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

## Поведінка

- Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.
- Сімейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Мілісекундна мітка – адаптація до Now() цього runtime.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. JournalSerial

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.

Зареєстровані форми:
```text
UO.JournalSerial(index:Integer) -> String
```

Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.

Перевірений фрагмент C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `JournalSerial`.

#### 2. JournalSerial

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Сімейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Мілісекундна мітка – адаптація до Now() цього runtime.

Перевірений фрагмент C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `JournalSerial`.

String - serial автора як 0x00001234; при неправильному індексі 0x00000000.


## Приклади

### Поле нового запису

```vb
# Поле нового запису
#
# Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

SUB Main()
    # 0 - індекс нового рядка. Перевіряється наявність буфера.
    # String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - індекс нового рядка. Перевіряється наявність буфера.
- String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

### Поле попереднього запису

```vb
# Поле попереднього запису
#
# Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

SUB Main()
    # 1 – попередній рядок, не serial=1.
    # Вибраний пошуком запис GetFoundedText/Line* не змінюється.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
# Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
#
# String - serial автора як 0x00001234; при неправильному індексі 0x00000000.

SUB Main()
    # value копіює поле на момент дзвінка. Очікування не оновлює змінну.
    # Щоб знову прочитати поточний рядок 0, викличте команду ще раз; це вже може бути інша
    # запис.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- value копіює поле на момент дзвінка. Очікування не оновлює змінну.
- Щоб знову прочитати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
