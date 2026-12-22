[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Gioco API UO: indice alfabetico

[Eventi del client di gioco](IT-CSharp-Events#uo-client-events)



[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Tutti i nomi C# registrati sono presentati su schede separate. Il caso del nome in C# è significativo; la firma e i valori accettabili sono riportati nella carta.

[Quando usare i comandi UO](IT-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](IT-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](IT-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](IT-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](IT-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](IT-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](IT-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](IT-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](IT-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](IT-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](IT-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](IT-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](IT-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](IT-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](IT-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](IT-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](IT-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](IT-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](IT-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](IT-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](IT-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](IT-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](IT-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](IT-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](IT-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](IT-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](IT-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](IT-UO-Commands-01#entry-api-uo-activatehandle) — Richiede a Windows/SDL di portare in primo piano la finestra del client corrente.
- [UO.AddChatUserIgnore](IT-UO-Commands-01#entry-api-uo-addchatuserignore) — Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.
- [UO.AddDir](IT-UO-Commands-01#entry-api-uo-adddir) — Il valore viene aggiunto all'elenco `AddDir` dello stato di runtime corrente.
- [UO.AddFigure](IT-UO-Commands-01#entry-api-uo-addfigure) — Aggiunge una figura locale alla mappa del mondo ClassicUO e restituisce il suo ID. La figura viene memorizzata sul lato client, il server di gioco non viene informato.
- [UO.AddFindList](IT-UO-Commands-01#entry-api-uo-addfindlist) — Aggiunge la regola type/hue all'insieme denominato per UO.FindList.
- [UO.AddGate](IT-UO-Commands-01#entry-api-uo-addgate) — Il valore viene aggiunto all'elenco `AddGate` dello stato di runtime corrente.
- [UO.AddGumpIgnoreByID](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) — Aggiunge il gump numerico ID all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Aggiunge il serial gump all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.
- [UO.AddIgnoreList](IT-UO-Commands-01#entry-api-uo-addignorelist) — Prepara un insieme di cose con nome che dovrebbero essere saltate durante la ricerca: ad esempio, non selezionare l'oro o non selezionare cose di un certo colore.
- [UO.AddJournalIgnore](IT-UO-Commands-01#entry-api-uo-addjournalignore) — Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.
- [UO.AddObject](IT-UO-Commands-01#entry-api-uo-addobject) — Memorizza un oggetto denominato serial per un utilizzo successivo da parte degli script.
- [UO.AddRecall](IT-UO-Commands-01#entry-api-uo-addrecall) — Il valore viene aggiunto all'elenco `AddRecall` dello stato di runtime corrente.
- [UO.AddStep](IT-UO-Commands-01#entry-api-uo-addstep) — Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato di runtime corrente.
- [UO.AddToJournal](IT-UO-Commands-01#entry-api-uo-addtojournal) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.AddToSystemJournal](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.AddToSystemJournalEx](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) — Visualizza una linea locale nella finestra di gioco e registra una visualizzazione approssimativa del disegno specificato. Utile per messaggi diagnostici di script distinguibili.
- [UO.AddType](IT-UO-Commands-01#entry-api-uo-addtype) — Memorizza un nome descrittivo per l'elemento o il tipo di grafica del corpo mobile.
- [UO.AddUserStatic](IT-UO-Commands-01#entry-api-uo-adduserstatic) — Aggiunge una voce statica personalizzata allo stato dello script locale.
- [UO.Alarm](IT-UO-Commands-01#entry-api-uo-alarm) — Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.
- [UO.Alive](IT-UO-Commands-01#entry-api-uo-alive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.AllPrice](IT-UO-Commands-01#entry-api-uo-allprice) — Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore.
- [UO.AlwaysRun](IT-UO-Commands-01#entry-api-uo-alwaysrun) — corsa permanente di questa esecuzione.
- [UO.ApiNameExists](IT-UO-Commands-01#entry-api-uo-apinameexists) — Controlla la registrazione del nome della funzione nativa richiamata.
- [UO.ApiParameterExists](IT-UO-Commands-01#entry-api-uo-apiparameterexists) — Controlla se è registrato un valore di runtime o un oggetto denominato.
- [UO.ApiSignatureExists](IT-UO-Commands-01#entry-api-uo-apisignatureexists) — Verifica la registrazione di un nome con il numero di argomenti specificato.
- [UO.Arm](IT-UO-Commands-01#entry-api-uo-arm) — Ripristina un set di armi e scudi con nome precedentemente salvato.
- [UO.Armor](IT-UO-Commands-01#entry-api-uo-armor) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.Attack](IT-UO-Commands-01#entry-api-uo-attack) — Dirige una richiesta di attacco a uno specifico serial.
- [UO.AttackNearest](IT-UO-Commands-02#entry-api-uo-attacknearest) — Seleziona un bersaglio di combattimento adatto e lo passa al gestore dell'attacco.
- [UO.AutoBuy](IT-UO-Commands-02#entry-api-uo-autobuy) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoBuyDelay](IT-UO-Commands-02#entry-api-uo-autobuydelay) — Leggere senza argomenti; modificare con un argomento — ritardo degli acquisti automatici.
- [UO.AutoBuyEnabled](IT-UO-Commands-02#entry-api-uo-autobuyenabled) — Leggere senza argomenti; modificare con un argomento — acquisto automatico.
- [UO.AutoBuyEx](IT-UO-Commands-02#entry-api-uo-autobuyex) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoBuyLists](IT-UO-Commands-02#entry-api-uo-autobuylists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole di acquisto.
- [UO.AutoBuyRules](IT-UO-Commands-02#entry-api-uo-autobuyrules) — Leggere senza argomenti; modificare con un argomento — regole di acquisto.
- [UO.AutoCloseDoorDelayMs](IT-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Leggere senza argomenti; modificare con un argomento — ritardo di chiusura delle porte.
- [UO.AutoCloseDoors](IT-UO-Commands-02#entry-api-uo-autoclosedoors) — Leggere senza argomenti; modificare con un argomento — chiusura delle porte dietro al giocatore.
- [UO.AutoloadFile](IT-UO-Commands-02#entry-api-uo-autoloadfile) — Leggere senza argomenti; modificare con un argomento — selezione del file iniziale.
- [UO.AutoLootBagSerial](IT-UO-Commands-02#entry-api-uo-autolootbagserial) — Leggere senza argomenti; modificare con un argomento — borsa di destinazione del bottino.
- [UO.AutoLootDelay](IT-UO-Commands-02#entry-api-uo-autolootdelay) — Leggere senza argomenti; modificare con un argomento — ritardo di raccolta del bottino.
- [UO.AutoLootEnabled](IT-UO-Commands-02#entry-api-uo-autolootenabled) — Leggere senza argomenti; modificare con un argomento — raccolta automatica del bottino.
- [UO.AutoLootFromGround](IT-UO-Commands-02#entry-api-uo-autolootfromground) — Leggere senza argomenti; modificare con un argomento — raccolta da terra.
- [UO.AutoLootLists](IT-UO-Commands-02#entry-api-uo-autolootlists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole del bottino.
- [UO.AutoLootRange](IT-UO-Commands-02#entry-api-uo-autolootrange) — Leggere senza argomenti; modificare con un argomento — raggio di raccolta.
- [UO.AutoLootRules](IT-UO-Commands-02#entry-api-uo-autolootrules) — Leggere senza argomenti; modificare con un argomento — regole del bottino.
- [UO.AutoMenu](IT-UO-Commands-02#entry-api-uo-automenu) — Durante l’aggiornamento il client cerca un menu aperto con `prompt` nel titolo e una voce con `choice`, ignorando maiuscole e minuscole.
- [UO.AutoNavigateAroundObstacles](IT-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Leggere senza argomenti; modificare con un argomento — aggiramento degli ostacoli per Step.
- [UO.AutoSell](IT-UO-Commands-02#entry-api-uo-autosell) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoSellDelay](IT-UO-Commands-02#entry-api-uo-autoselldelay) — Leggere senza argomenti; modificare con un argomento — ritardo delle vendite automatiche.
- [UO.AutoSellEnabled](IT-UO-Commands-02#entry-api-uo-autosellenabled) — Leggere senza argomenti; modificare con un argomento — vendita automatica.
- [UO.AutoSellLists](IT-UO-Commands-02#entry-api-uo-autoselllists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole di vendita.
- [UO.AutoSellRules](IT-UO-Commands-02#entry-api-uo-autosellrules) — Leggere senza argomenti; modificare con un argomento — regole di vendita.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](IT-UO-Commands-02#entry-api-uo-backpack) — Restituisce il ID dello zaino equipaggiato del personaggio attuale.
- [UO.BandageSelf](IT-UO-Commands-02#entry-api-uo-bandageself) — Posiziona il personaggio come bersaglio UO.Wait e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.
- [UO.BookClearText](IT-UO-Commands-02#entry-api-uo-bookcleartext) — Rimuove il testo da tutte le pagine di un libro modificabile aperto, preservando il titolo e l'autore.
- [UO.BookGetPageText](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) — Legge il testo di una pagina dell'ultimo libro aperto.
- [UO.BookSetHeader](IT-UO-Commands-02#entry-api-uo-booksetheader) — Specifica il titolo e l'autore del libro modificabile aperto.
- [UO.BookSetPageText](IT-UO-Commands-02#entry-api-uo-booksetpagetext) — Sostituisce il testo di una pagina di un libro modificabile aperto.
- [UO.BookSetText](IT-UO-Commands-02#entry-api-uo-booksettext) — Scrive il testo dalla prima pagina di un libro modificabile aperto.
- [UO.Bow](IT-UO-Commands-02#entry-api-uo-bow) — Invia l'azione del personaggio dell'arco tramite GameActions.EmoteAction.
- [UO.Buy](IT-UO-Commands-02#entry-api-uo-buy) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](IT-UO-Commands-02#entry-api-uo-calcdir) — Calcola la direzione da un punto del mondo a un altro. Il personaggio non si muove.
- [UO.CallSub](IT-UO-Commands-03#entry-api-uo-callsub) — Avvia il delegato C# precedentemente registrato nell'esecuzione corrente tramite RegisterRoutine(nome, gestore).
- [UO.CancelAllMenuHooks](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.
- [UO.CancelGump](IT-API-UO-CancelGump) — Chiude il gump del server selezionato tramite un risolutore compatibile CloseSimpleGump.
- [UO.CancelMenu](IT-API-UO-CancelMenu) — Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.
- [UO.CancelMove](IT-UO-Commands-03#entry-api-uo-cancelmove) — Disabilita consentendo ulteriori movimenti da parte dello script tramite MoveOff.
- [UO.CancelTarget](IT-API-UO-CancelTarget) — Annulla il cursore attivo e cancella le risposte preparate del mirino.
- [UO.CancelTrade](IT-UO-Commands-03#entry-api-uo-canceltrade) — Annulla lo scambio selezionato e ne chiude la finestra.
- [UO.CancelWaitTarget](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) — Cancella le risposte del mirino preparate.
- [UO.CanChangeName](IT-UO-Commands-03#entry-api-uo-canchangename) — Controlla il segno noto del client della capacità di rinominare mobile.
- [UO.Cast](IT-UO-Commands-03#entry-api-uo-cast) — Richiede l'uso di un incantesimo per nome.
- [UO.CastAbility](IT-UO-Commands-03#entry-api-uo-castability) — Attiva/disattiva l'abilità attualmente selezionata dell'arma attuale tramite UseAbility: richiamare nuovamente un'abilità già selezionata la deseleziona.
- [UO.CastToObject](IT-UO-Commands-03#entry-api-uo-casttoobject) — Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numerico ID.
- [UO.ChangeJournalLength](IT-UO-Commands-03#entry-api-uo-changejournallength) — Modifica il limite della cronologia del registro client che viene conservato.
- [UO.ChangeProfile](IT-UO-Commands-03#entry-api-uo-changeprofile) — Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.
- [UO.CharacterTitle](IT-UO-Commands-03#entry-api-uo-charactertitle) — Legge il titolo del personaggio.
- [UO.CharName](IT-UO-Commands-03#entry-api-uo-charname) — Legge il nome del personaggio.
- [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) — Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio.
- [UO.CharTitle](IT-UO-Commands-03#entry-api-uo-chartitle) — Legge il titolo del personaggio.
- [UO.CheckLag](IT-UO-Commands-03#entry-api-uo-checklag) — Controlla se è stata ricevuta una nuova risposta dal server di gioco entro il tempo assegnato. Utile prima di continuare lo script dopo un ritardo di rete.
- [UO.CheckLOS](IT-UO-Commands-03#entry-api-uo-checklos) — Verifica la passabilità locale di una linea tra due punti sulla mappa tramite CheckPortableLineOfSight.
- [UO.CircleTrans](IT-UO-Commands-03#entry-api-uo-circletrans) — Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.
- [UO.ClearBadLocationList](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) — Cancella tutte le coppie salvate da SetBadLocation.
- [UO.ClearBadObjectList](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) — Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nel runtime corrente.
- [UO.ClearChatUserIgnore](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) — Rimuove tutti i filtri del nome mittente senza distinzione tra maiuscole e minuscole JournalManager.
- [UO.ClearClassMask](IT-UO-Commands-03#entry-api-uo-clearclassmask) — Rimuove una regola dell'attrezzatura personalizzata o tutte le regole del runtime dello script corrente. Utile prima di riconfigurare i set o disabilitare la priorità temporanea.
- [UO.ClearContextMenu](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) — Rimuove il modello di menu contestuale locale corrente.
- [UO.ClearFigures](IT-UO-Commands-03#entry-api-uo-clearfigures) — Elimina tutte le forme di mappa personalizzate e le relative voci di runtime.
- [UO.ClearFindList](IT-UO-Commands-03#entry-api-uo-clearfindlist) — Rimuove le definizioni di un set di ricerca denominato o di tutti i set AddFindList del runtime corrente. Utilizzato prima di riconfigurare i filtri per evitare che le regole si accumulino.
- [UO.ClearGumpsIgnore](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) — Cancella entrambi i set di runtime Gump ID e Gump serial ignorati.
- [UO.ClearIgnoreList](IT-UO-Commands-03#entry-api-uo-clearignorelist) — Reimposta le eccezioni di ricerca. Con un nome - solo un set type/hue.
- [UO.ClearInfoWindow](IT-UO-Commands-03#entry-api-uo-clearinfowindow) — Cancella le righe della finestra di testo del client.
- [UO.ClearJournal](IT-UO-Commands-03#entry-api-uo-clearjournal) — Rimuove le righe dal registro locale condiviso.
- [UO.ClearJournalIgnore](IT-UO-Commands-03#entry-api-uo-clearjournalignore) — Rimuove tutti i filtri di testo JournalManager.
- [UO.ClearShopList](IT-UO-Commands-03#entry-api-uo-clearshoplist) — Svuota le regole di acquisto/vendita del proprietario e disabilita entrambi gli automatismi.
- [UO.ClearSystemJournal](IT-UO-Commands-03#entry-api-uo-clearsystemjournal) — Rimuove le righe con il nome dell'autore System.
- [UO.ClearUserStatics](IT-UO-Commands-03#entry-api-uo-clearuserstatics) — Rimuove tutte le voci di runtime statiche dell'utente e gli oggetti del gestore statico locale.
- [UO.Click](IT-UO-Commands-04#entry-api-uo-click) — Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
- [UO.ClickOnObject](IT-UO-Commands-04#entry-api-uo-clickonobject) — Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
- [UO.ClientHide](IT-UO-Commands-04#entry-api-uo-clienthide) — Nasconde serial un oggetto caricato o un altro personaggio solo nella visualizzazione ClassicUO, inclusi contenitori, bambole di carta e oggetti equipaggiati.
- [UO.ClientInfo](IT-UO-Commands-04#entry-api-uo-clientinfo) — Legge brevi informazioni sul client in esecuzione.
- [UO.ClientMarkChar](IT-UO-Commands-04#entry-api-uo-clientmarkchar) — Aggiorna le etichette del client LastTarget e/o LastAttack.
- [UO.ClientPath](IT-UO-Commands-04#entry-api-uo-clientpath) — Restituisce la directory di installazione/eseguibile del client.
- [UO.ClientPrint](IT-UO-Commands-04#entry-api-uo-clientprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.ClientPrintEx](IT-UO-Commands-04#entry-api-uo-clientprintex) — Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio.
- [UO.ClientProfilePath](IT-UO-Commands-04#entry-api-uo-clientprofilepath) — Restituisce la directory del profilo client corrente.
- [UO.ClientRequestObjectTarget](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.
- [UO.ClientRequestTileTarget](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — Apre un mirino locale per selezionare manualmente un punto/riquadro o un oggetto.
- [UO.ClientTargetResponse](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) — Copia il risultato dell'ultimo ClientRequest* locale in un array.
- [UO.ClientTargetResponsePresent](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.
- [UO.CloseClientGump](IT-UO-Commands-04#entry-api-uo-closeclientgump) — Rimuove i gump del server locale il cui ServerSerial corrisponde al ID passato.
- [UO.CloseClientUIWindow](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) — Chiude la finestra del client locale del tipo specificato per un oggetto specifico.
- [UO.CloseHandle](IT-UO-Commands-04#entry-api-uo-closehandle) — Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
- [UO.CloseMenu](IT-UO-Commands-04#entry-api-uo-closemenu) — Cancella tutti i menu del vecchio server attivi tramite CancelForBadNewbie.
- [UO.CloseSimpleGump](IT-UO-Commands-04#entry-api-uo-closesimplegump) — Chiude localmente un server gump che può essere chiuso da un indice rigoroso.
- [UO.CloseUO](IT-UO-Commands-04#entry-api-uo-closeuo) — Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
- [UO.ColdResist](IT-UO-Commands-04#entry-api-uo-coldresist) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.ColorPrint](IT-UO-Commands-04#entry-api-uo-colorprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.CommandPrefix](IT-UO-Commands-04#entry-api-uo-commandprefix) — Leggere senza argomenti; modificare con un argomento — prefisso dei comandi in chat.
- [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor) — Imposta UO hue per i successivi messaggi di sistema di questo runtime di script.
- [UO.ConfirmTrade](IT-UO-Commands-04#entry-api-uo-confirmtrade) — Imposta il flag di consenso personalizzato sull'exchange selezionato.
- [UO.Connect](IT-API-UO-Connect) — Richiede la connessione o la riconnessione della sessione client corrente.
- [UO.Connected](IT-API-UO-Connected) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.ConnectedTime](IT-UO-Commands-04#entry-api-uo-connectedtime) — Restituisce il timbro del calendario dell'ultimo ingresso riuscito del personaggio nel mondo.
- [UO.ConsoleEntryReply](IT-UO-Commands-04#entry-api-uo-consoleentryreply) — Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](IT-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](IT-UO-Commands-04#entry-api-uo-consoleprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.ContainerOf](IT-UO-Commands-04#entry-api-uo-containerof) — Legge il genitore immediato dell'elemento.
- [UO.ContainerOff](IT-UO-Commands-04#entry-api-uo-containeroff) — Reimposta il contenitore di runtime di ricezione designato.
- [UO.ConvertIntegerToFlags](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) — Analizza una maschera numerica di flag di riquadro in un array di nomi di enumerazione TileFlag.
- [UO.Count](IT-UO-Commands-04#entry-api-uo-count) — Esegue una ricerca e riassume le unità degli elementi trovati.
- [UO.CountEx](IT-API-UO-CountEx) — Conta le unità direttamente nel contenitore, senza cercare nelle borse annidate.
- [UO.CountGround](IT-UO-Commands-04#entry-api-uo-countground) — Esegue una ricerca e riassume le unità degli elementi trovati.

<a name="uo-letter-d"></a>

## D

- [UO.Date](IT-UO-Commands-05#entry-api-uo-date) — Legge la data del calendario locale del computer con il numero YYMMDD. Utile per nominare una serie di attività giornaliere o rilevare cambiamenti di data.
- [UO.Dead](IT-UO-Commands-05#entry-api-uo-dead) — Controlla la morte del personaggio.
- [UO.DeleteFindList](IT-UO-Commands-05#entry-api-uo-deletefindlist) — Rimuove tutte le definizioni che corrispondono al prefisso list, list/type o list/type/color specificato.
- [UO.DeleteIgnoreList](IT-UO-Commands-05#entry-api-uo-deleteignorelist) — Rimuove l'intero filtro denominato o le regole selezionate al suo interno.
- [UO.DeleteJournal](IT-UO-Commands-05#entry-api-uo-deletejournal) — Rimuove le righe dal registro locale condiviso.
- [UO.DeleteObject](IT-UO-Commands-05#entry-api-uo-deleteobject) — Rimuove il nome dell'oggetto memorizzato dalla tabella di runtime.
- [UO.Dex](IT-UO-Commands-05#entry-api-uo-dex) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.Dexterity](IT-UO-Commands-05#entry-api-uo-dexterity) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.Dir](IT-UO-Commands-05#entry-api-uo-dir) — Legge la direzione del carattere dal modello client.
- [UO.Direction](IT-UO-Commands-05#entry-api-uo-direction) — Legge la direzione del carattere dal modello client.
- [UO.Disarm](IT-UO-Commands-05#entry-api-uo-disarm) — Rimuove armi e scudi dalle mani: livelli 1 e 2. Non influisce sugli indumenti.
- [UO.Disconnect](IT-API-UO-Disconnect) — Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.
- [UO.DisconnectedTime](IT-API-UO-DisconnectedTime) — Restituisce il timbro del calendario dell'ultima volta che la connessione al gioco è stata persa.
- [UO.Dismount](IT-API-UO-Dismount) — Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo.
- [UO.Dist](IT-UO-Commands-05#entry-api-uo-dist) — Calcola la distanza in celle tra due punti del mondo: la maggiore delle differenze assolute tra X e Y.
- [UO.Drag](IT-UO-Commands-05#entry-api-uo-drag) — Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse in una finestra di Windows.
- [UO.DragItem](IT-UO-Commands-05#entry-api-uo-dragitem) — Raccoglie un oggetto specifico e lo ricorda per DropItem questo runtime.
- [UO.Dress](IT-UO-Commands-05#entry-api-uo-dress) — Ripristina un set di vestiti con nome salvato in precedenza.
- [UO.DressSavedSet](IT-UO-Commands-05#entry-api-uo-dresssavedset) — Ripristina un set di vestiti salvato chiamando UO.SetDress() senza nome.
- [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed) — Legge o imposta la pausa tra le operazioni di vestizione/svestizione nel runtime corrente. Aiuta a evitare di inviare una serie di azioni troppo rapidamente per le regole del server.
- [UO.Drop](IT-UO-Commands-05#entry-api-uo-drop) — Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al suolo sotto il personaggio.
- [UO.DropCheckCoord](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) — Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti a terra.
- [UO.DropDelay](IT-UO-Commands-05#entry-api-uo-dropdelay) — Legge o modifica il ritardo di runtime GrabDelay utilizzato dai trasferimenti di articoli.
- [UO.DropHere](IT-UO-Commands-05#entry-api-uo-drophere) — Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.
- [UO.DropItem](IT-UO-Commands-05#entry-api-uo-dropitem) — Reimposta un elemento precedentemente raccolto con successo tramite Drag/DragItem nello stesso runtime.
- [UO.Dump](IT-UO-Commands-05#entry-api-uo-dump) — Stampa un'istantanea diagnostica di un oggetto noto al client.
- [UO.Dye](IT-UO-Commands-05#entry-api-uo-dye) — Utilizza l'oggetto colorante trasferito; il secondo argomento preimposta l'oggetto UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](IT-UO-Commands-05#entry-api-uo-easyobject) — Memorizza il nome dell'oggetto senza una query di destinazione interattiva.
- [UO.EmoteAction](IT-UO-Commands-05#entry-api-uo-emoteaction) — Invia il nome della stringa di azione/animazione del carattere a GameActions.EmoteAction.
- [UO.EmptyContainer](IT-UO-Commands-06#entry-api-uo-emptycontainer) — Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore specificato.
- [UO.EnergyResist](IT-UO-Commands-06#entry-api-uo-energyresist) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.Equip](IT-UO-Commands-06#entry-api-uo-equip) — Equipaggia l'oggetto selezionato al livello specificato del tuo personaggio.
- [UO.EquipDressSet](IT-UO-Commands-06#entry-api-uo-equipdressset) — Nome alternativo DressSavedSet: ripristina lo stesso set di vestiti senza nome.
- [UO.EquipItems](IT-UO-Commands-06#entry-api-uo-equipitems) — Equipaggia un oggetto o una serie di oggetti. Lo strato di ogni articolo è determinato dai suoi dati indossabili, quindi l'articolo può essere indossato da uno zaino.
- [UO.EquipLastWeapon](IT-UO-Commands-06#entry-api-uo-equiplastweapon) — Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.
- [UO.EquipT](IT-UO-Commands-06#entry-api-uo-equipt) — Cerca un oggetto nello zaino per grafica e ne chiede l’equipaggiamento nello spazio indicato.
- [UO.Equipt](IT-UO-Commands-06#entry-api-uo-equipt-integer) — Chiede di equipaggiare un oggetto per spazio numerico e grafica. Indica se il client ha accettato la richiesta.
- [UO.EUO2ID](IT-UO-Commands-05#entry-api-uo-euo2id) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.EUO2Inj](IT-UO-Commands-05#entry-api-uo-euo2inj) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.EUO2Type](IT-UO-Commands-05#entry-api-uo-euo2type) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.Exec](IT-UO-Commands-06#entry-api-uo-exec) — Esegue un comando di gioco di testo o esegue un delegato C# registrato o un file C# caricato.
- [UO.Exists](IT-UO-Commands-06#entry-api-uo-exists) — Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
- [UO.ExtChangeProfile](IT-UO-Commands-06#entry-api-uo-extchangeprofile) — Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.
- [UO.ExtendedInfo](IT-UO-Commands-06#entry-api-uo-extendedinfo) — Restituisce quattro campi della configurazione della connessione client corrente.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](IT-UO-Commands-06#entry-api-uo-fillinfowindow) — Aggiunge una riga a una finestra di testo e la visualizza.
- [UO.FillNewWindow](IT-UO-Commands-06#entry-api-uo-fillnewwindow) — Sostituisce il contenuto della finestra di testo del client con il testo fornito e mostra la finestra.
- [UO.FilterSpeech](IT-UO-Commands-06#entry-api-uo-filterspeech) — Abilita o disabilita il filtro vocale del client.
- [UO.FilterWeather](IT-UO-Commands-06#entry-api-uo-filterweather) — Abilita o disabilita il filtro meteo del client.
- [UO.FindAnyType](IT-UO-Commands-06#entry-api-uo-findanytype) — Trova il mobile caricato più vicino con uno dei corpi graphic indicati.
- [UO.FindAtCoord](IT-UO-Commands-06#entry-api-uo-findatcoord) — Cerca gli oggetti del mondo caricati su un esatto riquadro X/Y della mappa corrente.
- [UO.FindByNotoriety](IT-UO-Commands-07#entry-api-uo-findbynotoriety) — Trova l'altro personaggio/NPC più vicino con uno degli stati di notorietà specificati.
- [UO.FindCount](IT-UO-Commands-07#entry-api-uo-findcount) — Legge il numero di uno nello stack specificato se viene passato ID. La forma senza argomenti mantiene un significato separato: il numero di oggetti dell'ultima ricerca.
- [UO.FindDistance](IT-UO-Commands-07#entry-api-uo-finddistance) — Legge o modifica il raggio di ricerca orizzontale predefinito.
- [UO.FindFullQuantity](IT-UO-Commands-07#entry-api-uo-findfullquantity) — Legge il numero totale di unità nell'ultima istantanea di ricerca.
- [UO.FindItem](IT-UO-Commands-07#entry-api-uo-finditem) — Legge serial del primo risultato dell'ultima ricerca regolare.
- [UO.FindList](IT-UO-Commands-07#entry-api-uo-findlist) — Cerca elementi scaricati o cellulari su più type/hue. Restituisce il primo serial come stringa e memorizza l'intero risultato ordinato per FindItem, FindCount e GetFoundItems.
- [UO.FindMan](IT-UO-Commands-07#entry-api-uo-findman) — Trova uno serial per notorietà, distanza, altezza, corpo e hue. Utilizzato per preselezionare un bersaglio senza attacco automatico.
- [UO.FindMobile](IT-UO-Commands-07#entry-api-uo-findmobile) — Trova il personaggio/creatura caricato più vicino utilizzando filtri di stringhe congiunte. Escluso il giocatore stesso.
- [UO.FindNotoriety](IT-UO-Commands-07#entry-api-uo-findnotoriety) — Cerca un altro mobile uno per uno body/type e notorietà consentita.
- [UO.FindQuantity](IT-UO-Commands-07#entry-api-uo-findquantity) — Legge la quantità corrente nel primo risultato della ricerca.
- [UO.FindType](IT-UO-Commands-08#entry-api-uo-findtype) — Cerca tra oggetti e personaggi già scaricati dal client.
- [UO.FindTypeEx](IT-UO-Commands-08#entry-api-uo-findtypeex) — Cerca un grafico e un colore in un contenitore o per terra e restituisce quello trovato ID.
- [UO.FindTypesArrayEx](IT-UO-Commands-08#entry-api-uo-findtypesarrayex) — In un attraversamento cerca grafici, colori e contenitori diversi e restituisce quello trovato ID. L'elenco completo viene letto tramite GetFoundItems.
- [UO.FindVertical](IT-UO-Commands-08#entry-api-uo-findvertical) — Legge o modifica il dislivello consentito nella ricerca predefinita.
- [UO.FireResist](IT-UO-Commands-08#entry-api-uo-fireresist) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.Flying](IT-UO-Commands-08#entry-api-uo-flying) — Controlla se il personaggio sta attualmente volando.
- [UO.Follow](IT-API-UO-Follow) — Abilita il tracciamento in background del carattere caricato/NPC o il movimento verso i punti X, Y, Z.
- [UO.FollowAccuracyZ](IT-API-UO-FollowAccuracyZ) — Legge o imposta la differenza di quota Z massima per `Follow` tramite l’ID di un personaggio o PNG.
- [UO.Followers](IT-UO-Commands-08#entry-api-uo-followers) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.FollowersMax](IT-UO-Commands-08#entry-api-uo-followersmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.FollowState](IT-API-UO-FollowState) — Legge lo stato del percorso Follow associato all’esecuzione corrente dello script. La chiamata è di sola lettura.
- [UO.FontColor](IT-UO-Commands-08#entry-api-uo-fontcolor) — Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.
- [UO.Forget](IT-UO-Commands-08#entry-api-uo-forget) — Senza messaggio, rimuove il nome memorizzato dagli oggetti runtime.
- [UO.FoundedParamId](IT-UO-Commands-08#entry-api-uo-foundedparamid) — Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
- [UO.Frozen](IT-UO-Commands-08#entry-api-uo-frozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.FunRunning](IT-UO-Commands-08#entry-api-uo-funrunning) — Controlla se viene eseguita la richiamata C# registrata con il nome specificato. Risultato 1 abilita la pausa manuale; un'attività completata o annullata dà 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](IT-UO-Commands-08#entry-api-uo-gameserveripstring) — Legge l'indirizzo del server configurato dalle impostazioni globali del client.
- [UO.GetAbilityID](IT-UO-Commands-08#entry-api-uo-getabilityid) — Risolve il nome dell'abilità dell'arma o la stringa numerica nella directory del client ID.
- [UO.GetAbilityName](IT-UO-Commands-08#entry-api-uo-getabilityname) — Restituisce il nome dell'abilità di un'arma dalla sua directory ID.
- [UO.GetActiveAbility](IT-UO-Commands-08#entry-api-uo-getactiveability) — Legge il nome dell'abilità di combattimento attivata del tuo personaggio.
- [UO.GetAlive](IT-UO-Commands-08#entry-api-uo-getalive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.GetAltName](IT-UO-Commands-09#entry-api-uo-getaltname) — Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
- [UO.GetArmor](IT-UO-Commands-09#entry-api-uo-getarmor) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetArrayLength](IT-UO-Commands-09#entry-api-uo-getarraylength) — Conta le celle immediate dell'array per un'iterazione limitata e una lettura sicura dell'indice.
- [UO.GetARStatus](IT-UO-Commands-08#entry-api-uo-getarstatus) — Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale.
- [UO.GetAutoBuyDelay](IT-UO-Commands-09#entry-api-uo-getautobuydelay) — ritardo degli acquisti automatici.
- [UO.GetAutoSellDelay](IT-UO-Commands-09#entry-api-uo-getautoselldelay) — ritardo delle vendite automatiche.
- [UO.GetBuffBarInfo](IT-UO-Commands-09#entry-api-uo-getbuffbarinfo) — Restituisce un'istantanea delle icone dei buff del personaggio corrente.
- [UO.GetCharsListForShard](IT-UO-Commands-09#entry-api-uo-getcharslistforshard) — Restituisce i nomi dei personaggi dello shard corrente noto al client.
- [UO.GetCliloc](IT-UO-Commands-09#entry-api-uo-getcliloc) — Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.
- [UO.GetClilocByID](IT-UO-Commands-09#entry-api-uo-getclilocbyid) — Traduce il modello clicoc dai file di gioco e sostituisce i parametri passati.
- [UO.GetColdResist](IT-UO-Commands-09#entry-api-uo-getcoldresist) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.GetColor](IT-UO-Commands-09#entry-api-uo-getcolor) — Legge l'oggetto hue e lo formatta come una stringa esadecimale.
- [UO.GetContent](IT-UO-Commands-09#entry-api-uo-getcontent) — Legge il contenuto diretto di un contenitore o di oggetti caricati a terra.
- [UO.GetContextMenu](IT-UO-Commands-09#entry-api-uo-getcontextmenu) — Legge le stringhe di elementi del modello di menu contestuale corrente.
- [UO.GetDead](IT-UO-Commands-09#entry-api-uo-getdead) — Controlla la morte del personaggio.
- [UO.GetDex](IT-UO-Commands-09#entry-api-uo-getdex) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.GetDexterity](IT-UO-Commands-09#entry-api-uo-getdexterity) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.GetDir](IT-UO-Commands-09#entry-api-uo-getdir) — Legge la direzione del carattere dal modello client.
- [UO.GetDirection](IT-UO-Commands-09#entry-api-uo-getdirection) — Legge la direzione del carattere dal modello client.
- [UO.GetDistance](IT-UO-Commands-09#entry-api-uo-getdistance) — Misura la distanza nelle celle in base alle differenze X/Y massime. Questa è una stima geometrica senza pathfinding.
- [UO.GetEasyUO](IT-UO-Commands-09#entry-api-uo-geteasyuo) — Legge una stringa dal registro Windows dell'utente EasyUO.
- [UO.GetEnergyResist](IT-UO-Commands-09#entry-api-uo-getenergyresist) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.GetEquipment](IT-UO-Commands-09#entry-api-uo-getequipment) — Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.
- [UO.GetFindedList](IT-UO-Commands-09#entry-api-uo-getfindedlist) — Crea una copia della lista ID dell'ultima ricerca normale.
- [UO.GetFireResist](IT-UO-Commands-09#entry-api-uo-getfireresist) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.GetFlags](IT-UO-Commands-09#entry-api-uo-getflags) — Legge la maschera di bit Entity.Flags da un oggetto noto locale.
- [UO.GetFlying](IT-UO-Commands-09#entry-api-uo-getflying) — Controlla se il personaggio sta attualmente volando.
- [UO.GetFollowers](IT-UO-Commands-09#entry-api-uo-getfollowers) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetFollowersMax](IT-UO-Commands-09#entry-api-uo-getfollowersmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetFoundedText](IT-UO-Commands-10#entry-api-uo-getfoundedtext) — Restituisce il testo della voce di registro selezionata.
- [UO.GetFoundedTextColor](IT-UO-Commands-10#entry-api-uo-getfoundedtextcolor) — Restituisce il colore della voce di registro selezionata.
- [UO.GetFoundedTextID](IT-UO-Commands-10#entry-api-uo-getfoundedtextid) — Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
- [UO.GetFoundedTextIndex](IT-UO-Commands-10#entry-api-uo-getfoundedtextindex) — Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
- [UO.GetFoundedTextSerial](IT-UO-Commands-10#entry-api-uo-getfoundedtextserial) — Restituisce serial l'autore della registrazione a giornale selezionata.
- [UO.GetFoundedTextTimer](IT-UO-Commands-10#entry-api-uo-getfoundedtexttimer) — Restituisce il timestamp in millisecondi della voce di log selezionata.
- [UO.GetFoundItems](IT-UO-Commands-10#entry-api-uo-getfounditems) — Crea una copia della lista ID dell'ultima ricerca normale.
- [UO.GetFrozen](IT-UO-Commands-10#entry-api-uo-getfrozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetGlobal](IT-API-UO-GetGlobal) — Legge per chiave un valore di testo condiviso fra script e profili.
- [UO.GetGlobalShared](IT-API-UO-GetGlobalShared) — Legge per chiave un valore di testo condiviso fra script e profili.
- [UO.GetGold](IT-UO-Commands-10#entry-api-uo-getgold) — Legge la quantità di oro dallo stato attuale del personaggio.
- [UO.GetGraphic](IT-UO-Commands-10#entry-api-uo-getgraphic) — Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.
- [UO.GetGump](IT-API-UO-GetGump) — Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra.
- [UO.GetGumpButtonsDescription](IT-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) — Restituisce le descrizioni dei normali pulsanti gump del server.
- [UO.GetGumpCount](IT-UO-Commands-10#entry-api-uo-getgumpcount) — Versione breve GetGumpsCount: numero di gump del server attivi.
- [UO.GetGumpFullLines](IT-UO-Commands-10#entry-api-uo-getgumpfulllines) — Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server nidificati.
- [UO.GetGumpID](IT-UO-Commands-10#entry-api-uo-getgumpid) — Legge l'ID del tipo di finestra GumpID dall'indice Gump del server.
- [UO.GetGumpInfo](IT-API-UO-GetGumpInfo) — Restituisce un'istantanea coerente degli identificatori e degli elementi di un singolo server gump.
- [UO.GetGumpsCount](IT-UO-Commands-10#entry-api-uo-getgumpscount) — Restituisce il numero di gump del server attivi.
- [UO.GetGumpSerial](IT-UO-Commands-10#entry-api-uo-getgumpserial) — Legge il proprietario dell'istanza/finestra serial in base all'indice Gump del server.
- [UO.GetGumpShortLines](IT-UO-Commands-10#entry-api-uo-getgumpshortlines) — Restituisce le descrizioni degli elementi di testo e dei pulsanti del server gump.
- [UO.GetGumpTextLines](IT-UO-Commands-10#entry-api-uo-getgumptextlines) — Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori gump del server.
- [UO.GetHidden](IT-UO-Commands-10#entry-api-uo-gethidden) — Mette alla prova la furtività del personaggio.
- [UO.GetHP](IT-UO-Commands-10#entry-api-uo-gethp) — Legge l'integrità attuale dal modello locale.
- [UO.GetIgnoreList](IT-UO-Commands-10#entry-api-uo-getignorelist) — Mostra lo specifico ID aggiunto al filtro serial tramite Ignore.
- [UO.GetInfo](IT-UO-Commands-10#entry-api-uo-getinfo) — Restituisce il nome del carattere solo per il selettore di caratteri esatto.
- [UO.GetInt](IT-UO-Commands-10#entry-api-uo-getint) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.GetIntelligence](IT-UO-Commands-10#entry-api-uo-getintelligence) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.GetJournal](IT-UO-Commands-10#entry-api-uo-getjournal) — Legge il testo di una riga all'indice corrente e seleziona quella voce per GetFoundedText/Line*.
- [UO.GetJournalColor](IT-UO-Commands-10#entry-api-uo-getjournalcolor) — Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
- [UO.GetJournalSerial](IT-UO-Commands-10#entry-api-uo-getjournalserial) — Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
- [UO.GetLandscapeTile](IT-UO-Commands-11#entry-api-uo-getlandscapetile) — Legge la terra di una cella della carta corrente.
- [UO.GetLandTileAt](IT-UO-Commands-10#entry-api-uo-getlandtileat) — Restituisce il record catastale esteso della cella selezionata.
- [UO.GetLandTileData](IT-UO-Commands-10#entry-api-uo-getlandtiledata) — Legge il record di riferimento del terreno esteso da Tiledata.
- [UO.GetLandTilesArray](IT-UO-Commands-10#entry-api-uo-getlandtilesarray) — Cerca le tessere terreno in graphic/type in un rettangolo.
- [UO.GetLandTilesArrayEx](IT-UO-Commands-11#entry-api-uo-getlandtilesarrayex) — Cerca le tessere terreno in graphic/type in un rettangolo.
- [UO.GetLastMenuItems](IT-UO-Commands-11#entry-api-uo-getlastmenuitems) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetLayer](IT-UO-Commands-11#entry-api-uo-getlayer) — Legge il nome dello spazio di equipaggiamento occupato da un oggetto.
- [UO.GetLayerCount](IT-UO-Commands-11#entry-api-uo-getlayercount) — Conta i record di geometria non terrestre in una cella.
- [UO.GetLife](IT-UO-Commands-11#entry-api-uo-getlife) — Legge l'integrità attuale dal modello locale.
- [UO.GetLocked](IT-UO-Commands-11#entry-api-uo-getlocked) — Controlla la paralisi mobile.
- [UO.GetLuck](IT-UO-Commands-11#entry-api-uo-getluck) — Legge il contatore dello stato del tuo personaggio: punti fortuna.
- [UO.GetMana](IT-UO-Commands-11#entry-api-uo-getmana) — Legge il mana attuale dal modello locale.
- [UO.GetMapCell](IT-UO-Commands-11#entry-api-uo-getmapcell) — Legge graphic, bandiere di altezza e terra in un quadrato della mappa.
- [UO.GetMaxHP](IT-UO-Commands-11#entry-api-uo-getmaxhp) — Legge l'integrità massima dal modello locale.
- [UO.GetMaxLife](IT-UO-Commands-11#entry-api-uo-getmaxlife) — Legge l'integrità massima dal modello locale.
- [UO.GetMaxMana](IT-UO-Commands-11#entry-api-uo-getmaxmana) — Legge il mana massimo dal modello locale.
- [UO.GetMaxStam](IT-UO-Commands-11#entry-api-uo-getmaxstam) — Legge la resistenza massima dal modello locale.
- [UO.GetMaxStamina](IT-UO-Commands-11#entry-api-uo-getmaxstamina) — Legge la resistenza massima dal modello locale.
- [UO.GetMaxWeight](IT-UO-Commands-11#entry-api-uo-getmaxweight) — Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.
- [UO.GetMenuItems](IT-UO-Commands-11#entry-api-uo-getmenuitems) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetMenuItemsEx](IT-UO-Commands-11#entry-api-uo-getmenuitemsex) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetMobile](IT-UO-Commands-11#entry-api-uo-getmobile) — Raccoglie un record compatto di proprietà una per una ID.
- [UO.GetMobiles](IT-UO-Commands-11#entry-api-uo-getmobiles) — Ottiene un array ID di caratteri caricati corrispondenti/NPC.
- [UO.GetMultiAllParts](IT-UO-Commands-11#entry-api-uo-getmultiallparts) — Legge i record di un componente di una casa.
- [UO.GetMultiPartsAtPosition](IT-UO-Commands-11#entry-api-uo-getmultipartsatposition) — Legge i componenti delle case nella cella del mondo specificata.
- [UO.GetMultis](IT-UO-Commands-11#entry-api-uo-getmultis) — Elenco degli oggetti caricati riconosciuti dal client come home/multi.
- [UO.GetName](IT-UO-Commands-11#entry-api-uo-getname) — Legge il nome di un oggetto o di un personaggio noto al client.
- [UO.GetNextStepZ](IT-UO-Commands-11#entry-api-uo-getnextstepz) — Calcola l'altezza stimata del passo successivo nella direzione specificata.
- [UO.GetNotoriety](IT-UO-Commands-11#entry-api-uo-getnotoriety) — Legge la reputazione del personaggio dal modello cliente.
- [UO.GetParalisa](IT-UO-Commands-12#entry-api-uo-getparalisa) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParalysed](IT-UO-Commands-12#entry-api-uo-getparalysed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParalyzed](IT-UO-Commands-12#entry-api-uo-getparalyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParent](IT-UO-Commands-12#entry-api-uo-getparent) — Legge il genitore immediato dell'elemento.
- [UO.GetPathArray](IT-UO-Commands-12#entry-api-uo-getpatharray) — Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa.
- [UO.GetPathArray3D](IT-UO-Commands-12#entry-api-uo-getpatharray3d) — Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi.
- [UO.GetPauseScriptOnDisconnectStatus](IT-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) — Legge la regola di pausa alla disconnessione del proprietario dell'esecuzione C# corrente.
- [UO.GetPetsCurrent](IT-UO-Commands-12#entry-api-uo-getpetscurrent) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetPetsMax](IT-UO-Commands-12#entry-api-uo-getpetsmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetPhysicalResist](IT-UO-Commands-12#entry-api-uo-getphysicalresist) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetPing](IT-UO-Commands-12#entry-api-uo-getping) — Legge il ritardo di risposta del server di gioco. Senza discussione, utilizza l'ultima dimensione; con un timeout richiede una nuova risposta.
- [UO.GetPlayerStatusText](IT-UO-Commands-12#entry-api-uo-getplayerstatustext) — Genera un breve testo con il nome e la salute dell'oggetto.
- [UO.GetPoisoned](IT-UO-Commands-12#entry-api-uo-getpoisoned) — Controlla l'avvelenamento del personaggio.
- [UO.GetPoisonResist](IT-UO-Commands-12#entry-api-uo-getpoisonresist) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.GetPrice](IT-UO-Commands-12#entry-api-uo-getprice) — Legge l'Item.Price noto al client per l'articolo serial.
- [UO.GetProfile](IT-UO-Commands-12#entry-api-uo-getprofile) — Legge la descrizione del carattere pubblico che il server invia per la finestra Profilo.
- [UO.GetQuantity](IT-UO-Commands-12#entry-api-uo-getquantity) — Legge il numero di unità in una pila di articoli.
- [UO.GetQuestArrow](IT-UO-Commands-12#entry-api-uo-getquestarrow) — Legge la posizione della freccia dell'attività del server. Consente allo script di sapere dove punta la freccia ricevuta dal server; non legge il comando Track.
- [UO.GetRace](IT-UO-Commands-12#entry-api-uo-getrace) — Legge la razza del personaggio dal modello client.
- [UO.GetResist](IT-UO-Commands-12#entry-api-uo-getresist) — Legge una delle resistenze del tuo personaggio utilizzando un selettore numerico o di stringa.
- [UO.GetResistCold](IT-UO-Commands-12#entry-api-uo-getresistcold) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.GetResistEnergy](IT-UO-Commands-12#entry-api-uo-getresistenergy) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.GetResistFire](IT-UO-Commands-12#entry-api-uo-getresistfire) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.GetResistPhysical](IT-UO-Commands-12#entry-api-uo-getresistphysical) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetResistPoison](IT-UO-Commands-13#entry-api-uo-getresistpoison) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.GetRun](IT-UO-Commands-13#entry-api-uo-getrun) — Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.
- [UO.GetRunMountTimer](IT-UO-Commands-13#entry-api-uo-getrunmounttimer) — Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetRunUnMountTimer](IT-UO-Commands-13#entry-api-uo-getrununmounttimer) — Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetScriptName](IT-UO-Commands-13#entry-api-uo-getscriptname) — Legge il nome visualizzato della corsa attiva.
- [UO.GetScriptPath](IT-UO-Commands-13#entry-api-uo-getscriptpath) — Legge il percorso del file di origine di avvio attivo.
- [UO.GetScriptsCount](IT-UO-Commands-13#entry-api-uo-getscriptscount) — Conta le esecuzioni attive in questo client.
- [UO.GetScriptsList](IT-UO-Commands-13#entry-api-uo-getscriptslist) — Restituisce gli indici degli script numerici correnti.
- [UO.GetScriptState](IT-UO-Commands-13#entry-api-uo-getscriptstate) — Legge lo stato di esecuzione per indice.
- [UO.GetSerial](IT-UO-Commands-13#entry-api-uo-getserial) — Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa esadecimale.
- [UO.GetSex](IT-UO-Commands-13#entry-api-uo-getsex) — Legge il sesso e il codice razziale dal modello client.
- [UO.GetShopList](IT-UO-Commands-13#entry-api-uo-getshoplist) — Legge i prodotti dell'ultima offerta attiva del venditore NPC. Ti consente di controllare il tipo, la quantità e il prezzo prima di acquistare o vendere.
- [UO.GetSkillCap](IT-UO-Commands-13#entry-api-uo-getskillcap) — Legge il limite di abilità ricevuto dal server.
- [UO.GetSkillCurrentValue](IT-UO-Commands-13#entry-api-uo-getskillcurrentvalue) — Legge il valore effettivo dell'abilità con i modificatori.
- [UO.GetSkillLockState](IT-UO-Commands-13#entry-api-uo-getskilllockstate) — Legge la modalità di cambio abilità locale.
- [UO.GetSkillValue](IT-UO-Commands-13#entry-api-uo-getskillvalue) — Legge il valore base dell'abilità senza modificatori.
- [UO.GetStam](IT-UO-Commands-13#entry-api-uo-getstam) — Legge la resistenza attuale dal modello locale.
- [UO.GetStamina](IT-UO-Commands-13#entry-api-uo-getstamina) — Legge la resistenza attuale dal modello locale.
- [UO.GetStaticArt](IT-UO-Commands-13#entry-api-uo-getstaticart) — Ottiene una singola immagine grafica dai file grafici di Ultima Online installati e la restituisce in memoria nel formato BMP.
- [UO.GetStaticTileAt](IT-UO-Commands-13#entry-api-uo-getstatictileat) — Restituisce un record esteso di un record sopra il suolo della cella selezionata.
- [UO.GetStaticTileData](IT-UO-Commands-13#entry-api-uo-getstatictiledata) — Legge la voce di riferimento esteso statico graphic da Tiledata.
- [UO.GetStaticTiles](IT-UO-Commands-13#entry-api-uo-getstatictiles) — Legge le voci sopra il suolo in una cella della mappa corrente.
- [UO.GetStaticTilesArray](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) — Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.
- [UO.GetStaticTilesArrayEx](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) — Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.
- [UO.GetStatLockState](IT-UO-Commands-13#entry-api-uo-getstatlockstate) — Legge la modalità di modifica delle caratteristiche locali.
- [UO.GetStatus](IT-UO-Commands-13#entry-api-uo-getstatus) — Invia una richiesta al server per lo stato del mobile specificato.
- [UO.GetStr](IT-UO-Commands-14#entry-api-uo-getstr) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.GetStrength](IT-UO-Commands-14#entry-api-uo-getstrength) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.GetSurfaceZ](IT-UO-Commands-14#entry-api-uo-getsurfacez) — Legge l'altezza media della superficie del terreno in una cella.
- [UO.GetTileFlags](IT-UO-Commands-14#entry-api-uo-gettileflags) — Legge la maschera di bit della proprietà graphic dalla voce Tiledata.
- [UO.GetTileHeight](IT-UO-Commands-14#entry-api-uo-gettileheight) — Legge l'altezza graphic dalla voce Tiledata.
- [UO.GetTileLayer](IT-UO-Commands-14#entry-api-uo-gettilelayer) — Legge il numero del livello dell'apparecchiatura dalla voce Tiledata.
- [UO.GetTileName](IT-UO-Commands-14#entry-api-uo-gettilename) — Legge il nome graphic dalla voce Tiledata.
- [UO.GetTileXYM](IT-UO-Commands-14#entry-api-uo-gettilexym) — Legge il graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata.
- [UO.GetTitle](IT-UO-Commands-14#entry-api-uo-gettitle) — Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
- [UO.GetTooltip](IT-UO-Commands-14#entry-api-uo-gettooltip) — Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.
- [UO.GetTooltipRec](IT-UO-Commands-14#entry-api-uo-gettooltiprec) — Legge le proprietà strutturate: cliloc ID e i parametri di ciascuna voce OPL.
- [UO.GetTradeContainer](IT-UO-Commands-14#entry-api-uo-gettradecontainer) — Restituisce il numerico serial di uno dei due contenitori di scambio.
- [UO.GetTradeOpponent](IT-UO-Commands-14#entry-api-uo-gettradeopponent) — Restituisce il numero serial del carattere partner.
- [UO.GetTradeOpponentName](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) — Restituisce il nome del partner ricevuto insieme alla finestra di scambio.
- [UO.GetType](IT-UO-Commands-14#entry-api-uo-gettype) — Legge il numerico graphic di un elemento o body di un carattere.
- [UO.GetUserCodepage](IT-UO-Commands-14#entry-api-uo-getusercodepage) — Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
- [UO.GetUserStatic](IT-UO-Commands-14#entry-api-uo-getuserstatic) — Legge un record statico dell'utente salvato.
- [UO.GetUserStatics](IT-UO-Commands-14#entry-api-uo-getuserstatics) — Legge lo stato.UserStatics.
- [UO.GetWalkMountTimer](IT-UO-Commands-14#entry-api-uo-getwalkmounttimer) — Mostra l'intervallo configurato di un passo della camminata a cavallo in millisecondi.
- [UO.GetWalkUnmountTimer](IT-UO-Commands-14#entry-api-uo-getwalkunmounttimer) — Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetWeaponAbilities](IT-UO-Commands-14#entry-api-uo-getweaponabilities) — Bridge legge Player.Abilities, applica il valore ((byte) e 0x7F), memorizza il positivo ID nell'ordine originale.
- [UO.GetWeight](IT-UO-Commands-14#entry-api-uo-getweight) — Legge il contatore dello stato del tuo personaggio: peso attuale in pietre.
- [UO.GetWord](IT-UO-Commands-14#entry-api-uo-getword) — Ottiene una singola parola o campo dal testo. Utile per analizzare coordinate, un elenco di priorità o impostazioni di script salvate.
- [UO.GetWordCount](IT-UO-Commands-14#entry-api-uo-getwordcount) — Conta i campi di testo non vuoti. Consente di verificare il numero di coordinate prima dell'analisi e di determinare i limiti di enumerazione dell'elenco.
- [UO.GetWorldCell](IT-UO-Commands-14#entry-api-uo-getworldcell) — Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.
- [UO.GetWorldItems](IT-UO-Commands-14#entry-api-uo-getworlditems) — Restituisce un array ID di elementi del mondo o il contenitore selezionato.
- [UO.GetWorldNum](IT-UO-Commands-14#entry-api-uo-getworldnum) — Legge il numero della carta corrente dal modello client.
- [UO.GetWorldTilesArray](IT-UO-Commands-15#entry-api-uo-getworldtilesarray) — Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.
- [UO.GetX](IT-UO-Commands-15#entry-api-uo-getx) — Legge il campo X dell'oggetto caricato o del carattere corrente.
- [UO.GetY](IT-UO-Commands-15#entry-api-uo-gety) — Legge il campo Y dell'oggetto caricato o del carattere corrente.
- [UO.GetYellowBar](IT-UO-Commands-15#entry-api-uo-getyellowbar) — Controlla il flag giallo della barra della salute mobile.
- [UO.GetZ](IT-UO-Commands-15#entry-api-uo-getz) — Legge il campo Z dell'oggetto caricato o del carattere corrente.
- [UO.GListClear](IT-UO-Commands-08#entry-api-uo-glistclear) — Cancella l'intero elenco temporaneo prima di una nuova serie di azioni.
- [UO.GListGet](IT-UO-Commands-08#entry-api-uo-glistget) — Legge un valore da un elenco temporaneo in base al nome della regola o del contatore.
- [UO.GListPosName](IT-UO-Commands-08#entry-api-uo-glistposname) — Legge il nome del record in base alla sua posizione per enumerare le regole.
- [UO.GListPosValue](IT-UO-Commands-08#entry-api-uo-glistposvalue) — Legge il valore di una voce per posizione, ad esempio graphic, da un elenco precompilato.
- [UO.GListSet](IT-UO-Commands-08#entry-api-uo-glistset) — Scrive un valore denominato in un elenco temporaneo: ad esempio, graphic regole di bottino o contatore di oggetti elaborati.
- [UO.GListSize](IT-UO-Commands-08#entry-api-uo-glistsize) — Conta le voci denominate in un elenco temporaneo per verificare la presenza di vuoti o limitare la forza bruta.
- [UO.GlobalChatActiveChannel](IT-UO-Commands-15#entry-api-uo-globalchatactivechannel) — Legge ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](IT-UO-Commands-15#entry-api-uo-globalchatchannelslist) — Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).
- [UO.GlobalChatJoinChannel](IT-UO-Commands-15#entry-api-uo-globalchatjoinchannel) — Richiede l'ingresso nel canale di chat globale.
- [UO.GlobalChatLeaveChannel](IT-UO-Commands-15#entry-api-uo-globalchatleavechannel) — Richieste di lasciare il canale di chat globale.
- [UO.GlobalChatSendMsg](IT-UO-Commands-15#entry-api-uo-globalchatsendmsg) — Invia un messaggio alla chat globale.
- [UO.Gold](IT-UO-Commands-15#entry-api-uo-gold) — Legge la quantità di oro dallo stato attuale del personaggio.
- [UO.Grab](IT-UO-Commands-15#entry-api-uo-grab) — Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
- [UO.Ground](IT-UO-Commands-15#entry-api-uo-ground) — Restituisce un designatore di terreno speciale per il parametro del contenitore di ricerca o la destinazione del trasferimento.
- [UO.GumpAutoCheckBox](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpAutoRadiobutton](IT-UO-Commands-15#entry-api-uo-gumpautoradiobutton) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpAutoTextEntry](IT-UO-Commands-15#entry-api-uo-gumpautotextentry) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpExists](IT-UO-Commands-15#entry-api-uo-gumpexists) — Verifica la presenza di un server Gump utilizzando un selettore o la coppia esatta serial/GumpID.
- [UO.GumpObject](IT-UO-Commands-15#entry-api-uo-gumpobject) — Seleziona un server gump esistente per le chiamate successive.

<a name="uo-letter-h"></a>

## H

- [UO.Help](IT-UO-Commands-15#entry-api-uo-help) — Mostra un suggerimento locale su C# Scripts IDE.
- [UO.HelpRequest](IT-UO-Commands-15#entry-api-uo-helprequest) — Richiede il menu di aiuto del server.
- [UO.Hex2Int](IT-UO-Commands-15#entry-api-uo-hex2int) — Converte un valore numerico o un testo numerico in un int.
- [UO.Hidden](IT-UO-Commands-15#entry-api-uo-hidden) — Mette alla prova la furtività del personaggio.
- [UO.Hide](IT-API-UO-Hide) — Hide nasconde localmente un oggetto caricato senza usare Hiding.
- [UO.HighJournal](IT-UO-Commands-15#entry-api-uo-highjournal) — Restituisce l'indice di log massimo disponibile.
- [UO.HP](IT-UO-Commands-15#entry-api-uo-hp) — Legge l'integrità attuale dal modello locale.
- [UO.HTTP_Body](IT-UO-Commands-15#entry-api-uo-http_body) — Legge il testo dell'ultima risposta HTTP di questo script.
- [UO.HTTP_Get](IT-UO-Commands-15#entry-api-uo-http_get) — Carica i dati su HTTP/HTTPS. Adatto per leggere le impostazioni del tuo servizio o ricevere un file; non gestisce la connessione del gioco né esegue il codice scaricato.
- [UO.HTTP_Header](IT-UO-Commands-15#entry-api-uo-http_header) — Legge le intestazioni dell'ultima risposta HTTP di questo script: ad esempio Content-Type, per scoprire il formato dati dichiarato.
- [UO.HTTP_Post](IT-UO-Commands-15#entry-api-uo-http_post) — Invia un testo al suo servizio HTTP utilizzando il metodo POST e restituisce il testo di risposta.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](IT-UO-Commands-16#entry-api-uo-ignore) — Aggiunge o rimuove serial dalla normale lista di ricerca ignorata.
- [UO.IgnoreDistanceCheck](IT-UO-Commands-16#entry-api-uo-ignoredistancecheck) — Leggere senza argomenti; modificare con un argomento — esclusione del controllo locale della distanza.
- [UO.IgnoreOff](IT-UO-Commands-16#entry-api-uo-ignoreoff) — Rimuove un serial dalla normale lista da ignorare.
- [UO.IgnoreReset](IT-UO-Commands-16#entry-api-uo-ignorereset) — Cancella l'elenco normale di serial ignorati.
- [UO.IgnoreStaminaCheck](IT-UO-Commands-16#entry-api-uo-ignorestaminacheck) — Leggere senza argomenti; modificare con un argomento — esclusione della soglia locale di resistenza.
- [UO.Info](IT-API-UO-Info) — Mostra i dati di un oggetto o di una creatura caricati. Lo script riceve il rapporto come testo.
- [UO.InfoColor](IT-API-UO-InfoColor) — Mostra il colore di un oggetto o personaggio. Senza argomenti, la chat chiede il bersaglio e lo script usa l’ultimo.
- [UO.InfoFindList](IT-API-UO-InfoFindList) — Mostra le voci dell’elenco di ricerca e il loro numero.
- [UO.InfoGump](IT-API-UO-InfoGump) — Legge una finestra di gioco aperta per ID o indice. Senza argomenti seleziona l’ultima.
- [UO.InfoGumps](IT-API-UO-InfoGumps) — Elenca le finestre di gioco aperte.
- [UO.InfoTile](IT-API-UO-InfoTile) — Mostra i dati di una casella. Senza argomenti, lo script legge la casella sotto il personaggio.
- [UO.Inj2EUO](IT-UO-Commands-16#entry-api-uo-inj2euo) — Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
- [UO.InJournal](IT-UO-Commands-16#entry-api-uo-injournal) — Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
- [UO.InJournalBetweenTimes](IT-UO-Commands-16#entry-api-uo-injournalbetweentimes) — Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.
- [UO.InParty](IT-UO-Commands-16#entry-api-uo-inparty) — Verifica la presenza di un gruppo corrente in base allo stato Party del client.
- [UO.Int](IT-UO-Commands-16#entry-api-uo-int) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.Int2Hex](IT-UO-Commands-16#entry-api-uo-int2hex) — Formatta int come una stringa esadecimale serial.
- [UO.Intelligence](IT-UO-Commands-16#entry-api-uo-intelligence) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.InviteToParty](IT-UO-Commands-16#entry-api-uo-invitetoparty) — Richiede un invito per un personaggio a unirsi al gruppo.
- [UO.IsActiveSpellAbility](IT-UO-Commands-16#entry-api-uo-isactivespellability) — Controlla se il server ha segnalato lo stato attivo dell'abilità/incantesimo selezionato.
- [UO.IsAlive](IT-UO-Commands-16#entry-api-uo-isalive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.IsContainer](IT-UO-Commands-16#entry-api-uo-iscontainer) — Controlla il flag Contenitore nei Tiledata del tipo grafico dell'oggetto caricato.
- [UO.IsDead](IT-UO-Commands-16#entry-api-uo-isdead) — Controlla la morte del personaggio.
- [UO.IsFemale](IT-UO-Commands-16#entry-api-uo-isfemale) — Controlla il segno del genere femminile mobile.
- [UO.IsFlying](IT-UO-Commands-16#entry-api-uo-isflying) — Controlla se il personaggio sta attualmente volando.
- [UO.IsFrozen](IT-UO-Commands-16#entry-api-uo-isfrozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsGump](IT-UO-Commands-16#entry-api-uo-isgump) — Controlla se c'è almeno un server gump attivo.
- [UO.IsGumpCanBeClosed](IT-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) — Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.
- [UO.IsHidden](IT-UO-Commands-16#entry-api-uo-ishidden) — Mette alla prova la furtività del personaggio.
- [UO.IsHouse](IT-UO-Commands-16#entry-api-uo-ishouse) — Controlla il multi flag per un oggetto caricato: una casa, una nave o un'altra struttura multi-tile.
- [UO.IsMineTile](IT-UO-Commands-16#entry-api-uo-isminetile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsMovable](IT-UO-Commands-16#entry-api-uo-ismovable) — Controlla i segni locali di portabilità di un oggetto noto utilizzando le regole di selezione Classic UO.
- [UO.IsMoving](IT-UO-Commands-16#entry-api-uo-ismoving) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.IsNPC](IT-UO-Commands-17#entry-api-uo-isnpc-explicit) — Controlla se l’ID indica una creatura o un giocatore caricato.
- [UO.IsNpc](IT-UO-Commands-17#entry-api-uo-isnpc) — Controlla se una creatura o un giocatore è caricato. Senza argomenti controlla il proprio personaggio.
- [UO.IsObjectExists](IT-UO-Commands-17#entry-api-uo-isobjectexists) — Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
- [UO.IsOnline](IT-UO-Commands-17#entry-api-uo-isonline) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.IsParalysed](IT-UO-Commands-17#entry-api-uo-isparalysed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsParalyzed](IT-UO-Commands-17#entry-api-uo-isparalyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsPoisoned](IT-UO-Commands-17#entry-api-uo-ispoisoned) — Controlla l'avvelenamento del personaggio.
- [UO.IsRunning](IT-UO-Commands-17#entry-api-uo-isrunning) — Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.
- [UO.IsTrade](IT-UO-Commands-17#entry-api-uo-istrade) — Verifica la presenza di una finestra di scambio sicura aperta.
- [UO.IsTreeTile](IT-UO-Commands-17#entry-api-uo-istreetile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsWaitTargetActive](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) — Controlla se le risposte preparate rimangono nella coda di destinazione.
- [UO.IsWarMode](IT-UO-Commands-17#entry-api-uo-iswarmode) — Controlla la posizione di combattimento mobile.
- [UO.IsWaterTile](IT-UO-Commands-17#entry-api-uo-iswatertile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsWorldCellPassable](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) — Controlla una transizione verso una cella del mondo adiacente e restituisce la bandiera passabile insieme all'altezza.
- [UO.IsYellowHits](IT-UO-Commands-17#entry-api-uo-isyellowhits) — Controlla il flag giallo della barra della salute mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](IT-UO-Commands-17#entry-api-uo-journal) — Legge il testo di una riga all'indice corrente e seleziona quella voce per GetFoundedText/Line*.
- [UO.JournalColor](IT-UO-Commands-17#entry-api-uo-journalcolor) — Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
- [UO.JournalSerial](IT-UO-Commands-17#entry-api-uo-journalserial) — Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
- [UO.JournalTimer](IT-UO-Commands-17#entry-api-uo-journaltimer) — Legge il campo timestamp di una riga all'indice corrente senza modificare la voce selezionata.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](IT-UO-Commands-17#entry-api-uo-keepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.KeyPress](IT-UO-Commands-17#entry-api-uo-keypress) — Sintetizza una o più pressioni di tasti virtuali.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](IT-API-UO-LastAttack) — Legge serial dell'ultimo bersaglio dell'attacco.
- [UO.LastContainer](IT-API-UO-LastContainer) — Legge serial dell'ultimo contenitore.
- [UO.LastGump](IT-UO-Commands-17#entry-api-uo-lastgump) — Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o l'ultimo elemento dell'elenco corrente.
- [UO.LastJournalMessage](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) — Legge il testo della voce di registro locale più recente.
- [UO.LastMessage](IT-UO-Commands-17#entry-api-uo-lastmessage) — Legge il testo della voce di registro locale più recente.
- [UO.LastObject](IT-API-UO-LastObject) — Legge serial dell'ultimo oggetto utilizzato.
- [UO.LastStatus](IT-UO-Commands-17#entry-api-uo-laststatus) — Restituisce serial dell'ultimo oggetto per il quale il client ha accettato lo stato.
- [UO.LastStatusX](IT-UO-Commands-17#entry-api-uo-laststatusx) — Restituisce la coordinata X memorizzata dell'ultimo oggetto di stato accettato.
- [UO.LastStatusY](IT-UO-Commands-17#entry-api-uo-laststatusy) — Restituisce la coordinata Y memorizzata dell'ultimo oggetto di stato accettato.
- [UO.LastStepQUsedDoor](IT-UO-Commands-18#entry-api-uo-laststepquseddoor) — Legge o modifica manualmente il flag di tentativo di apertura della porta dell'ultimo comando StepQ.
- [UO.LastTarget](IT-UO-Commands-18#entry-api-uo-lasttarget) — Legge serial dell'ultimo oggetto target salvato.
- [UO.LastTargetX](IT-UO-Commands-18#entry-api-uo-lasttargetx) — Legge la coordinata X salvata quando è stato selezionato l'ultimo target.
- [UO.LastTargetY](IT-UO-Commands-18#entry-api-uo-lasttargety) — Legge la coordinata Y salvata quando è stato selezionato l'ultimo target.
- [UO.LastTile](IT-UO-Commands-18#entry-api-uo-lasttile) — Legge l'ultima destinazione riquadro salvata.
- [UO.Launch](IT-UO-Commands-18#entry-api-uo-launch) — Avvia un programma esterno o apre un documento tramite Windows.
- [UO.LClick](IT-UO-Commands-17#entry-api-uo-lclick) — Sintetizza un singolo clic del mouse: pulsante sinistro.
- [UO.LDblClick](IT-UO-Commands-17#entry-api-uo-ldblclick) — Sintetizza un doppio clic del mouse: pulsante sinistro.
- [UO.Life](IT-UO-Commands-18#entry-api-uo-life) — Legge l'integrità attuale dal modello locale.
- [UO.Light](IT-UO-Commands-18#entry-api-uo-light) — Imposta localmente l'illuminazione generale del client.
- [UO.LimitMove](IT-API-UO-LimitMove) — UO.LimitMove() restituisce la distanza massima dalla destinazione in caselle.
- [UO.LineCount](IT-UO-Commands-18#entry-api-uo-linecount) — Legge il numero di righe corrispondenti dall'ultima ricerca.
- [UO.LineID](IT-UO-Commands-18#entry-api-uo-lineid) — Restituisce il numero serial dell'autore della registrazione a giornale selezionata.
- [UO.LineIndex](IT-UO-Commands-18#entry-api-uo-lineindex) — Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
- [UO.LineMsgType](IT-UO-Commands-18#entry-api-uo-linemsgtype) — Restituisce il tipo di messaggio di rete della voce di registro selezionata.
- [UO.LineName](IT-UO-Commands-18#entry-api-uo-linename) — Restituisce il nome dell'autore della voce di diario selezionata.
- [UO.LineTextColor](IT-UO-Commands-18#entry-api-uo-linetextcolor) — Restituisce il colore numerico della voce di registro selezionata.
- [UO.LineTextFont](IT-UO-Commands-18#entry-api-uo-linetextfont) — Restituisce il carattere della voce di registro selezionata.
- [UO.LineTime](IT-UO-Commands-18#entry-api-uo-linetime) — Restituisce il timestamp del calendario della voce di registro selezionata.
- [UO.LineType](IT-UO-Commands-18#entry-api-uo-linetype) — Restituisce la categoria di testo della voce di registro selezionata.
- [UO.LoadHotkeys](IT-UO-Commands-18#entry-api-uo-loadhotkeys) — Carica macro e tasti di scelta rapida salvati.
- [UO.LOSOptions](IT-UO-Commands-17#entry-api-uo-losoptions) — Legge o salva la maschera dei parametri locali LOS runtime.
- [UO.LowJournal](IT-UO-Commands-18#entry-api-uo-lowjournal) — Restituisce l'indice di log minimo disponibile.
- [UO.Luck](IT-UO-Commands-18#entry-api-uo-luck) — Legge il contatore dello stato del tuo personaggio: punti fortuna.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](IT-UO-Commands-18#entry-api-uo-makefakeitem) — Crea o modifica solo un elemento client locale.
- [UO.Mana](IT-UO-Commands-18#entry-api-uo-mana) — Legge il mana attuale dal modello locale.
- [UO.MassMove](IT-UO-Commands-18#entry-api-uo-massmove) — Abilita un trasferimento di massa una tantum di elementi del tipo selezionato.
- [UO.MassPriceMove](IT-UO-Commands-18#entry-api-uo-masspricemove) — Abilita il trasferimento di massa di articoli di un TYPE con prezzi automatici nell'inventario del tuo fornitore.
- [UO.MaxHP](IT-UO-Commands-19#entry-api-uo-maxhp) — Legge l'integrità massima dal modello locale.
- [UO.MaxLife](IT-UO-Commands-19#entry-api-uo-maxlife) — Legge l'integrità massima dal modello locale.
- [UO.MaxMana](IT-UO-Commands-19#entry-api-uo-maxmana) — Legge il mana massimo dal modello locale.
- [UO.MaxStam](IT-UO-Commands-19#entry-api-uo-maxstam) — Legge la resistenza massima dal modello locale.
- [UO.MaxStamina](IT-UO-Commands-19#entry-api-uo-maxstamina) — Legge la resistenza massima dal modello locale.
- [UO.MaxWeight](IT-UO-Commands-19#entry-api-uo-maxweight) — Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.
- [UO.MenuHookPresent](IT-UO-Commands-19#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.
- [UO.MenuPresent](IT-UO-Commands-19#entry-api-uo-menupresent) — MenuPresent chiama direttamente WaitingMenu.
- [UO.Messenger](IT-UO-Commands-19#entry-api-uo-messenger) — Crea un oggetto per le notifiche di testo e la ricezione di messaggi Telegram, Discord o Viber.
- [UO.MFGI](IT-UO-Commands-18#entry-api-uo-mfgi) — Stampa l'elenco corrente dei risultati della ricerca.
- [UO.MobileCanBeRenamed](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) — Controlla il segno noto del client della capacità di rinominare mobile.
- [UO.Morph](IT-UO-Commands-19#entry-api-uo-morph) — Cambia localmente il graphic del personaggio corrente.
- [UO.Mount](IT-API-UO-Mount) — Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo.
- [UO.Move](IT-API-UO-Move) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.moveBetweenTwoCorners](IT-UO-Commands-26#entry-api-uo-movebetweentwocorners) — Risoluzione diagonale con due quadrati laterali bloccati.
- [UO.MoveBoat](IT-UO-Commands-19#entry-api-uo-moveboat) — Richiede la direzione e la velocità della barca.
- [UO.moveCheckStamina](IT-UO-Commands-26#entry-api-uo-movecheckstamina) — resistenza minima di movimento di questa esecuzione.
- [UO.moveExitOnDisconnect](IT-API-UO-moveExitOnDisconnect) — Arresta/rifiuta il movimento quando la connessione viene interrotta.
- [UO.moveHeuristicMult](IT-UO-Commands-26#entry-api-uo-moveheuristicmult) — Moltiplicatore euristico di Pathfinder come percentuale.
- [UO.moveHiddenObstacleRadius](IT-API-UO-moveHiddenObstacleRadius) — Legge o imposta il raggio di aggiramento degli ostacoli invisibili per l’esecuzione corrente. Il valore iniziale è 10 caselle.
- [UO.MoveItem](IT-UO-Commands-19#entry-api-uo-moveitem) — Trasporta un oggetto/pila specifico tramite serial: catturato e lasciato cadere in un contenitore o a terra.
- [UO.MoveItems](IT-UO-Commands-19#entry-api-uo-moveitems) — Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra.
- [UO.MoveOff](IT-UO-Commands-19#entry-api-uo-moveoff) — Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- [UO.MoveOn](IT-UO-Commands-19#entry-api-uo-moveon) — Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- [UO.moveOpenDoor](IT-UO-Commands-26#entry-api-uo-moveopendoor) — Tentativi di aprire le porte nella direzione di marcia.
- [UO.MoverStop](IT-UO-Commands-19#entry-api-uo-moverstop) — Interrompe il percorso automatico di Pathfinder.
- [UO.moveThroughCorner](IT-UO-Commands-26#entry-api-uo-movethroughcorner) — Risoluzione della diagonale tra le celle con una cella laterale bloccata.
- [UO.moveThroughNPC](IT-UO-Commands-26#entry-api-uo-movethroughnpc) — Consentire tentativi di passaggio attraverso i personaggi.
- [UO.moveTurnCost](IT-UO-Commands-27#entry-api-uo-moveturncost) — Costo aggiuntivo per cambiare direzione quando si trova un percorso.
- [UO.MoveXY](IT-API-UO-MoveXY) — Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato. Dopo i cinque argomenti obbligatori si possono passare fino a otto argomenti facoltativi nell’ordine indicato.
- [UO.MoveXYZ](IT-API-UO-MoveXYZ) — Sposta il personaggio in un punto del mondo con tolleranze orizzontali e verticali separate.
- [UO.Moving](IT-UO-Commands-19#entry-api-uo-moving) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.Msg](IT-UO-Commands-19#entry-api-uo-msg) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-letter-n"></a>

## N

- [UO.Name](IT-UO-Commands-19#entry-api-uo-name) — Legge il nome del personaggio.
- [UO.Notoriety](IT-UO-Commands-19#entry-api-uo-notoriety) — Legge la reputazione del personaggio dal modello cliente.
- [UO.NumGumpButton](IT-UO-Commands-19#entry-api-uo-numgumpbutton) — Attiva un pulsante gump del server esistente in base all'indice rigoroso della finestra e all'esatto ButtonID.
- [UO.NumGumpCheckBox](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) — Imposta lo stato del flag nel server gump per indice.
- [UO.NumGumpRadiobutton](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) — Imposta lo stato di un pulsante di opzione in un server gump per indice.
- [UO.NumGumpTextEntry](IT-UO-Commands-19#entry-api-uo-numgumptextentry) — Imposta il testo del campo di input nel server gump per indice.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](IT-UO-Commands-19#entry-api-uo-objatlayer) — Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.
- [UO.ObjAtLayerEx](IT-UO-Commands-19#entry-api-uo-objatlayerex) — Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.
- [UO.ObstacleLookAhead](IT-UO-Commands-19#entry-api-uo-obstaclelookahead) — Leggere senza argomenti; modificare con un argomento — controllo anticipato del percorso.
- [UO.ObstacleScanDistance](IT-UO-Commands-19#entry-api-uo-obstaclescandistance) — Leggere senza argomenti; modificare con un argomento — budget laterale di aggiramento.
- [UO.Online](IT-UO-Commands-20#entry-api-uo-online) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.OpenContainer](IT-API-UO-OpenContainer) — Richieste di apertura di un contenitore.
- [UO.OpenDoor](IT-UO-Commands-20#entry-api-uo-opendoor) — Richiede che la porta venga aperta per il personaggio.
- [UO.OpenIDE](IT-API-UO-OpenIDE) — Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama BadNewbieScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](IT-UO-Commands-20#entry-api-uo-paralyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.PartyAcceptInvite](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) — Accetta l'invito salvato al gruppo.
- [UO.PartyCanLootMe](IT-UO-Commands-20#entry-api-uo-partycanlootme) — Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
- [UO.PartyDeclineInvite](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) — Rifiuta un invito di gruppo salvato.
- [UO.PartyLeave](IT-UO-Commands-20#entry-api-uo-partyleave) — Richiede al personaggio corrente di lasciare il gruppo.
- [UO.PartyMembersList](IT-UO-Commands-20#entry-api-uo-partymemberslist) — Bridge filtra le voci Party.Members non vuote e le memorizza serial nell'ordine dell'elenco.
- [UO.PartyPrivateMessageTo](IT-UO-Commands-20#entry-api-uo-partyprivatemessageto) — Invia un messaggio privato a un membro del gruppo.
- [UO.PartySay](IT-UO-Commands-20#entry-api-uo-partysay) — Invia un messaggio all'intero gruppo.
- [UO.PauseResumeScript](IT-API-UO-PauseResumeScript) — Attiva/disattiva la pausa manuale di una corsa attiva. Utilizzare per interrompere temporaneamente l'estrazione o un'altra procedura senza perdere i progressi attuali.
- [UO.PauseScriptsOnDisconnect](IT-API-UO-PauseScriptsOnDisconnect) — Leggere senza argomenti; modificare con un argomento — pausa dopo la perdita di connessione.
- [UO.PetsCurrent](IT-UO-Commands-20#entry-api-uo-petscurrent) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.PetsMax](IT-UO-Commands-20#entry-api-uo-petsmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.PhysicalResist](IT-UO-Commands-20#entry-api-uo-physicalresist) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.Picking](IT-UO-Commands-20#entry-api-uo-picking) — Controlla se il cursore del client è occupato da un oggetto prelevato.
- [UO.PlayWav](IT-UO-Commands-20#entry-api-uo-playwav) — Riproduce un file audio locale.
- [UO.Poison](IT-UO-Commands-20#entry-api-uo-poison) — Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.
- [UO.Poisoned](IT-UO-Commands-20#entry-api-uo-poisoned) — Controlla l'avvelenamento del personaggio.
- [UO.PoisonResist](IT-UO-Commands-20#entry-api-uo-poisonresist) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.PredictedDirection](IT-UO-Commands-20#entry-api-uo-predicteddirection) — Legge il lato della direzione prevista dopo i passi già in coda del personaggio.
- [UO.PredictedX](IT-UO-Commands-20#entry-api-uo-predictedx) — Legge la coordinata X prevista dopo i passi già in coda del personaggio.
- [UO.PredictedY](IT-UO-Commands-20#entry-api-uo-predictedy) — Legge la coordinata Y prevista dopo i passi già in coda del personaggio.
- [UO.PredictedZ](IT-UO-Commands-20#entry-api-uo-predictedz) — Legge l'altezza Z prevista dopo i passi già in coda del personaggio.
- [UO.Press](IT-UO-Commands-20#entry-api-uo-press) — Sintetizza una o più pressioni di tasti virtuali.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.PrivateGetTile](IT-UO-Commands-20#entry-api-uo-privategettile) — Cerca il primo graphic nell'intervallo specificato nella cella locale.
- [UO.ProfileName](IT-API-UO-ProfileName) — Legge il nome del profilo corrente.
- [UO.ProfileShardName](IT-API-UO-ProfileShardName) — Legge il nome del frammento.
- [UO.ProxyIP](IT-UO-Commands-20#entry-api-uo-proxyip) — Legge l'indirizzo proxy del profilo corrente per verificare il percorso selezionato prima di connettersi.
- [UO.ProxyPort](IT-UO-Commands-20#entry-api-uo-proxyport) — Legge la porta proxy del profilo corrente per verificare la coppia indirizzo/porta.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](IT-UO-Commands-20#entry-api-uo-questrequest) — Richiede il menu delle attività del server.

<a name="uo-letter-r"></a>

## R

- [UO.Race](IT-UO-Commands-20#entry-api-uo-race) — Legge la razza del personaggio dal modello client.
- [UO.Random](IT-UO-Commands-21#entry-api-uo-random) — Restituisce un numero intero casuale. Il nuovo modulo UO.Random(min, max) seleziona il numero DAL min AL max compreso.
- [UO.RClick](IT-UO-Commands-20#entry-api-uo-rclick) — Sintetizza un singolo clic del mouse: pulsante destro.
- [UO.RDblClick](IT-UO-Commands-20#entry-api-uo-rdblclick) — Sintetizza un doppio clic del mouse: pulsante destro.
- [UO.ReadStaticsXY](IT-UO-Commands-21#entry-api-uo-readstaticsxy) — Legge i record statici flat della carta corrente nella cella.
- [UO.ReceiveObjectName](IT-UO-Commands-21#entry-api-uo-receiveobjectname) — Richiede il nome di un oggetto con una richiesta con un solo clic.
- [UO.RemoveEarrings](IT-UO-Commands-21#entry-api-uo-removeearrings) — Richiede la rimozione di un elemento dal livello Ear.
- [UO.RemoveFigure](IT-UO-Commands-21#entry-api-uo-removefigure) — Elimina una figura sulla mappa locale tramite il suo ID.
- [UO.RemoveFromParty](IT-UO-Commands-21#entry-api-uo-removefromparty) — Richiede la rimozione di un membro del gruppo entro serial.
- [UO.RemoveHat](IT-UO-Commands-21#entry-api-uo-removehat) — Richiede la rimozione di un elemento dal livello Hat.
- [UO.RemoveNeckless](IT-UO-Commands-21#entry-api-uo-removeneckless) — Richiede la rimozione di un elemento dal livello Collo.
- [UO.RemoveRing](IT-UO-Commands-21#entry-api-uo-removering) — Richiede la rimozione di un elemento dal livello Anello.
- [UO.RemoveUserStatic](IT-UO-Commands-21#entry-api-uo-removeuserstatic) — Elimina il record statico dell'utente su ID.
- [UO.Rename](IT-UO-Commands-21#entry-api-uo-rename) — Richiede la modifica del nome del personaggio/animale domestico.
- [UO.RenameMobile](IT-UO-Commands-21#entry-api-uo-renamemobile) — Richiede la modifica del nome del personaggio/animale domestico.
- [UO.ReqProfile](IT-UO-Commands-21#entry-api-uo-reqprofile) — Stampa il testo del profilo conosciuto del personaggio.
- [UO.RequestContextMenu](IT-UO-Commands-21#entry-api-uo-requestcontextmenu) — Richiede il menu contestuale dell'oggetto.
- [UO.RequestStats](IT-UO-Commands-21#entry-api-uo-requeststats) — Richiede lo stato del personaggio tramite serial.
- [UO.ReqVirtuesGump](IT-UO-Commands-21#entry-api-uo-reqvirtuesgump) — Richiede la finestra delle virtù di un personaggio.
- [UO.Resend](IT-API-UO-Resend) — Invia una richiesta per risincronizzare il mondo.
- [UO.ResetProfile](IT-UO-Commands-21#entry-api-uo-resetprofile) — Ripristina il profilo attivo ai valori predefiniti.
- [UO.ResistCold](IT-UO-Commands-21#entry-api-uo-resistcold) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.ResistEnergy](IT-UO-Commands-21#entry-api-uo-resistenergy) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.ResistFire](IT-UO-Commands-21#entry-api-uo-resistfire) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.ResistPhysical](IT-UO-Commands-21#entry-api-uo-resistphysical) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.ResistPoison](IT-UO-Commands-21#entry-api-uo-resistpoison) — Legge il campo di resistenza del personaggio attuale: veleno.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](IT-UO-Commands-21#entry-api-uo-salute) — Richiede un'animazione di saluto.
- [UO.SaveConfig](IT-UO-Commands-21#entry-api-uo-saveconfig) — Salva il profilo ClassicUO corrente.
- [UO.SaveHotkeys](IT-UO-Commands-21#entry-api-uo-savehotkeys) — Salva macro e tasti di scelta rapida.
- [UO.Say](IT-UO-Commands-21#entry-api-uo-say) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.SayU](IT-UO-Commands-21#entry-api-uo-sayu) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.ScanInt](IT-UO-Commands-21#entry-api-uo-scanint) — Trova il primo numero con segno double/hex nella stringa, a partire dalla posizione.
- [UO.SelectGump](IT-UO-Commands-21#entry-api-uo-selectgump) — Seleziona un server gump esistente per le chiamate successive.
- [UO.SelectIgnoreList](IT-UO-Commands-21#entry-api-uo-selectignorelist) — Attiva/disattiva il filtro di ricerca denominato attivo.
- [UO.Self](IT-UO-Commands-21#entry-api-uo-self) — Restituisce ID del carattere corrente.
- [UO.Sell](IT-UO-Commands-21#entry-api-uo-sell) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.SendGumpSelect](IT-UO-Commands-22#entry-api-uo-sendgumpselect) — Invia il ButtonID per il server gump selezionato.
- [UO.SendShopReply](IT-UO-Commands-22#entry-api-uo-sendshopreply) — Invia la selezione del prodotto all'ultima offerta attiva del venditore NPC. La direzione della transazione è determinata dall'offerta: acquistare da NPC o vendergli.
- [UO.ServerPrint](IT-UO-Commands-22#entry-api-uo-serverprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.Set](IT-UO-Commands-22#entry-api-uo-set) — Modifica una delle tre impostazioni legacy.
- [UO.SetARExtParams](IT-UO-Commands-22#entry-api-uo-setarextparams) — Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.
- [UO.SetArm](IT-UO-Commands-22#entry-api-uo-setarm) — Ricorda l'arma e lo scudo attuali in un set con nome.
- [UO.SetARStatus](IT-UO-Commands-22#entry-api-uo-setarstatus) — Abilita o disabilita la riconnessione automatica.
- [UO.SetAutoBuyDelay](IT-UO-Commands-22#entry-api-uo-setautobuydelay) — ritardo degli acquisti automatici.
- [UO.SetAutoSellDelay](IT-UO-Commands-22#entry-api-uo-setautoselldelay) — ritardo delle vendite automatiche.
- [UO.SetBadLocation](IT-UO-Commands-22#entry-api-uo-setbadlocation) — Aggiunge X/Y all'elenco delle celle proibite per i seguenti percorsi MoveXY, MoveXYZ e richiede GetPathArray/GetPathArray3D.
- [UO.SetBadObject](IT-UO-Commands-22#entry-api-uo-setbadobject) — Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.
- [UO.SetCatchBag](IT-UO-Commands-22#entry-api-uo-setcatchbag) — Sceglie il contenitore di destinazione degli oggetti spostati da `Grab`.
- [UO.SetClassMask](IT-UO-Commands-22#entry-api-uo-setclassmask) — Crea o sostituisce una classe di equipaggiamento personalizzata per classMask in UO.AttackNearest. Scegli un nome e cose graphic/type; i titoli di lavoro incorporati non sono richiesti.
- [UO.SetContextMenuHook](IT-UO-Commands-22#entry-api-uo-setcontextmenuhook) — Registra una selezione una tantum di una voce del menu contestuale.
- [UO.SetDefault](IT-UO-Commands-22#entry-api-uo-setdefault) — Salva l'alias denominato serial nello stato di runtime.
- [UO.SetDress](IT-UO-Commands-22#entry-api-uo-setdress) — Ricorda gli indumenti e le armature attualmente indossati per il successivo restauro.
- [UO.SetDressSpeed](IT-UO-Commands-22#entry-api-uo-setdressspeed) — Imposta una pausa tra le richieste di cambio d'abito.
- [UO.SetEasyUO](IT-UO-Commands-22#entry-api-uo-seteasyuo) — Scrive un valore stringa nel registro di Windows EasyUO.
- [UO.SetEvent](IT-UO-Commands-22#entry-api-uo-setevent) — Abilita o disabilita il monitoraggio dei cambiamenti nello stato del personaggio e ti consente di selezionare una reazione una tantum o ripetuta.
- [UO.SetEventProc](IT-UO-Commands-22#entry-api-uo-seteventproc) — Designa una procedura che il client eseguirà quando uno stato osservato cambia: ad esempio, quando si perde la salute, il mana cambia o appare un nuovo mobile.
- [UO.SetGlobal](IT-API-UO-SetGlobal) — Salva un valore di testo per chiave nello spazio condiviso fra script e profili.
- [UO.SetGlobalShared](IT-API-UO-SetGlobalShared) — Salva un valore di testo per chiave nello spazio condiviso fra script e profili.
- [UO.SetGump](IT-UO-Commands-22#entry-api-uo-setgump) — Modifica il campo di un server gump esistente.
- [UO.SetJournalLine](IT-UO-Commands-22#entry-api-uo-setjournalline) — Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.
- [UO.SetMulPath](IT-UO-Commands-22#entry-api-uo-setmulpath) — Salva la stringa del percorso mulPath in fase di esecuzione.
- [UO.SetPauseScriptOnDisconnectStatus](IT-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) — Modifica la regola di pausa alla disconnessione del proprietario dell'esecuzione C# corrente.
- [UO.SetRec](IT-UO-Commands-22#entry-api-uo-setrec) — Prepara la registrazione del prossimo comando legacy UO.
- [UO.SetReceivingContainer](IT-UO-Commands-22#entry-api-uo-setreceivingcontainer) — Imposta il contenitore di ricezione per il futuro Grab.
- [UO.SetRunMountTimer](IT-UO-Commands-23#entry-api-uo-setrunmounttimer) — Imposta l'intervallo di passi per correre a cavallo.
- [UO.SetRunUnmountTimer](IT-UO-Commands-23#entry-api-uo-setrununmounttimer) — Imposta l'intervallo del passo di camminata.
- [UO.SetScriptName](IT-UO-Commands-23#entry-api-uo-setscriptname) — Modifica il nome visualizzato di una corsa attiva. Aiuta a distinguere tra le attività in esecuzione nell'elenco e tramite GetScriptName.
- [UO.SetSeason](IT-UO-Commands-23#entry-api-uo-setseason) — Cambia localmente la stagione visualizzata.
- [UO.SetShowZ](IT-UO-Commands-23#entry-api-uo-setshowz) — Cambia il flag locale showZ runtime.
- [UO.SetSilentMode](IT-UO-Commands-23#entry-api-uo-setsilentmode) — Cambia il flag locale SilentMode runtime.
- [UO.SetSkillLockState](IT-UO-Commands-23#entry-api-uo-setskilllockstate) — Richiede una modifica alla modalità abilità.
- [UO.SetStatLockState](IT-UO-Commands-23#entry-api-uo-setstatlockstate) — Richiede una modifica alla modalità caratteristica.
- [UO.SetStatState](IT-UO-Commands-23#entry-api-uo-setstatstate) — Richiede una modifica alla modalità caratteristica.
- [UO.SetWalkMountTimer](IT-UO-Commands-23#entry-api-uo-setwalkmounttimer) — Imposta l'intervallo dei passi per camminare a cavallo.
- [UO.SetWalkUnmountTimer](IT-UO-Commands-23#entry-api-uo-setwalkunmounttimer) — Imposta l'intervallo del passo di camminata.
- [UO.SetWarMode](IT-UO-Commands-23#entry-api-uo-setwarmode) — Richiede la modalità di combattimento o pacifica del personaggio.
- [UO.Sex](IT-UO-Commands-23#entry-api-uo-sex) — Legge il sesso e il codice razziale dal modello client.
- [UO.ShardName](IT-API-UO-ShardName) — Legge il nome del frammento.
- [UO.ShardPath](IT-API-UO-ShardPath) — Legge il percorso del profilo corrente.
- [UO.Shop](IT-UO-Commands-23#entry-api-uo-shop) — Stampa un elenco locale delle linee commerciali.
- [UO.ShowJournal](IT-UO-Commands-23#entry-api-uo-showjournal) — Apre una finestra di registro del client locale.
- [UO.ShutdownWindows](IT-UO-Commands-23#entry-api-uo-shutdownwindows) — Rifiuta sempre un tentativo di arresto di Windows da uno script.
- [UO.SingleProcedureExecution](IT-API-UO-SingleProcedureExecution) — Leggere senza argomenti; modificare con un argomento — ammissione di una sola procedura.
- [UO.SingleProcedurePerFile](IT-API-UO-SingleProcedurePerFile) — Leggere senza argomenti; modificare con un argomento — esecuzione sequenziale delle procedure di un file.
- [UO.SkillLockState](IT-UO-Commands-23#entry-api-uo-skilllockstate) — Richiede una modifica alla modalità abilità.
- [UO.SkillVal](IT-UO-Commands-23#entry-api-uo-skillval) — Legge il valore ereditato di un'abilità o la sua modalità/crescita.
- [UO.Snap](IT-UO-Commands-23#entry-api-uo-snap) — Salva un'istantanea della finestra grafica del client.
- [UO.Snoop](IT-UO-Commands-23#entry-api-uo-snoop) — Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
- [UO.Sound](IT-UO-Commands-23#entry-api-uo-sound) — Riproduce l'audio su ID dalle risorse client.
- [UO.Specmove](IT-UO-Commands-23#entry-api-uo-specmove) — Invia una richiesta di passaggio direttamente al bridge.
- [UO.Stam](IT-UO-Commands-23#entry-api-uo-stam) — Legge la resistenza attuale dal modello locale.
- [UO.Stamina](IT-UO-Commands-23#entry-api-uo-stamina) — Legge la resistenza attuale dal modello locale.
- [UO.StartScript](IT-UO-Commands-23#entry-api-uo-startscript) — Avvia uno script C# dal suo percorso e restituisce il numero di esecuzioni attive o un codice di errore.
- [UO.StealthCnt](IT-UO-Commands-23#entry-api-uo-stealthcnt) — Legge il contatore dello spostamento furtivo locale del personaggio.
- [UO.Step](IT-UO-Commands-23#entry-api-uo-step) — Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.
- [UO.StepQ](IT-UO-Commands-23#entry-api-uo-stepq) — Richiede un passaggio nella coda; il modulo aggiuntivo potrà attendere che la coda si liberi e venga confermato.
- [UO.StopAllScripts](IT-UO-Commands-23#entry-api-uo-stopallscripts) — Funziona solo con le esecuzioni della sessione corrente. Una scheda aperta senza esecuzione non è un avvio attivo. L'arresto non elimina il file originale né interrompe la connessione al server.
- [UO.StopBoat](IT-UO-Commands-23#entry-api-uo-stopboat) — Richiede alla barca di fermarsi.
- [UO.StopScript](IT-UO-Commands-24#entry-api-uo-stopscript) — Richiede l'annullamento di un lancio attivo, incluso uno in pausa. Utilizzare quando è necessario completare questa esecuzione anziché continuare in seguito.
- [UO.Str](IT-API-UO-Str) — Legge la forza attuale (Strength) del personaggio.
- [UO.Strength](IT-UO-Commands-24#entry-api-uo-strength) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.SubExists](IT-UO-Commands-24#entry-api-uo-subexists) — Controlla se il delegato C# con il nome specificato è registrato con l'esecuzione corrente.

<a name="uo-letter-t"></a>

## T

- [UO.Target](IT-UO-Commands-24#entry-api-uo-target) — Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.
- [UO.TargetByResource](IT-UO-Commands-24#entry-api-uo-targetbyresource) — Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
- [UO.TargetID](IT-UO-Commands-24#entry-api-uo-targetid) — Legge l'ID del cursore di destinazione corrente.
- [UO.Targeting](IT-UO-Commands-24#entry-api-uo-targeting) — Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
- [UO.TargetPresent](IT-API-UO-TargetPresent) — Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
- [UO.TargetToObject](IT-API-UO-TargetToObject) — Risponde immediatamente a un oggetto serial di destinazione del server già attivo.
- [UO.TargetToTile](IT-API-UO-TargetToTile) — Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
- [UO.TargetToXYZ](IT-UO-Commands-24#entry-api-uo-targettoxyz) — Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
- [UO.Terminate](IT-UO-Commands-24#entry-api-uo-terminate) — Chiede di arrestare l’esecuzione indicata, l’ultima o tutte le esecuzioni.
- [UO.TerminateAll](IT-UO-Commands-24#entry-api-uo-terminateall) — Chiede di arrestare tutte le esecuzioni della sessione.
- [UO.TextClear](IT-UO-Commands-24#entry-api-uo-textclear) — Cancella il buffer della finestra di testo locale.
- [UO.TextClose](IT-UO-Commands-24#entry-api-uo-textclose) — Chiude la finestra di testo locale, salvando il buffer.
- [UO.TextOpen](IT-UO-Commands-24#entry-api-uo-textopen) — Apre una finestra di testo locale.
- [UO.TextPrint](IT-UO-Commands-24#entry-api-uo-textprint) — Aggiunge una riga a una finestra di testo locale e la apre.
- [UO.TicksAnim](IT-API-UO-TicksAnim) — Legge il contrassegno salvato TicksAnim.
- [UO.TicksDead](IT-UO-Commands-24#entry-api-uo-ticksdead) — Legge o segnala una morte notata per la prima volta.
- [UO.TicksSkill](IT-API-UO-TicksSkill) — Legge il contrassegno salvato TicksSkill.
- [UO.TicksSpell](IT-API-UO-TicksSpell) — Legge il contrassegno salvato TicksSpell.
- [UO.TicksTarget](IT-UO-Commands-24#entry-api-uo-tickstarget) — Legge l'ultimo timestamp di provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.
- [UO.TicksUse](IT-API-UO-TicksUse) — Legge il contrassegno salvato TicksUse.
- [UO.Time](IT-UO-Commands-24#entry-api-uo-time) — Legge l'ora locale del giorno del computer utilizzando il numero HHMMSS. Comodo per selezionare il tempo di funzionamento consentito, non per misurare la durata.
- [UO.Timer](IT-UO-Commands-24#entry-api-uo-timer) — Legge il tempo di esecuzione del runtime corrente in decimi di secondo. Adatto per i tuoi ritardi e segni di azione.
- [UO.ToggleFly](IT-UO-Commands-24#entry-api-uo-togglefly) — Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra.
- [UO.Track](IT-UO-Commands-24#entry-api-uo-track) — Crea o rimuove una freccia locale alle coordinate. Aiuta a segnare il luogo del ritorno. Non attiva l'abilità Tracciamento, non cerca creature e non muove il personaggio.
- [UO.TradeCheck](IT-UO-Commands-24#entry-api-uo-tradecheck) — Legge i flag di consenso; il modulo a tre parametri modifica anche la propria casella di controllo.
- [UO.TradeContainer](IT-UO-Commands-24#entry-api-uo-tradecontainer) — Restituisce serial del suo contenitore di scambio come stringa esadecimale.
- [UO.TradeCount](IT-UO-Commands-24#entry-api-uo-tradecount) — Restituisce il numero di finestre di scambio aperte.
- [UO.TradeName](IT-UO-Commands-24#entry-api-uo-tradename) — Restituisce il nome del partner dalla finestra di scambio in base all'indice da zero.
- [UO.TradeOpponent](IT-UO-Commands-24#entry-api-uo-tradeopponent) — Restituisce serial del contenitore partner come stringa esadecimale; questo non è un carattere ID.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](IT-UO-Commands-24#entry-api-uo-undress) — Rimuove vestiti e armature dagli strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Mani, capelli, barba, zaino, cavalcatura e sponda non sono interessati.
- [UO.Unequip](IT-UO-Commands-25#entry-api-uo-unequip) — Rimuove il suo oggetto dallo strato specificato nel suo zaino.
- [UO.UnequipItems](IT-UO-Commands-25#entry-api-uo-unequipitems) — Ripone nello zaino gli oggetti personali elencati. ID dell'oggetto di qualcun altro non rimuove il tuo oggetto dallo stesso livello.
- [UO.UnsetArm](IT-UO-Commands-25#entry-api-uo-unsetarm) — Rimuove una voce per un set di armi con nome senza disarmare il personaggio.
- [UO.UnsetCatchBag](IT-UO-Commands-25#entry-api-uo-unsetcatchbag) — Cancella il contenitore di ricezione per Grab.
- [UO.UnsetDress](IT-UO-Commands-25#entry-api-uo-unsetdress) — Elimina una voce per un set di vestiti con nome senza rimuovere gli articoli.
- [UO.UnsetReceivingContainer](IT-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) — Cancella il contenitore di ricezione salvato.
- [UO.UOAMessage](IT-UO-Commands-24#entry-api-uo-uoamessage) — Stampa un messaggio locale su ClassicUO con hue impostato su UO.FontColor. Adatto per notifiche di script sull'inventario, sullo stato del percorso o sul completamento della fase.
- [UO.UOSay](IT-UO-Commands-24#entry-api-uo-uosay) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.UOSayColor](IT-UO-Commands-24#entry-api-uo-uosaycolor) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.UpdateFigure](IT-UO-Commands-25#entry-api-uo-updatefigure) — Sostituisce la descrizione di una figura esistente sulla mappa locale.
- [UO.UpdateObject](IT-UO-Commands-25#entry-api-uo-updateobject) — Richiede un aggiornamento a un oggetto già caricato.
- [UO.UseAbility](IT-UO-Commands-25#entry-api-uo-useability) — Richiede l'abilità disponibile per l'arma attuale.
- [UO.UseFromGround](IT-UO-Commands-25#entry-api-uo-usefromground) — Cerca un oggetto del graphic dato sul terreno/nel mondo e richiama immediatamente la sua applicazione.
- [UO.UseItemOnMobile](IT-UO-Commands-25#entry-api-uo-useitemonmobile) — Prepara il bersaglio del personaggio e usa l'oggetto.
- [UO.UseObject](IT-UO-Commands-25#entry-api-uo-useobject) — Richiede l'utilizzo di un oggetto da serial. Chiamate del bridge GameActions.DoubleClick; L'elemento non è stato cercato type.
- [UO.UseOtherPaperdollScroll](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) — Utilizza il serial specificato tramite bridge.UseObject, solitamente aprendo la bambola di carta del personaggio.
- [UO.UsePrimaryAbility](IT-UO-Commands-25#entry-api-uo-useprimaryability) — Evoca l'abilità primaria dell'arma.
- [UO.UseProxy](IT-UO-Commands-25#entry-api-uo-useproxy) — Controlla se questa sessione è configurata per la connessione tramite un proxy.
- [UO.UseRec](IT-UO-Commands-25#entry-api-uo-userec) — Ripete il comando legacy salvato UO.
- [UO.UserObject](IT-UO-Commands-25#entry-api-uo-userobject) — Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.
- [UO.UserStaticExists](IT-UO-Commands-25#entry-api-uo-userstaticexists) — Verifica la presenza di ID nei record statici dell'utente.
- [UO.UseSecondaryAbility](IT-UO-Commands-25#entry-api-uo-usesecondaryability) — Evoca un'abilità aggiuntiva dell'arma.
- [UO.UseSelfPaperdollScroll](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) — Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.
- [UO.UseSkill](IT-UO-Commands-25#entry-api-uo-useskill) — Chiede al server di utilizzare l'abilità per nome.
- [UO.UseType](IT-UO-Commands-25#entry-api-uo-usetype) — Trova un elemento del graphic/type desiderato e lo applica.
- [UO.UseVirtue](IT-UO-Commands-25#entry-api-uo-usevirtue) — Richiede l'applicazione della virtù.
- [UO.UseWorldObject](IT-UO-Commands-25#entry-api-uo-useworldobject) — Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](IT-UO-Commands-25#entry-api-uo-vendormenu) — Utilizza un venditore o registra un hook di menu permanente.
- [UO.Version](IT-UO-Commands-25#entry-api-uo-version) — Stampa il nome e la versione runtime del prodotto.
- [UO.ViewRange](IT-UO-Commands-25#entry-api-uo-viewrange) — Leggere senza argomenti; modificare con un argomento — distanza di visibilità richiesta.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](IT-API-UO-Wait) — Mette in pausa lo script corrente per il numero specificato di millisecondi. Utile tra controlli di stato ripetuti per impedire l'esecuzione dello script in un ciclo continuo.
- [UO.WaitForClientTargetResponse](IT-UO-Commands-25#entry-api-uo-waitforclienttargetresponse) — Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](IT-API-UO-WaitForTarget) — Attende la visualizzazione del cursore di destinazione attivo entro il timeout.
- [UO.WaitGump](IT-API-UO-WaitGump) — Registra una sequenza di risposte singole ai pulsanti. L'esecuzione dello script continua immediatamente; l'assenza di una finestra non causa un ritardo di 30 secondi.
- [UO.WaitGumpCheck](IT-UO-Commands-25#entry-api-uo-waitgumpcheck) — Modifica fino a tre campi della casella di controllo del gump corrente.
- [UO.WaitGumpEntry](IT-UO-Commands-26#entry-api-uo-waitgumpentry) — Modifica fino a tre campi di testo del gump corrente.
- [UO.Waiting](IT-UO-Commands-26#entry-api-uo-waiting) — Controlla se le risposte preparate rimangono nella coda di destinazione.
- [UO.WaitingForJournalText](IT-API-UO-WaitingForJournalText) — È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.
- [UO.WaitingForMenu](IT-API-UO-WaitingForMenu) — Il numero richiesto di apparizioni del menu del server è limitato.
- [UO.WaitingMenu](IT-UO-Commands-26#entry-api-uo-waitingmenu) — Legge _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](IT-UO-Commands-26#entry-api-uo-waitjournalline) — Attende un messaggio adatto nel registro locale.
- [UO.WaitJournalLineSystem](IT-UO-Commands-26#entry-api-uo-waitjournallinesystem) — Attende un messaggio opportuno con il nome dell'autore System.
- [UO.WaitMenu](IT-UO-Commands-26#entry-api-uo-waitmenu) — Ogni coppia titolo/voce aggiunge una regola monouso; le forme con 2/4/6 argomenti creano rispettivamente 1/2/3 regole.
- [UO.WaitTarget](IT-UO-Commands-26#entry-api-uo-waittarget) — Posiziona serial nella coda della richiesta di destinazione successiva o seleziona una destinazione utilizzando i filtri.
- [UO.WaitTargetGround](IT-UO-Commands-26#entry-api-uo-waittargetground) — Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
- [UO.WaitTargetLast](IT-UO-Commands-26#entry-api-uo-waittargetlast) — Prepara una risposta al server di destinazione successivo tramite l'alias lasttarget.
- [UO.WaitTargetObject](IT-UO-Commands-26#entry-api-uo-waittargetobject) — Prepara una o due risposte serial consecutive alle visualizzazioni del server.
- [UO.WaitTargetObjectType](IT-UO-Commands-26#entry-api-uo-waittargetobjecttype) — Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
- [UO.WaitTargetSelf](IT-UO-Commands-26#entry-api-uo-waittargetself) — Prepara una risposta al server di destinazione successivo tramite l'alias self.
- [UO.WaitTargetTile](IT-UO-Commands-26#entry-api-uo-waittargettile) — Prepara un target di coordinate con grafica a riquadri opzionale.
- [UO.WaitTargetType](IT-UO-Commands-26#entry-api-uo-waittargettype) — Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
- [UO.WaitTargetXYZ](IT-UO-Commands-26#entry-api-uo-waittargetxyz) — Prepara un bersaglio coordinato con graphic=0 per la prossima vista del server.
- [UO.WaitTextEntry](IT-UO-Commands-26#entry-api-uo-waittextentry) — Cerca di scrivere il testo nella voce di testo del gump corrente.
- [UO.WarMode](IT-UO-Commands-26#entry-api-uo-warmode) — Legge o interroga la modalità di combattimento del personaggio.
- [UO.WarTargetID](IT-API-UO-WarTargetID) — Legge serial dell'ultimo bersaglio dell'attacco.
- [UO.WearItem](IT-UO-Commands-26#entry-api-uo-wearitem) — Equipaggia l'oggetto selezionato sul livello numerico del tuo personaggio.
- [UO.Weight](IT-UO-Commands-26#entry-api-uo-weight) — Legge il contatore dello stato del tuo personaggio: peso attuale in pietre.
- [UO.WorldNum](IT-UO-Commands-26#entry-api-uo-worldnum) — Legge il numero della carta corrente dal modello client.

<a name="uo-letter-x"></a>

## X

- [UO.X](IT-UO-Commands-26#entry-api-uo-x) — Legge la coordinata X dal modello client.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](IT-UO-Commands-26#entry-api-uo-y) — Legge la coordinata Y dal modello client.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](IT-UO-Commands-26#entry-api-uo-z) — Legge l'altezza Z dal modello client.

<!-- GAMEPLAY-API -->

## Stato di esecuzione e impostazioni di gioco

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
