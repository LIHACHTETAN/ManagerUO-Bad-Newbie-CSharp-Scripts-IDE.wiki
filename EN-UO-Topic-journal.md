[Українська](UO-Topic-journal) · [Русский](RU-UO-Topic-journal) · [English](EN-UO-Topic-journal) · [Deutsch](DE-UO-Topic-journal) · [Français](FR-UO-Topic-journal) · [Italiano](IT-UO-Topic-journal) · [Español](ES-UO-Topic-journal) · [繁體中文](ZH-TW-UO-Topic-journal) · [日本語](JA-UO-Topic-journal) · [한국어](KO-UO-Topic-journal)

# Journal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Search and wait for messages, line indexes, time, color and serial of the author. Separate old log lines from the message you expect after the action.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Journal | [UO.Journal](EN-API-UO-Journal) |
| InJournal | [UO.InJournal](EN-API-UO-InJournal) |
| InJournalBetweenTimes | [UO.InJournalBetweenTimes](EN-API-UO-InJournalBetweenTimes) |
| WaitJournalLine | [UO.WaitJournalLine](EN-API-UO-WaitJournalLine) |
| System Journal | [UO.AddToSystemJournal](EN-API-UO-AddToSystemJournal) · [UO.AddToSystemJournalEx](EN-API-UO-AddToSystemJournalEx) · [UO.ClearSystemJournal](EN-API-UO-ClearSystemJournal) · [UO.WaitJournalLineSystem](EN-API-UO-WaitJournalLineSystem) |
| Journal Ignore | [UO.AddJournalIgnore](EN-API-UO-AddJournalIgnore) · [UO.ClearJournalIgnore](EN-API-UO-ClearJournalIgnore) |
| Journal Color | [UO.JournalColor](EN-API-UO-JournalColor) · [UO.GetJournalColor](EN-API-UO-GetJournalColor) |
| Journal Serial | [UO.JournalSerial](EN-API-UO-JournalSerial) · [UO.GetJournalSerial](EN-API-UO-GetJournalSerial) |
| Journal Timer | [UO.JournalTimer](EN-API-UO-JournalTimer) |
| Found Text | [UO.GetFoundedText](EN-API-UO-GetFoundedText) · [UO.GetFoundedTextColor](EN-API-UO-GetFoundedTextColor) · [UO.GetFoundedTextID](EN-API-UO-GetFoundedTextID) · [UO.GetFoundedTextIndex](EN-API-UO-GetFoundedTextIndex) · [UO.GetFoundedTextSerial](EN-API-UO-GetFoundedTextSerial) · [UO.GetFoundedTextTimer](EN-API-UO-GetFoundedTextTimer) |

<a id="все-команды-темы"></a>
## All theme commands

### Journal

[UO.Journal](EN-API-UO-Journal) · [UO.GetJournal](EN-API-UO-GetJournal) · [UO.InJournal](EN-API-UO-InJournal) · [UO.InJournalBetweenTimes](EN-API-UO-InJournalBetweenTimes) · [UO.LowJournal](EN-API-UO-LowJournal) · [UO.HighJournal](EN-API-UO-HighJournal) · [UO.ClearJournal](EN-API-UO-ClearJournal) · [UO.DeleteJournal](EN-API-UO-DeleteJournal) · [UO.ChangeJournalLength](EN-API-UO-ChangeJournalLength) · [UO.SetJournalLine](EN-API-UO-SetJournalLine) · [UO.AddToJournal](EN-API-UO-AddToJournal) · [UO.LastJournalMessage](EN-API-UO-LastJournalMessage) · [UO.LastMessage](EN-API-UO-LastMessage)

### Waiting

[UO.WaitJournalLine](EN-API-UO-WaitJournalLine) · [UO.WaitJournalLineSystem](EN-API-UO-WaitJournalLineSystem) · [UO.WaitingForJournalText](EN-API-UO-WaitingForJournalText)

### System Journal

[UO.AddToSystemJournal](EN-API-UO-AddToSystemJournal) · [UO.AddToSystemJournalEx](EN-API-UO-AddToSystemJournalEx) · [UO.ClearSystemJournal](EN-API-UO-ClearSystemJournal)

### Journal Ignore

[UO.AddJournalIgnore](EN-API-UO-AddJournalIgnore) · [UO.ClearJournalIgnore](EN-API-UO-ClearJournalIgnore)

### Line Information

[UO.JournalColor](EN-API-UO-JournalColor) · [UO.GetJournalColor](EN-API-UO-GetJournalColor) · [UO.JournalSerial](EN-API-UO-JournalSerial) · [UO.GetJournalSerial](EN-API-UO-GetJournalSerial) · [UO.JournalTimer](EN-API-UO-JournalTimer) · [UO.LineCount](EN-API-UO-LineCount) · [UO.LineID](EN-API-UO-LineID) · [UO.LineIndex](EN-API-UO-LineIndex) · [UO.LineMsgType](EN-API-UO-LineMsgType) · [UO.LineName](EN-API-UO-LineName) · [UO.LineTextColor](EN-API-UO-LineTextColor) · [UO.LineTextFont](EN-API-UO-LineTextFont) · [UO.LineTime](EN-API-UO-LineTime) · [UO.LineType](EN-API-UO-LineType)

### Found Text

[UO.FoundedParamId](EN-API-UO-FoundedParamId) · [UO.GetFoundedText](EN-API-UO-GetFoundedText) · [UO.GetFoundedTextColor](EN-API-UO-GetFoundedTextColor) · [UO.GetFoundedTextID](EN-API-UO-GetFoundedTextID) · [UO.GetFoundedTextIndex](EN-API-UO-GetFoundedTextIndex) · [UO.GetFoundedTextSerial](EN-API-UO-GetFoundedTextSerial) · [UO.GetFoundedTextTimer](EN-API-UO-GetFoundedTextTimer)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.InJournal

[Parameters, result and all scenarios](EN-API-UO-InJournal)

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

[Parameters, result and all scenarios](EN-API-UO-WaitJournalLine)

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
