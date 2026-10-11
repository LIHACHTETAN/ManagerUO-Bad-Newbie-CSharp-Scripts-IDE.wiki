[Українська](API-UO-DropCheckCoord) · [Русский](RU-API-UO-DropCheckCoord) · [English](EN-API-UO-DropCheckCoord) · [Deutsch](DE-API-UO-DropCheckCoord) · [Français](FR-API-UO-DropCheckCoord) · [Italiano](IT-API-UO-DropCheckCoord) · [Español](ES-API-UO-DropCheckCoord) · [繁體中文](ZH-TW-API-UO-DropCheckCoord) · [日本語](JA-API-UO-DropCheckCoord) · [한국어](KO-API-UO-DropCheckCoord)

# UO.DropCheckCoord

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen gelassen werden.

## Parameter

- `value` – Optionaler Wert: 0 deaktiviert, int ungleich Null aktiviert. Ohne Argument wird der Zustand nur gelesen.

## Rückgabewert

int 0/1 — aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl zurück.

## Verhalten

- Wenn MoveItemChecked einem Boden zugewiesen ist und die Flagge aktiviert ist, wird der Tschebyscheff-X/Y-Abstand zurückgewiesen, der größer als 2 Zellen vom Charakter ist. Bei der Prüfung werden die Koordinaten nicht geändert und die Serverberechtigung zur Übertragung wird nicht überprüft. Containerzuweisungen sind nicht auf dieses Flag beschränkt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Leseflag – direktes Skript

**Parameter und Ablauf:**

- Read gibt die aktuelle normalisierte Einstellung zurück.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

### 2. Bereichsschutz aktivieren – Skriptfunktion

**Parameter und Ablauf:**

- Bodentransfers über MoveItemChecked sind jetzt auf zwei Felder beschränkt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

### 3. Wiederherstellungseinstellung – Skriptklasse

**Parameter und Ablauf:**

- Der ursprüngliche Wert wird gespeichert und explizit wiederhergestellt.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```
