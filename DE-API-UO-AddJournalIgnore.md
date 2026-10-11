[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Fügt einen lokalen Textfilter für ClassicUO-Spielprotokolleinträge hinzu.

## Parameter

- `Convert.ToString` – nicht leeres Textfragment zur Suche im Text des Journaleintrags.

## Rückgabewert

`void`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

## Verhalten

- Der Text ist an den Rändern abgeschnitten; Es wird keine Leerzeile hinzugefügt. Bei der Überprüfung eines Datensatzes erfolgt die Suche nach einem Teilstring ohne Berücksichtigung der Groß-/Kleinschreibung. Der übereinstimmende Eintrag wird lokal im Client-Protokoll ausgeblendet; Der Server empfängt den Filter nicht. `UO.ClearJournalIgnore()` löscht alle hinzugefügten Textfilter. Bereits angezeigte Einträge werden beim Löschen nicht wiederhergestellt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Verstecke neue Beiträge, die diesen Satz enthalten. - direktes Drehbuch

**Parameter und Ablauf:**

- Verstecke neue Beiträge, die diesen Satz enthalten.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird. - Skriptfunktion

**Parameter und Ablauf:**

- Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt. - Skriptklasse

**Parameter und Ablauf:**

- Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
