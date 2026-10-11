[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.

## Parameter

- `startTime` – Obligatorische Bezeichnung Now(), int Millisekunden ab dem Start der Laufzeit. Zeilen mit einer Beschriftung nicht kleiner als startTime werden überprüft; 0 umfasst Einträge mit der Bezeichnung Null.
- `maxDelay` – Obligatorische maximale Wartezeit in Millisekunden. 0 und negative Werte bedeuten einen sofortigen Durchgang und nicht ein unendliches Warten.
- `text` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `equals` – Optionaler int: 0 (Standard) – Teilzeichenfolge; Wert ungleich Null – der gesamte Text muss mit einer Alternative übereinstimmen.
- `ignoreCase` – Optionaler int: 0 (Standard) – Groß- und Kleinschreibung beachten; ungleich Null – ignorieren.
- `skillNameOrObjectId` – Optionaler Skill nach Name, serial/Hex-Zeichenfolge oder auflösbarem Objektalias. Zuerst wird der Name der Fertigkeit erkannt, andernfalls wird das Objekt verwendet. 0/leere Zeile deaktiviert die Aktion. Die Fertigkeit/der Gegenstand wird vor der Suche einmal ausgelöst.

## Rückgabewert

void – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Abschluss bedeutet GetFoundedTextIndex >= 0, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/Datensatz gelöscht. GetFoundedTextID zeigt die passende Alternative nur bei erfolgreicher Auswahl an.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Umfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das bool-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erwarten Sie einen Teilstring – direktes Skript

**Parameter und Ablauf:**

- startTime – vor dem Warten markieren; maxDelay=2000 ms; Vergleich von Teilzeichenfolgen unter Berücksichtigung der Groß- und Kleinschreibung.
- Der Befehl gibt nicht true/false zurück: Der ausgewählte Eintrag wird überprüft.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Exakte Übereinstimmung ohne Groß- und Kleinschreibung – Skriptfunktion

**Parameter und Ablauf:**

- startTime=0; maxDelay=0 – ein Durchgang. equal=1 – vollständiger Text, ignoreCase=1 – keine Groß-/Kleinschreibung.
- Die Alternativnummer 0 oder 1 wird angezeigt; eine lange Zeile mit zusätzlichen Wörtern wird nicht funktionieren.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Führen Sie den Skill aus und erwarten Sie das Ergebnis – die Skriptklasse

**Parameter und Ablauf:**

- Das sechste Argument von Hiding führt den Skill einmal aus. equal=0 – Teilzeichenfolge, ignoreCase=1 – kein Fall.
- Die Wörter „hidden/failed“ sind Beispiele. Ersetzen Sie sie durch den Text Ihres Servers. Anstelle einer Fertigkeit können Sie serial oder lastobject angeben, um den Gegenstand zu verwenden.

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
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
