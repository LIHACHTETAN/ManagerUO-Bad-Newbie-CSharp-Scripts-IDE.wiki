[Українська](API-UO-LineID) · [Русский](RU-API-UO-LineID) · [English](EN-API-UO-LineID) · [Deutsch](DE-API-UO-LineID) · [Français](FR-API-UO-LineID) · [Italiano](IT-API-UO-LineID) · [Español](ES-API-UO-LineID) · [繁體中文](ZH-TW-API-UO-LineID) · [日本語](JA-API-UO-LineID) · [한국어](KO-API-UO-LineID)

# UO.LineID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.LineID();
```

Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int - 32-Bit serial des Autors. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund des vorzeichenbehafteten int zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige Hex-Darstellung bei. Dies ist nicht graphic/type.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int - 32-Bit serial des Autors. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund des vorzeichenbehafteten int zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige Hex-Darstellung bei. Dies ist nicht graphic/type.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
