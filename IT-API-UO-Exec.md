[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Exec(object? arg0);
```

Esegue un comando di gioco di testo o esegue un delegato C# registrato o un file C# caricato.

## Parametri

- `arg0` - stringa di comando: ad esempio, "useskill Hiding", "exec Worker 42" o "exec Child.csx::Main 'north gate' 42". Un'espressione C# come 2+3 all'interno di una stringa non viene valutata automaticamente.

## Valore restituito

void: nessun risultato. Restituire il controllo non significa la fine del lancio o la conferma dell'azione di gioco da parte del server.

## Comportamento

- Per prima cosa viene controllato il registro locale RegisterRoutine. Sono supportati "Name args", "exec Name args" e "_exec Name args". Il delegato riceve string[]: l'argomento 42 rimane la stringa "42" e '00123' mantiene gli zeri iniziali. Le virgolette singole o doppie concatenano un argomento con spazi; '' specifica una stringa vuota. Una citazione non chiusa causa un errore. In questo percorso, la barra rovesciata viene mantenuta alla lettera; Non utilizzare la sintassi di escape C# all'interno del testo del comando già scritto.
- Il delegato locale viene eseguito in modo asincrono. Per attendere che finisca, usa FunRunning e WaitAsync. Il riavvio del nome attivo non crea una copia e non rimuove la pausa. L'errore dell'helper viene passato allo script principale al checkpoint.
- Le voci dei file caricati esplicitamente vengono avviate dal gestore corrente con il proprio Args e la propria durata. La semplice accettazione della richiesta di avvio non significa che il file abbia finito di funzionare.
- I normali comandi di gioco vengono passati al dispatcher nativo. Qui vengono memorizzati i contratti dei parametri del corrispondente comando UO; Print/Msg/Say/ConsolePrint/TextPrint combina il resto della riga in testo. Per tipi ed espressioni C# precisi, utilizzare una chiamata diretta come UO.UseSkill("Hiding"). Un comando sconosciuto, argomenti non validi o virgolette possono causare il rilevamento di un'eccezione da parte di try/catch.
- Alias ​​della console: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Usa l'abilità selezionata - script diretto

**Parametri e flusso di esecuzione:**

- Nascondere è l'unico argomento per UseSkill. Entrando nel mondo, il cliente invia una richiesta per utilizzare l'abilità; il successo dell'occultamento è determinato dal server. Stessa operazione con chiamata diretta: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Passa l'etichetta della stringa alla procedura locale - funzione dello script

**Parametri e flusso di esecuzione:**

- SelectSavedRoute è definito di seguito e registra il nome del percorso selezionato. Le virgolette attorno a 00123 preservano gli zeri iniziali. Exec esegue il delegato registrato in modo asincrono. Il ciclo con FunRunning e WaitAsync attende esplicitamente che finisca, quindi lo script restituisce la stringa 00123. Questo è un salvataggio del nome dell'allenamento, non un comando di movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Esegui un osservatore separato - Classe script

**Parametri e flusso di esecuzione:**

- Esegui questo script C#: RegisterRoutine associa il nome WeightWatch alla funzione dichiarata dell'esecuzione corrente. exec WeightWatch avvia tre misurazioni del peso a intervalli 1000 ms e non ne attende il completamento. Lo script principale rimane attivo mentre l'assistente locale è in esecuzione; L'assistente non ha un indice manager separato. Se l'attività è già in pausa, Exec ancora una volta non la riprende.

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
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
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

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Carica lo script dalla cartella con spazi - script diretto

**Parametri e flusso di esecuzione:**

- Sostituisci il percorso con il file C# esistente con la tua procedura Main. startscript carica il file e chiede a Main di essere eseguito. Le virgolette appartengono al comando testuale; le barre rovesciate del percorso vengono mantenute. Vedere IDE per gli errori di avvio, poiché Exec non restituisce un riconoscimento.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
