[Українська](API-UO-LastStepQUsedDoor) · [Русский](RU-API-UO-LastStepQUsedDoor) · [English](EN-API-UO-LastStepQUsedDoor) · [Deutsch](DE-API-UO-LastStepQUsedDoor) · [Français](FR-API-UO-LastStepQUsedDoor) · [Italiano](IT-API-UO-LastStepQUsedDoor) · [Español](ES-API-UO-LastStepQUsedDoor) · [繁體中文](ZH-TW-API-UO-LastStepQUsedDoor) · [日本語](JA-API-UO-LastStepQUsedDoor) · [한국어](KO-API-UO-LastStepQUsedDoor)

# UO.LastStepQUsedDoor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Legge o modifica manualmente il flag di tentativo di apertura della porta dell'ultimo comando StepQ.

## Parametri

- `value` — Intero facoltativo. Esattamente questo numero viene memorizzato con l'argomento; senza argomenti, la lettura viene eseguita.

## Valore restituito

int — segno salvato. Il solito StepQ lo resetta a 0 e, quando moveOpenDoor è abilitato, registra il risultato di TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Il modulo manuale consente altri numeri. Questa non è una porta serial o la conferma della sua apertura.

## Comportamento

- Il controllo non legge lo stato della porta dal server. La chiamata di fallback OpenDoor non modifica la tacca di zero.
- Se StepQ fallisce anticipatamente a causa della connessione/durata, il ripristino non è ancora stato eseguito, quindi il valore precedente potrebbe rimanere.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi mark - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Senza argomenti, viene letto il numero memorizzato.
- Non usarlo come ID per UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

### 2. Reimpostare prima di tentare una funzione step-script

**Parametri e flusso di esecuzione:**

- value=0 cancella il segno precedente. direzione=2 — E; corri=false.
- Il risultato StepQ e il segno della porta hanno significati diversi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

### 3. Salva e ripristina contrassegno - Classe di script

**Parametri e flusso di esecuzione:**

- precedente: valore salvato.
- Il ripristino manuale non esegue alcuna azione sulla porta.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```
