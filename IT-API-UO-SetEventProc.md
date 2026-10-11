[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

Designa una procedura che il client eseguirà quando uno stato osservato cambia: ad esempio, quando si perde la salute, il mana cambia o appare un nuovo mobile. Permette di separare la reazione dal ciclo principale. La registrazione in sé non esegue nulla: lo script principale deve rimanere attivo; I punti di controllo C#, WaitAsync e UO.Wait gestiscono gli eventi.

## Parametri

- `Eventname` — Una stringa con uno dei cinque nomi: ChangeHitPoints, ChangeMana, ChangeStamina, Morte, SeeNewPlayer. Il caso non è importante; è accettabile il prefisso ev, ad esempio evChangeMana. Lo spazio bianco attorno ai bordi viene rimosso. Non esiste un catalogo numerico degli eventi; un nome arbitrario non crea un nuovo evento.

## Valore restituito

void - nessun valore. Chiamata su una linea separata, senza risultato var = e senza confronto con true/1. Il completamento della registrazione non conferma che il gestore è stato trovato, avviato o che il server ha eseguito un'azione. Se il nome della procedura non viene trovato nell'evento, la chiamata non avviene.

## Comportamento

- Entrambi gli argomenti sono obbligatori. L'abbonamento è ricorrente: le nuove modifiche rilevate causano nuovi tentativi di avvio. In uno script in esecuzione, un gestore viene assegnato a un nome di evento normalizzato; la nuova registrazione lo sostituisce e aggiorna lo snapshot iniziale. SetEventProc(event, "") annulla l'iscrizione nello stesso script. Per una reazione una tantum, usa SetEvent(event, true, false, "Handler").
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

### 1. Monitora i cambiamenti di integrità per 10 secondi - script diretto

**Parametri e flusso di esecuzione:**

- ChangeHitPoints osserva HP del suo personaggio. OnHealthChanged - nome del metodo sotto/sopra Main nello stesso file caricato. UO.Wait gestisce gli eventi; un secondo argomento vuoto disabilita la ripetizione.
- Il conduttore si limita ad avvisare e non seleziona automaticamente il trattamento. Quando si cambia HP 60 → 50 → 70 vengono eseguite due reazioni; Questo non è un contatore di visite.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Il monitoraggio del mana e della resistenza durante la preparazione è una funzione dello script

**Parametri e flusso di esecuzione:**

- evChangeMana e ChangeMana sono un evento. Esistono due abbonamenti indipendenti e due gestori diversi, non due gestori con lo stesso nome. Le soglie 20 e 10 possono essere modificate.
- L'attesa dura 5 secondi. Viene rilevato anche il ripristino delle risorse, ma non emette un avviso quando il valore è già superiore alla soglia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Nota i nuovi cellulari, quindi disabilita il monitoraggio - classe script

**Parametri e flusso di esecuzione:**

- SeeNewPlayer rileva la presenza di serial nell'insieme di cellulari caricato, incluso NPC. Caricare cinque creature contemporaneamente non garantisce cinque evocazioni.
- GetMobiles() - lettura separata del set effettivo, non ID dall'evento. Per selezionare un nemico sono necessarie condizioni esplicite; l'esempio non attacca intenzionalmente nessuno.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
