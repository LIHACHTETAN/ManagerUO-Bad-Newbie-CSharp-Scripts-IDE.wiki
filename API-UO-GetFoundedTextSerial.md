# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает serial автора выбранной записи журнала.

## Точный синтаксис

```text
UO.GetFoundedTextSerial() -> String
```

## Параметры

Параметров нет.

## Возвращает

String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetFoundedTextSerial

Возвращает serial автора выбранной записи журнала. Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор. Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска. Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetFoundedTextSerial`.

Итог внешней команды: String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.


## Примеры

### Читать поле после поиска

```vb
# Читать поле после поиска
#
# Возвращает serial автора выбранной записи журнала.
#
# String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type
# предмета и не индекс журнала.

SUB Main()
    # notice — пример искомого текста. Getter вызывается без параметров только после успешного
    # поиска.
    # String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type
    # предмета и не индекс журнала.

    # notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

### Прочитать поле конкретной строки

```vb
# Прочитать поле конкретной строки
#
# Возвращает serial автора выбранной записи журнала.
#
# String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type
# предмета и не индекс журнала.

SUB Main()
    # Journal(0) выбирает новую запись. index и value читаются до Print.
    # Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

    # Journal(0) выбирает новую запись. index и value читаются до Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Возвращает serial автора выбранной записи журнала.
#
# String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type
# предмета и не индекс журнала.

SUB Main()
    # Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию
    # нужного поля.
    # Сохранённая VAR не меняется при новом поиске, очистке или поступлении сообщений.

    # Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая VAR не меняется при новом поиске, очистке или поступлении сообщений.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
