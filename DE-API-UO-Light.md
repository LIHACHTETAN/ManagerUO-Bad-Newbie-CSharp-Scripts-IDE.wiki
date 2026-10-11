[Українська](API-UO-Light) · [Русский](RU-API-UO-Light) · [English](EN-API-UO-Light) · [Deutsch](DE-API-UO-Light) · [Français](FR-API-UO-Light) · [Italiano](IT-API-UO-Light) · [Español](ES-API-UO-Light) · [繁體中文](ZH-TW-API-UO-Light) · [日本語](JA-API-UO-Light) · [한국어](KO-API-UO-Light)

# UO.Light

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Legt lokal die Gesamtbeleuchtung des Clients fest.

## Parameter

- `value` – Optionale Ganzzahl: 0..30, begrenzt auf diesen Bereich. Die Form ohne Argumente verwendet 0; Dies ist ein Schreibvorgang, kein Lesevorgang.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.
- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Legt lokal die Gesamtbeleuchtung des Clients fest.

```csharp
UO.Light();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```
