[Українська](API-UO-ClearJournal) · [Русский](RU-API-UO-ClearJournal) · [English](EN-API-UO-ClearJournal) · [Deutsch](DE-API-UO-ClearJournal) · [Français](FR-API-UO-ClearJournal) · [Italiano](IT-API-UO-ClearJournal) · [Español](ES-API-UO-ClearJournal) · [繁體中文](ZH-TW-API-UO-ClearJournal) · [日本語](JA-API-UO-ClearJournal) · [한국어](KO-API-UO-ClearJournal)

# UO.ClearJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClearJournal();
```

Rimuove le righe dal registro locale condiviso.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore delle visite e la selezione dello script corrente vengono reimpostati.

## Comportamento

- Il buffer condiviso è disponibile per tutti gli script: le righe cancellate non sono più presenti. Le istantanee precedentemente salvate da altri script potrebbero rimanere, ma il loro indice diventerà -1.
- Senza un filtro di testo, l'intero buffer Classic UO viene cancellato, incluso System. Il file di registro locale e i messaggi del server non vengono eliminati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Cancella l'area del registro selezionata - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti. Tutte le righe del buffer condiviso vengono cancellate.
- L'ultimo contatore di ricerca diventa 0; Print può aggiungere una nuova riga dopo aver cancellato.

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Cancella prima dell'attesa - Funzione script

**Parametri e flusso di esecuzione:**

- La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in millisecondi.
- Un timestamp è solitamente sufficiente per escludere i vecchi messaggi; La pulizia influisce anche su altri script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Selezionare Reimposta voce selezionata - Classe script

**Parametri e flusso di esecuzione:**

- Dopo la pulizia tramite lo script corrente indice=-1, anche se è stata eliminata solo una parte del buffer.
- La variabile text memorizza la copia letta in precedenza e GetFoundedText è già stata cancellata.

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
        var text = UO.Journal(0);
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
