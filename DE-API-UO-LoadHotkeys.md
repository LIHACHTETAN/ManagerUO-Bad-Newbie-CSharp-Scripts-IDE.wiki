[Українська](API-UO-LoadHotkeys) · [Русский](RU-API-UO-LoadHotkeys) · [English](EN-API-UO-LoadHotkeys) · [Deutsch](DE-API-UO-LoadHotkeys) · [Français](FR-API-UO-LoadHotkeys) · [Italiano](IT-API-UO-LoadHotkeys) · [Español](ES-API-UO-LoadHotkeys) · [繁體中文](ZH-TW-API-UO-LoadHotkeys) · [日本語](JA-API-UO-LoadHotkeys) · [한국어](KO-API-UO-LoadHotkeys)

# UO.LoadHotkeys

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.LoadHotkeys();
```

Lädt gespeicherte Makros und Hotkeys.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Lädt gespeicherte Makros und Hotkeys.

```csharp
UO.LoadHotkeys();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```
