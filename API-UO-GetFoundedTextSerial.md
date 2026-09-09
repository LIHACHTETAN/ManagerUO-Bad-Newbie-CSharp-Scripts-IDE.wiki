# UO.GetFoundedTextSerial

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Сообщения клиента](Runtime-API-23-Client-Messages)

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->

Возвращает serial автора выбранной записи журнала.

## Точный синтаксис

```text
UO.GetFoundedTextSerial() -> String
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

## Параметры

Параметров нет.

## Возвращает

String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

## Примеры

### Пример 1. Читать поле после поиска

```vb
SUB Main()
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- String — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

### Пример 2. Прочитать поле конкретной строки

```vb
SUB Main()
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

### Пример 3. Сохранить поле перед следующим поиском

```vb
SUB Main()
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
