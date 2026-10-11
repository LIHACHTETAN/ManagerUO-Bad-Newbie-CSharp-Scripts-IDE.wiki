[Українська](API-UO-GetGumpsCount) · [Русский](RU-API-UO-GetGumpsCount) · [English](EN-API-UO-GetGumpsCount) · [Deutsch](DE-API-UO-GetGumpsCount) · [Français](FR-API-UO-GetGumpsCount) · [Italiano](IT-API-UO-GetGumpsCount) · [Español](ES-API-UO-GetGumpsCount) · [繁體中文](ZH-TW-API-UO-GetGumpsCount) · [日本語](JA-API-UO-GetGumpsCount) · [한국어](KO-API-UO-GetGumpsCount)

# UO.GetGumpsCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetGumpsCount();
```

Gibt die Anzahl der aktiven Server-Gumps zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int >= 0 — Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Suchen Sie nach Windows-Direktskripten

**Parameter und Ablauf:**

- Es gibt keine Argumente. count=0 bedeutet, dass in der aktuellen Liste keine Serverfenster vorhanden sind.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Liste ID – Skriptfunktion

**Parameter und Ablauf:**

- i ist der Index mit 0. Das resultierende ID identifiziert Fenstertypen und nicht Positionen in der Liste.
- Wenn sich die Fenster während des Spaziergangs ändern, muss die Liste erneut gelesen werden. count blockiert die Schnittstelle nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Letztes Element der Liste lesen – Skriptklasse

**Parameter und Ablauf:**

- count-1 ist der letzte Index der aktuellen Liste, keine Garantie für das neueste Fenster. info ist leer, wenn das Fenster vor dem Lesen verschwunden ist.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
