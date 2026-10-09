# UO.JournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает поле hue строки по текущему индексу, не меняя выбранную запись.

## Точный синтаксис

```text
UO.JournalColor(index:Integer) -> String
```

## Параметры

- `index` — Обязательный Integer — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

## Возвращает

String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

## Поведение

- Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.
- Семейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Миллисекундная метка — адаптация к Now() этого runtime.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. JournalColor

Читает поле hue строки по текущему индексу, не меняя выбранную запись.

Зарегистрированные формы:
```text
UO.JournalColor(index:Integer) -> String
```

Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.

Проверенный фрагмент C#:
```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `JournalColor`.

#### 2. JournalColor

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Семейство Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Миллисекундная метка — адаптация к Now() этого runtime.

Проверенный фрагмент C#:
```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `JournalColor`.

String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.


## Примеры

### Поле новой записи

```vb
# Поле новой записи
#
# Читает поле hue строки по текущему индексу, не меняя выбранную запись.
#
# String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

SUB Main()
    # 0 — индекс новой строки. Проверяется наличие буфера.
    # String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — индекс новой строки. Проверяется наличие буфера.
- String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

### Поле предыдущей записи

```vb
# Поле предыдущей записи
#
# Читает поле hue строки по текущему индексу, не меняя выбранную запись.
#
# String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

SUB Main()
    # 1 — предыдущая строка, не serial=1.
    # Выбранная поиском запись GetFoundedText/Line* не изменяется.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalColor(1)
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
# Читает поле hue строки по текущему индексу, не меняя выбранную запись.
#
# String — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

SUB Main()
    # value копирует поле на момент вызова. Ожидание не обновляет переменную.
    # Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая
    # запись.

    VAR value = UO.JournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- value копирует поле на момент вызова. Ожидание не обновляет переменную.
- Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая запись.

---

[ru](API-UO-JournalColor) · [en](API-UO-JournalColor-en) · [uk](API-UO-JournalColor-uk) · [de](API-UO-JournalColor-de) · [fr](API-UO-JournalColor-fr) · [it](API-UO-JournalColor-it) · [es](API-UO-JournalColor-es) · [zh-tw](API-UO-JournalColor-zh-tw) · [ja](API-UO-JournalColor-ja) · [ko](API-UO-JournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
