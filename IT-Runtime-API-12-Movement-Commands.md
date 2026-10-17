[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Comandi di movimento

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addstep"></a>
### [UO.AddStep](IT-UO-Topic-movement#uo-addstep)

[Movimento](IT-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](IT-UO-Topic-movement#uo-cancelmove)

[Movimento](IT-UO-Topic-movement)

Disabilita consentendo ulteriori movimenti da parte dello script tramite MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](IT-UO-Topic-movement#uo-fixwalk)

[Movimento](IT-UO-Topic-movement)

Stampa un avviso che la patch del client nativo legacy FixWalk non è richiesta da ClassicUO.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](IT-UO-Topic-movement#uo-getdirection)

[Movimento](IT-UO-Topic-movement)

Legge la direzione del carattere dal modello client.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](IT-UO-Topic-world-geometry#uo-getnextstepz)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Calcola l'altezza stimata del passo successivo nella direzione specificata.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](IT-UO-Topic-movement#uo-getwalkmounttimer)

[Movimento](IT-UO-Topic-movement)

Mostra l'intervallo configurato di un passo della camminata a cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](IT-UO-Topic-movement#uo-getwalkunmounttimer)

[Movimento](IT-UO-Topic-movement)

Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](IT-UO-Topic-movement#uo-laststepquseddoor)

[Movimento](IT-UO-Topic-movement)

Legge o modifica manualmente il flag di tentativo di apertura della porta dell'ultimo comando StepQ.


<a id="api-uo-massmove"></a>
### [UO.MassMove](IT-UO-Topic-items#uo-massmove)

[Oggetti](IT-UO-Topic-items)

Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo l'attivazione MassMove trascinare con il mouse un elemento adatto: da questo viene determinato il contenitore di origine. Altri articoli di questo tipo provenienti dalla stessa fonte seguono automaticamente. Il terzo parametro è TYPE/Grafica, non ID dell'elemento. Tutti i moduli prevedono l'attesa del primo bonifico manuale; la destinazione esplicita specifica dove andrà.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](IT-UO-Topic-shops-vendors#uo-masspricemove)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Abilita il trasferimento di massa di articoli di un TYPE con prezzi automatici nell'inventario del tuo fornitore. La fonte è determinata dal primo trasferimento manuale. Ciascuna pila viene trasferita interamente ed è considerata un elemento; dopo la sua richiesta di prezzo, il cliente risponde e solo dopo continua la coda.


<a id="api-uo-move"></a>
### [UO.Move](IT-UO-Topic-movement#uo-move)

[Movimento](IT-UO-Topic-movement)

Legge se esiste un percorso automatico o passaggi di caratteri non ancora completati.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movimento](IT-UO-Topic-movement)

Risoluzione diagonale con due quadrati laterali bloccati.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](IT-UO-Topic-boats#uo-moveboat)

[Barche](IT-UO-Topic-boats)

Richiede la direzione e la velocità della barca.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movimento](IT-UO-Topic-movement)

Arresta/rifiuta il movimento quando la connessione viene interrotta.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movimento](IT-UO-Topic-movement)

Moltiplicatore euristico di Pathfinder come percentuale.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](IT-UO-Topic-items-Part-2#uo-moveitem)

[Oggetti](IT-UO-Topic-items)

Trasporta un oggetto/pila specifico tramite serial: catturato e lasciato cadere in un contenitore o a terra.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](IT-UO-Topic-items-Part-2#uo-moveitems)

[Oggetti](IT-UO-Topic-items)

Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra. Gli elementi sono selezionati da graphic e hue; ogni stack viene trasferito interamente. Si tratta di trasportare oggetti, non di camminare con il personaggio o di attivare interattivamente MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](IT-UO-Topic-movement#uo-moveoff)

[Movimento](IT-UO-Topic-movement)

Disabilita i passaggi chiave PMove compatibili.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](IT-UO-Topic-movement#uo-moveon)

[Movimento](IT-UO-Topic-movement)

Abilita i passaggi chiave PMove compatibili.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](IT-UO-Topic-movement#uo-moverstop)

[Movimento](IT-UO-Topic-movement)

Interrompe il percorso automatico di Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](IT-UO-Topic-movement-Part-2#uo-moveturncost)

[Movimento](IT-UO-Topic-movement)

Costo aggiuntivo per cambiare direzione quando si trova un percorso.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](IT-UO-Topic-movement#uo-movexy)

[Movimento](IT-UO-Topic-movement)

Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz)

[Movimento](IT-UO-Topic-movement)

Sposta il personaggio in un punto del mondo con tolleranze orizzontali e verticali separate.


<a id="api-uo-pmove"></a>
### [UO.PMove](IT-UO-Topic-movement-Part-2#uo-pmove)

[Movimento](IT-UO-Topic-movement)

Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](IT-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movimento](IT-UO-Topic-movement)

Legge il lato della direzione prevista dopo i passi già in coda del personaggio.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](IT-UO-Topic-character-Part-4#uo-removeearrings)

[Carattere](IT-UO-Topic-character)

Richiede la rimozione di un elemento dal livello Ear.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](IT-UO-Topic-client-ui#uo-removefigure)

[Client UI](IT-UO-Topic-client-ui)

Elimina una figura sulla mappa locale tramite il suo ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](IT-UO-Topic-party#uo-removefromparty)

[Gruppo](IT-UO-Topic-party)

Richiede la rimozione di un membro del gruppo entro serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](IT-UO-Topic-character-Part-4#uo-removehat)

[Carattere](IT-UO-Topic-character)

Richiede la rimozione di un elemento dal livello Hat.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](IT-UO-Topic-character-Part-4#uo-removeneckless)

[Carattere](IT-UO-Topic-character)

Richiede la rimozione di un elemento dal livello Collo.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](IT-UO-Topic-character-Part-4#uo-removering)

[Carattere](IT-UO-Topic-character)

Richiede la rimozione di un elemento dal livello Anello.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](IT-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Elimina il record statico dell'utente su ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](IT-UO-Topic-combat#uo-specmove)

[Combattimento](IT-UO-Topic-combat)

Invia una richiesta di passaggio direttamente al bridge.


<a id="api-uo-step"></a>
### [UO.Step](IT-UO-Topic-movement-Part-2#uo-step)

[Movimento](IT-UO-Topic-movement)

Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.


<a id="api-uo-stepq"></a>
### [UO.StepQ](IT-UO-Topic-movement-Part-2#uo-stepq)

[Movimento](IT-UO-Topic-movement)

Richiede un passaggio nella coda; il modulo aggiuntivo potrà attendere che la coda si liberi e venga confermato.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](IT-UO-Topic-boats#uo-stopboat)

[Barche](IT-UO-Topic-boats)

Richiede alla barca di fermarsi.

[UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento. UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
