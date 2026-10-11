[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Platziert serial in der Warteschlange der nächsten Zielanforderung oder wählt mithilfe von Filtern ein Ziel aus.

## Parameter

- `target` – Positiv erlaubt serial/alias wird direkt gesetzt, andere Parameter werden ignoriert. 0 oder -1 ermöglicht die Suche; Ein weiterer numerischer Wächter löscht das nächste Ziel.
- `type` – Optional graphic/type oder Typmaske; -1 ohne Einschränkung. Benannte Typen werden durch ResolveType/ParseTypeMask aufgelöst.
- `color` - Optional hue: -1 oder 0xFFFF ohne Einschränkung.
- `distance` – Optionaler maximaler Abstand in Zellen; Der Standardwert ist GetFindDistance. Das Parsen von ResolveCompactDistance ermöglicht spezielle Werte entsprechend der Sucheinstellung.
- `notoriety` – Optionale Zahlen-/Maskenbekanntheit. Eine nicht leere Maske schränkt mobile Kandidaten ein; Ohne sie werden Mobiltelefone und world-Artikel berücksichtigt.
- `nearest` – Optional bool, Standard true: Sortiert nach Entfernung, dann serial.
- `maxZ` – Optionale maximale Bauchmuskeln (Z-selfZ), Standard GetFindVertical.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bei der Suche werden self, serial=0, reguläre Ignorierlisten und ausgewählte benannte type-Filter ausgeschlossen; Duplikate werden entfernt. Direkt positiv serial passiert diese Filter nicht.
- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige Sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet das Ziel nicht und wartet nicht darauf, dass der Server es verarbeitet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Platziert serial in der Warteschlange der nächsten Zielanforderung oder wählt mithilfe von Filtern ein Ziel aus.

```csharp
UO.WaitTarget("self");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bei der Suche werden self, serial=0, reguläre Ignorierlisten und ausgewählte benannte type-Filter ausgeschlossen; Duplikate werden entfernt. Direkt positiv serial passiert diese Filter nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige Sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet das Ziel nicht und wartet nicht darauf, dass der Server es verarbeitet.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
