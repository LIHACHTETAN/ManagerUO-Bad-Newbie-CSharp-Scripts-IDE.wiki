# Journal

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Поиск и ожидание сообщений, индексы строк, время, цвет и serial автора. Отделяйте старые строки журнала от сообщения, которое ожидаете после действия.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Journal | [UO.Journal](API-UO-Journal) |
| InJournal | [UO.InJournal](API-UO-InJournal) |
| InJournalBetweenTimes | [UO.InJournalBetweenTimes](API-UO-InJournalBetweenTimes) |
| WaitJournalLine | [UO.WaitJournalLine](API-UO-WaitJournalLine) |
| System Journal | [UO.AddToSystemJournal](API-UO-AddToSystemJournal) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx) · [UO.ClearSystemJournal](API-UO-ClearSystemJournal) · [UO.WaitJournalLineSystem](API-UO-WaitJournalLineSystem) |
| Journal Ignore | [UO.AddJournalIgnore](API-UO-AddJournalIgnore) · [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore) |
| Journal Color | [UO.JournalColor](API-UO-JournalColor) · [UO.GetJournalColor](API-UO-GetJournalColor) |
| Journal Serial | [UO.JournalSerial](API-UO-JournalSerial) · [UO.GetJournalSerial](API-UO-GetJournalSerial) |
| Journal Timer | [UO.JournalTimer](API-UO-JournalTimer) |
| Found Text | [UO.GetFoundedText](API-UO-GetFoundedText) · [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor) · [UO.GetFoundedTextID](API-UO-GetFoundedTextID) · [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex) · [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial) · [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer) |


<a id="все-команды-темы"></a>
## Все команды темы


### Journal


[UO.Journal](API-UO-Journal) · [UO.GetJournal](API-UO-GetJournal) · [UO.InJournal](API-UO-InJournal) · [UO.InJournalBetweenTimes](API-UO-InJournalBetweenTimes) · [UO.LowJournal](API-UO-LowJournal) · [UO.HighJournal](API-UO-HighJournal) · [UO.ClearJournal](API-UO-ClearJournal) · [UO.DeleteJournal](API-UO-DeleteJournal) · [UO.ChangeJournalLength](API-UO-ChangeJournalLength) · [UO.SetJournalLine](API-UO-SetJournalLine) · [UO.AddToJournal](API-UO-AddToJournal) · [UO.LastJournalMessage](API-UO-LastJournalMessage) · [UO.LastMessage](API-UO-LastMessage)


### Waiting


[UO.WaitJournalLine](API-UO-WaitJournalLine) · [UO.WaitJournalLineSystem](API-UO-WaitJournalLineSystem) · [UO.WaitingForJournalText](API-UO-WaitingForJournalText)


### System Journal


[UO.AddToSystemJournal](API-UO-AddToSystemJournal) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx) · [UO.ClearSystemJournal](API-UO-ClearSystemJournal)


### Journal Ignore


[UO.AddJournalIgnore](API-UO-AddJournalIgnore) · [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore)


### Line Information


[UO.JournalColor](API-UO-JournalColor) · [UO.GetJournalColor](API-UO-GetJournalColor) · [UO.JournalSerial](API-UO-JournalSerial) · [UO.GetJournalSerial](API-UO-GetJournalSerial) · [UO.JournalTimer](API-UO-JournalTimer) · [UO.LineCount](API-UO-LineCount) · [UO.LineID](API-UO-LineID) · [UO.LineIndex](API-UO-LineIndex) · [UO.LineMsgType](API-UO-LineMsgType) · [UO.LineName](API-UO-LineName) · [UO.LineTextColor](API-UO-LineTextColor) · [UO.LineTextFont](API-UO-LineTextFont) · [UO.LineTime](API-UO-LineTime) · [UO.LineType](API-UO-LineType)


### Found Text


[UO.FoundedParamId](API-UO-FoundedParamId) · [UO.GetFoundedText](API-UO-GetFoundedText) · [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor) · [UO.GetFoundedTextID](API-UO-GetFoundedTextID) · [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex) · [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial) · [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.InJournal

[Полная карточка: параметры, возврат и разбор](API-UO-InJournal)

```vb
SUB Main()
    # pattern=You see — подстрока, регистр важен. found=0 означает отсутствие.
    # Текст копируется из найденной записи; приход нового сообщения не заменяет его.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

### UO.WaitJournalLine

[Полная карточка: параметры, возврат и разбор](API-UO-WaitJournalLine)

```vb
SUB Main()
    # started — граница до ожидания. 3000 — максимум ожидания в миллисекундах. Шаблон содержит два
    # исхода.
    # FALSE — текст не найден за этот срок; сервер мог использовать другую формулировку.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```
