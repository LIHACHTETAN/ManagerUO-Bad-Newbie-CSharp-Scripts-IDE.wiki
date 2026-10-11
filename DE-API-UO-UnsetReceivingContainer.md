[Українська](API-UO-UnsetReceivingContainer) · [Русский](RU-API-UO-UnsetReceivingContainer) · [English](EN-API-UO-UnsetReceivingContainer) · [Deutsch](DE-API-UO-UnsetReceivingContainer) · [Français](FR-API-UO-UnsetReceivingContainer) · [Italiano](IT-API-UO-UnsetReceivingContainer) · [Español](ES-API-UO-UnsetReceivingContainer) · [繁體中文](ZH-TW-API-UO-UnsetReceivingContainer) · [日本語](JA-API-UO-UnsetReceivingContainer) · [한국어](KO-API-UO-UnsetReceivingContainer)

# UO.UnsetReceivingContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.UnsetReceivingContainer();
```

Löscht den gespeicherten Empfangscontainer.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht den gespeicherten Empfangscontainer.

```csharp
UO.UnsetReceivingContainer();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
