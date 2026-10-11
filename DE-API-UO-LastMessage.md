[Українська](API-UO-LastMessage) · [Русский](RU-API-UO-LastMessage) · [English](EN-API-UO-LastMessage) · [Deutsch](DE-API-UO-LastMessage) · [Français](FR-API-UO-LastMessage) · [Italiano](IT-API-UO-LastMessage) · [Español](ES-API-UO-LastMessage) · [繁體中文](ZH-TW-API-UO-LastMessage) · [日本語](JA-API-UO-LastMessage) · [한국어](KO-API-UO-LastMessage)

# UO.LastMessage

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.LastMessage();
```

Liest den Text des neuesten lokalen Protokolleintrags.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.

## Verhalten

- Dieser Getter liest den neuen Eintrag, behält aber die alte Auswahl GetFoundedText/Line* bei. Um den neuesten Eintrag auszuwählen, verwenden Sie LastJournalMessage oder Journal (0).
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Text lesen und speichern – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente; text kopiert die aktuelle letzte Zeile.
- Der Ausdruck nach dem Lesen kann selbst zur letzten Nachricht werden.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

### 2. Teilzeichenfolge prüfen – Skriptfunktion

**Parameter und Ablauf:**

- FindText gibt die Position von 1 oder 0 zurück. Es wird nur die letzte Zeile überprüft.
- Um das gesamte Protokoll zu durchsuchen, verwenden Sie InJournal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Mit Suchergebnis vergleichen – Skriptklasse

**Parameter und Ablauf:**

- Der übereinstimmende Wert wird gespeichert, bis der letzte gelesen wird, sodass er sich bei einer neuen Auswahl nicht ändert.
- Die letzte Nachricht kann sich von der gefundenen unterscheiden; gefunden > 0 bedeutet erfolgreiche Suche.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
