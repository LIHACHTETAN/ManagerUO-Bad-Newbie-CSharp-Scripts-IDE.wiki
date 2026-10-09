# UO.NewMoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sposta il personaggio in X/Y, attende la fine e controlla il raggiungimento dell'obiettivo; supporta restrizioni aggiuntive e callback.

## Sintassi esatta

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

## Parametri

- `Xdst` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `x` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `Ydst` — Coordinate mondiali di destinazione Y, 0..65535.
- `y` — Coordinate mondiali di destinazione Y, 0..65535.
- `Optimized` — TRUE - modalità normale di ricerca e controllo del percorso da seguire; FALSE - euristica ridotta e controllo del passo più vicino. FALSE non disabilita l'evitamento degli ostacoli.
- `Accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in tale tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y esatto.
- `Running` — TRUE/1 - richiesta di esecuzione, FALSE/0 - passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.
- `StepCallback` — Nome SUB/funzione opzionale come stringa. Riceve gli x,y,z effettivi come tre Integer dopo un cambiamento di posizione notato; Puoi immediatamente eseguire operazioni aritmetiche su di essi. 0 o una stringa vuota disconnette la chiamata. Unit o un risultato numerico diverso da zero continua a muoversi; 0 si ferma. Un altro numero diverso da zero invece di un nome è un errore.
- `timeout` — Limite di timeout opzionale in millisecondi; un argomento mancante, 0, e un valore negativo indicano l'assenza di questo limite aggiuntivo.
- `maxSteps` — Un limite facoltativo ai cambiamenti di posizione osservati, non ai pacchetti di rete. 0/negativo/assente - senza questo limite. Potrebbero essere necessari diversi passaggi tra i sondaggi, quindi questo non è un contatore di cellule accurato.
- `maxDistance` — Un limite opzionale sulla distanza iniziale max(abs(dx),abs(dy)) al target. 0/assenza lo disabilita. Questa non è la deviazione consentita durante l'attraversamento e non la lunghezza del percorso trovato.
- `AccuracyZ` — Tolleranza altezza: abs(Z effettivo - Z richiesto), limitato da 0..255. Lo zero richiede un'altitudine precisa; 255 disabilita essenzialmente la limitazione Z. Per NewMoveXY, il bersaglio Z è uguale allo Z del personaggio quando evocato; la tolleranza predefinita è 255.
- `avoidMobiles` — Flag opzionale: TRUE impedisce il passaggio dei caratteri contati; FALSE permette il tentativo. Senza argomenti, viene utilizzato moveThroughNPC. Il server potrebbe ancora negare l'accesso.
- `openDoors` — Bandiera opzionale per l'apertura delle porte lungo il percorso. Senza argomenti, viene utilizzato moveOpenDoor; TRUE non fornisce l'accesso alle porte chiuse.
- `stopOnStuck` — TRUE termina il movimento con 0 se dopo la pianificazione circa 1000 ms X/Y/Z non sono cambiati. Le porzioni attive di ricerca e ricalcolo reimpostano questo timer; timeout separato continua a funzionare. FALSE predefinito.

## Restituisce

Integer 1 - al termine del controllo, il personaggio si trova nella tolleranza X/Y/Z data, anche quando era già lì prima della sfida. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto o condizione di arresto attivata. Questo non è il numero di passi o serial; In caso di cancellazione di emergenza, la procedura viene interrotta invece di restituire normalmente 0.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Il percorso completo A* viene creato prima del primo passaggio, in brevi porzioni tra gli aggiornamenti del client. Quando Optimized=TRUE vengono selezionate le seguenti celle 4 del percorso; a FALSE - il passo più vicino. Questo è un controllo del percorso già calcolato e non della distanza dell'intero percorso e non dei cursori della deviazione quando si sposta il mouse.
- Un guasto del server DenyWalk o un nuovo ostacolo richiede un ricalcolo dalla posizione corrente dopo aver completato la coda di passaggi. Il numero di ripetizioni e la frequenza di ricalcolo sono limitati; la mancanza di percorso può terminare il movimento con 0.
- Il percorso appartiene alla procedura che lo ha avviato: il suo arresto di emergenza annulla il rimanente percorso automatico. Se un'altra corsa o un altro utente ha già sostituito il percorso, l'annullamento del proprietario precedente non influisce sul nuovo percorso. I passaggi già inviati non vengono richiamati.
- SetBadLocation e SetBadObject vengono applicati come istantanea dei divieti attuali di runtime quando viene avviato il percorso. Vengono salvati durante il ricalcolo interno. La modifica o la cancellazione degli elenchi influisce sul percorso successivo, anziché sovrascriverne uno già in corso.
- Dopo aver accettato la richiesta, la chiamata attende nel thread dello script. La ricerca iniziale e il ricalcolo vengono eseguiti sul flusso di gioco in porzioni: un massimo di espansione del nodo 32 e un budget debole di circa 1 ms per porzione. Un controllo cellulare complesso o una lettura della carta possono superare questo budget. Tra una porzione e l'altra il client continua ad aggiornarsi; il limite di ricerca completo rimane i nodi 10000.
- timeout viene conteggiato dopo l'accettazione della richiesta e comprende le successive porzioni di ricerca e ricalcolo. stopOnStuck non considera una ricerca funzionante come un carattere bloccato; Una volta completata la pianificazione, non verrà più presa in considerazione alcuna modifica della posizione. Lo 1/0 finale verifica le coordinate effettive e non solo la preparazione del percorso.
- Il risultato tiene conto della posizione locale del cliente; è ancora possibile la successiva correzione del server. L'esecuzione di comandi di movimento concorrenti da routine diverse modifica il percorso generale del personaggio.
- Le impostazioni moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost e moveBetweenTwoCorners influiscono sulle prestazioni. avoidMobiles/openDoors espliciti sovrascrivono i valori corrispondenti per questa chiamata.
- Il risultato 0 non indica la causa esatta. Controlla le coordinate, la connessione, la resistenza e il registro; non ripetere il movimento all'infinito senza WAIT e un limite di tentativi.
- Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.
- Il Pathfinder condiviso conserva al massimo 8 esclusioni temporanee di passaggi diretti X/Y/Z per 2000 ms, ricavate solo da passi di movimento rifiutati della richiesta attiva. Rotazioni, sequenze sconosciute, risincronizzazioni e richieste vecchie o altrui non creano questo indizio. Nuove richieste esterne o un contesto mappa/giocatore invalidato lo cancellano. La geometria caricata permette di tentare un aggiramento, senza conoscere tutti gli ostacoli del server. Senza progresso X/Y/Z del giocatore sono consentiti al massimo 8 ricalcoli interni, distanti almeno 40 ms. Un percorso incompleto o il budget esaurito termina il tragitto. Il compito a coordinate finisce dopo i passi inviati; Follow mobile può riprovare dopo la propria attesa.

### Funzioni interne: dalla chiamata al risultato

Di seguito è riportata la catena di clienti effettiva. Questa è una descrizione delle funzioni interne C# e non dei comandi BASIC aggiuntivi. Le funzioni trigger di esempio, incluse GoToPoint e AfterStep, sono dichiarate nella loro interezza nella sezione Esempi.

#### 1. CompactNewMoveXY

Analizza gli argomenti posizionali 5..13. Prende il target Z dalla posizione corrente, controlla il nome callback; i limiti mancanti sono 0, accuracyZ 255 predefinito.

Trasferisce i valori preparati a MoveToCanonical. Questo è un metodo C# interno; il suo nome non può essere chiamato come comando UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactNewMoveXY`.

#### 2. MoveToCanonical

MoveToCanonical legge LastMovementRequestId dopo l’accettazione di MoveTo. IsMovementRequestCurrent controlla identificatore/contesto; recupero attivo e Completed sono validi, Blocked finale/Cancelled/Invalidated no. StopMovementRequest controlla identificatore/contesto prima di StopAutoWalkIfRequestGeneration. Una meta già raggiunta non crea una richiesta.

Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Passa i parametri dal thread dello script al thread del gioco tramite Invoke. Crea un'istantanea SetBadLocation/SetBadObject, chiama Pathfinder.WalkTo e ricorda la generazione del percorso per la cancellazione del proprietario.

Restituisce 1 se WalkTo ha accettato il percorso, altrimenti 0. Questo è un risultato intermedio: la squadra stessa sta ancora aspettando il completamento e controllando l'obiettivo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

Accetta target, tolleranza, camminata/corsa, regole di porta/angolo/personaggio, costi e divieti. Rifiuta la mancanza di carattere, la paralisi e la resistenza insufficiente. Interrompe il percorso precedente, cancella la ricerca, seleziona la partenza, salva i parametri.

Le chiamate dallo script, dall'interfaccia, dal follower e dalla richiesta del server includono incremental: BeginPathSearch prepara la ricerca, AdvancePathSearch esegue la prima parte. true può indicare una ricerca in sospeso accettata; il movimento inizia solo dopo un viaggio completo. La vecchia modalità sincrona C# viene mantenuta per compatibilità con la PluginHost nativa.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

Non ci sono argomenti. Reimposta i nodi utilizzati, gli indici di stato aperto/chiuso, la coda di priorità, gli slot liberi e la lunghezza del percorso.

Non esiste alcun valore di ritorno. Gli oggetti del nodo già allocati vengono riutilizzati; ciò riduce le riallocazioni di memoria ma non modifica la velocità effettiva.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

Non ci sono argomenti. Ottiene GetEndPosition: la posizione dopo i passaggi già in coda e la direzione corrente.

Salva la partenza X/Y/Z/direzione e mappa. Quando si ricalcola ProcessAutoWalk, si attende prima che la coda si liberi; se la posizione iniziale o la mappa cambia tra una porzione e l'altra, la ricerca riprende dal punto corrente.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

Accetta maxNodes. Wrapper compatibile sincrono: chiama BeginPathSearch, quindi AdvancePathSearch fino al completamento. Le chiamate client di base utilizzano blocchi tramite ProcessAutoWalk e non chiamano questo wrapper.

true - viene creato il percorso completo; false - percorso non trovato entro i limiti. Questa modalità C# può occupare l'intera ricerca in una sola chiamata e viene salvata per il contratto di plug-in nativo esistente.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

Accetta maxNodes generale. Cancella il flag del risultato, crea un nodo iniziale con X/Y/Z/direzione, imposta il punteggio e salva la posizione di ricerca corrente.

Non esiste alcun valore di ritorno: lo stato diventa pending. Se l'inizio rientra già nelle tolleranze X/Y/Z, salva immediatamente il percorso a un punto e lo stato di successo. Nessun pacchetto di movimento viene inviato qui.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

Nessun argomento: continua la ricerca salvata. Espande il massimo 32 del nodo fino a OpenNodes/FindCheapestNode. Dopo circa 1 ms ritorna tra le espansioni, lasciando la coda, i genitori e il nodo corrente per il prossimo aggiornamento.

Quando si recupera un bersaglio, ripristina l'intero percorso lungo Parent, compreso l'inizio, e segna il successo. Quando la coda o il limite totale è esaurito, segnala un errore. Lascia pending fino al completamento. Il budget temporale è morbido: l'attuale espansione e lettura della geometria termina per prima.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

Accetta l'attuale PathNode. Prova otto direzioni attraverso CanWalk. Se il controllo cambia direzione invece di quella richiesta, tale vicino non viene aggiunto.

Per un vicino valido, chiama AddNodeToList; true significa che almeno un'aggiunta non ha segnalato un overflow. Questo non è un segno del raggiungimento dell’obiettivo finale.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

Accetta la direzione e X/Y/Z tramite il collegamento. GetNewXY seleziona una cella adiacente; CalculateNewZ controlla altezze e oggetti, quindi tiene conto delle regole dell'angolo diagonale.

Restituisce la pervietà bool e può cambiare direzione/coordinate. Pertanto, OpenNodes e ValidatePathLookahead controllano non solo true, ma anche la coincidenza con la direzione e il punto richiesti.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

Accetta la direzione numerica, X e Y come riferimento. Secondo la tabella delle direzioni, aggiunge un offset di una cella.

Modifiche X/Y; non invia nulla al server e non controlla altezze o ostacoli.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

Accetta destinazione X/Y, origine Z per riferimento e direzione. Tiene conto del divieto di cella applicato e della modalità personaggio: normale, morto/GM, volante o cavalluccio marino. CalculateMinMaxZ calcola i limiti dell'ascensore, CreateItemList raccoglie superfici e ostacoli.

Controlla la distanza e la superficie consentite, in caso di esito positivo, scrive il Z appropriato e restituisce true. false significa che non è consentito il pass locale; il server potrebbe avere regole aggiuntive.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

Ottiene i limiti dell'altezza di riferimento, le coordinate/altezza, la direzione e la modalità di movimento. Sulla base della cella iniziale, delle superfici e dei ponti, chiarisce i limiti inferiore e superiore del gradino.

Restituisce il limite superiore calcolato e aggiorna gli argomenti minZ/maxZ; se non è presente alcuna geometria di origine, restituisce 0. Questo è un calcolo della geometria ausiliaria, non un numero di piano o un comando di movimento già pronto.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

Ottiene l'elenco riutilizzabile PathObject, la modalità cella e movimento. Raccoglie oggetti/personaggi terrestri, statici e caricati con altezza e passaggio, superficie, ponte e bandiere diagonali.

false: la cella sorgente non è stata ottenuta dalla mappa; true - la raccolta è completata, il contenuto dell'elenco viene controllato separatamente. I filtri dipendono dalle bandiere dei personaggi, tiledata, impostazioni di passaggio e aperture delle porte; la funzione non carica l'intero mondo dei server sconosciuti.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

Riceve X/Y/Z e la direzione. Genera una chiave di stato per un dizionario e un set.

Se il prezzo del turno è diverso da zero, cambia la direzione; altrimenti la direzione nella chiave è 0. In questo modo non vengono erroneamente combinate coordinate identiche con diverse penalità di rotazione futura.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

Ottiene il nodo padre, la nuova direzione del passo e il tipo di bordo. Per gli script, il passaggio diretto è 10, il passaggio diagonale è 14. Se la direzione è cambiata, aggiunge moveTurnCost, limitato all'interno di WalkTo a 100000.

Restituisce il costo di un bordo. Queste sono unità di peso interne, non millisecondi, non il numero di passi già effettuati e non la velocità di corsa.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

Ottiene un punto candidato. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). Per gli script h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 con divisione intera e limite superiore.

Quando Optimized=TRUE, viene preso moveHeuristicMult (default 93, minimo 1); con FALSE viene utilizzato 1. L'altezza viene controllata quando si seleziona un bersaglio e la passabilità, anziché essere aggiunta a questa euristica. Se il valore è superiore a 100, il costo ottimale non è più garantito.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

Ottiene il tipo di elenco, la direzione, X/Y/Z, padre e tipo di bordo. Gli stati chiusi non vengono aggiunti nuovamente. Per lo stato aperto resta un costo inferiore g; per uno nuovo, alloca o riutilizza uno slot. Quando è chiuso, trasferisce i dati a un nodo chiuso stabile.

Salva Parent e f=g+h, aggiunge priorità alla coda. Restituisce l'indice -1 se non c'è abbastanza spazio. Dizionario/set sostituisce la ricerca lineare sulle celle 10000.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

Recupera la priorità minima dalla coda, ignorando le voci obsolete dopo che uno slot è stato svalutato o riutilizzato. Controlla l'indice dello stato corrente.

Chiude il nodo; solo ora segna l'obiettivo raggiunto. Restituisce l'indice di un nodo chiuso o -1. Trovare un bersaglio tra i vicini non è sufficiente per selezionare il percorso migliore.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

Accetta l'indice del percorso e la posizione prevista X/Y/Z. Controlla fino a 4 delle seguenti celle in Optimized=TRUE, una in FALSE, chiamando in sequenza CanWalk.

true - tutte le direzioni controllate e X/Y/Z coincidevano con il piano; false - necessita di ricalcolo. Questo sta testando parte di un percorso già costruito, piuttosto che limitare la portata dell'intero bersaglio.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

Riceve lo StepInfo salvato prima di svuotare la coda. Solo un passo di movimento rifiutato della richiesta corrente e dello stesso giocatore/mappa aggiunge un passaggio XYZ diretto all’elenco di massimo 8 voci per 2000 ms. Imposta _replanRequested con AutoWalking; ricerca e invio avvengono dopo.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

Rifiuta l’assenza del giocatore o 8 tentativi senza progresso X/Y/Z. Conserva destinazione/regole, azzera la ricerca, aggiorna la partenza, incrementa il contatore e attende almeno 40 ms prima del prossimo ricalcolo. true accetta una ricerca a blocchi, non un percorso completo; false rifiuta il ricalcolo o la ricerca sincrona.

true accetta una ricerca a blocchi, non un percorso completo; false rifiuta il ricalcolo o la ricerca sincrona.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

Controlla la presenza del personaggio, connessione/resistenza, pertinenza della partenza e mappa; Durante il ricalcolo attende la fine della coda e cooldown. Esegue una parte di una ricerca incompleta. Finché il percorso non è pronto, non viene inviato alcun passaggio. Quindi rispetta il limite Walker, allinea l'indice a GetEndPosition e chiama ValidatePathLookahead.

Quando openDoors tenta di aprire la porta successiva tramite TryOpenDoor, lo fa Player.Walk. Un errore in un passaggio locale richiede un ricalcolo. Questa procedura viene chiamata dal client durante gli aggiornamenti; non avvia un ciclo infinito di invio di pacchetti.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. InvokeStepCallback

Ottiene il nome stringa della funzione script e il X/Y/Z notato. Evoca runtime.CallSubrutineValues con tre Integer; le coordinate preservano il tipo numerico, quindi x-startX e il confronto dell'altezza funzionano senza conversione di stringhe.

Unit o un risultato numerico diverso da zero significa continuare; 0 - fermati. Callback viene chiamato dopo che viene rilevata una modifica e non è garantito che venga chiamato dopo ogni pacchetto di rete. Il codice completo per AfterStep è fornito nel comando di esempio.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `InvokeStepCallback`.

#### 26. StopAutoWalk

Interrompe il percorso automatico e la ricerca incompleta, cambia la generazione, cancella parametri, divieti e il flag di ricalcolo. Gli aggiornamenti successivi non possono riprendere una ricerca annullata.

Non richiama i passaggi già inviati al server. Pertanto, l'arresto della richiesta non equivale a un rollback istantaneo della posizione.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 27. StopAutoWalkIfGeneration

Ottiene il numero di generazione del percorso memorizzato.

Interrompe il percorso solo se la generazione corrisponde. L'annullamento di un vecchio script non annulla il nuovo percorso dell'altro proprietario.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 28. IsMovementRequestCurrent

MoveToCanonical legge LastMovementRequestId dopo l’accettazione di MoveTo. IsMovementRequestCurrent controlla identificatore/contesto; recupero attivo e Completed sono validi, Blocked finale/Cancelled/Invalidated no. StopMovementRequest controlla identificatore/contesto prima di StopAutoWalkIfRequestGeneration. Una meta già raggiunta non crea una richiesta.

Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 29. StopMovementRequest

MoveToCanonical legge LastMovementRequestId dopo l’accettazione di MoveTo. IsMovementRequestCurrent controlla identificatore/contesto; recupero attivo e Completed sono validi, Blocked finale/Cancelled/Invalidated no. StopMovementRequest controlla identificatore/contesto prima di StopAutoWalkIfRequestGeneration. Una meta già raggiunta non crea una richiesta.

Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Le ottimizzazioni qui hanno un significato specifico: coda di priorità, indici di stato, riutilizzo dei nodi, controllo delle celle vicine e ricalcolo limitato. Non aumentano la velocità consentita dal server. I cursori trasversali per il movimento manuale del mouse sono un meccanismo diverso; Optimized e moveHeuristicMult non sostituiscono questi cursori.


## Esempi

### Vai al punto successivo e controlla il risultato

```vb
# Vai al punto successivo e controlla il risultato
#
# Sposta il personaggio in X/Y, attende la fine e controlla il raggiungimento dell'obiettivo; supporta
# restrizioni aggiuntive e callback.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB Main()
    # x/y - obiettivo mondiale; Optimized=TRUE, Accuracy=0 richiedono set X/Y, Running=FALSE esatti
    # camminare.
    # ok - Integer 1 o 0 e non il numero di celle passate. Il target deve essere disponibile sulla corrente
    # mappa.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x/y - obiettivo mondiale; Optimized=TRUE, Accuracy=0 richiedono set X/Y, Running=FALSE esatti per camminare.
- ok - Integer 1 o 0 e non il numero di celle passate. Il bersaglio deve essere disponibile sulla mappa corrente.

### Correre con limiti di tempo e distanza

```vb
# Correre con limiti di tempo e distanza
#
# Sposta il personaggio in X/Y, attende la fine e controlla il raggiungimento dell'obiettivo; supporta
# restrizioni aggiuntive e callback.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB Main()
    # 1445/1690 è un esempio di bersaglio; Accuracy=1 permette di fermarsi nelle vicinanze. Running=TRUE. StepCallback=0
    # disabilita callback.
    # timeout=5000 ms; maxSteps=100 movimenti osservati; maxDistance=30 viene selezionato dall'originale
    # punti.
    # AccuracyZ=255 non necessita di pavimento; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE includono
    # queste condizioni.

    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1445/1690 è un esempio di target; Accuracy=1 permette di fermarsi nelle vicinanze. Running=TRUE. StepCallback=0 disabilita callback.
- timeout=5000 ms; maxSteps=100 movimenti osservati; maxDistance=30 viene controllato dal punto iniziale.
- AccuracyZ=255 non necessita di pavimento; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE includono queste condizioni.

### Metti alla prova la tua resistenza in callback

```vb
# Metti alla prova la tua resistenza in callback
#
# Sposta il personaggio in X/Y, attende la fine e controlla il raggiungimento dell'obiettivo; supporta
# restrizioni aggiuntive e callback.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    # StepCallback="AfterStep" riceve tre coordinate. RETURN 0 alle fermate Stamina<=10
    # movimento; continua un valore diverso da zero.
    # timeout=5000 ms limita l'attesa. Callback viene chiamato dopo che viene notato un cambiamento, non
    # garantito per ogni passaggio della rete; Non fare una lunga attesa o un nuovo percorso al suo interno.

    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- StepCallback="AfterStep" riceve tre coordinate. RETURN 0 a Stamina<=10 smette di muoversi; continua un valore diverso da zero.
- timeout=5000 ms limita l'attesa. Callback viene chiamato dopo che viene notata una modifica e non è garantito ad ogni passaggio della rete; Non fare una lunga attesa o un nuovo percorso al suo interno.

### GoToPoint: codice funzione helper completo e Main

```vb
# GoToPoint è dichiarato in questo script; questo non è un comando integrato UO.
# Copia l'INTERO esempio in .sc: la funzione e Main sono necessari insieme.
# Catena di chiamate: Main -> GoToPoint -> UO.NewMoveXY integrato.
# In questo esempio non sono presenti altre funzioni nascoste o file Include.

# x, y: coordinate mondiali del bersaglio, 0..65535.
# accuracy: tolleranza secondo X/Y nelle celle; NewMoveXY lo limita a 0..20.
# running: TRUE - corsa, FALSE - camminata.
# Ritorno: 1 = TRUE - target in tolleranza; 0 = FALSE - l'obiettivo non è stato raggiunto.
FUNCTION GoToPoint(x, y, accuracy, running)
    # 1. Prepariamo parametri aggiuntivi NewMoveXY.
    VAR optimized = TRUE
    # callback=0: La funzione utente non viene richiamata dopo i passaggi.
    VAR callback = 0
    # timeout — 8000 ms attende dopo aver accettato il percorso.
    VAR timeout = 8000
    # Limite dei cambiamenti di posizione osservati, contatore di cellule non accurato.
    VAR maxSteps = 100

    # 2. Il comando integrato crea ed esegue il percorso.
    # Se c'è un ostacolo, può ricalcolarlo dalla posizione attuale.
    # Questa chiamata è in attesa di un risultato. L'intero A* non viene riscritto qui.
    VAR reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps)

    # 3. Trasferiamo lo 1/0 ricevuto nuovamente sullo Main senza movimenti ripetuti.
    RETURN reached
END FUNCTION

SUB Main()
    # Obiettivo dell'allenamento: tre celle a est sulla mappa attuale.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    # accuracy=0 richiede X/Y esatto, richieste TRUE in esecuzione.
    VAR reached = GoToPoint(x, y, 0, TRUE)

    # = TRUE equivale a = 1. Per la negazione: = FALSE o = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GoToPoint è una funzione di supporto solo per questo esempio. I suoi quattro parametri x/y/accuracy/running sono descritti sopra FUNCTION; il corpo completo della funzione si trova nello stesso blocco copiato.
- Main calcola il target e chiama GoToPoint. Aggiunge optimized=TRUE, callback=0, timeout=8000 e maxSteps=100, chiama NewMoveXY una volta e passa lo Integer restituito a Main.
- NewMoveXY è un comando client integrato. La ricerca di A*, il controllo di pervietà e l'elaborazione dei passaggi del server sono implementati nel client e non in procedure nascoste aggiuntive di questo script.
- In questo esempio, callback è disabilitato. Se un altro esempio specifica il nome callback o richiama un'ulteriore funzione dello script, anche la sua definizione deve essere fornita integralmente.
- IF reached = TRUE e IF reached = 1 controllano il successo allo stesso modo. FALSE e 0 - risultato negativo. Interrompi interrompe l'esecuzione e non è necessario che restituisca FALSE.

### Come vengono calcolati l'ammissione e il costo: script completo della formazione

```vb
# manual-check: movement-cost
# Questi sono calcoli di allenamento basati sulle formule del cliente, non sul secondo A*.
# Le funzioni seguenti NON muovono il personaggio né controllano la mappa.
# Spiegano le singole azioni all'interno dello NewMoveXY integrato.

# Controllo tolleranza da MoveToCanonical.
# x/y/z — punto osservato; goalX/goalY/goalZ - bersaglio.
# accuracy: 0..20, accuracyZ: 0..255; eccoli già preparati.
# Restituisce: 1=TRUE solo se tutte e tre le restrizioni sono soddisfatte.
FUNCTION DestinationReached(x, y, z, goalX, goalY, goalZ, accuracy, accuracyZ)
    RETURN ABS(goalX-x) <= accuracy AND ABS(goalY-y) <= accuracy AND ABS(goalZ-z) <= accuracyZ
END FUNCTION

# Formula Pathfinder.GetGoalDistCost per movimento programmato.
# multiplier: minimo 1; Optimized=TRUE prende moveHeuristicMult,
# predefinito 93. Optimized=FALSE trasmette qui 1.
# Il rimborso rappresenta una stima completa del costo rimanente, NON il numero di passaggi.
FUNCTION GoalEstimate(x, y, goalX, goalY, accuracy, multiplier)
    VAR dx = ABS(goalX-x)-accuracy
    VAR dy = ABS(goalY-y)-accuracy
    IF dx < 0 THEN
        dx = 0
    END IF
    IF dy < 0 THEN
        dy = 0
    END IF
    VAR larger = dx
    VAR smaller = dy
    IF dy > dx THEN
        larger = dy
        smaller = dx
    END IF
    # Passo dritto: 10; diagonale: 14, da qui l'aggiunta 4.
    # 10.0 e 4.0 impediscono la moltiplicazione dell'intero a bit 32 e l'overflow.
    VAR estimate = (10.0*larger + 4.0*smaller)*multiplier/100.0
    # La stessa limitazione della valutazione dall'alto come all'interno del cliente.
    # Limita Decimal TO FIX: FIX restituisce Integer e controlla l'overflow.
    IF estimate > 1073741823 THEN
        RETURN 1073741823
    END IF
    # Dopo il vincolo, FIX scarta in modo sicuro la parte frazionaria.
    RETURN FIX(estimate)
END FUNCTION

# Formula Pathfinder.MovementCost per un bordo del percorso.
# Indicazioni: 0..7; diagonal: TRUE/FALSE; turnCost: 0..100000.
# Ritorno - costo della costola. La corsa non accelera questa formula.
FUNCTION EdgeCost(previousDirection, nextDirection, diagonal, turnCost)
    VAR cost = 10
    IF diagonal THEN
        cost = 14
    END IF
    IF previousDirection <> nextDirection THEN
        cost = cost + turnCost
    END IF
    RETURN cost
END FUNCTION

SUB Main()
    # (10,10) -> (15,13), accuracy=1: dx=4, dy=2.
    # h = FIX((10*4+4*2)*93/100) = 44.
    VAR estimate = GoalEstimate(10, 10, 15, 13, 1, 93)
    # Rotazione 0->1, diagonale e penalità 10: 14+10=24.
    VAR edge = EdgeCost(0, 1, TRUE, 10)
    # Cella (14,12,20) nella tolleranza target (15,13,20).
    VAR reached = DestinationReached(14, 12, 20, 15, 13, 20, 1, 0)
    UO.Print('Estimate=44: ' + STR(estimate))
    UO.Print('Edge cost=24: ' + STR(edge))
    UO.Print('Reached=1: ' + STR(reached))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'intero esempio è autonomo: DestinationReached, GoalEstimate, EdgeCost e Main sono dichiarati in un blocco. ABS/FIX/STR e UO.Print sono funzioni registrate di runtime.
- DestinationReached riceve otto parametri e mostra un controllo accurato della tolleranza. La coincidenza di X/Y con un altro Z non dà TRUE se la deviazione di altezza supera accuracyZ.
- GoalEstimate riceve il candidato X/Y, gli obiettivi X/Y, la tolleranza preparata e il moltiplicatore. Toglie la tolleranza già consentita, calcola il preventivo di costo in Decimal, lo limita a 1073741823 e solo successivamente scarta la frazione tramite FIX. L'ordine è importante: FIX prima del limite può causare un errore di overflow Integer. Questa è un'euristica h, non un calcolo del percorso completo: qui non ci sono ostacoli reali.
- EdgeCost riceve due direzioni, un segno diagonale e una quota di virata preparata. Quando si cambia direzione, viene aggiunta una penalità. Nel cliente, il costo totale del candidato è f = g + h, dove g è la somma dei bordi attraversati.
- Main utilizza numeri condizionali, quindi l'esempio può essere studiato senza un percorso e oggetti server. L'output dovrebbe mostrare 44, 24 e 1. Non apre nulla né invia comandi di movimento.
- La semplificazione è chiaramente limitata a tre formule. Non è prevista la lettura delle carte, la coda A*, la conferma del server o il ricalcolo. Le loro effettive funzioni interne sono discusse nella sezione sul comportamento; completare il percorso stesso tramite NewMoveXY.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-NewMoveXY) · [en](API-UO-NewMoveXY-en) · [uk](API-UO-NewMoveXY-uk) · [de](API-UO-NewMoveXY-de) · [fr](API-UO-NewMoveXY-fr) · [it](API-UO-NewMoveXY-it) · [es](API-UO-NewMoveXY-es) · [zh-tw](API-UO-NewMoveXY-zh-tw) · [ja](API-UO-NewMoveXY-ja) · [ko](API-UO-NewMoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
