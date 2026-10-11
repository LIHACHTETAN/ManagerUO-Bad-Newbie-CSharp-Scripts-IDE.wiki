[Українська](API-UO-ShowJournal) · [Русский](RU-API-UO-ShowJournal) · [English](EN-API-UO-ShowJournal) · [Deutsch](DE-API-UO-ShowJournal) · [Français](FR-API-UO-ShowJournal) · [Italiano](IT-API-UO-ShowJournal) · [Español](ES-API-UO-ShowJournal) · [繁體中文](ZH-TW-API-UO-ShowJournal) · [日本語](JA-API-UO-ShowJournal) · [한국어](KO-API-UO-ShowJournal)

# UO.ShowJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ShowJournal();
```

Apre una finestra di registro del client locale.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre una finestra di registro del client locale.

```csharp
UO.ShowJournal();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```
