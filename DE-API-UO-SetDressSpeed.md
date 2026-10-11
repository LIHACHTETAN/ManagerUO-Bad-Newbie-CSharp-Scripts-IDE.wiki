[Українська](API-UO-SetDressSpeed) · [Русский](RU-API-UO-SetDressSpeed) · [English](EN-API-UO-SetDressSpeed) · [Deutsch](DE-API-UO-SetDressSpeed) · [Français](FR-API-UO-SetDressSpeed) · [Italiano](IT-API-UO-SetDressSpeed) · [Español](ES-API-UO-SetDressSpeed) · [繁體中文](ZH-TW-API-UO-SetDressSpeed) · [日本語](JA-API-UO-SetDressSpeed) · [한국어](KO-API-UO-SetDressSpeed)

# UO.SetDressSpeed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetDressSpeed(object? arg0);
```

Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

## Parameter

- `delayms` – int, Millisekunden. Der Wert ist auf 10..10000 einschließlich begrenzt.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SetDressSpeed speichert den Zustand.DressSpeed = max(10, min(10000, Verzögerungsms)). Die Operationen gespeicherter Sätze machen sich dies zunutze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.
- Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Legt eine Pause zwischen Aufforderungen zum Umziehen fest.

```csharp
UO.SetDressSpeed(250);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SetDressSpeed speichert den Zustand.DressSpeed = max(10, min(10000, Verzögerungsms)). Die Operationen gespeicherter Sätze machen sich dies zunutze; Die Geschwindigkeit der vom Server zugelassenen Aktionen ändert sich nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ein Wert kleiner als 10 wird zu 10, ein Wert größer als 10000 wird zu 10000. Das Team nimmt keine Gegenstände an oder aus.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```
