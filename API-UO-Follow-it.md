# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Consente di seguire in background il personaggio caricato/NPC o il movimento fino al punto X, Y, Z. Durante la guida il cliente verifica le condizioni di fermata trasmesse; lo script continua l'esecuzione immediatamente dopo la chiamata.

## Sintassi esatta

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## Parametri

- `target` — Carattere Serial/NPC: Integer, hex/stringa decimale, lasttarget o un nome precedentemente salvato tramite AddObject. Queste non sono graphic/type e non sono coordinate. Non puoi seguire te stesso o un oggetto. 0 smette di seguire. Senza argomenti, anche Follow() lo ferma; la vista non appare.
- `distance` — Tolleranza per X/Y nelle celle: massimo |dx| e |dy|. Per il carattere Integer 1..18, predefinito 1; la differenza tra Z e 16 è accettabile. Per il punto Integer 0..18, l'argomento è obbligatorio: 0 richiede X/Y esatto, 2 consente di fermarsi entro due celle; Z dovrebbe corrispondere esattamente. Un valore non valido non sostituisce il comportamento precedente.
- `running` — Valore compatibile con Boolean: true/1 - corsa, false/0 - camminata; predefinito true. Rimangono i limiti di velocità del server, resistenza, paralisi e ostacoli. Il flag non accelera i passaggi del server.
- `stopConditions` — Serie opzionale di condizioni di arresto: quarto argomento per carattere, sesto per coordinate. Ogni elemento è un array di esattamente tre valori [field, comparison, threshold]. field e comparison - linee, threshold - Integer/Decimal; true/false (1/0) sono adatti per bandiere. L'attivazione di QUALSIASI condizione viene terminata da Follow (OR). Un array vuoto non aggiunge condizioni. Il numero di elementi non è limitato dagli elementi fissi 3/5/10, ma è limitato dalla memoria; Gli elenchi di grandi dimensioni vengono controllati in blocchi. I campi e le unità consentiti sono elencati di seguito; un campo sconosciuto, un operatore o un modulo di matrice non valido provoca un errore prima di sostituire il precedente Follow.
- `x` — Solo moduli con argomenti 5/6: coordinate globali intere sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono le coordinate della finestra/gump e non serial. Non è previsto alcun trasferimento su un'altra carta.
- `y` — Solo moduli con argomenti 5/6: coordinate globali intere sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono le coordinate della finestra/gump e non serial. Non è previsto alcun trasferimento su un'altra carta.
- `z` — Solo moduli con argomenti 5/6: altezza del mondo intero -128..127. Questa altezza è necessaria per il completamento, quindi specificare Z della superficie disponibile del pavimento desiderato. Non ci sono valori separati “qualsiasi Z” o selezione automatica dell’altezza.

## Restituisce

Integer 1 (true) — la seguente modalità è stata accettata dal client o è stata completata una richiesta di arresto; Integer 0 (false) - non è stato caricato alcun personaggio adatto, il giocatore non è disponibile/morto, il bersaglio non è visibile, la distanza non è corretta o il client non supporta la squadra. Questo non è il risultato dell'arrivo, non serial e non il numero di passi. Ammessi IF result = 1 e IF result = true. Errori di tipo/nome oggetto sconosciuto possono causare un errore di script. Per le coordinate, 0 significa anche X/Y/Z non valido o tolleranza. 1 significa accettare solo l'attività in background; l'arrivo e la futura occupazione devono ancora essere confermati.

## Comportamento

- Esattamente una modalità Follow per client: carattere o coordinate. Una chiamata riuscita sostituisce nuovamente la destinazione e i parametri. Una sfida fallita non annulla il goal precedente. Per seguire un personaggio, questo deve essere già nella lista caricata Mobiles all'interno di ClientViewRange; il punto delle coordinate potrebbe essere più lontano dalla vista.
- Quando si raggiunge distance vicino al personaggio, la camminata si interrompe, ma la modalità rimane attiva e riprende il movimento quando il bersaglio si allontana. In prossimità del punto delle coordinate, l'attività è completamente completata se vengono soddisfatte la tolleranza X/Y e la tolleranza esatta Z. Il comando non segnala la raggiungibilità garantita del percorso all'avvio.
- Follow(), Follow(0), MoverStop(), il movimento manuale del mouse/freccia, un nuovo percorso di script o il seguito del client standard interromperanno questa modalità. Anche TerminateAll/Terminate("all") lo ferma. L'annullamento dello script proprietario ancora in esecuzione lo interrompe Follow.
- Entrambe le modalità terminano quando la mappa o il personaggio cambiano, il giocatore muore o la connessione viene interrotta. Inoltre, seguire il personaggio si interrompe quando il bersaglio scompare dalla memoria/visualizzazione. La comparsa successiva di un bersaglio non attiva automaticamente la modalità: è necessario un nuovo Follow.
- La chiusura di IDE non interrompe la modalità. Il completamento normale dello script in esecuzione lascia Follow abilitato. Una pausa dello script non è di per sé una pausa per quella modalità client; prima della pausa, utilizzare Follow(0) quando è necessario interrompere il movimento.
- Pathfinder cerca il percorso a blocchi nel thread del gioco; una ricerca in corso non viene riavviata. Gli aggiornamenti ordinari del percorso mobile distano almeno 500 ms. Dopo un rifiuto o la fine del percorso senza avvicinamento, le prime tre attese sono di 1000 ms, poi 2000, 4000 e al massimo 5000 ms. Le variazioni di X/Y/Z del giocatore o della destinazione azzerano il contatore degli errori; una destinazione spostata può ridurre l’attesa a 500 ms. Non esiste un limite totale di tentativi per un mobile valido: la modalità può restare attiva senza movimento. Usa elapsed o arrestala esplicitamente. Un compito a coordinate termina dopo un errore definitivo del percorso.
- Follow non avvia la ricerca di un bersaglio scomparso, non si teletrasporta né apre le porte da solo. I passaggi già inviati al server potrebbero terminare dopo un comando di arresto. Nell'opzione Classic senza Basic IDE il comando script non è disponibile.
- Campi distanza/tempo: distance — distanza attuale dal bersaglio nelle celle max(abs(dx),abs(dy)); height è la differenza assoluta Z in unità mondiali; elapsed - millesimi di secondo dall'adozione di questo Follow. distance > 12 si ferma quando ci si sposta oltre le celle 12, elapsed >= 30000 - dopo 30 secondi. Follow con successo ripetuto ricomincia a contare.
- Lo stato del tuo personaggio: self.hp / self.mana / self.stam - valori attuali; self.hppercent / self.manapercent / self.stampercent - percentuali di 0..100 dal massimo corrispondente. Massimo sconosciuto (<=0) significa valore sconosciuto: la condizione per questa caratteristica non funziona e non riceve lo 0 fittizio.
- Campi logici del tuo personaggio: self.poisoned (avvelenato), self.paralyzed (paralizzato), self.hidden (nascosto). Valori 1/0. Ad esempio, self.paralyzed = true smette di seguirlo quando è paralizzato.
- Campi target: target.dead - mobile morto, target.hidden - nascosto, target.visible - visibile al client (non CheckLOS), target.hp / target.hppercent - caricato HP/interesse. Se HP max è sconosciuto, la condizione HP non si attiva. Il server può inviare la scala relativa HP del personaggio di qualcun altro, quindi hppercent è più conveniente per lei.
- Campi target aggiuntivi: target.notoriety - stato 0..7 (0 sconosciuto, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body - graphic numerico del corpo. Questo non è abbigliamento type. Ad esempio, target.notoriety <> 2 interrompe il supporto quando lo stato Ally viene perso.
- Operatori: "=", "<>", "<", "<=", ">", ">=". L'uguaglianza è esatta; per gli interessi di solito è necessaria una soglia di <= o >=. I campi non fanno distinzione tra maiuscole e minuscole. Le condizioni sono dati, non eseguibili dalle righe BASIC: i comandi arbitrari o i nomi di funzioni in field non vengono chiamati.
- Una copia delle condizioni viene acquisita quando viene richiamata, comprese le soglie numeriche. La modifica dell'array/variabile di origine non aggiorna la modalità; ripetere Follow con il nuovo array. Una modalità annullata non riprende automaticamente quando la condizione non è più soddisfatta.
- Le condizioni vengono controllate sia durante il movimento che quando il personaggio è già vicino al bersaglio. Un elenco regolare di elementi fino a 64 viene controllato in un frame di gioco, il controllo successivo non è precedente a dopo 250 ms. L'elenco più grande contiene elementi 64 per fotogramma, quindi una pausa di 250 ms. Il campo elapsed potrebbe fermarsi oltre la soglia prevista per la durata del controllo/frame: non è un timer preciso.
- Finché non viene completato il primo controllo dell'intero elenco, non inizia un nuovo percorso. Se la condizione è già soddisfatta, Follow restituirà 1 per la richiesta accettata, quindi si fermerà all'aggiornamento senza il primo passaggio. Potrebbero essere già stati inviati pacchetti di passi del movimento precedente.
- Le nuove condizioni non disabilitano i motivi di arresto obbligatorio: perdita di bersaglio/giocatore/carta/connessione, morte del giocatore, cancellazione del proprietario, Terminate all e movimento manuale/altro. Il codice dello script non viene eseguito nel thread del gioco; Vengono controllati solo i valori locali elencati.
- Forme coordinate: Follow(x,y,z,distance,running) e Follow(x,y,z,distance,running,stopConditions). I primi cinque argomenti sono obbligatori. Follow(x,y,z) non è una notazione abbreviata di coordinate: i tre argomenti significano ancora target,distance,running.
- In modalità coordinate, distance nella condizione indica la distanza rimanente lungo X/Y fino al punto, height è la differenza assoluta dal suo Z; elapsed e tutti i self.* funzionano normalmente. I campi target.* non sono validi: il punto non ha HP, corpo o stato. Il tentativo di passarli provoca un errore di script finché la vecchia modalità non viene sostituita.
- Le condizioni vengono controllate prima del primo percorso, durante il suo calcolo e mentre il personaggio si muove. L'attivazione di qualsiasi condizione rimuove l'attività e cancella il percorso ad essa appartenente. La frequenza e l'elaborazione di elenchi di grandi dimensioni sono le stesse che seguono un carattere; i passaggi già inviati al server potrebbero essere completati.
- L'attività di coordinate termina quando viene raggiunto il punto oppure la ricerca e il movimento falliscono/terminano senza raggiungerlo. Non vengono attivati ​​tentativi infiniti fino a un punto irraggiungibile. Vengono mantenuti i consueti ricalcoli interni di Pathfinder in caso di ostacoli. Una volta completata, l'abbandono della posizione non riprende l'attività.
- Se Pathfinder ha già inviato gli ultimi passaggi e completato il percorso, ma questi passaggi sono ancora in esecuzione/in attesa di conferma, l'attività continua a verificare le condizioni. La coda dei passaggi inviati in sé non viene cancellata: deve essere elaborata dal normale meccanismo di spostamento e conferma del server.
- La lista può essere assemblata tramite List.Add in DO...LOOP o FOR, e poi passata una volta a checks.ToArray() come ultimo argomento della forma appropriata. Non è necessario richiamare nuovamente Follow ad ogni iterazione: questo sostituisce la modalità e ripristina elapsed. Il numero di righe non è limitato a un numero limitato, ma l'insieme di field supportato è limitato ai campi sopra elencati.
- Per i tuoi calcoli e le combinazioni AND/OR, utilizza il solito ciclo BASIC: LOOP UNTIL (condizione1) OrElse (condizione2) e per l'esecuzione simultanea - AndAlso e parentesi. LOOP termina solo il loop, quindi dopo chiama esplicitamente UO.Follow(0), preferibilmente su Finally. Questo ciclo e i relativi controlli esistono mentre lo script è in esecuzione; l'array stopConditions viene controllato dal client stesso anche dopo il normale completamento dello script.
- Dopo 2000 ms senza variazioni di X/Y/Z del giocatore, Follow mobile può richiedere un nuovo percorso verso un bersaglio fermo. Il controllo attende la scadenza del tentativo, la fine della ricerca, lo svuotamento di Player.Steps e della coda Walker e il momento consentito per il prossimo passo. Rispetta velocità lente e conferme in attesa; non cancella i passi inviati. Follow a coordinate non avvia questa ripetizione esterna illimitata: il recupero resta nel Pathfinder limitato.
- Il Pathfinder condiviso conserva al massimo 8 esclusioni temporanee di passaggi diretti X/Y/Z per 2000 ms, ricavate solo da passi di movimento rifiutati della richiesta attiva. Rotazioni, sequenze sconosciute, risincronizzazioni e richieste vecchie o altrui non creano questo indizio. Nuove richieste esterne o un contesto mappa/giocatore invalidato lo cancellano. La geometria caricata permette di tentare un aggiramento, senza conoscere tutti gli ostacoli del server. Senza progresso X/Y/Z del giocatore sono consentiti al massimo 8 ricalcoli interni, distanti almeno 40 ms. Un percorso incompleto o il budget esaurito termina il tragitto. Il compito a coordinate finisce dopo i passi inviati; Follow mobile può riprovare dopo la propria attesa.
- Il controller confronta l’identificatore della propria richiesta di movimento, non soltanto AutoWalking: la fine naturale del percorso non è un comando altrui. StopOwnedPath passa l’identificatore a StopAutoWalkIfRequestGeneration. Una nuova richiesta esterna termina il vecchio Follow; fermarlo non annulla il nuovo percorso altrui.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. InjectionApiUO

Il costruttore registra sette forme di UO.Follow: 0..4 argomento per carattere/stop, 5/6 per punto. Nei moduli 4/6, controlla una serie di condizioni.

Attraverso IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge trasmette una richiesta al client e restituisce Integer 1 / 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

Nel thread del gioco, controlla la disponibilità di Basic e avvia il controller.

Disabilita il valore predefinito precedente dopo aver accettato un nuovo obiettivo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

Controlla il bersaglio e la distanza, ricorda la carta, il giocatore e il proprietario.

Sostituisce la modalità precedente solo dopo aver verificato con successo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder cerca il percorso a blocchi nel thread del gioco; una ricerca in corso non viene riavviata. Gli aggiornamenti ordinari del percorso mobile distano almeno 500 ms. Dopo un rifiuto o la fine del percorso senza avvicinamento, le prime tre attese sono di 1000 ms, poi 2000, 4000 e al massimo 5000 ms. Le variazioni di X/Y/Z del giocatore o della destinazione azzerano il contatore degli errori; una destinazione spostata può ridurre l’attesa a 500 ms. Non esiste un limite totale di tentativi per un mobile valido: la modalità può restare attiva senza movimento. Usa elapsed o arrestala esplicitamente. Un compito a coordinate termina dopo un errore definitivo del percorso.

Dopo 2000 ms senza variazioni di X/Y/Z del giocatore, Follow mobile può richiedere un nuovo percorso verso un bersaglio fermo. Il controllo attende la scadenza del tentativo, la fine della ricerca, lo svuotamento di Player.Steps e della coda Walker e il momento consentito per il prossimo passo. Rispetta velocità lente e conferme in attesa; non cancella i passi inviati. Follow a coordinate non avvia questa ripetizione esterna illimitata: il recupero resta nel Pathfinder limitato.

Vicino al bersaglio, interrompe il percorso e attende il movimento successivo, mantenendo la modalità.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

Evoca StopOwnedPath e purifica il bersaglio/proprietario.

Il controller confronta l’identificatore della propria richiesta di movimento, non soltanto AutoWalking: la fine naturale del percorso non è un comando altrui. StopOwnedPath passa l’identificatore a StopAutoWalkIfRequestGeneration. Una nuova richiesta esterna termina il vecchio Follow; fermarlo non annulla il nuovo percorso altrui.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

Nel thread dello script controlla una serie di stringhe, nomi di campi, operatori e soglie numeriche.

Crea condizioni immutabili; l'errore non sostituisce la modalità precedente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

Prima di pianificare il movimento, non controlla più di 64 condizioni per frame; dopo un passaggio completo, attende 250 ms.

La prima partita chiama Stop; gli elenchi di grandi dimensioni non vengono elaborati interamente in un frame.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

Controlla le coordinate, la tolleranza, la condizione del giocatore e la compatibilità delle condizioni; salva un punto sulla mappa corrente.

Restituisce un segno di accettazione dell'incarico; questo non è ancora arrivato al punto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

Controlla le condizioni prima della pianificazione e durante il viaggio attivo. Trasmette Pathfinder esatto Z e tolleranza X/Y.

Quando un percorso viene raggiunto, interrotto o fallisce, l'attività viene cancellata; il numero di traccia protegge il nuovo movimento.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

Incrementa _failedPlans fino a 32: limita il contatore, non i tentativi. I primi tre errori danno 1000 ms, poi 2000, 4000 e 5000 ms. Memorizza _nextPlan = now + delay senza cercare o inviare passi.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

Riceve lo StepInfo salvato prima di svuotare la coda. Solo un passo di movimento rifiutato della richiesta corrente e dello stesso giocatore/mappa aggiunge un passaggio XYZ diretto all’elenco di massimo 8 voci per 2000 ms. Imposta _replanRequested con AutoWalking; ricerca e invio avvengono dopo.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

Rifiuta l’assenza del giocatore o 8 tentativi senza progresso X/Y/Z. Conserva destinazione/regole, azzera la ricerca, aggiorna la partenza, incrementa il contatore e attende almeno 40 ms prima del prossimo ricalcolo. true accetta una ricerca a blocchi, non un percorso completo; false rifiuta il ricalcolo o la ricerca sincrona.

true accetta una ricerca a blocchi, non un percorso completo; false rifiuta il ricalcolo o la ricerca sincrona.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

Non vengono creati nuovi thread o cicli di attesa per ogni Follow. Il controller viene aggiornato insieme allo script manager, indipendentemente dalla finestra IDE aperta.


## Esempi

### Corri dietro all'ultimo bersaglio

```vb
SUB Main()
    # Per prima cosa, seleziona il personaggio/NPC con un normale bersaglio di gioco.
    VAR leader = UO.GetSerial("lasttarget")
    # Solo target: distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- leader - serial dell'ultimo bersaglio. L'unità conferma l'accettazione del regime, non l'arrivo. Dopo END SUB la modalità continua a funzionare fino all'arresto/perdita del bersaglio.

### Cammina per tre quadrati, poi fermati

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader, distance=3 celle, running=false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # Lo script è libero di fare altro lavoro. Qui aspettiamo 10 secondi.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT viene misurato in millisecondi. Follow(0) disattiva la modalità seguente generale; i successivi movimenti del bersaglio non causano più movimento.

### Limita il tempo di viaggio e assicurati di spegnerlo

```vb
SUB Main()
    # Il nome leader è precedentemente memorizzato tramite AddObject.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # Non ririlasciamo Follow in un ciclo: la modalità sta già osservando il bersaglio.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # Senza argomenti, fermati. Questo non significa scegliere un nuovo obiettivo.
        UO.Follow()
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- distance=2, running=true; massime aspettative 20 per 500 ms. Exists verifica la presenza di un oggetto, ma non la raggiungibilità del percorso. FINALLY interrompe la modalità in caso di uscita/errore normale; La cancellazione di emergenza del proprietario viene inoltre gestita dal cliente.

### Fermati per distanza, HP o tempo

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # Tre condizioni: indici 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 ecco la distanza di tracciamento, non il limite 12 è più alto.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # Lo script termina, il client continua il supporto e i controlli.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Arresto per QUALSIASI condizione: il target è più lontano delle celle 12 OPPURE il nostro HP non è superiore a 40% OPPURE sono trascorsi 30 secondi. Questo non è AND. StopWhen è riportato per intero, può essere spostato in Include. Uno significa accettazione, non arrivo.

### Aggiungi condizioni tramite un elenco senza una dimensione predefinita

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # È possibile aggiungere checks.Add(...) per altre condizioni/soglie.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ci fermiamo se il bersaglio è scomparso/morto/non è più Ally, non è rimasta più di 5 resistenza o la differenza in Z ha superato 16. false significa camminare. ToArray passa un elenco di righe di condizione; la dimensione non è specificata in anticipo. Se il bersaglio non è più Ally, il movimento non inizierà.

### Seguire fino all'avvicinamento, quindi disattivare completamente la modalità

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # Il normale Follow vicino al bersaglio rimane attivo. Condizione distance<=3
    # disattiva completamente la modalità: non seguiamo più l'ulteriore partenza del bersaglio.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Distanza mantenuta 1, condizione di arresto <=3; controllando ogni 250 ms potresti notare il risultato con un ritardo. Il timeout ms 15000 non consente il supporto a tempo indeterminato. Restituire Follow significa comunque accettare, non raggiungere i tre quadrati.

### Raccogliere le condizioni in DO ... LOOP: fermarsi allo stato 5 o 6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # Modifica l'elenco: qui sono presenti due stati, ma puoi aggiungerne altri.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # Aggiungiamo condizioni di altro tipo all'elenco costruito.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Una chiamata imposta l'intero elenco, non solo l'ultima riga.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DO WHILE raccoglie una condizione separata per ciascun elemento di statuses. Stop allo stato 5 OR 6, proprio HP <=40% OR dopo 30000 ms. Uno statuses vuoto salterà il ciclo, ma rimarranno le due condizioni successive. Aggiungi nuove linee fino a Follow; una successiva modifica a List non modifica la copia già installata. Per i controlli background non è necessario ripetere il corpo del loop.

### Espressioni proprie in LOOP UNTIL e tappa obbligatoria in Finally

```vb
FUNCTION StopEscort(leader, startedAt)
    # Funzione script, non stringa di campo stopConditions.
    # HP qui è in unità sanitarie, non in percentuale.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # Millisecondi; non UO.Timer().
    # Controlliamo anche prima del primo passaggio/attesa.
    # GetSerial restituisce la stringa hex, quindi la confrontiamo con la stringa zero.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # Non effettuiamo sondaggi continui sul gioco senza aspettare.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # L'uscita da LOOP non disattiva di per sé il seguito dello sfondo.
        UO.Follow(0)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- StopEscort(leader, startedAt) restituisce 1/0 compatibile con Boolean: il target è più lontano delle celle 12 O del proprio HP <=30 O 30 sono trascorsi secondi. Aggiungi OrElse (un'altra_condizione); per una combinazione obbligatoria di due controlli, utilizzare (condizione A AndAlso condizione B). HP sconosciuto può essere letto come 0; l'esempio quindi si rifiuta di iniziare. Mentre lo script è in esecuzione, controlla le espressioni circa ogni 250 ms; sospendere lo script sospende questi controlli. Finally invia uno stop in caso di uscita/errore normale; La cancellazione del proprietario viene inoltre tracciata dal cliente. Se il target è scomparso e il client ha già fermato Follow, questo ciclo terminerà secondo le sue condizioni, non oltre il controllo del timeout. Per lavorare dopo END SUB, utilizzare il quarto argomento come negli esempi precedenti.

### Corri verso l'esatto X, Y, Z

```vb
SUB Main()
    # Sostituisci le coordinate e Z con un punto accessibile sulla tua mappa.
    # distance=0: esatto X/Y; running=true: in corsa.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cinque argomenti: X=1445, Y=1690, Z=0, tolleranza X/Y=0, esegui. La restituzione di 1 indica l'accettazione e l'arrivo non completato. Una volta lì, l'attività si spegnerà completamente. Per interrompere manualmente in anticipo, chiamare UO.Follow(0).

### Al punto con uno stop in base alla tua HP, paralisi o tempo

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Una sfida: punto, ammissione due celle, corsa, l'intera gamma di condizioni.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB non disabilita i controlli dei clienti durante il viaggio.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Alla paralisi HP <=40%, o dopo 30 secondi, il client interrompe il percorso corrente. Altrimenti, l'attività terminerà entro due celle X/Y da (1445,1690), rigorosamente a Z=0. I controlli continuano sia durante la ricerca del percorso che durante lo spostamento; Questo non è un controllo una tantum prima dell'inizio. target.* non si applica in questo caso.

### Vai al punto, ma termina la scorta tre celle prima

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Funzione personalizzata: crea una singola riga di condizione.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # Il punto è dieci celle a est della posizione attuale.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- distance=0 nella chiamata specifica un arrivo esatto, ma la condizione distance<=3 termina l'attività prima, quando il controllo successivo rileva tale distanza. false significa camminare. Anche la differenza Z>16 o 20000 ms interrompe l'attività. La direzione non garantisce la percorribilità; sostituire l'offset con il punto del percorso.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
