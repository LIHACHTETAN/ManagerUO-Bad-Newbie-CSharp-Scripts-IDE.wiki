[Українська](API-UO-IsGump) · [Русский](RU-API-UO-IsGump) · [English](EN-API-UO-IsGump) · [Deutsch](DE-API-UO-IsGump) · [Français](FR-API-UO-IsGump) · [Italiano](IT-API-UO-IsGump) · [Español](ES-API-UO-IsGump) · [繁體中文](ZH-TW-API-UO-IsGump) · [日本語](JA-API-UO-IsGump) · [한국어](KO-API-UO-IsGump)

# UO.IsGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsGump();
```

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int — 1, wenn die Liste nicht leer ist; 0 wenn leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Bedingtes Lesen – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. GetGumpInfo(0) liest das erste Element und gibt möglicherweise ein leeres Array zurück, wenn das Fenster bereits geschlossen wurde.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Quantität und Präsenz unterscheiden – Skriptfunktion

**Parameter und Ablauf:**

- Wenn drei stabile Fenster vorhanden sind=1, Anzahl=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

### 3. Begrenztes Warten – Skriptklasse

**Parameter und Ablauf:**

- Warten Sie nicht länger als ca. 3000 ms, prüfen Sie alle 50 ms. Das letzte Geschenk zeigt den Zustand nach dem Warten.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
