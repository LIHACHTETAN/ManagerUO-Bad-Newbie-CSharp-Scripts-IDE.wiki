[Українська](API-UO-GetBuffBarInfo) · [Русский](RU-API-UO-GetBuffBarInfo) · [English](EN-API-UO-GetBuffBarInfo) · [Deutsch](DE-API-UO-GetBuffBarInfo) · [Français](FR-API-UO-GetBuffBarInfo) · [Italiano](IT-API-UO-GetBuffBarInfo) · [Español](ES-API-UO-GetBuffBarInfo) · [繁體中文](ZH-TW-API-UO-GetBuffBarInfo) · [日本語](JA-API-UO-GetBuffBarInfo) · [한국어](KO-API-UO-GetBuffBarInfo)

# UO.GetBuffBarInfo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetBuffBarInfo();
```

Gibt einen Schnappschuss der Buff-Symbole des aktuellen Charakters zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array von Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für Timer=uint.MaxValue; sonst max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres Array.

## Verhalten

- Die Daten werden von Player.BuffIcons.Values ​​übernommen, ohne dass eine Anfrage an den Server gestellt wird. Der Wert remainingMilliseconds bezieht sich auf den Client-Timer und ist möglicherweise veraltet; -1 bezeichnet einen unbegrenzten Timer, keinen Fehler. Text kann | enthalten Es wird also nicht erwartet, dass es genau vier einfache Wörter enthält.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zeigen Sie einen Schnappschuss der Buff-Leiste an – direktes Skript

**Parameter und Ablauf:**

- Jede Zeile enthält type, graphic, Timer-Rest und Text.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Anzahl bekannter Buffs – Skriptfunktion

**Parameter und Ablauf:**

- Die Größe spiegelt die aktuellen Client-Symbole wider.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Frischer Schuss nach einer Pause – Drehbuchunterricht

**Parameter und Ablauf:**

- Der neue Aufruf liest den aktuellen Satz erneut; Das alte Array bleibt eine Momentaufnahme.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
