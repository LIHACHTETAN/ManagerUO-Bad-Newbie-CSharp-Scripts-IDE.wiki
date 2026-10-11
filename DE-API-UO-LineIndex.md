[Українська](API-UO-LineIndex) · [Русский](RU-API-UO-LineIndex) · [English](EN-API-UO-LineIndex) · [Deutsch](DE-API-UO-LineIndex) · [Français](FR-API-UO-LineIndex) · [Italiano](IT-API-UO-LineIndex) · [Español](ES-API-UO-LineIndex) · [繁體中文](ZH-TW-API-UO-LineIndex) · [日本語](JA-API-UO-LineIndex) · [한국어](KO-API-UO-LineIndex)

# UO.LineIndex

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.LineIndex();
```

Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl gibt oder der ausgewählte Eintrag bereits gelöscht/vorbelegt wurde. Dies ist nicht das Ergebnis von InJournal: 1 muss nicht vom Index abgezogen werden.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Der Index wird basierend auf der Identität des Datensatzes neu berechnet. Neue Nachrichten erhöhen es. Der alte gespeicherte Index ist nicht konstant ID; Für Text ist GetFoundedText sicherer.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Index des gefundenen Datensatzes – direktes Skript

**Parameter und Ablauf:**

- Getter ohne Argumente liest die Auswahl des aktuellen Skripts. 0 – neue Zeile, -1 – keine Zeile im aktuellen Puffer.
- Der Text wird aus dem gespeicherten Eintrag übernommen, sodass er nicht durch neue Nachrichten ersetzt wird.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Aktivieren Sie „Vorwärtslesen – Skriptfunktion“.

**Parameter und Ablauf:**

- Journal(0) wählt den letzten Eintrag aus; Die Prüfung schließt ein leeres Protokoll aus.
- Für einen gültigen Eintrag ist leerer Text zulässig.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Index nach Warten aktualisieren – Skriptklasse

**Parameter und Ablauf:**

- Das Warten auf 100 ms ermöglicht den Eingang neuer Nachrichten. after findet den gleichen Eintrag wieder.
- nach kann zunehmen oder zu -1 werden, wenn es entfernt wird; GetFoundedText enthält noch den gespeicherten Text.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
