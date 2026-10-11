[Українська](API-UO-ReadStaticsXY) · [Русский](RU-API-UO-ReadStaticsXY) · [English](EN-API-UO-ReadStaticsXY) · [Deutsch](DE-API-UO-ReadStaticsXY) · [Français](FR-API-UO-ReadStaticsXY) · [Italiano](IT-API-UO-ReadStaticsXY) · [Español](ES-API-UO-ReadStaticsXY) · [繁體中文](ZH-TW-API-UO-ReadStaticsXY) · [日本語](JA-API-UO-ReadStaticsXY) · [한국어](KO-API-UO-ReadStaticsXY)

# UO.ReadStaticsXY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

Liest flache statische Datensätze der aktuellen Karte in der Zelle.

## Parameter

- `X` — int Weltkoordinaten der Zelle.
- `Y` — int Weltkoordinaten der Zelle.
- `WorldNum` — int-Nummer der aktuellen Karte. Eine andere Karte wird nicht geladen und gibt ein leeres Array aus.

## Rückgabewert

Array int, Tripel [graphic, Z, hue, graphic, Z, hue, ...]. Keine Zuordnung/Nichtübereinstimmung WorldNum ist ein leeres Array.

## Verhalten

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.
- Anzahl der Datensätze = ArrayLength(Ergebnis)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest flache statische Datensätze der aktuellen Karte in der Zelle.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Anzahl der Datensätze = ArrayLength(Ergebnis)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
