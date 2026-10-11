[Українська](API-UO-IsContainer) · [Русский](RU-API-UO-IsContainer) · [English](EN-API-UO-IsContainer) · [Deutsch](DE-API-UO-IsContainer) · [Français](FR-API-UO-IsContainer) · [Italiano](IT-API-UO-IsContainer) · [Español](ES-API-UO-IsContainer) · [繁體中文](ZH-TW-API-UO-IsContainer) · [日本語](JA-API-UO-IsContainer) · [한국어](KO-API-UO-IsContainer)

# UO.IsContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsContainer(object? arg0);
```

Überprüft das Container-Flag in den Kacheldaten des Grafiktyps des geladenen Elements.

## Parameter

- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

## Rückgabewert

int 1 – ein bekanntes Element hat ein Containerattribut in seinen graphic-Daten. int 0 – es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Dabei handelt es sich nicht um die Anzahl der Dinge im Behälter, nicht um ein Zeichen eines offenen Deckels und nicht um eine Bestätigung des Zugriffs auf den Inhalt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zuletzt verwendetes Element prüfen – direktes Skript

**Parameter und Ablauf:**

- Das Element ist das serial des Objekts lastobject, nicht sein type.
- Der Befehl liest nur das Containerattribut und öffnet es nicht.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Container vor der Suche auswählen – Skriptfunktion

**Parameter und Ablauf:**

- Die Tasche muss vorab ausgewählt werden und der Inhalt muss dem Kunden bekannt sein.
- FindType erhält type Gold, alle hue- und serial-Container. Ein leeres Ergebnis beweist nicht, dass der Servercontainer leer ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie separat die Anwesenheit und Klassifizierung – Szenarioklasse

**Parameter und Ablauf:**

- Exists und IsContainer beantworten unterschiedliche Fragen zum gleichen serial.
- Wenn Tiledata ungeeignet oder noch nicht verfügbar sind, kann die Klassifizierung von der erwarteten abweichen; Verwenden Sie es nicht zur Überprüfung der Brustrechte.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```
