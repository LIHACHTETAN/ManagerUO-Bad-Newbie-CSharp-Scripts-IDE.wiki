[Українська](API-UO-SubExists) · [Русский](RU-API-UO-SubExists) · [English](EN-API-UO-SubExists) · [Deutsch](DE-API-UO-SubExists) · [Français](FR-API-UO-SubExists) · [Italiano](IT-API-UO-SubExists) · [Español](ES-API-UO-SubExists) · [繁體中文](ZH-TW-API-UO-SubExists) · [日本語](JA-API-UO-SubExists) · [한국어](KO-API-UO-SubExists)

# UO.SubExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.SubExists(object? arg0);
```

Controlla se il delegato C# con il nome specificato è registrato con l'esecuzione corrente. Si tratta di un registro delle funzioni di callback per una determinata sessione, senza ricercare automaticamente metodi arbitrari attraverso la riflessione; gli input di file caricati esplicitamente sono accessibili anche tramite chiave.

## Parametri

- `arg0` è il nome della stringa dato da RegisterRoutine. Lo spazio bianco attorno ai bordi viene rimosso; Le ricerche di nomi registrati non fanno distinzione tra maiuscole e minuscole.

## Valore restituito

int: 1 - la condizione è soddisfatta, 0 - non soddisfatta. Salva il risultato di una chiamata se sono necessari più controlli.

## Comportamento

- La registrazione e le attività appartengono alla stessa esecuzione. Un altro personaggio, profilo o esecuzione successiva ha il proprio registro.
- RegisterRoutine accetta `Action`, `Func<Task>` o un delegato con un array di argomenti stringa su Exec. La rimozione della registrazione non esegue il codice e impedisce ulteriori ricerche del nome.
- Lo script principale deve rimanere attivo finché sono necessari i suoi aiutanti: una volta completato, le attività vengono cancellate e le registrazioni e gli abbonamenti vengono rilasciati.
- FunRunning non è un indice di gestione. GetScriptsList e GetScriptState descrivono lanci di file indipendenti; la richiamata locale non riceve un indice separato.
- L'errore di callback viene passato allo script principale al controllo successivo. I loop WaitAsync, UO.Wait e C# strumentati supportano la pausa, l'annullamento e l'elaborazione della coda degli eventi.

## File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Esegui la procedura opzionale disponibile: script diretto

**Parametri e flusso di esecuzione:**

- Il comando restituisce int: in C# controlla risultato != 0 o risultato == 1; il confronto diretto con true non è accettabile. La definizione di WeightWatch è fornita di seguito ed è registrata tramite RegisterRoutine prima che venga chiamato il comando.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Seleziona il gestore di fallback - funzione script

**Parametri e flusso di esecuzione:**

- WeightWatch può essere caricato da un altro file. Se non è presente viene selezionato il ManaWatch qui dichiarato. Se il primario viene trovato ma non può essere avviato, non ci sarà alcuna transizione automatica al secondario.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla entrambe le definizioni prima di eseguire - classe script

**Parametri e flusso di esecuzione:**

- HaveMonitors verifica due nomi utilizzando &&. Se ne manca almeno uno, Main non richiama alcuna attività. Viene testato un insieme di definizioni, non una garanzia di successo dell'esecuzione simultanea.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
