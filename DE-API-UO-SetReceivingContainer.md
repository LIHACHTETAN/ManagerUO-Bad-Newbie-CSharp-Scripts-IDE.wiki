[Українська](API-UO-SetReceivingContainer) · [Русский](RU-API-UO-SetReceivingContainer) · [English](EN-API-UO-SetReceivingContainer) · [Deutsch](DE-API-UO-SetReceivingContainer) · [Français](FR-API-UO-SetReceivingContainer) · [Italiano](IT-API-UO-SetReceivingContainer) · [Español](ES-API-UO-SetReceivingContainer) · [繁體中文](ZH-TW-API-UO-SetReceivingContainer) · [日本語](JA-API-UO-SetReceivingContainer) · [한국어](KO-API-UO-SetReceivingContainer)

# UO.SetReceivingContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? arg0);
```

Legt den Empfangsbehälter für den zukünftigen Grab fest.

## Parameter

- `id` – Optional serial/Alias. „my“/“backpack“ – aktueller Rucksack. Positives ID bleibt ohne Existenzprüfung erhalten; 0/negativ/kein Argument löscht die Einstellung.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Die Zeichenfolge wird mit GetObject aufgelöst, mit Ausnahme des speziellen my/backpack. Bridge.SetReceivingContainer weist State zu.ReceivingContainer. Der Artikel wird durch diesen Aufruf nicht übernommen.
- Nach der Räumung verwendet Grab den Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Legt den Empfangsbehälter für den zukünftigen Grab fest.

```csharp
UO.SetReceivingContainer("backpack");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Zeichenfolge wird mit GetObject aufgelöst, mit Ausnahme des speziellen my/backpack. Bridge.SetReceivingContainer weist State zu.ReceivingContainer. Der Artikel wird durch diesen Aufruf nicht übernommen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer();
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Nach der Räumung verwendet Grab den Rucksack ohne expliziten Zweck. Ein positives ID allein bestätigt nicht, dass der Container geladen ist oder für den Server zugänglich ist.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
