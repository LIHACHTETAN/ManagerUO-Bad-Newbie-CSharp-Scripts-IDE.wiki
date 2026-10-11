[Українська](API-UO-IsMineTile) · [Русский](RU-API-UO-IsMineTile) · [English](EN-API-UO-IsMineTile) · [Deutsch](DE-API-UO-IsMineTile) · [Français](FR-API-UO-IsMineTile) · [Italiano](IT-API-UO-IsMineTile) · [Español](ES-API-UO-IsMineTile) · [繁體中文](ZH-TW-API-UO-IsMineTile) · [日本語](JA-API-UO-IsMineTile) · [한국어](KO-API-UO-IsMineTile)

# UO.IsMineTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

## Parameter

- `x` — int X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — int Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

## Rückgabewert

Numerisches Flag int: 1 – ein der Bedingung entsprechendes Objekt wurde gefunden; 0 - Es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

## Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Statisch/Multi mit StaticFilters.IsRock oder einem Namen, der Höhle, Berg oder Felsen enthält, Groß- und Kleinschreibung wird nicht berücksichtigt.
- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Statisch/Multi mit StaticFilters.IsRock oder einem Namen, der Höhle, Berg oder Felsen enthält, Groß- und Kleinschreibung wird nicht berücksichtigt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```
