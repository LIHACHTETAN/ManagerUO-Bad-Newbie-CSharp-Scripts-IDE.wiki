[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.TicksDead();
```

Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int – UO.Timer in Zehntelsekunden ab Beginn der Laufzeit, zunächst 0. Nicht die Anzahl der Todesfälle und nicht die Dauer des Todes.

## Verhalten

- Wenn bei jedem Aufruf „bridge.Dead()!=0“ und „ticksDead==0“ gilt, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.
- Dies ist die Markierung des ersten Aufrufs TicksDead zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

```csharp
UO.Print(UO.TicksDead());
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Wenn bei jedem Aufruf „bridge.Dead()!=0“ und „ticksDead==0“ gilt, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist die Markierung des ersten Aufrufs TicksDead zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
