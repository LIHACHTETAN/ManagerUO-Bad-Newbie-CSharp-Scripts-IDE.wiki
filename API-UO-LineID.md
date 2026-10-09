# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает числовой serial автора выбранной записи журнала.

## Точный синтаксис

```text
UO.LineID() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не graphic/type.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Возвращает числовой serial автора выбранной записи журнала.

Зарегистрированные формы:
```text
UO.LineID() -> Any
```

Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.

Проверенный фрагмент C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не graphic/type.


## Примеры

### Читать поле после поиска

```vb
# Читать поле после поиска
#
# Возвращает числовой serial автора выбранной записи журнала.
#
# Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число
# из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не
# graphic/type.

SUB Main()
    # notice — пример искомого текста. Getter вызывается без параметров только после успешного
    # поиска.
    # Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число
    # из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не graphic/type.

### Прочитать поле конкретной строки

```vb
# Прочитать поле конкретной строки
#
# Возвращает числовой serial автора выбранной записи журнала.
#
# Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число
# из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не
# graphic/type.

SUB Main()
    # Journal(0) выбирает новую запись. index и value читаются до Print.
    # Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

### Сохранить поле перед следующим поиском

```vb
# Сохранить поле перед следующим поиском
#
# Возвращает числовой serial автора выбранной записи журнала.
#
# Integer — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число
# из-за signed Integer; GetFoundedTextSerial сохраняет полное hex-представление. Это не
# graphic/type.

SUB Main()
    # Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию
    # нужного поля.
    # Сохранённая VAR не меняется при новом поиске, очистке или поступлении сообщений.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая VAR не меняется при новом поиске, очистке или поступлении сообщений.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
