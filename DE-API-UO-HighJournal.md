[Українська](API-UO-HighJournal) · [Русский](RU-API-UO-HighJournal) · [English](EN-API-UO-HighJournal) · [Deutsch](DE-API-UO-HighJournal) · [Français](FR-API-UO-HighJournal) · [Italiano](IT-API-UO-HighJournal) · [Español](ES-API-UO-HighJournal) · [繁體中文](ZH-TW-API-UO-HighJournal) · [日本語](JA-API-UO-HighJournal) · [한국어](KO-API-UO-HighJournal)

# UO.HighJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.HighJournal();
```

Gibt den maximal verfügbaren Protokollindex zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert
int: -1 wenn das Magazin leer ist; andernfalls ist die Anzahl der gespeicherten Datensätze minus 1 der Index des ältesten verfügbaren Datensatzes. Journal/GetJournal verwenden Nullindizes vom neuen zum alten Datensatz; ein positives Ergebnis InJournal verwendet eine andere Einzelzählung.

## Verhalten

- Neue Nachrichten und Aufräumarbeiten verändern die Grenzen. Die Reihenfolge hier ist Journal(0) vom neuen Eintrag zum alten Eintrag.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Auf Einträge prüfen – direktes Skript

**Parameter und Ablauf:**

- Eine negative Grenze bedeutet einen leeren Puffer.
- Wenn der Puffer nicht leer ist, liest Journal(0) einen neuen Eintrag.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anzahl der verfügbaren Zeilen – Skriptfunktion

**Parameter und Ablauf:**

- HighJournal=-1, wenn das Protokoll leer ist, also total=0. LowJournal beschreibt die untere Grenze, nicht die Anzahl der Zeilen.
- Dies ist die Gesamtzahl der lokal gespeicherten Zeilen; LineCount bezieht sich auf die letzte Suche.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

### 3. Zeile am Rand lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Index wird direkt an Journal übergeben, ohne dass eins abgezogen wird.
- Der Index kann sich mit eingehenden Nachrichten verschieben; Der Puffer wird zwischen Aufrufen nicht eingefroren.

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
