[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.StealthCnt();
```

Liest den lokalen Stealth-Offset-Zähler des Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist die akkumulierte Summe max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Dies ist keine garantierte Anzahl an Server-Stealth-Schritten oder das verbleibende Limit.

## Verhalten

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und das aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y-Werten durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.
- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Eine Änderung von Z ohne X/Y erhöht den Zähler nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den lokalen Stealth-Offset-Zähler des Charakters.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und das aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y-Werten durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Eine Änderung von Z ohne X/Y erhöht den Zähler nicht.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
