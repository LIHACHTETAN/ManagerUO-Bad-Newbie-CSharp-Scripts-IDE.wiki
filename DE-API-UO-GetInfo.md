[Українська](API-UO-GetInfo) · [Русский](RU-API-UO-GetInfo) · [English](EN-API-UO-GetInfo) · [Deutsch](DE-API-UO-GetInfo) · [Français](FR-API-UO-GetInfo) · [Italiano](IT-API-UO-GetInfo) · [Español](ES-API-UO-GetInfo) · [繁體中文](ZH-TW-API-UO-GetInfo) · [日本語](JA-API-UO-GetInfo) · [한국어](KO-API-UO-GetInfo)

# UO.GetInfo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetInfo(object? arg0);
```

Gibt den Zeichennamen nur für die genaue Zeichenauswahl zurück.

## Parameter

- `arg` - string. Der genaue Wert von Zeichenaufrufen unter Berücksichtigung der Groß-/Kleinschreibung GetName("self"); Alle anderen Werte werden nicht erkannt.

## Rückgabewert

string – der Name Ihres Charakters für Charakter; String-Literal UNKNOWN für alle anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

## Verhalten

- Beim Vergleich StringComparison.Ordinal wird die Groß-/Kleinschreibung beachtet. Es wird nur die Zeichenauswahl unterstützt. Der Befehl stellt keine Netzwerkanfragen: Er liest den Namen aus dem lokalen Zeichenmodell. Fenster FillInfoWindow wird separat gesteuert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Charaktername – direktes Skript

**Parameter und Ablauf:**

- Das genaue Zeichenliteral lautet self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

### 2. Anderer Fall – Skriptfunktion

**Parameter und Ablauf:**

- Das Zeichen stimmt nicht überein und gibt UNKNOWN zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

### 3. Unbekannter Selektor – Skriptklasse

**Parameter und Ablauf:**

- Das Profil wird von dieser Implementierung nicht unterstützt.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```
