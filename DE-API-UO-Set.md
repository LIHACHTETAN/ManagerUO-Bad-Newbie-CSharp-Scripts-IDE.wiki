[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Set(object? arg0, object? arg1);
```

Ändert eine von drei Legacy-Einstellungen.

## Parameter

- `name` – Zeichenfolge ohne Berücksichtigung der Groß-/Kleinschreibung: „finddistance“, „grabdelay“ oder „equipfordress“. Der unbekannte Name wird stillschweigend ignoriert.
- `value` - int oder double/0x-Text. Für die Zeichenfolgenform TryStr2Int; Falscher Text wird zu 0, kein Fehler.
- `valueStr` - int oder double/0x-Text. Für die Zeichenfolgenform TryStr2Int; Falscher Text wird zu 0, kein Fehler.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- finddistance ruft Bridge auf.SetFindDistance, Grabdelay ruft Bridge auf.SetGrabDelay, equipfordress weist Status zu.UseEquipForDress. Dies sind drei separate Einstellungen; Es gibt keinen universellen Setter für beliebige Eigenschaften.
- Der Stringwert wird zunächst TryStr2Int mit Fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert eine von drei Legacy-Einstellungen.

```csharp
UO.Set("finddistance", 10);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- finddistance ruft Bridge auf.SetFindDistance, Grabdelay ruft Bridge auf.SetGrabDelay, equipfordress weist Status zu.UseEquipForDress. Dies sind drei separate Einstellungen; Es gibt keinen universellen Setter für beliebige Eigenschaften.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Stringwert wird zunächst TryStr2Int mit Fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
