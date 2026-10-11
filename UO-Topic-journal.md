[Українська](UO-Topic-journal) · [Русский](RU-UO-Topic-journal) · [English](EN-UO-Topic-journal) · [Deutsch](DE-UO-Topic-journal) · [Français](FR-UO-Topic-journal) · [Italiano](IT-UO-Topic-journal) · [Español](ES-UO-Topic-journal) · [繁體中文](ZH-TW-UO-Topic-journal) · [日本語](JA-UO-Topic-journal) · [한국어](KO-UO-Topic-journal)

# Journal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Пошук та очікування повідомлень, індекси рядків, час, колір та serial автора. Відокремлюйте старі рядки журналу від повідомлення, яке очікуєте після дії.

## Розділи

| Тема | Команди та пояснення |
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
## Усі команди теми

### Journal

[UO.Journal](API-UO-Journal) · [UO.GetJournal](API-UO-GetJournal) · [UO.InJournal](API-UO-InJournal) · [UO.InJournalBetweenTimes](API-UO-InJournalBetweenTimes) · [UO.LowJournal](API-UO-LowJournal) · [UO.HighJournal](API-UO-HighJournal) · [UO.ClearJournal](API-UO-ClearJournal) · [UO.DeleteJournal](API-UO-DeleteJournal) · [UO.ChangeJournalLength](API-UO-ChangeJournalLength) · [UO.SetJournalLine](API-UO-SetJournalLine) · [UO.AddToJournal](API-UO-AddToJournal) · [UO.LastJournalMessage](API-UO-LastJournalMessage) · [UO.LastMessage](API-UO-LastMessage)

### Waiting

[UO.WaitJournalLine](API-UO-WaitJournalLine) · [UO.WaitJournalLineSystem](API-UO-WaitJournalLineSystem) · [UO.WaitingForJournalText](API-UO-WaitingForJournalText)

### Система Journal

[UO.AddToSystemJournal](API-UO-AddToSystemJournal) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx) · [UO.ClearSystemJournal](API-UO-ClearSystemJournal)

### Journal Ignore

[UO.AddJournalIgnore](API-UO-AddJournalIgnore) · [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore)

### Інформація про лінію

[UO.JournalColor](API-UO-JournalColor) · [UO.GetJournalColor](API-UO-GetJournalColor) · [UO.JournalSerial](API-UO-JournalSerial) · [UO.GetJournalSerial](API-UO-GetJournalSerial) · [UO.JournalTimer](API-UO-JournalTimer) · [UO.LineCount](API-UO-LineCount) · [UO.LineID](API-UO-LineID) · [UO.LineIndex](API-UO-LineIndex) · [UO.LineMsgType](API-UO-LineMsgType) · [UO.LineName](API-UO-LineName) · [UO.LineTextColor](API-UO-LineTextColor) · [UO.LineTextFont](API-UO-LineTextFont) · [UO.LineTime](API-UO-LineTime) · [UO.LineType](API-UO-LineType)

### Знайдений текст

[UO.FoundedParamId](API-UO-FoundedParamId) · [UO.GetFoundedText](API-UO-GetFoundedText) · [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor) · [UO.GetFoundedTextID](API-UO-GetFoundedTextID) · [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex) · [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial) · [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.InJournal

[Параметри, результат та всі сценарії](API-UO-InJournal)

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitJournalLine

[Параметри, результат та всі сценарії](API-UO-WaitJournalLine)

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
