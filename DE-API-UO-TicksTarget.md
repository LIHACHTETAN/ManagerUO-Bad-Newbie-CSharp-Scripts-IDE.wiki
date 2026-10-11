[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.TicksTarget();
```

Liest den letzten Bereitstellungszeitstempel des Ziels über WaitTargetObject/WaitTargetTile und deren aufrufende Shells.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab Beginn der Laufzeit. Vor dem ersten derartigen Training - 0. Dies ist eine Markierung, keine Wartezeit, keine Millisekunde und kein ID-Ziel.

## Verhalten

- Sofort TargetToObject/TargetToTile/TargetToXYZ Bereiten Sie die Warteschlange nicht vor und aktualisieren Sie diese Markierung nicht.
- Einige Suchbefehle geben die Antwort direkt über die Brücke weiter; TicksTarget ist nicht die universelle Zeit einer Zieländerung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erinnern Sie sich an den Moment der Vorbereitung – direktes Drehbuch

**Parameter und Ablauf:**

- Es gibt keine Argumente; WaitTargetSelf aktualisiert die Höhe.
- Der Stempel wird in Zehntelsekunden gemessen.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2. Verstrichene Zeit berechnen – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait=250 Millisekunden.
- Aufgrund der diskreten Natur der Markierung ist die verstrichene Zeit normalerweise 2 oder 3 und nicht 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Stellen Sie die gleiche Zeit für die numerische serial – Szenarioklasse sicher

**Parameter und Ablauf:**

- selfId - int serial deines Charakters.
- Die numerische Form aktualisiert die Markierung wie die Zeichenfolgenform; TicksTarget hat keine Parameter.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
