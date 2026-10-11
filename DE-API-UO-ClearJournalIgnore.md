[Українська](API-UO-ClearJournalIgnore) · [Русский](RU-API-UO-ClearJournalIgnore) · [English](EN-API-UO-ClearJournalIgnore) · [Deutsch](DE-API-UO-ClearJournalIgnore) · [Français](FR-API-UO-ClearJournalIgnore) · [Italiano](IT-API-UO-ClearJournalIgnore) · [Español](ES-API-UO-ClearJournalIgnore) · [繁體中文](ZH-TW-API-UO-ClearJournalIgnore) · [日本語](JA-API-UO-ClearJournalIgnore) · [한국어](KO-API-UO-ClearJournalIgnore)

# UO.ClearJournalIgnore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearJournalIgnore();
```

Entfernt alle Textfilter JournalManager.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Durch das Entfernen von Filtern wird der Verlauf nicht gelöscht und die AddChatUserIgnore-Namensfilter werden nicht aufgehoben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt alle Textfilter JournalManager.

```csharp
UO.ClearJournalIgnore();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Lassen Sie zu, dass der Text „Sie sehen“ erneut angezeigt wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```
