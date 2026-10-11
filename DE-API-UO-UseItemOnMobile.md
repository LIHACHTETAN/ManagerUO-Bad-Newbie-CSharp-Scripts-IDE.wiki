[Українська](API-UO-UseItemOnMobile) · [Русский](RU-API-UO-UseItemOnMobile) · [English](EN-API-UO-UseItemOnMobile) · [Deutsch](DE-API-UO-UseItemOnMobile) · [Français](FR-API-UO-UseItemOnMobile) · [Italiano](IT-API-UO-UseItemOnMobile) · [Español](ES-API-UO-UseItemOnMobile) · [繁體中文](ZH-TW-API-UO-UseItemOnMobile) · [日本語](JA-API-UO-UseItemOnMobile) · [한국어](KO-API-UO-UseItemOnMobile)

# UO.UseItemOnMobile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

## Parameter

- `ItemSerial` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `TargetSerial` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft zuerst Bridge.WaitTargetObject(TargetSerial) auf, dann Bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten Bridge-Aufrufe aktualisieren die TicksTarget/TicksUse-Laufzeit nicht.
- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf den Cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes Ziel verfehlt wird. Der Server bestimmt jedoch dennoch, ob die Aktion gültig ist.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft zuerst Bridge.WaitTargetObject(TargetSerial) auf, dann Bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten Bridge-Aufrufe aktualisieren die TicksTarget/TicksUse-Laufzeit nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf den Cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes Ziel verfehlt wird. Der Server bestimmt jedoch dennoch, ob die Aktion gültig ist.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
