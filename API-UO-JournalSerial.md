# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает поле serial строки по текущему индексу, не меняя выбранную запись.

## Точный синтаксис

```text
UO.JournalSerial(index:Integer) -> String
```

## Параметры

- `index` — Обязательный Integer — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

## Возвращает

String — serial автора как 0x00001234; при неверном индексе 0x00000000.

## Поведение

- Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.
- Семейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Миллисекундная метка — адаптация к Now() этого runtime.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. JournalSerial

Читает поле serial строки по текущему индексу, не меняя выбранную запись.

Зарегистрированные формы:
```text
UO.JournalSerial(index:Integer) -> String
```

Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.

Проверенный фрагмент C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `JournalSerial`.

#### 2. JournalSerial

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Семейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Миллисекундная метка — адаптация к Now() этого runtime.

Проверенный фрагмент C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `JournalSerial`.

String — serial автора как 0x00001234; при неверном индексе 0x00000000.


## Примеры

### Поле новой записи

```vb
# Поле новой записи
#
# Читает поле serial строки по текущему индексу, не меняя выбранную запись.
#
# String — serial автора как 0x00001234; при неверном индексе 0x00000000.

SUB Main()
    # 0 — индекс новой строки. Проверяется наличие буфера.
    # String — serial автора как 0x00001234; при неверном индексе 0x00000000.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — индекс новой строки. Проверяется наличие буфера.
- String — serial автора как 0x00001234; при неверном индексе 0x00000000.

### Поле предыдущей записи

```vb
# Поле предыдущей записи
#
# Читает поле serial строки по текущему индексу, не меняя выбранную запись.
#
# String — serial автора как 0x00001234; при неверном индексе 0x00000000.

SUB Main()
    # 1 — предыдущая строка, не serial=1.
    # Выбранная поиском запись GetFoundedText/Line* не изменяется.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 1 — предыдущая строка, не serial=1.
- Выбранная поиском запись GetFoundedText/Line* не изменяется.

### Сохранить значение перед следующим действием

```vb
# Сохранить значение перед следующим действием
#
# Читает поле serial строки по текущему индексу, не меняя выбранную запись.
#
# String — serial автора как 0x00001234; при неверном индексе 0x00000000.

SUB Main()
    # value копирует поле на момент вызова. Ожидание не обновляет переменную.
    # Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая
    # запись.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- value копирует поле на момент вызова. Ожидание не обновляет переменную.
- Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая запись.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
