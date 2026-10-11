[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

Abilita o disabilita il monitoraggio dei cambiamenti nello stato del personaggio e ti consente di selezionare una reazione una tantum o ripetuta. Ad esempio, puoi annullare il bersaglio rimanente una volta dopo la morte o ricevere avvisi sulla resistenza bassa. Il gestore è specificato separatamente dalla condizione; lo script principale dovrebbe continuare ad essere eseguito UO.Wait.

## Parametri

- `name` — Una stringa con uno dei cinque nomi: ChangeHitPoints, ChangeMana, ChangeStamina, Morte, SeeNewPlayer. Il caso non è importante; è accettabile il prefisso ev, ad esempio evChangeMana. Lo spazio bianco attorno ai bordi viene rimosso. Non esiste un catalogo numerico degli eventi; un nome arbitrario non crea un nuovo evento.
- `nameValue` - Stesso nome dell'evento del nome; questo è il nome del primo parametro in una forma a quattro argomenti, non un valore facoltativo.
- `stateValue` - true/1 attiva la sorveglianza, false/0 annulla l'iscrizione. Passa valori booleani senza virgolette. In una conversione numerica, qualsiasi numero intero diverso da zero include un'osservazione. La disabilitazione non attende né arresta un gestore già in esecuzione.
- `repeatOrHandler` — Il terzo argomento ha due scopi. Una stringa non numerica e non vuota, come "OnManaChanged", specifica un gestore di ripetizione automatica. Numero/bool imposta solo la ripetizione: false/0 — un'operazione, true/1 — ripetizione; nessun gestore è assegnato in questo modulo. Anche la stringa "1" è numerica e non è un nome di procedura. Per un gestore occasionale, utilizzare quattro argomenti.
- `repeatValue` - Nel modulo con quattro argomenti: false/0 - elimina l'abbonamento dopo la prima transizione rilevata, true/1 - lascialo per le modifiche successive. Un abbonamento una tantum viene annullato anche quando il gestore non viene trovato o il gestore ne rifiuta il lancio; Non confondere il rilevamento di un evento con il completamento con successo di una procedura.

## Valore restituito

void - nessun valore. Chiamata su una linea separata, senza risultato var = e senza confronto con true/1. Il completamento della registrazione non conferma che il gestore è stato trovato, avviato o che il server ha eseguito un'azione. Se il nome della procedura non viene trovato nell'evento, la chiamata non avviene.

## Comportamento

- Due argomenti: false disabilita l'evento; true prevede l'osservazione ripetuta senza conduttore. Qualsiasi procedura con un nome corrispondente non viene sostituita automaticamente. Questo modulo non restituisce alcun risultato e non sostituisce il test HP/Mana/Dead.
- I quattro argomenti specificano esplicitamente il nome dell'evento, l'abilitazione, la ripetizione e il gestore. Entrambi i parametri booleani sono scritti senza virgolette. false/0 = one-shot: l'abbonamento viene annullato dopo la prima transizione rilevata, non dopo la fine del gestore.
- La nuova registrazione di un evento sostituisce le sue impostazioni precedenti e ricorda lo stato corrente come nuovo punto di riferimento. Le sottoscrizioni SetEvent e SetEventProc a un nome normalizzato all'interno di uno script utilizzano un record e non si accumulano.
- ChangeHitPoints confronta l'attuale HP self con l'istantanea precedente; si attiva sia quando si perde che quando si ripristina la salute. ChangeMana e ChangeStamina reagiscono in modo simile in entrambe le direzioni. Non si tratta solo di danni, consumo di mana o fatica.
- La morte viene innescata quando si passa da vivo a morto. La registrazione di un personaggio già morto non chiama immediatamente il gestore; morire di nuovo dopo la resurrezione può innescarlo nuovamente.
- SeeNewPlayer confronta l'insieme dei cellulari scaricati escludendo 0 e self. Il nome non significa testare il giocatore reale: questo include NPC e le creature. Uno o più nuovi serial per controllo provocano un tentativo di avvio. Anche il ritorno del defunto mobile dal set caricato può essere considerato una nuova apparizione. ID non viene passato al gestore: gli oggetti necessari devono essere trovati separatamente.
- UO.Wait e WaitAsync dividono l'attesa in intervalli fino a 25 ms e controllano gli eventi dopo ciascuno; Anche UO.Wait(0) esegue il controllo. Si tratta di interrogare lo stato disponibile anziché intercettare ogni pacchetto di rete: i cambiamenti rapidi e i ritorni tra i controlli potrebbero essere persi. Non esiste un monitoraggio costante in un ciclo di calcolo senza UO.Wait o dopo il completamento dello script principale.
- Il nome del gestore è pre-associato al delegato C# tramite RegisterRoutine. La richiamata viene eseguita in modo asincrono in questa sessione; un compito non si sovrappone a se stesso. Dopo la fine della sceneggiatura principale, le sue ulteriori azioni sono vietate.
- Una sottoscrizione si riferisce a un'istanza di uno script in esecuzione. Rimuovilo in Main, che lo ha creato: il comando con lo stesso nome all'interno di un gestore lanciato separatamente cambierà le proprie sottoscrizioni. L'annullamento della registrazione non interrompe un gestore già in esecuzione. Utilizzare try/`finally` per l'uscita normale o un errore gestibile; l'arresto forzato interrompe anche l'ulteriore polling di questo script.
- Un nome evento sconosciuto e non vuoto viene rifiutato con un messaggio di sistema al momento della registrazione. Un nome vuoto non fa nulla. La presenza di un handler viene verificata solo quando attivato; È meglio rilevare in anticipo un errore nel suo nome tramite SubExists e controllare lo script in IDE.

In C# l'handler deve essere registrato esplicitamente: RegisterRoutine("Handler", Handler). Le modifiche a HP, mana e resistenza arrivano attraverso la coda degli eventi nativi; La morte e SeeNewPlayer vengono confrontati con le istantanee del mondo locale. Le sottoscrizioni dirette con argomenti sono disponibili tramite SubscribeEvent("UO.JournalEntry", gestore) e nomi nativi simili. Tutti gli abbonamenti vengono rilasciati quando questa esecuzione viene completata o annullata.

## File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Annulla un bersaglio incompleto una volta dopo la morte - script diretto

**Parametri e flusso di esecuzione:**

- L'osservazione dura otto secondi. La morte di un personaggio già morto non chiama immediatamente il conduttore. Il secondo evento di morte dopo la resurrezione non viene più elaborato in questo esempio.
- Il gestore controlla il cursore attivo del target al momento dell'esecuzione e solo allora chiama CancelTarget. In questo esempio una coda preparata senza cursore attivo non viene annullata. La sceneggiatura non resuscita il personaggio, non interrompe tutte le sceneggiature e non termina Main. Non eseguire l'esempio se desideri mantenere attivo il target.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Avvertenza sulla resistenza ripetuta: forma breve - funzione script

**Parametri e flusso di esecuzione:**

- 24 × 250 ms – sei secondi. 10 è la nostra soglia nel gestore, non l'argomento aggiuntivo SetEvent. Anche l'aumento della resistenza è causato dal conduttore, ma con un valore da 10 il messaggio non viene visualizzato.
- true, "OnFatigue" è diverso da true, true: quest'ultima opzione specifica la ripetizione senza procedura. Lo script non aumenta la resistenza né modifica la velocità del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Attiva/disattiva il gestore del mana senza accumulare abbonamenti - classe di script

**Parametri e flusso di esecuzione:**

- Per i primi due secondi, ogni modifica rilevata attiva OnManaLog. Per i successivi tre secondi viene utilizzato OnLowMana. La registrazione di un secondo gestore non lo attiva di per sé.
- La sostituzione non interrompe la vecchia procedura già in esecuzione. Questi gestori brevi non utilizzano le variabili locali principali. Se l'imposizione di procedure è vietata, il manager può rifiutare il lancio: per questa modalità, controlla Mana direttamente in Main.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
