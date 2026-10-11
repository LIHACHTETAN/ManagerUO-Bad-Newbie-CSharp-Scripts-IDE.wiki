[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.

## Parameter

- `newLength` – Anzahl der Datensätze, die in int konvertiert werden sollen. Laufzeitbegrenzungen unten auf 1; JournalManager begrenzt die oben genannten Konstanten.MAX_JOURNAL_HISTORY_COUNT.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Speichert den Status.JournalLength und ruft dann SetJournalLength auf. JournalManager reduziert den vorhandenen Verlauf, indem die ältesten Einträge auf ein neues Limit entfernt werden. Gefilterte Einträge und Protokollanzeige sind separate Mechanismen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Verlauf zu 100-Datensätzen – direktes Skript

**Parameter und Ablauf:**

- Das neue Limit begrenzt die Anzahl der gespeicherten Datensätze.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Minimaler Verlauf – Skriptfunktion

**Parameter und Ablauf:**

- Bei der Reduzierung des Limits werden alte Einträge gelöscht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Null-Eingabe – Skriptklasse

**Parameter und Ablauf:**

- Der Nullpunkt wird auf 1 normalisiert, anstatt das Protokoll zu löschen.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
