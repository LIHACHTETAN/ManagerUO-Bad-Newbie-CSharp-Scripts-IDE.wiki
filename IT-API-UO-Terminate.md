[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Parametri

- `subrutineName` - Stringa opzionale: nome della procedura in esecuzione, ad esempio Harvest; o la chiave esatta dalla directory, ad esempio Harvest.csx::Main. Il caso non è importante. "all" significa ferma tutto ed equivale a UO.TerminateAll(). Una stringa vuota, come nessun argomento, seleziona l'ultima procedura in esecuzione. Un nome sconosciuto e non vuoto non ferma nulla.

## Valore restituito

void: il comando non restituisce un numero e non attende la terminazione del thread di lavoro. Richiede immediatamente la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; le pause, i punti di interruzione e le attese integrate vengono interrotte. Le azioni del server già inviate prima dell'annullamento non vengono annullate.

## Comportamento

- UO.Terminate() seleziona le procedure in base all'ordine di esecuzione anziché per nome, riga dell'editor, ora dell'ultima azione o ordine di visualizzazione. Anche una procedura in pausa è considerata in esecuzione.
- Il target locale appartenente a questa corsa viene cancellato e il restante percorso automatico viene annullato. La cancellazione del movimento viene eseguita sul thread del gioco; se il percorso è già stato sostituito da un altro percorso o utente, il precedente proprietario non lo interrompe. I passaggi inviati al server non vengono richiamati.
- Il comando rimane disponibile quando è abilitata l'impostazione per un avvio simultaneo. Una procedura annullata libera spazio solo dopo che il relativo thread di lavoro è stato cancellato; Prima di ciò, il nuovo lancio viene saltato.
- L'arresto per nome annulla anche i corrispondenti avvii in sospeso. Le procedure completate non vengono modificate. Il cliente segnala nello stato l'assenza di un lancio adeguato. Una chiamata bloccata a un plug-in nativo di terze parti che non supporta la cancellazione non può essere interrotta in modo sicuro interrompendo forzatamente il thread.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Smetti di raccogliere per nome, lasciando altre procedure: script diretto

**Parametri e flusso di esecuzione:**

- Il singolo parametro subrutineName riceve il valore procedureName, che è la stringa Harvest.
- Tutte le procedure eseguite contemporaneamente con il nome Harvest ricevono la cancellazione, anche da file diversi. Una procedura con un nome diverso, ad esempio Heal, continua a essere eseguita.
- Print indica che è stata inviata una richiesta di cancellazione, anziché confermare il completamento di tutti i thread. Questo metodo di utilità deve essere eseguibile; quando è abilitato il divieto di procedure parallele, utilizzare lo stesso UO.Terminate("Harvest") direttamente nella macro di comando.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Seleziona Principale solo da una funzione file-script specifica

**Parametri e flusso di esecuzione:**

- Il parametro subrutineName riceve la chiave completa Harvest.csx::Main: il nome del file relativo all'Autoload, due due punti e il nome della procedura.
- Sostituisci la chiave di esempio con la chiave esatta della tua procedura. Per il secondo annuncio con lo stesso nome, la directory può contenere il suffisso #2.
- Questa chiave non corrisponde a hedge.csx::Main: l'altro file rimane in esecuzione. Se la chiave non viene trovata, non viene selezionata alcuna procedura casuale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Modulo console compatibile tramite Exec - classe script

**Parametri e flusso di esecuzione:**

- UO.Exec riceve un parametro di comando stringa. All'interno della riga, terminate è un comando e Harvest è il suo unico argomento con il nome della procedura.
- Questa è la stessa richiesta di arresto di UO.Terminate("Harvest"). Nella chat di gioco, il prefisso standard è, termina Harvest.
- Non aggiungere il nome del file invece del nome della procedura senza ::; separatore. Per una selezione precisa, utilizzare il modulo dell'esempio precedente.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Interrompi l'ultima esecuzione quando l'integrità è bassa: script diretto

**Parametri e flusso di esecuzione:**

- Il modulo senza argomenti seleziona l'ultimo script in esecuzione, incluso quello in pausa. Questa è una politica di esempio, non una risposta obbligatoria alla cattiva salute; viene visualizzato un messaggio prima della richiesta di cancellazione.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
