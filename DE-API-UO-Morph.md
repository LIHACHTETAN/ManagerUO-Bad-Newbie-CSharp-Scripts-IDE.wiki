[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Morph(object? arg0);
```

Ändert lokal den graphic des aktuellen Zeichens.

## Parameter

- `type` - int body graphic oder die Zeichenfolge type aufgelöst durch ResolveType. 0 stellt graphic wieder her, das mit dem ersten Morph gespeichert wurde; eine Zahl ungleich Null wird auf ushort reduziert.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf wird _originalGraphic gespeichert und dann Player.Graphic zugewiesen. Laufzeitaktualisierungen ticksAnim=Timer, auch wenn Player fehlt.
- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser Brückenfunktion nicht überprüft und auf 16 Bits reduziert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert lokal den graphic des aktuellen Zeichens.

```csharp
UO.Morph("0x0190");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf wird _originalGraphic gespeichert und dann Player.Graphic zugewiesen. Laufzeitaktualisierungen ticksAnim=Timer, auch wenn Player fehlt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser Brückenfunktion nicht überprüft und auf 16 Bits reduziert.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
