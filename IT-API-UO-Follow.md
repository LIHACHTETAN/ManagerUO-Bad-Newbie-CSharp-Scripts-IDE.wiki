# UO.Follow

[Funzioni interne e codice sorgente](IT-Runtime-Movement-Internals#follow-request)

Follow applica UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners e un’istantanea di SetBadLocation/SetBadObject. La distanza di avvicinamento 0 è valida anche per i personaggi ed è distinta da UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-firme-c"></a>
## Firme C#

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Abilita il tracciamento in background del carattere caricato/NPC o il movimento verso i punti X, Y, Z. Durante il movimento, il client controlla le condizioni di arresto trasmesse; lo script continua l'esecuzione immediatamente dopo la chiamata.

<a name="uo-follow-parametri"></a>
## Parametri

- `target` — Carattere seriale/NPC: int, stringa esadecimale/decimale, lasttarget o nome precedentemente salvato tramite AddObject. Queste non sono graphic/type o coordinate. Non puoi seguire te stesso o un oggetto. 0 smette di seguire. Senza argomenti, anche Follow() lo ferma; la vista non appare.
- `distance` — Tolleranza X/Y nelle celle: massima |dx| e |dy|. Per il carattere int 0..18, default 1; [UO.FollowAccuracyZ](IT-API-UO-FollowAccuracyZ) regola la tolleranza Z, che vale 16 per impostazione predefinita. Per il punto int 0..18, l'argomento è obbligatorio: 0 richiede X/Y esatti, 2 consente di fermarsi entro due celle; Z deve corrispondere esattamente. Un valore non valido non sostituisce il comportamento precedente.
- `running` - Valore compatibile con bool: true/1 - corsa, false/0 - camminata; l'impostazione predefinita è true. Rimangono i limiti di velocità del server, resistenza, paralisi e ostacoli. Il flag non accelera i passaggi del server.
- `stopConditions` — Matrice opzionale di condizioni di arresto: quarto argomento per carattere, sesto per coordinate. Ogni elemento è un array di esattamente tre valori [campo, confronto, soglia]. campo e confronto sono stringhe, la soglia è int/double; true/false (1/0) sono adatti per i flag. L'attivazione di QUALSIASI condizione viene terminata da Follow (OR). Un array vuoto non aggiunge condizioni. Il numero di elementi non è limitato agli elementi fissi 3/5/10, ma è limitato dalla memoria; Gli elenchi di grandi dimensioni vengono controllati in blocchi. I campi e le unità consentiti sono elencati di seguito; un campo sconosciuto, un operatore o un modulo di matrice non valido provoca un errore prima che il precedente Follow venga sostituito.
- `x` - Solo moduli con argomenti 5/6: coordinate del mondo intero sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono coordinate window/gump o serial. Non è previsto alcun trasferimento su un'altra carta.
- `y` - Solo moduli con argomenti 5/6: coordinate del mondo intero sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono coordinate window/gump o serial. Non è previsto alcun trasferimento su un'altra carta.
- `z` — Passa `"all"` come `z` per accettare qualsiasi altezza raggiungibile entro la distanza indicata da X e Y. Un valore numerico di Z imposta l’altezza di destinazione. La tolleranza `height` si applica solo a un valore numerico di Z.

<a name="uo-follow-valore-restituito"></a>
## Valore restituito

int 1 (true) — la modalità seguente è stata accettata dal client o è stata completata una richiesta di arresto; int 0 (false) - non è stato caricato alcun personaggio adatto, il giocatore non è disponibile/morto, il bersaglio non è visibile, la distanza non è corretta o il client non supporta la squadra. Questo non è il risultato dell'arrivo, né serial, né il numero di passi. In C# utilizzare if (risultato != 0) o if (risultato == 1); il risultato è di tipo int, non bool. Errori di tipo/nome oggetto sconosciuto possono causare un errore di script. Per le coordinate, 0 significa anche X/Y/Z non valido o tolleranza. 1 significa accettare solo l'attività in background; l'arrivo e la futura occupazione devono ancora essere confermati.

<a name="uo-follow-comportamento"></a>
## Comportamento

- Esattamente una modalità Follow per cliente: carattere o coordinate. Una chiamata riuscita sostituisce nuovamente la destinazione e i parametri. Una sfida fallita non annulla il goal precedente. Per seguire un personaggio, questi deve essere già nella lista dei Mobiles caricati entro ClientViewRange; il punto delle coordinate potrebbe essere più lontano dalla vista.
- Quando si raggiunge una certa distanza dal personaggio, la camminata si interrompe, ma la modalità rimane attiva e riprende il movimento quando il bersaglio si allontana. Vicino al punto fiduciale, l'attività viene completata se vengono soddisfatte la tolleranza X/Y e la Z esatta. Il comando non segnala una raggiungibilità garantita del percorso una volta lanciato.
- Una chiamata a `UO.Follow()` o `UO.Follow(0)` interrompe l’attività in corso. L’elenco degli ostacoli viene acquisito all’avvio di un percorso. I passi già inviati al server possono ancora essere completati.
- Follow(), Follow(0), MoverStop(), il movimento manuale del mouse/freccia, un nuovo percorso di script o il seguito del client standard interromperanno questa modalità. Anche TerminateAll/Terminate("all") lo ferma. L'annullamento di uno script proprietario ancora in esecuzione lo interrompe Follow.
- Un cambio di mappa o personaggio oppure la morte del giocatore termina entrambe le modalità. La perdita della connessione sospende il `Follow` avviato da uno script. Il movimento può riprendere sulla stessa mappa con lo stesso personaggio in vita se lo script è ancora in esecuzione e mantiene il controllo del movimento. Dopo l’accesso, il client cerca il bersaglio mancante tramite ID all’incirca ogni 250 ms, per un massimo di 5 secondi. Una volta caricato, il bersaglio deve essere a portata di vista. Se il bersaglio scompare con la connessione attiva, serve un nuovo `Follow`.
- La fine normale o l’annullamento dello script che ha avviato `Follow` interrompe il comando. Il movimento può proseguire dopo la chiusura dell’IDE o mentre lo script è in pausa. Per fermarlo prima della pausa, chiama `UO.Follow(0)`.
- Pathfinder calcola il percorso in blocchi nel flusso di gioco; una ricerca incompleta non viene riavviata. Per mobile il normale aggiornamento del percorso è limitato a 500 ms. Dopo un guasto o la conclusione di una rotta senza avvicinamento, i primi tre ritardi tra tentativi sono 1000 ms, quindi 2000, 4000 e un massimo di 5000 ms. Il contatore dei rimbalzi viene azzerato quando cambia il giocatore X/Y/Z o il bersaglio; la modifica del target può ridurre l'attesa fino a 500 ms. Non esiste un limite generale al numero di ripetizioni per un target mobile disponibile: la modalità può rimanere attiva senza spostarsi, quindi impostarla su trascorso o interromperla esplicitamente. L'attività di coordinate termina quando il percorso fallisce completamente.
- Campi distanza/tempo: distanza: distanza corrente dal bersaglio nelle celle max(abs(dx),abs(dy)); altezza - differenza assoluta Z in unità mondiali; trascorsi - millisecondi da quando questo Follow è stato accettato. distanza > 12 si ferma quando ci si sposta oltre 12 celle, trascorse >= 30000 - dopo 30 secondi. Un Follow ripetuto con successo riavvia nuovamente il conto alla rovescia.
- Lo stato del tuo personaggio: self.hp / self.mana / self.stam - valori attuali; self.hppercent / self.manapercent / self.stampercent - percentuali 0..100 dal massimo corrispondente. Massimo sconosciuto (<=0) significa valore sconosciuto: la condizione per questa caratteristica non viene attivata, piuttosto che ricevere il 0 fittizio.
- Campi logici per il tuo personaggio: self.poisoned (avvelenato), self.paralyzed (paralizzato), self.hidden (nascosto). Valori 1/0. Nell'array delle condizioni Follow, la regola per il campo "self.paralyzed" con l'operatore "=" e il valore true smette di seguire quando è paralizzato. Questo è il nome stringa del campo regola, non la variabile C# self.
- Campi obiettivo: target.dead - morto mobile, target.hidden - nascosto, target.visible - visibile al client (non CheckLOS), target.hp / target.hppercent - caricato HP/percent. Se HP max non è noto, la condizione HP fallisce. Il server può inviare la scala relativa HP del carattere di qualcun altro, quindi hppercent è più conveniente per questo.
- Campi target aggiuntivi: target.notorietà - status 0..7 (0 sconosciuto, 1 Innocente, 2 Alleato, 3 Grigio, 4 Criminale, 5 Nemico, 6 Assassino, 7 Invulnerabile); bersaglio.body — numerico graphic del corpo. Questi non sono vestiti type. Ad esempio target.notoriety != 2 interrompe il tracciamento quando viene perso lo stato di Alleato.
- Una copia delle condizioni viene acquisita quando viene richiamata, comprese le soglie numeriche. La modifica dell'array/variabile di origine non aggiorna la modalità; ripeti Follow con il nuovo array. La modalità annullata non riprende automaticamente quando la condizione non è più soddisfatta.
- Le condizioni vengono controllate sia durante il movimento che quando il personaggio è già vicino al bersaglio. Un elenco regolare di un massimo di 64 elementi viene controllato in un frame di gioco, il controllo successivo non avviene prima di 250 ms. Un elenco più ampio: 64 elementi per fotogramma, quindi una pausa 250 ms. Il campo trascorso potrebbe fermarsi oltre la soglia per la durata del controllo/frame: non è un timer preciso.
- Finché non viene completato il primo controllo dell'intero elenco, non inizia un nuovo percorso. Se la condizione è già soddisfatta, Follow restituirà 1 per la richiesta accettata, quindi si fermerà all'aggiornamento senza il primo passaggio. Potrebbero essere già stati inviati pacchetti di passi del movimento precedente.
- Le nuove condizioni non disabilitano i motivi di stop obbligatori: perdita di bersaglio/giocatore/mappa, morte del giocatore, cancellazione del proprietario, Terminate tutto e movimento manuale/altro. Il codice dello script non viene eseguito nel thread del gioco; Vengono controllati solo i valori locali elencati.
- Forme di coordinate: Follow(x,y,z,distanza,corsa) e Follow(x,y,z,distanza,corsa,stopConditions). I primi cinque argomenti sono obbligatori. Follow(x,y,z) non è una scorciatoia per le coordinate: i tre argomenti significano comunque target,distanza,corsa.
- In modalità coordinate, la distanza nella condizione indica la distanza X/Y rimanente dal punto, l'altezza è la differenza assoluta dalla sua Z; trascorso e tutti i self.* funzionano come al solito. I campi target.* non sono validi: il punto non ha HP, corpo o stato. Il tentativo di passarli provoca un errore di script finché la vecchia modalità non viene sostituita.
- Le condizioni vengono controllate prima del primo percorso, durante il suo calcolo e mentre il personaggio si muove. L'attivazione di qualsiasi condizione rimuove l'attività e cancella il percorso ad essa appartenente. La frequenza e l'elaborazione di elenchi di grandi dimensioni sono le stesse che seguono un carattere; i passaggi già inviati al server potrebbero essere completati.
- L'attività di coordinate termina quando viene raggiunto il punto oppure la ricerca e il movimento falliscono/terminano senza raggiungerlo. Non vengono attivati ​​tentativi infiniti fino a un punto irraggiungibile. I normali ricalcoli interni di Pathfinder per gli ostacoli vengono mantenuti. Una volta completata, l'abbandono della posizione non riprende l'attività.
- Se Pathfinder ha già inviato gli ultimi passaggi e completato il percorso, ma tali passaggi sono ancora in esecuzione/in attesa di conferma, l'attività continua a verificare le condizioni. La coda dei passaggi inviati in sé non viene cancellata: deve essere elaborata dal normale meccanismo di spostamento e conferma del server.
- La lista può essere assemblata tramite List.Add a DO ... fine del ciclo o FOR e poi passata una volta a checks.ToArray() come ultimo argomento della forma appropriata. Non è necessario richiamare nuovamente Follow ad ogni iterazione: questo sostituisce la modalità e azzera il tempo trascorso. Il numero di righe non è limitato a un numero limitato, ma l'insieme di campi supportati è limitato ai campi elencati sopra.
- After 2000 ms without changing X/Y/Z player mobile-Follow can re-request a path to a stationary target. Il controllo viene eseguito solo quando si verifica la scadenza successiva, al di fuori della ricerca, dopo il rilascio di Player.Steps e della coda Walker e quando è consentito il passaggio successivo. There is no cost to moving at a slow pace and waiting for confirmations; I passaggi inviati non vengono cancellati. La coordinata Follow non lancia tale ripetizione infinita esterna: il ripristino del suo percorso è gestito dal Pathfinder limitato.
- Quando restano passi sul percorso verso un personaggio o un punto X/Y/Z e la destinazione è ancora da raggiungere, il client misura il tempo in cui è pronto a inviare un passo. Se per 2 secondi in questo stato nessun passo entra nella coda di invio, il client ricalcola il percorso dalla posizione corrente verso la stessa destinazione. Il tempo si conta quando la cadenza di movimento consente un passo e non sono in corso pause, risincronizzazioni, ricerche del percorso, richieste di movimento in attesa o animazioni di un passo. Il client gestisce separatamente il rifiuto di un passo da parte del server.
- Il Pathfinder generale memorizza fino a 8 divieti direzionali temporanei X/Y/Z per 2000 ms, solo in caso di movimento rifiutato della corrispondente richiesta attiva. Rotazione, sequenza sconosciuta, risincronizzazione e richiesta vecchia/estranea non creano tale divieto. Una nuova richiesta esterna e la perdita del contesto mappa/giocatore li cancella. La ricerca della geometria caricata tenta di aggirare la transizione; non conosce tutti gli ostacoli del server. Senza modificare X/Y/Z del giocatore, sono consentiti fino a 8 ricalcoli interni con una pausa di almeno 40 ms. Non esiste un percorso completo oppure il budget è esaurito: il percorso termina. L'attività coordinata viene quindi completata dopo l'elaborazione dei passaggi inviati; mobile-Follow potrebbe riprovare a causa del ritardo.
- Il controller confronta il numero della propria richiesta di movimento, non il fatto AutoWalking: la fine naturale del percorso non è considerata un comando estraneo. StopOwnedPath trasferisce il numero memorizzato a StopAutoWalkIfRequestGeneration. La nuova richiesta esterna termina la vecchia Follow; fermarlo non cancella il nuovo percorso di qualcun altro.

<a name="uo-follow-script-c-autonomi"></a>
## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-follow-esempio-semplice"></a>
### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-corri-dietro-allultimo-bersaglio-script-diretto"></a>
### 1. Corri dietro all'ultimo bersaglio: script diretto

**Parametri e flusso di esecuzione:**

- leader — serial dell'ultimo bersaglio. L'unità conferma l'accettazione del regime, non l'arrivo. Dopo la fine del metodo, la modalità continua a funzionare fino all'arresto/perdita del bersaglio.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-cammina-per-tre-caselle-e-poi-fermati-funzione-dello-script"></a>
### 2. Cammina per tre caselle e poi fermati: funzione dello script

**Parametri e flusso di esecuzione:**

- UO.Wait viene misurato in millisecondi. Follow(0) disattiva la modalità follow generale; i successivi movimenti del bersaglio non causano più movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-limita-il-tempo-di-viaggio-e-garantisci-di-disattivarlo---classe-scenario"></a>
### 3. Limita il tempo di viaggio e garantisci di disattivarlo - classe scenario

**Parametri e flusso di esecuzione:**

- distanza=2, corsa=true; aspettative massime di 20 oltre 500 ms. Exists verifica la presenza di un oggetto, ma non la raggiungibilità del percorso. `finally` interrompe la modalità durante l'uscita/errore normale; La cancellazione di emergenza del proprietario viene inoltre gestita dal cliente.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-fermati-per-distanza-hp-o-tempo---script-diretto"></a>
### 4. Fermati per distanza, HP o tempo - script diretto

**Parametri e flusso di esecuzione:**

- Arresto per QUALSIASI condizione: il bersaglio è più lontano di 12 celle O il nostro HP non sono trascorsi più di 40% O 30 secondi. Questo non è AND. StopWhen è fornito per intero, può essere incluso in Include. Uno significa accettazione, non arrivo.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-aggiungi-condizioni-tramite-un-elenco-senza-una-dimensione-predefinita---funzione-script"></a>
### 5. Aggiungi condizioni tramite un elenco senza una dimensione predefinita - funzione script

**Parametri e flusso di esecuzione:**

- Ci fermiamo se il bersaglio è scomparso/morto/non è più alleato, non è rimasta più di 5 resistenza o se la differenza in Z ha superato 16. false significa camminare. ToArray passa un elenco di righe di condizione; la dimensione non è specificata in anticipo. Se il bersaglio non è più un alleato, il movimento non inizierà.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-seguilo-finché-non-ti-avvicini-quindi-disattiva-completamente-la-modalità---classe-scenario"></a>
### 6. Seguilo finché non ti avvicini, quindi disattiva completamente la modalità - classe scenario

**Parametri e flusso di esecuzione:**

- Distanza mantenuta 1, condizione di arresto <=3; controllando ogni 250 ms potresti notare un risultato ritardato. Timeout 15000 ms non consente il tracciamento indefinitamente. Restituire Follow significa comunque accettare, non raggiungere i tre quadrati.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-raccogli-le-condizioni-in-do--fine-del-ciclo-stop-allo-stato-5-o-6---script-diretto"></a>
### 7. Raccogli le condizioni in DO ... fine del ciclo: stop allo stato 5 o 6 - script diretto

**Parametri e flusso di esecuzione:**

- mentre raccoglie una condizione separata per ciascun elemento status. Fermati allo stato 5 OR 6, possiedi HP <=40% OR dopo 30000 ms. Gli stati vuoti salteranno il ciclo, ma rimarranno le due condizioni successive. Aggiungi nuove righe fino a Follow; una successiva modifica alla Lista non modifica la copia già installata. Per i controlli dei precedenti, non è necessario ripetere il corpo del ciclo.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-proprie-espressioni-alla-fine-del-ciclo-until-e-una-fermata-obbligatoria-a-finalmente---funzione-dello-script"></a>
### 8. Proprie espressioni alla fine del ciclo UNTIL e una fermata obbligatoria a Finalmente - funzione dello script

**Parametri e flusso di esecuzione:**

- StopEscort(leader, startedAt) restituisce bool compatibile 1/0: bersaglio oltre 12 celle O proprio HP <=30 O 30 secondi sono trascorsi. Aggiungi || (un'altra_condizione); Per una combinazione obbligatoria di due controlli, utilizzare (condizioneA && condizioneB). Sconosciuto HP può essere letto come 0; l'esempio quindi si rifiuta di iniziare. Mentre lo script è in esecuzione, controlla le espressioni circa ogni 250 ms; sospendere lo script sospende questi controlli. Infine invia un arresto in caso di uscita/errore normale; La cancellazione del proprietario viene inoltre tracciata dal cliente. Se il target è scomparso e il client si è già fermato Follow, questo ciclo terminerà alle sue condizioni, non oltre il controllo del timeout. Per lavorare dopo la fine del metodo, utilizzare il quarto argomento, come negli esempi precedenti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-esegui-fino-alla-classe-di-script-x-y-z-esatta"></a>
### 9. Esegui fino alla classe di script X, Y, Z esatta

**Parametri e flusso di esecuzione:**

- Cinque argomenti: X=1445, Y=1690, Z=0, tolleranza X/Y=0, esegui. Il reso 1 significa accettazione, non arrivo già completato. Una volta lì, l'attività si spegnerà completamente. Per interrompere manualmente in anticipo, chiamare UO.Follow(0).

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-fino-a-un-punto-con-una-fermata-secondo-il-tuo-hp-paralisi-o-tempo---uno-script-diretto"></a>
### 10. Fino a un punto con una fermata secondo il tuo HP, paralisi o tempo - uno script diretto

**Parametri e flusso di esecuzione:**

- A HP <=40%, paralisi, o dopo 30 secondi, il client interrompe il suo percorso attuale. Altrimenti, l'attività terminerà entro due celle X/Y di (1445,1690), rigorosamente a Z=0. I controlli continuano sia durante la ricerca del percorso che durante lo spostamento; Questo non è un controllo una tantum prima dell'inizio. target.* non si applica qui.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-andare-al-dunque-ma-terminare-la-scorta-tre-celle-prima-è-una-funzione-della-sceneggiatura"></a>
### 11. Andare al dunque, ma terminare la scorta tre celle prima è una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- distance=0 nella chiamata specifica un arrivo esatto, ma la condizione distance<=3 termina l'attività prima, quando il controllo successivo rileva tale distanza. false significa camminare. Anche la differenza Z>16 o 20000 ms interrompe l'attività. La direzione non garantisce la percorribilità; sostituire l'offset con il punto del percorso.

<a name="uo-follow-velocità-di-guida-standard"></a>
## Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-implementazione-del-comando"></a>
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**Parametri:** `target` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Parametri:** `target` (Any), `distance` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Parametri:** `target` (Any), `distance` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Parametri:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## Altezza automatica

Passa `"all"` come `z` per accettare qualsiasi altezza raggiungibile entro la distanza indicata da X e Y. Un valore numerico di Z imposta l’altezza di destinazione. La tolleranza `height` si applica solo a un valore numerico di Z.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
