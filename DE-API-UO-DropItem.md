[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Setzt einen zuvor erfolgreich per Drag/DragItem aufgenommenen Gegenstand in derselben Laufzeit zurück.

## Parameter

- `MoveIntoID` – Serielles Ziel, backpack oder Name des Sets AddObject. Die Zahl 0 bedeutet Erde. Verwenden Sie backpack anstelle von self: Dieses Argument auf niedriger Ebene löst self in das serial eines Zeichens auf.
- `X` – Für einen Behälter – in den Gummi stellen (-1/65535 automatisch); für die Erde - Welt X.
- `Y` – Für einen Behälter – in den Gummi stellen (-1/65535 automatisch); für die Erde - Welt Y.
- `Z` – Höhe zurücksetzen; im Container normalerweise 0, am Boden der tatsächliche Z-Punkt.

## Rückgabewert

int 1 – der Reset wurde gesendet und der Cursor ist als Dropped markiert; 0 - Es gab kein erfolgreiches DragItem, der Cursor hat sich geändert/nicht erreichbar oder die Zuweisung ist ungültig. Metadaten object? Die Kompatibilität ändert an diesem Ergebnis nichts. Es ist keine Menge oder serial.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Alle vier Argumente sind erforderlich. Bei dieser Option wird der Gegenstand nicht erneut eingenommen; Drop und MoveItem führen eine vollständige Übertragung durch serial.
- Es wird überprüft, ob das von dieser Laufzeit gespeicherte Element gehalten wird. Ein von jemand anderem oder mit der Hand genommener Gegenstand darf nicht versehentlich fallen gelassen werden.
- Nach dem Senden wird der Aufnahmespeicher gelöscht. Die Einstellung GrabDelay fügt dem Skriptfluss eine Pause hinzu. Nach Rückkehr ist ein Serverausfall möglich.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Automatischer Rucksackplatz – direktes Skript

**Parameter und Ablauf:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Die erfolgreiche Erfassung wird vor der Freigabe überprüft.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Platz in der Truhe – Skriptfunktion

**Parameter und Ablauf:**

- Brust wird über AddObject angegeben. X=60/Y=70 – Koordinaten in seinem Gaumen.
- amount=10 bezieht sich auf Drag, DropItem hat keinen eigenen Betrag.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Auf dem Boden unter dem Charakter platzieren – Szenarioklasse

**Parameter und Ablauf:**

- MoveIntoID=0 wählt eindeutig Land aus.
- X/Y/Z ist der Weltpunkt, nicht die Koordinaten des Containers.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
