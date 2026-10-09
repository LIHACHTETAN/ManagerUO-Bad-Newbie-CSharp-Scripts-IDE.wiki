# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает текст самой новой записи локального журнала.

## Точный синтаксис

```text
UO.LastMessage() -> String
```

## Параметры

Параметров нет.

## Возвращает

String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой текст.

## Поведение

- Этот getter читает новую запись, но сохраняет прежний выбор GetFoundedText/Line*. Для выбора последней записи используйте LastJournalMessage или Journal(0).
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. LastMessage

Читает текст самой новой записи локального журнала.

Зарегистрированные формы:
```text
UO.LastMessage() -> String
```

Этот getter читает новую запись, но сохраняет прежний выбор GetFoundedText/Line*. Для выбора последней записи используйте LastJournalMessage или Journal(0).

Проверенный фрагмент C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LastMessage`.

#### 2. LastMessage

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

Проверенный фрагмент C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `LastMessage`.

String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой текст.


## Примеры

### Прочитать и сохранить текст

```vb
# Прочитать и сохранить текст
#
# Читает текст самой новой записи локального журнала.
#
# String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой
# текст.

SUB Main()
    # Аргументов нет; text копирует текущую последнюю строку.
    # Печать после чтения может сама стать последним сообщением.

    VAR text = UO.LastMessage()
    UO.Print(text)
END SUB
```

**Разбор параметров и выполнения:**

- Аргументов нет; text копирует текущую последнюю строку.
- Печать после чтения может сама стать последним сообщением.

### Проверить подстроку

```vb
# Проверить подстроку
#
# Читает текст самой новой записи локального журнала.
#
# String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой
# текст.

SUB Main()
    # InStr возвращает позицию от 1 либо 0. Проверяется только одна последняя строка.
    # Для поиска по всему журналу используйте InJournal.

    VAR text = UO.LastMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- InStr возвращает позицию от 1 либо 0. Проверяется только одна последняя строка.
- Для поиска по всему журналу используйте InJournal.

### Сравнить с результатом поиска

```vb
# Сравнить с результатом поиска
#
# Читает текст самой новой записи локального журнала.
#
# String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой
# текст.

SUB Main()
    # matched сохраняется до чтения latest, поэтому не меняется при новом выборе.
    # Последнее сообщение может отличаться от найденного; found > 0 означает успешный поиск.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Разбор параметров и выполнения:**

- matched сохраняется до чтения latest, поэтому не меняется при новом выборе.
- Последнее сообщение может отличаться от найденного; found > 0 означает успешный поиск.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
