# UO.MoveXYZ

[Funzioni interne e codice sorgente](IT-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-firme-c"></a>
## Firme C#

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Sposta il personaggio in un punto del mondo con tolleranze orizzontali e verticali separate.

<a name="uo-movexyz-parametri"></a>
## Parametri

- `x` - Richiesto int: coordinate mondiali della destinazione X, 0..65535, sulla mappa corrente. Non la coordinata gump.
- `y` - Richiesto int: coordinate mondiali della destinazione Y, 0..65535, sulla mappa corrente.
- `z` - Obbligatorio int: altitudine mondiale target -128..127. Questa è l'altezza della superficie, non il numero del piano.
- `accuracyXY` — Richiesto int. Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in questa tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.
- `accuracyZ` — Richiesto int. Tolleranza altezza: abs (Z effettiva - Z richiesta), limitata da 0..255. Lo zero richiede un'altitudine precisa; 255 disabilita virtualmente il limite Z.
- `running` — Flag booleano obbligatorio. true/1 — richiesta di esecuzione, false/0 — passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.
- `timeout` - Limite di attesa opzionale in millisecondi; un argomento mancante, 0 e un valore negativo indicano l'assenza di questo limite aggiuntivo. Il conto alla rovescia inizia dopo che il percorso è stato accettato per l'esecuzione; questo non è un limite rigido alla durata dell'intera chiamata insieme alla preparazione del percorso.
- `maxSteps` — Limite opzionale dei cambiamenti di posizione osservati, non dei pacchetti di rete. 0/negativo/assente - senza questo limite. Potrebbero essere necessari diversi passaggi tra i sondaggi, quindi questo non è un contatore di cellule accurato.
- `avoidMobiles` — Flag opzionale: true impedisce di passare attraverso i caratteri presi in considerazione; false consente il tentativo. Senza argomento, viene utilizzato moveThroughNPC. Il server potrebbe ancora negare l'accesso.
- `openDoors` — Flag opzionale per l'apertura delle porte lungo il percorso. Senza argomento, viene utilizzato moveOpenDoor; true non fornisce l'accesso alle porte chiuse.

<a name="uo-movexyz-valore-restituito"></a>
## Valore restituito

int 1 - al termine del controllo il personaggio si trova nella tolleranza data X/Y/Z, anche quando era già lì prima della sfida. int 0 - coordinate non valide, lancio fallito, punto non raggiunto o condizione di arresto attivata. Non è il numero di passi o serial; In caso di cancellazione d'emergenza, la procedura viene interrotta invece di tornare normalmente 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-movexyz-comportamento"></a>
## Comportamento

- Come funziona, passo 1: controlla le coordinate, la connessione configurata e le condizioni di durata. Se il carattere è già all'interno di accuracyXY e accuracyZ, ritorna immediatamente 1 senza un nuovo percorso.
- Passo 2: costruisce un percorso sulla mappa corrente tenendo conto dell'altezza della superficie, degli ostacoli e delle condizioni di passaggio selezionate. La modalità ottimizzata è abilitata nel comando qui; Non è necessario passare tale parametro a MoveXYZ.
- Passo 3: inizia a camminare o correre lungo il percorso e attende il risultato nella procedura corrente. La riga successiva alla chiamata viene eseguita al termine; l'interfaccia client continua a funzionare.
- Passo 4: Se un passo fallisce o si verifica un nuovo ostacolo, il cliente può ricalcolare il percorso dalla posizione attuale. I tentativi sono limitati. Quando si verifica un timeout o viene raggiunto il limite dei movimenti osservabili oltre il target, il movimento si ferma con 0.
- Passaggio 5: al termine del movimento, confronta gli effettivi X/Y/Z del cliente con il target. Sono obbligatori sia abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY che abs(Z-z)<=accuracyZ. Ad esempio, per il target 1279/540/20 con tolleranze 1 e 2 X=1278..1280, Y=539..541 sono adatti, Z=18..22.
- La forma minima contiene sei argomenti: UO.MoveXYZ(1279,540,20,1,2,true). Ulteriori argomenti vengono aggiunti a destra nell'ordine timeout, maxSteps, avoidMobiles, openDoors. Per specificare openDoors è necessario superare anche le posizioni precedenti; gli spazi vuoti tra le virgole non sono supportati.
- Il percorso appartiene alla procedura che lo ha avviato: il suo arresto di emergenza annulla il rimanente percorso automatico. Se un'altra corsa o un altro utente ha già sostituito il percorso, l'annullamento del proprietario precedente non influisce sul nuovo percorso. I passaggi già inviati non vengono richiamati.
- SetBadLocation e SetBadObject vengono utilizzati come istantanea dei divieti del runtime corrente quando viene avviato il percorso. Vengono salvati durante il ricalcolo interno. La modifica o la cancellazione degli elenchi influisce sul percorso successivo, anziché sovrascriverne uno già in corso.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- il timeout viene conteggiato dopo l'accettazione della richiesta e comprende le successive porzioni di ricerca e ricalcolo. Il 1/0 finale controlla le coordinate effettive, non solo la disponibilità del percorso.
- Il risultato tiene conto della posizione locale del cliente; è ancora possibile la successiva correzione del server. L'esecuzione di comandi di movimento concorrenti da routine diverse modifica il percorso generale del personaggio.
- Le impostazioni moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost e moveBetweenTwoCorners influiscono sulle prestazioni. Gli espliciti avoidMobiles/openDoors sovrascrivono i valori corrispondenti per questa chiamata.
- Il risultato 0 non indica la causa esatta. Controlla le coordinate, la connessione, la resistenza e il registro; non ripetere il movimento all'infinito senza UO.Wait e un limite di tentativi.
- Il bridge principale registra il numero di richiesta, le istanze del giocatore/Pathfinder/della mappa e l'indice della mappa. Una nuova richiesta, cambio di contesto o rifiuto definitivo dà 0; il controllo viene ripetuto dopo la lettura delle coordinate. Timeout e maxSteps interrompono solo la richiesta salvata, non una nuova rotta straniera. Temporaneamente Bloccato, mentre il recupero è ancora attivo, non perde il possesso: l'attesa continua. Per il bridge legacy esterno senza IApiMovementOwnershipBridge, viene mantenuto il meccanismo compatibile precedente.
- Quando restano passi sul percorso verso il punto richiesto e la destinazione è ancora da raggiungere, il client misura il tempo in cui è pronto a inviare un passo. Se per 2 secondi in questo stato nessun passo entra nella coda di invio, il client ricalcola il percorso dalla posizione corrente verso la stessa destinazione. Il tempo si conta quando la cadenza di movimento consente un passo e non sono in corso pause, risincronizzazioni, ricerche del percorso, richieste di movimento in attesa o animazioni di un passo. Solo una risposta effettiva del server conferma o rifiuta un passo inviato. Il `timeout` impostato, il limite `maxSteps` o un arresto manuale possono terminare prima il comando.
- Il Pathfinder generale memorizza fino a 8 divieti direzionali temporanei X/Y/Z per 2000 ms, solo in caso di movimento rifiutato della corrispondente richiesta attiva. Rotazione, sequenza sconosciuta, risincronizzazione e richiesta vecchia/estranea non creano tale divieto. Una nuova richiesta esterna e la perdita del contesto mappa/giocatore li cancella. La ricerca della geometria caricata tenta di aggirare la transizione; non conosce tutti gli ostacoli del server. Senza modificare X/Y/Z del giocatore, sono consentiti fino a 8 ricalcoli interni con una pausa di almeno 40 ms. Non esiste un percorso completo oppure il budget è esaurito: il percorso termina. L'attività coordinata viene quindi completata dopo l'elaborazione dei passaggi inviati; mobile-Follow potrebbe riprovare a causa del ritardo.

<a name="uo-movexyz-script-c-autonomi"></a>
## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-movexyz-esempio-semplice"></a>
### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-cella-vicina-alla-stessa-altezza---scrittura-diretta"></a>
### 1. Cella vicina alla stessa altezza - scrittura diretta

**Parametri e flusso di esecuzione:**

- x/y/z è il punto target. accuracyXY=0 e accuracyZ=0 richiedono una posizione precisa.
- correre=false - camminare. Se la superficie adiacente ha un'altezza diversa, il risultato potrebbe essere 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-avvicinarsi-ad-un-punto-allaltezza-richiesta-e-verificare-il-risultato---funzione-script"></a>
### 2. Avvicinarsi ad un punto all'altezza richiesta e verificare il risultato - funzione script

**Parametri e flusso di esecuzione:**

- Preparazione: il personaggio deve essere nel gioco e il punto deve esistere sulla mappa corrente. 1279/540/20 sono coordinate di allenamento: sostituiscile con il tuo punto disponibile, inclusa l'altezza effettiva della superficie.
- 1. destinationX=1279 è il primo argomento, la coordinata mondiale X del bersaglio.
- 2. destinationY=540 è il secondo argomento, la coordinata mondiale Y del bersaglio.
- 3. destinationZ=20 — terzo argomento, altezza. La squadra deve trovare un passaggio o una scala; il valore 20 di per sé non si trasferisce al pavimento.
- 4. accuracyXY=1 ti consente di finire entro una cella lungo ciascuna coordinata orizzontale. È adatta anche la cella diagonalmente adiacente.
- 5. accuracyZ=2 consente altezze da 18 a 22 compreso. Una corrispondenza X/Y su un altro piano non è sufficiente per avere successo.
- 6. running=true richiede esecuzione. Per camminare, sostituisci true con false.
- 7. timeout=8000 limita l'attesa dopo l'inizio del percorso a otto secondi. Trascorso questo tempo, mentre il movimento è ancora in corso, il comando lo ferma e restituisce 0.
- 8. maxSteps=100 limita il numero di cambiamenti di posizione osservati. Questo non è il numero esatto di quadrati attraversati; possono verificarsi più passaggi tra i sondaggi.
- 9. avoidMobiles=true impedisce di passare attraverso i caratteri presi in considerazione nel calcolo del percorso.
- 10. openDoors=true consente tentativi di aprire porte lungo il percorso. Questo flag non aggira una porta chiusa o le restrizioni del server.
- raggiunto riceve int 1 o 0 al termine della chiamata. se raggiunto == 1 esegue il ramo con successo; altrimenti gestisce il mancato raggiungimento dell'obiettivo senza ripetere all'infinito il comando.
- L'ultima riga stampa l'attuale X/Y/Z per il controllo. Se la procedura si interrompe, non verranno eseguite ulteriori righe, incluso questo output.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-correre-con-limiti-e-divieto-di-aprire-le-porte---classe-scenario"></a>
### 3. Correre con limiti e divieto di aprire le porte - classe scenario

**Parametri e flusso di esecuzione:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 dei movimenti osservati, avoidMobiles=true e openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-funzione-già-pronta-con-commenti-allinterno-dello-script---script-diretto"></a>
### 4. Funzione già pronta con commenti all'interno dello script - script diretto

**Parametri e flusso di esecuzione:**

- Le righe con # sono commenti C#: vengono salvate durante la copia e non vengono eseguite. L'esempio contiene entrambe le parti necessarie: la funzione GoToPoint e la procedura eseguibile Main.
- Tutti e sei i parametri GoToPoint vengono passati a MoveXYZ senza modifiche. All'interno della funzione sono specificati quattro parametri aggiuntivi: 8000 ms, 100 cambiamenti di posizione osservati, spostamento dei caratteri e apertura della porta.
- Allo scopo sono adatti 1279/540/20 con tolleranze 1/2 X=1278..1280, Y=539..541, Z=18..22. Un punto ad un'altra quota oltre 18..22 non è considerato raggiunto.
- Questo è un wrapper attorno al comando reale e non una seconda implementazione del pathfinding nello script. Non chiama un GetPathArray extra e non attiva infiniti tentativi. Se non viene raggiunto, la procedura chiamante riceve 0 e sceglie un'ulteriore azione.

<a name="uo-movexyz-velocità-di-guida-standard"></a>
## Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-implementazione-del-comando"></a>
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
