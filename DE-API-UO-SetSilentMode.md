[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetSilentMode(object? arg0);
```

Ändert das lokale Flag SilentMode zur Laufzeit.

## Parameter

- `Value` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

```csharp
UO.SetSilentMode(1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
