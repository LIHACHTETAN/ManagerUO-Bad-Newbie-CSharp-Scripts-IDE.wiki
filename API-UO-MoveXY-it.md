# UO.MoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.

## Sintassi esatta

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```

## Parametri

- `Xdst` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `x` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `Ydst` — Coordinate mondiali di destinazione Y, 0..65535.
- `y` — Coordinate mondiali di destinazione Y, 0..65535.
- `Optimized` — TRUE - modalità normale di ricerca e controllo del percorso da seguire; FALSE - euristica ridotta e controllo del passo più vicino. FALSE non disabilita l'evitamento degli ostacoli.
- `Accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in tale tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y esatto.
- `Running` — TRUE/1 - richiesta di esecuzione, FALSE/0 - passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.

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
- Al momento della chiamata viene preso il target Z, tolleranza Z=255. Per ulteriori restrizioni, utilizzare NewMoveXY; per selezionare l'altezza - MoveXYZ.
- Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.
- Il Pathfinder condiviso conserva al massimo 8 esclusioni temporanee di passaggi diretti X/Y/Z per 2000 ms, ricavate solo da passi di movimento rifiutati della richiesta attiva. Rotazioni, sequenze sconosciute, risincronizzazioni e richieste vecchie o altrui non creano questo indizio. Nuove richieste esterne o un contesto mappa/giocatore invalidato lo cancellano. La geometria caricata permette di tentare un aggiramento, senza conoscere tutti gli ostacoli del server. Senza progresso X/Y/Z del giocatore sono consentiti al massimo 8 ricalcoli interni, distanti almeno 40 ms. Un percorso incompleto o il budget esaurito termina il tragitto. Il compito a coordinate finisce dopo i passi inviati; Follow mobile può riprovare dopo la propria attesa.

### Funzioni interne: dalla chiamata al risultato

Di seguito è riportata la catena di clienti effettiva. Questa è una descrizione delle funzioni interne C# e non dei comandi BASIC aggiuntivi. Le funzioni trigger di esempio, incluse GoToPoint e AfterStep, sono dichiarate nella loro interezza nella sezione Esempi.

#### 1. ExecuteClientApiCompatibility

Il ramo MoveXY analizza i cinque argomenti X/Y/Optimized/Accuracy/Running; la funzione locale MoveTo li indirizza a MoveToCanonical con la corrente Z e accuracyZ=255.

Trasferisce i valori preparati a MoveToCanonical. Questo è un metodo C# interno; il suo nome non può essere chiamato come comando UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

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

#### 25. StopAutoWalk

Interrompe il percorso automatico e la ricerca incompleta, cambia la generazione, cancella parametri, divieti e il flag di ricalcolo. Gli aggiornamenti successivi non possono riprendere una ricerca annullata.

Non richiama i passaggi già inviati al server. Pertanto, l'arresto della richiesta non equivale a un rollback istantaneo della posizione.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

Ottiene il numero di generazione del percorso memorizzato.

Interrompe il percorso solo se la generazione corrisponde. L'annullamento di un vecchio script non annulla il nuovo percorso dell'altro proprietario.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveToCanonical legge LastMovementRequestId dopo l’accettazione di MoveTo. IsMovementRequestCurrent controlla identificatore/contesto; recupero attivo e Completed sono validi, Blocked finale/Cancelled/Invalidated no. StopMovementRequest controlla identificatore/contesto prima di StopAutoWalkIfRequestGeneration. Una meta già raggiunta non crea una richiesta.

Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveToCanonical legge LastMovementRequestId dopo l’accettazione di MoveTo. IsMovementRequestCurrent controlla identificatore/contesto; recupero attivo e Completed sono validi, Blocked finale/Cancelled/Invalidated no. StopMovementRequest controlla identificatore/contesto prima di StopAutoWalkIfRequestGeneration. Una meta già raggiunta non crea una richiesta.

Il bridge reale conserva identificatore, istanze giocatore/Pathfinder/mappa e indice mappa. Una nuova richiesta, un contesto diverso o un errore definitivo dà 0; il controllo si ripete dopo le coordinate e l’ultimo callback. Timeout, maxSteps e callback=0 fermano solo la richiesta conservata, mai un percorso altrui più recente. Blocked temporaneo con recupero ancora attivo conserva la proprietà e l’attesa. I bridge legacy esterni senza IApiMovementOwnershipBridge mantengono il meccanismo compatibile.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Le ottimizzazioni qui hanno un significato specifico: coda di priorità, indici di stato, riutilizzo dei nodi, controllo delle celle vicine e ricalcolo limitato. Non aumentano la velocità consentita dal server. I cursori trasversali per il movimento manuale del mouse sono un meccanismo diverso; Optimized e moveHeuristicMult non sostituiscono questi cursori.


## Esempi

### Punto esatto a piedi

```vb
# Punto esatto a piedi
#
# Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB Main()
    # Xdst - due celle a est; Ydst non cambia.
    # Optimized=TRUE, Accuracy=0, Running=FALSE. La chiamata restituisce il risultato una volta completata.

    VAR ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Xdst - due celle a est; Ydst non cambia.
- Optimized=TRUE, Accuracy=0, Running=FALSE. La chiamata restituisce il risultato una volta completata.

### Avvicinati all'oggetto

```vb
# Avvicinati all'oggetto
#
# Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB Main()
    # Xdst/Ydst vengono letti dall'oggetto selezionato; deve essere un oggetto del mondo, non un oggetto interiore
    # contenitore.
    # Accuracy=1 ti permette di stare nelle vicinanze; Running=TRUE. Le altezze non si limitano a questa sfida.

    IF UO.Exists('lasttarget') THEN
        VAR ok = UO.MoveXY(UO.GetX('lasttarget'), UO.GetY('lasttarget'), TRUE, 1, TRUE)
        UO.Print('Approach result: ' + STR(ok))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Xdst/Ydst vengono letti dall'oggetto selezionato; deve essere un oggetto del mondo, non un oggetto all'interno del contenitore.
- Accuracy=1 ti permette di stare nelle vicinanze; Running=TRUE. Le altezze non si limitano a questa sfida.

### Imposta temporaneamente la resistenza minima

```vb
# Imposta temporaneamente la resistenza minima
#
# Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.
#
# Integer 1 - al termine del controllo il carattere rientra nella tolleranza specificata X/Y/Z, compreso quando
# era già lì prima della chiamata. Integer 0 - coordinate non valide, lancio fallito, punto non raggiunto
# o una condizione di arresto attivata. Questo non è il numero di passi o serial; previa cancellazione d'emergenza
# la procedura viene interrotta invece di restituire normalmente 0.

SUB Main()
    # Sostituisci il target 1445/1690 con il tuo. La soglia di resistenza è impostata da un'impostazione separata, non dalla sesta
    # parametro MoveXY.
    # Dopo una restituzione normale, viene ripristinato il valore originale. In caso di interruzione di emergenza
    # le ulteriori righe non vengono eseguite.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.MoveXY(1445, 1690, TRUE, 0, FALSE)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisci il target 1445/1690 con il tuo. La soglia di resistenza è impostata da un'impostazione separata, non dal sesto parametro MoveXY.
- Dopo una restituzione normale, viene ripristinato il valore originale. Se si verifica un'interruzione, non verranno eseguite ulteriori righe.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-MoveXY) · [en](API-UO-MoveXY-en) · [uk](API-UO-MoveXY-uk) · [de](API-UO-MoveXY-de) · [fr](API-UO-MoveXY-fr) · [it](API-UO-MoveXY-it) · [es](API-UO-MoveXY-es) · [zh-tw](API-UO-MoveXY-zh-tw) · [ja](API-UO-MoveXY-ja) · [ko](API-UO-MoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
