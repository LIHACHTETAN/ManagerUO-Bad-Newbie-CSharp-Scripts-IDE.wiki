[Українська](API-UO-FilterSpeech) · [Русский](RU-API-UO-FilterSpeech) · [English](EN-API-UO-FilterSpeech) · [Deutsch](DE-API-UO-FilterSpeech) · [Français](FR-API-UO-FilterSpeech) · [Italiano](IT-API-UO-FilterSpeech) · [Español](ES-API-UO-FilterSpeech) · [繁體中文](ZH-TW-API-UO-FilterSpeech) · [日本語](JA-API-UO-FilterSpeech) · [한국어](KO-API-UO-FilterSpeech)

# UO.FilterSpeech

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? arg0);
```

Aktiviert oder deaktiviert den Client-Sprachfilter.

## Parameter

- `enabled` – Optionaler Wert: ohne Argument ist der Filter aktiviert; 0 schaltet sich aus, int ungleich Null schaltet ein.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Schreibt das normalisierte Flag in den Laufzeitstatus und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ohne Argument aktivieren – direktes Skript

**Parameter und Ablauf:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

```csharp
UO.FilterSpeech();
```

### 2. Ausschalten – Skriptfunktion

**Parameter und Ablauf:**

- Ein explizites 0 schaltet den Client-Filter aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterSpeech(0);
    return null;
}
```

### 3. Einschalten und dann ausschalten – Skriptklasse

**Parameter und Ablauf:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```
