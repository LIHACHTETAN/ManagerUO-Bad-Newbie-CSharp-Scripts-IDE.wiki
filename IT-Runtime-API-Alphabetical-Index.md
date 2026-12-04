[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Gioco API UO: indice alfabetico

[Eventi del client di gioco](IT-CSharp-Events#uo-client-events)



[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Tutti i nomi C# registrati sono presentati su schede separate. Il caso del nome in C# è significativo; la firma e i valori accettabili sono riportati nella carta.

[Quando usare i comandi UO](IT-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](IT-UO-Topic-client-ui#uo-activatehandle) — Richiede a Windows/SDL di portare in primo piano la finestra del client corrente.
- [UO.AddChatUserIgnore](IT-UO-Topic-speech-chat#uo-addchatuserignore) — Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.
- [UO.AddDir](IT-UO-Topic-movement#uo-adddir) — Il valore viene aggiunto all'elenco `AddDir` dello stato di runtime corrente.
- [UO.AddFigure](IT-UO-Topic-client-ui#uo-addfigure) — Aggiunge una figura locale alla mappa del mondo ClassicUO e restituisce il suo ID. La figura viene memorizzata sul lato client, il server di gioco non viene informato.
- [UO.AddFindList](IT-UO-Topic-search#uo-addfindlist) — Aggiunge la regola type/hue all'insieme denominato per UO.FindList.
- [UO.AddGate](IT-UO-Topic-magic#uo-addgate) — Il valore viene aggiunto all'elenco `AddGate` dello stato di runtime corrente.
- [UO.AddGumpIgnoreByID](IT-UO-Topic-gumps#uo-addgumpignorebyid) — Aggiunge il gump numerico ID all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](IT-UO-Topic-gumps#uo-addgumpignorebyserial) — Aggiunge il serial gump all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.
- [UO.AddIgnoreList](IT-UO-Topic-search#uo-addignorelist) — Prepara un insieme di cose con nome che dovrebbero essere saltate durante la ricerca: ad esempio, non selezionare l'oro o non selezionare cose di un certo colore.
- [UO.AddJournalIgnore](IT-UO-Topic-journal#uo-addjournalignore) — Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.
- [UO.AddObject](IT-UO-Topic-items#uo-addobject) — Memorizza un oggetto denominato serial per un utilizzo successivo da parte degli script.
- [UO.AddRecall](IT-UO-Topic-magic#uo-addrecall) — Il valore viene aggiunto all'elenco `AddRecall` dello stato di runtime corrente.
- [UO.AddStep](IT-UO-Topic-movement#uo-addstep) — Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato di runtime corrente.
- [UO.AddToJournal](IT-UO-Topic-journal#uo-addtojournal) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.AddToSystemJournal](IT-UO-Topic-journal#uo-addtosystemjournal) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.AddToSystemJournalEx](IT-UO-Topic-journal#uo-addtosystemjournalex) — Visualizza una linea locale nella finestra di gioco e registra una visualizzazione approssimativa del disegno specificato. Utile per messaggi diagnostici di script distinguibili.
- [UO.AddType](IT-UO-Topic-items#uo-addtype) — Memorizza un nome descrittivo per l'elemento o il tipo di grafica del corpo mobile.
- [UO.AddUserStatic](IT-UO-Topic-world-geometry#uo-adduserstatic) — Aggiunge una voce statica personalizzata allo stato dello script locale.
- [UO.Alarm](IT-UO-Topic-sound-visual-environment#uo-alarm) — Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.
- [UO.Alive](IT-UO-Topic-character#uo-alive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.AllPrice](IT-UO-Topic-shops-vendors#uo-allprice) — Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore.
- [UO.AlwaysRun](IT-UO-Topic-movement#uo-alwaysrun) — corsa permanente di questa esecuzione.
- [UO.ApiNameExists](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) — Controlla la registrazione del nome della funzione nativa richiamata.
- [UO.ApiParameterExists](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Controlla se è registrato un valore di runtime o un oggetto denominato.
- [UO.ApiSignatureExists](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Verifica la registrazione di un nome con il numero di argomenti specificato.
- [UO.Arm](IT-UO-Topic-character#uo-arm) — Ripristina un set di armi e scudi con nome precedentemente salvato.
- [UO.Armor](IT-UO-Topic-character#uo-armor) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.Attack](IT-UO-Topic-combat#uo-attack) — Dirige una richiesta di attacco a uno specifico serial.
- [UO.AttackNearest](IT-UO-Topic-combat#uo-attacknearest) — Seleziona un bersaglio di combattimento adatto e lo passa al gestore dell'attacco.
- [UO.AutoBuy](IT-UO-Topic-shops-vendors#uo-autobuy) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Leggere senza argomenti; modificare con un argomento — ritardo degli acquisti automatici.
- [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Leggere senza argomenti; modificare con un argomento — acquisto automatico.
- [UO.AutoBuyEx](IT-UO-Topic-shops-vendors#uo-autobuyex) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole di acquisto.
- [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Leggere senza argomenti; modificare con un argomento — regole di acquisto.
- [UO.AutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Leggere senza argomenti; modificare con un argomento — ritardo di chiusura delle porte.
- [UO.AutoCloseDoors](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) — Leggere senza argomenti; modificare con un argomento — chiusura delle porte dietro al giocatore.
- [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Leggere senza argomenti; modificare con un argomento — selezione del file iniziale.
- [UO.AutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Leggere senza argomenti; modificare con un argomento — borsa di destinazione del bottino.
- [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Leggere senza argomenti; modificare con un argomento — ritardo di raccolta del bottino.
- [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Leggere senza argomenti; modificare con un argomento — raccolta automatica del bottino.
- [UO.AutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Leggere senza argomenti; modificare con un argomento — raccolta da terra.
- [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole del bottino.
- [UO.AutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Leggere senza argomenti; modificare con un argomento — raggio di raccolta.
- [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Leggere senza argomenti; modificare con un argomento — regole del bottino.
- [UO.AutoMenu](IT-UO-Topic-menus-context-menus#uo-automenu) — Durante l’aggiornamento il client cerca un menu aperto con `prompt` nel titolo e una voce con `choice`, ignorando maiuscole e minuscole.
- [UO.AutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Leggere senza argomenti; modificare con un argomento — aggiramento degli ostacoli per Step.
- [UO.AutoSell](IT-UO-Topic-shops-vendors#uo-autosell) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.AutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Leggere senza argomenti; modificare con un argomento — ritardo delle vendite automatiche.
- [UO.AutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Leggere senza argomenti; modificare con un argomento — vendita automatica.
- [UO.AutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Leggere senza argomenti; modificare con un argomento — elenchi di regole di vendita.
- [UO.AutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Leggere senza argomenti; modificare con un argomento — regole di vendita.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](IT-UO-Topic-containers#uo-backpack) — Restituisce il ID dello zaino equipaggiato del personaggio attuale.
- [UO.BandageSelf](IT-UO-Topic-combat#uo-bandageself) — Posiziona il personaggio come bersaglio UO.Wait e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.
- [UO.BookClearText](IT-UO-Topic-books#uo-bookcleartext) — Rimuove il testo da tutte le pagine di un libro modificabile aperto, preservando il titolo e l'autore.
- [UO.BookGetPageText](IT-UO-Topic-books#uo-bookgetpagetext) — Legge il testo di una pagina dell'ultimo libro aperto.
- [UO.BookSetHeader](IT-UO-Topic-books#uo-booksetheader) — Specifica il titolo e l'autore del libro modificabile aperto.
- [UO.BookSetPageText](IT-UO-Topic-books#uo-booksetpagetext) — Sostituisce il testo di una pagina di un libro modificabile aperto.
- [UO.BookSetText](IT-UO-Topic-books#uo-booksettext) — Scrive il testo dalla prima pagina di un libro modificabile aperto.
- [UO.Bow](IT-UO-Topic-speech-chat#uo-bow) — Invia l'azione del personaggio dell'arco tramite GameActions.EmoteAction.
- [UO.Buy](IT-UO-Topic-shops-vendors#uo-buy) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](IT-UO-Topic-movement#uo-calcdir) — Calcola la direzione da un punto del mondo a un altro. Il personaggio non si muove.
- [UO.CallSub](IT-UO-Topic-scripts-runtime#uo-callsub) — Avvia il delegato C# precedentemente registrato nell'esecuzione corrente tramite RegisterRoutine(nome, gestore).
- [UO.CancelAllMenuHooks](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.
- [UO.CancelGump](IT-UO-Topic-gumps#uo-cancelgump) — Chiude il gump del server selezionato tramite un risolutore compatibile CloseSimpleGump.
- [UO.CancelMenu](IT-UO-Topic-menus-context-menus#uo-cancelmenu) — Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.
- [UO.CancelMove](IT-UO-Topic-movement#uo-cancelmove) — Disabilita consentendo ulteriori movimenti da parte dello script tramite MoveOff.
- [UO.CancelTarget](IT-UO-Topic-targeting#uo-canceltarget) — Annulla il cursore attivo e cancella le risposte preparate del mirino.
- [UO.CancelTrade](IT-UO-Topic-trade#uo-canceltrade) — Annulla lo scambio selezionato e ne chiude la finestra.
- [UO.CancelWaitTarget](IT-UO-Topic-targeting#uo-cancelwaittarget) — Cancella le risposte del mirino preparate.
- [UO.CanChangeName](IT-UO-Topic-mobiles#uo-canchangename) — Controlla il segno noto del client della capacità di rinominare mobile.
- [UO.Cast](IT-UO-Topic-magic#uo-cast) — Richiede l'uso di un incantesimo per nome.
- [UO.CastAbility](IT-UO-Topic-magic#uo-castability) — Attiva/disattiva l'abilità attualmente selezionata dell'arma attuale tramite UseAbility: richiamare nuovamente un'abilità già selezionata la deseleziona.
- [UO.CastToObject](IT-UO-Topic-magic#uo-casttoobject) — Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numerico ID.
- [UO.ChangeJournalLength](IT-UO-Topic-journal#uo-changejournallength) — Modifica il limite della cronologia del registro client che viene conservato.
- [UO.ChangeProfile](IT-UO-Topic-profiles-configuration#uo-changeprofile) — Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.
- [UO.CharacterTitle](IT-UO-Topic-character#uo-charactertitle) — Legge il titolo del personaggio.
- [UO.CharName](IT-UO-Topic-character#uo-charname) — Legge il nome del personaggio.
- [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) — Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio.
- [UO.CharTitle](IT-UO-Topic-character#uo-chartitle) — Legge il titolo del personaggio.
- [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag) — Controlla se è stata ricevuta una nuova risposta dal server di gioco entro il tempo assegnato. Utile prima di continuare lo script dopo un ritardo di rete.
- [UO.CheckLOS](IT-UO-Topic-world-geometry#uo-checklos) — Verifica la passabilità locale di una linea tra due punti sulla mappa tramite CheckPortableLineOfSight.
- [UO.CircleTrans](IT-UO-Topic-client-ui#uo-circletrans) — Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.
- [UO.ClearBadLocationList](IT-UO-Topic-search#uo-clearbadlocationlist) — Cancella tutte le coppie salvate da SetBadLocation.
- [UO.ClearBadObjectList](IT-UO-Topic-search#uo-clearbadobjectlist) — Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nel runtime corrente.
- [UO.ClearChatUserIgnore](IT-UO-Topic-speech-chat#uo-clearchatuserignore) — Rimuove tutti i filtri del nome mittente senza distinzione tra maiuscole e minuscole JournalManager.
- [UO.ClearClassMask](IT-UO-Topic-combat#uo-clearclassmask) — Rimuove una regola dell'attrezzatura personalizzata o tutte le regole del runtime dello script corrente. Utile prima di riconfigurare i set o disabilitare la priorità temporanea.
- [UO.ClearContextMenu](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) — Rimuove il modello di menu contestuale locale corrente.
- [UO.ClearFigures](IT-UO-Topic-client-ui#uo-clearfigures) — Elimina tutte le forme di mappa personalizzate e le relative voci di runtime.
- [UO.ClearFindList](IT-UO-Topic-search#uo-clearfindlist) — Rimuove le definizioni di un set di ricerca denominato o di tutti i set AddFindList del runtime corrente. Utilizzato prima di riconfigurare i filtri per evitare che le regole si accumulino.
- [UO.ClearGumpsIgnore](IT-UO-Topic-gumps#uo-cleargumpsignore) — Cancella entrambi i set di runtime Gump ID e Gump serial ignorati.
- [UO.ClearIgnoreList](IT-UO-Topic-search#uo-clearignorelist) — Reimposta le eccezioni di ricerca. Con un nome - solo un set type/hue.
- [UO.ClearInfoWindow](IT-UO-Topic-client-ui#uo-clearinfowindow) — Cancella le righe della finestra di testo del client.
- [UO.ClearJournal](IT-UO-Topic-journal#uo-clearjournal) — Rimuove le righe dal registro locale condiviso.
- [UO.ClearJournalIgnore](IT-UO-Topic-journal#uo-clearjournalignore) — Rimuove tutti i filtri di testo JournalManager.
- [UO.ClearShopList](IT-UO-Topic-shops-vendors#uo-clearshoplist) — Svuota le regole di acquisto/vendita del proprietario e disabilita entrambi gli automatismi.
- [UO.ClearSystemJournal](IT-UO-Topic-journal#uo-clearsystemjournal) — Rimuove le righe con il nome dell'autore System.
- [UO.ClearUserStatics](IT-UO-Topic-world-geometry#uo-clearuserstatics) — Rimuove tutte le voci di runtime statiche dell'utente e gli oggetti del gestore statico locale.
- [UO.Click](IT-UO-Topic-mouse-keyboard#uo-click) — Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
- [UO.ClickOnObject](IT-UO-Topic-items#uo-clickonobject) — Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
- [UO.ClientHide](IT-UO-Topic-client-ui#uo-clienthide) — Nasconde serial un oggetto caricato o un altro personaggio solo nella visualizzazione ClassicUO, inclusi contenitori, bambole di carta e oggetti equipaggiati.
- [UO.ClientInfo](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) — Legge brevi informazioni sul client in esecuzione.
- [UO.ClientMarkChar](IT-UO-Topic-client-ui#uo-clientmarkchar) — Aggiorna le etichette del client LastTarget e/o LastAttack.
- [UO.ClientPath](IT-UO-Topic-profiles-configuration#uo-clientpath) — Restituisce la directory di installazione/eseguibile del client.
- [UO.ClientPrint](IT-UO-Topic-client-ui#uo-clientprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.ClientPrintEx](IT-UO-Topic-client-ui#uo-clientprintex) — Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio.
- [UO.ClientProfilePath](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) — Restituisce la directory del profilo client corrente.
- [UO.ClientRequestObjectTarget](IT-UO-Topic-targeting#uo-clientrequestobjecttarget) — Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.
- [UO.ClientRequestTileTarget](IT-UO-Topic-targeting#uo-clientrequesttiletarget) — Apre un mirino locale per selezionare manualmente un punto/riquadro o un oggetto.
- [UO.ClientTargetResponse](IT-UO-Topic-targeting#uo-clienttargetresponse) — Copia il risultato dell'ultimo ClientRequest* locale in un array.
- [UO.ClientTargetResponsePresent](IT-UO-Topic-targeting#uo-clienttargetresponsepresent) — Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.
- [UO.CloseClientGump](IT-UO-Topic-gumps#uo-closeclientgump) — Rimuove i gump del server locale il cui ServerSerial corrisponde al ID passato.
- [UO.CloseClientUIWindow](IT-UO-Topic-client-ui#uo-closeclientuiwindow) — Chiude la finestra del client locale del tipo specificato per un oggetto specifico.
- [UO.CloseHandle](IT-UO-Topic-client-ui#uo-closehandle) — Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
- [UO.CloseMenu](IT-UO-Topic-menus-context-menus#uo-closemenu) — Cancella tutti i menu del vecchio server attivi tramite CancelForBadNewbie.
- [UO.CloseSimpleGump](IT-UO-Topic-client-ui#uo-closesimplegump) — Chiude localmente un server gump che può essere chiuso da un indice rigoroso.
- [UO.CloseUO](IT-UO-Topic-client-connection#uo-closeuo) — Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
- [UO.ColdResist](IT-UO-Topic-character#uo-coldresist) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.ColorPrint](IT-UO-Topic-client-ui#uo-colorprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.CommandPrefix](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Leggere senza argomenti; modificare con un argomento — prefisso dei comandi in chat.
- [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor) — Imposta UO hue per i successivi messaggi di sistema di questo runtime di script.
- [UO.ConfirmTrade](IT-UO-Topic-trade#uo-confirmtrade) — Imposta il flag di consenso personalizzato sull'exchange selezionato.
- [UO.Connect](IT-UO-Topic-client-connection#uo-connect) — Richiede la connessione o la riconnessione della sessione client corrente.
- [UO.Connected](IT-UO-Topic-client-connection#uo-connected) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.ConnectedTime](IT-UO-Topic-client-connection#uo-connectedtime) — Restituisce il timbro del calendario dell'ultimo ingresso riuscito del personaggio nel mondo.
- [UO.ConsoleEntryReply](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) — Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](IT-UO-Topic-client-ui#uo-consoleprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.ContainerOf](IT-UO-Topic-containers#uo-containerof) — Legge il genitore immediato dell'elemento.
- [UO.ContainerOff](IT-UO-Topic-containers#uo-containeroff) — Reimposta il contenitore di runtime di ricezione designato.
- [UO.ConvertIntegerToFlags](IT-UO-Topic-world-geometry#uo-convertintegertoflags) — Analizza una maschera numerica di flag di riquadro in un array di nomi di enumerazione TileFlag.
- [UO.Count](IT-UO-Topic-search#uo-count) — Esegue una ricerca e riassume le unità degli elementi trovati.
- [UO.CountEx](IT-UO-Topic-search#uo-countex) — Conta le unità direttamente nel contenitore, senza cercare nelle borse annidate.
- [UO.CountGround](IT-UO-Topic-search#uo-countground) — Esegue una ricerca e riassume le unità degli elementi trovati.

<a name="uo-letter-d"></a>

## D

- [UO.Date](IT-UO-Topic-scripts-runtime#uo-date) — Legge la data del calendario locale del computer con il numero YYMMDD. Utile per nominare una serie di attività giornaliere o rilevare cambiamenti di data.
- [UO.Dead](IT-UO-Topic-character#uo-dead) — Controlla la morte del personaggio.
- [UO.DeleteFindList](IT-UO-Topic-search#uo-deletefindlist) — Rimuove tutte le definizioni che corrispondono al prefisso list, list/type o list/type/color specificato.
- [UO.DeleteIgnoreList](IT-UO-Topic-search#uo-deleteignorelist) — Rimuove l'intero filtro denominato o le regole selezionate al suo interno.
- [UO.DeleteJournal](IT-UO-Topic-journal#uo-deletejournal) — Rimuove le righe dal registro locale condiviso.
- [UO.DeleteObject](IT-UO-Topic-items#uo-deleteobject) — Rimuove il nome dell'oggetto memorizzato dalla tabella di runtime.
- [UO.Dex](IT-UO-Topic-character#uo-dex) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.Dexterity](IT-UO-Topic-character#uo-dexterity) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.Dir](IT-UO-Topic-movement#uo-dir) — Legge la direzione del carattere dal modello client.
- [UO.Direction](IT-UO-Topic-movement#uo-direction) — Legge la direzione del carattere dal modello client.
- [UO.Disarm](IT-UO-Topic-character#uo-disarm) — Rimuove armi e scudi dalle mani: livelli 1 e 2. Non influisce sugli indumenti.
- [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect) — Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.
- [UO.DisconnectedTime](IT-UO-Topic-client-connection#uo-disconnectedtime) — Restituisce il timbro del calendario dell'ultima volta che la connessione al gioco è stata persa.
- [UO.Dismount](IT-UO-Topic-character#uo-dismount) — Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo.
- [UO.Dist](IT-UO-Topic-world-geometry#uo-dist) — Calcola la distanza in celle tra due punti del mondo: la maggiore delle differenze assolute tra X e Y.
- [UO.Drag](IT-UO-Topic-items#uo-drag) — Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse in una finestra di Windows.
- [UO.DragItem](IT-UO-Topic-items#uo-dragitem) — Raccoglie un oggetto specifico e lo ricorda per DropItem questo runtime.
- [UO.Dress](IT-UO-Topic-character#uo-dress) — Ripristina un set di vestiti con nome salvato in precedenza.
- [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) — Ripristina un set di vestiti salvato chiamando UO.SetDress() senza nome.
- [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) — Legge o imposta la pausa tra le operazioni di vestizione/svestizione nel runtime corrente. Aiuta a evitare di inviare una serie di azioni troppo rapidamente per le regole del server.
- [UO.Drop](IT-UO-Topic-items#uo-drop) — Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al suolo sotto il personaggio.
- [UO.DropCheckCoord](IT-UO-Topic-items#uo-dropcheckcoord) — Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti a terra.
- [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) — Legge o modifica il ritardo di runtime GrabDelay utilizzato dai trasferimenti di articoli.
- [UO.DropHere](IT-UO-Topic-items#uo-drophere) — Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.
- [UO.DropItem](IT-UO-Topic-items#uo-dropitem) — Reimposta un elemento precedentemente raccolto con successo tramite Drag/DragItem nello stesso runtime.
- [UO.Dump](IT-UO-Topic-diagnostics-introspection#uo-dump) — Stampa un'istantanea diagnostica di un oggetto noto al client.
- [UO.Dye](IT-UO-Topic-items#uo-dye) — Utilizza l'oggetto colorante trasferito; il secondo argomento preimposta l'oggetto UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](IT-UO-Topic-items#uo-easyobject) — Memorizza il nome dell'oggetto senza una query di destinazione interattiva.
- [UO.EmoteAction](IT-UO-Topic-speech-chat#uo-emoteaction) — Invia il nome della stringa di azione/animazione del carattere a GameActions.EmoteAction.
- [UO.EmptyContainer](IT-UO-Topic-items#uo-emptycontainer) — Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore specificato.
- [UO.EnergyResist](IT-UO-Topic-character#uo-energyresist) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.Equip](IT-UO-Topic-character#uo-equip) — Equipaggia l'oggetto selezionato al livello specificato del tuo personaggio.
- [UO.EquipDressSet](IT-UO-Topic-character#uo-equipdressset) — Nome alternativo DressSavedSet: ripristina lo stesso set di vestiti senza nome.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) — Equipaggia un oggetto o una serie di oggetti. Lo strato di ogni articolo è determinato dai suoi dati indossabili, quindi l'articolo può essere indossato da uno zaino.
- [UO.EquipLastWeapon](IT-UO-Topic-character#uo-equiplastweapon) — Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.
- [UO.EquipT](IT-UO-Topic-character#uo-equipt) — Cerca un oggetto nello zaino per grafica e ne chiede l’equipaggiamento nello spazio indicato.
- [UO.Equipt](IT-UO-Topic-character#uo-equipt-integer) — Chiede di equipaggiare un oggetto per spazio numerico e grafica. Indica se il client ha accettato la richiesta.
- [UO.EUO2ID](IT-UO-Topic-conversion-compatibility#uo-euo2id) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.EUO2Inj](IT-UO-Topic-conversion-compatibility#uo-euo2inj) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.EUO2Type](IT-UO-Topic-conversion-compatibility#uo-euo2type) — Decodifica la notazione letterale EasyUO in radice 26 con A=0.
- [UO.Exec](IT-UO-Topic-scripts-runtime#uo-exec) — Esegue un comando di gioco di testo o esegue un delegato C# registrato o un file C# caricato.
- [UO.Exists](IT-UO-Topic-items#uo-exists) — Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
- [UO.ExtChangeProfile](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) — Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.
- [UO.ExtendedInfo](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) — Restituisce quattro campi della configurazione della connessione client corrente.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](IT-UO-Topic-client-ui#uo-fillinfowindow) — Aggiunge una riga a una finestra di testo e la visualizza.
- [UO.FillNewWindow](IT-UO-Topic-client-ui#uo-fillnewwindow) — Sostituisce il contenuto della finestra di testo del client con il testo fornito e mostra la finestra.
- [UO.FilterSpeech](IT-UO-Topic-speech-chat#uo-filterspeech) — Abilita o disabilita il filtro vocale del client.
- [UO.FilterWeather](IT-UO-Topic-sound-visual-environment#uo-filterweather) — Abilita o disabilita il filtro meteo del client.
- [UO.FindAnyType](IT-UO-Topic-search#uo-findanytype) — Trova il mobile caricato più vicino con uno dei corpi graphic indicati.
- [UO.FindAtCoord](IT-UO-Topic-search#uo-findatcoord) — Cerca gli oggetti del mondo caricati su un esatto riquadro X/Y della mappa corrente.
- [UO.FindByNotoriety](IT-UO-Topic-search#uo-findbynotoriety) — Trova l'altro personaggio/NPC più vicino con uno degli stati di notorietà specificati.
- [UO.FindCount](IT-UO-Topic-search#uo-findcount) — Legge il numero di uno nello stack specificato se viene passato ID. La forma senza argomenti mantiene un significato separato: il numero di oggetti dell'ultima ricerca.
- [UO.FindDistance](IT-UO-Topic-search#uo-finddistance) — Legge o modifica il raggio di ricerca orizzontale predefinito.
- [UO.FindFullQuantity](IT-UO-Topic-search#uo-findfullquantity) — Legge il numero totale di unità nell'ultima istantanea di ricerca.
- [UO.FindItem](IT-UO-Topic-search#uo-finditem) — Legge serial del primo risultato dell'ultima ricerca regolare.
- [UO.FindList](IT-UO-Topic-search#uo-findlist) — Cerca elementi scaricati o cellulari su più type/hue. Restituisce il primo serial come stringa e memorizza l'intero risultato ordinato per FindItem, FindCount e GetFoundItems.
- [UO.FindMan](IT-UO-Topic-search-Part-2#uo-findman) — Trova uno serial per notorietà, distanza, altezza, corpo e hue. Utilizzato per preselezionare un bersaglio senza attacco automatico.
- [UO.FindMobile](IT-UO-Topic-search-Part-2#uo-findmobile) — Trova il personaggio/creatura caricato più vicino utilizzando filtri di stringhe congiunte. Escluso il giocatore stesso.
- [UO.FindNotoriety](IT-UO-Topic-search-Part-2#uo-findnotoriety) — Cerca un altro mobile uno per uno body/type e notorietà consentita.
- [UO.FindQuantity](IT-UO-Topic-search-Part-2#uo-findquantity) — Legge la quantità corrente nel primo risultato della ricerca.
- [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype) — Cerca tra oggetti e personaggi già scaricati dal client.
- [UO.FindTypeEx](IT-UO-Topic-search-Part-2#uo-findtypeex) — Cerca un grafico e un colore in un contenitore o per terra e restituisce quello trovato ID.
- [UO.FindTypesArrayEx](IT-UO-Topic-search-Part-2#uo-findtypesarrayex) — In un attraversamento cerca grafici, colori e contenitori diversi e restituisce quello trovato ID. L'elenco completo viene letto tramite GetFoundItems.
- [UO.FindVertical](IT-UO-Topic-search-Part-2#uo-findvertical) — Legge o modifica il dislivello consentito nella ricerca predefinita.
- [UO.FireResist](IT-UO-Topic-character#uo-fireresist) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.Flying](IT-UO-Topic-character#uo-flying) — Controlla se il personaggio sta attualmente volando.
- [UO.Follow](IT-UO-Topic-movement#uo-follow) — Abilita il tracciamento in background del carattere caricato/NPC o il movimento verso i punti X, Y, Z.
- [UO.FollowAccuracyZ](IT-API-UO-FollowAccuracyZ) — Legge o imposta la differenza di quota Z massima per `Follow` tramite l’ID di un personaggio o PNG.
- [UO.Followers](IT-UO-Topic-mobiles#uo-followers) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.FollowersMax](IT-UO-Topic-mobiles#uo-followersmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.FollowState](IT-API-UO-FollowState) — Legge lo stato del percorso Follow associato all’esecuzione corrente dello script. La chiamata è di sola lettura.
- [UO.FontColor](IT-UO-Topic-client-ui#uo-fontcolor) — Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.
- [UO.Forget](IT-UO-Topic-items#uo-forget) — Senza messaggio, rimuove il nome memorizzato dagli oggetti runtime.
- [UO.FoundedParamId](IT-UO-Topic-journal#uo-foundedparamid) — Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
- [UO.Frozen](IT-UO-Topic-character#uo-frozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.FunRunning](IT-UO-Topic-scripts-runtime#uo-funrunning) — Controlla se viene eseguita la richiamata C# registrata con il nome specificato. Risultato 1 abilita la pausa manuale; un'attività completata o annullata dà 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](IT-UO-Topic-client-connection#uo-gameserveripstring) — Legge l'indirizzo del server configurato dalle impostazioni globali del client.
- [UO.GetAbilityID](IT-UO-Topic-combat#uo-getabilityid) — Risolve il nome dell'abilità dell'arma o la stringa numerica nella directory del client ID.
- [UO.GetAbilityName](IT-UO-Topic-combat#uo-getabilityname) — Restituisce il nome dell'abilità di un'arma dalla sua directory ID.
- [UO.GetActiveAbility](IT-UO-Topic-combat#uo-getactiveability) — Legge il nome dell'abilità di combattimento attivata del tuo personaggio.
- [UO.GetAlive](IT-UO-Topic-character#uo-getalive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.GetAltName](IT-UO-Topic-items#uo-getaltname) — Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
- [UO.GetArmor](IT-UO-Topic-character#uo-getarmor) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetArrayLength](IT-UO-Topic-files-json-data#uo-getarraylength) — Conta le celle immediate dell'array per un'iterazione limitata e una lettura sicura dell'indice.
- [UO.GetARStatus](IT-UO-Topic-character#uo-getarstatus) — Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale.
- [UO.GetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-getautobuydelay) — ritardo degli acquisti automatici.
- [UO.GetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-getautoselldelay) — ritardo delle vendite automatiche.
- [UO.GetBuffBarInfo](IT-UO-Topic-buffs-effects#uo-getbuffbarinfo) — Restituisce un'istantanea delle icone dei buff del personaggio corrente.
- [UO.GetCharsListForShard](IT-UO-Topic-client-connection#uo-getcharslistforshard) — Restituisce i nomi dei personaggi dello shard corrente noto al client.
- [UO.GetCliloc](IT-UO-Topic-localization#uo-getcliloc) — Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.
- [UO.GetClilocByID](IT-UO-Topic-localization#uo-getclilocbyid) — Traduce il modello clicoc dai file di gioco e sostituisce i parametri passati.
- [UO.GetColdResist](IT-UO-Topic-character#uo-getcoldresist) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.GetColor](IT-UO-Topic-items#uo-getcolor) — Legge l'oggetto hue e lo formatta come una stringa esadecimale.
- [UO.GetContent](IT-UO-Topic-containers#uo-getcontent) — Legge il contenuto diretto di un contenitore o di oggetti caricati a terra.
- [UO.GetContextMenu](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) — Legge le stringhe di elementi del modello di menu contestuale corrente.
- [UO.GetDead](IT-UO-Topic-character#uo-getdead) — Controlla la morte del personaggio.
- [UO.GetDex](IT-UO-Topic-character#uo-getdex) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.GetDexterity](IT-UO-Topic-character#uo-getdexterity) — Legge l'agilità attuale (Dexterity, DEX) del personaggio.
- [UO.GetDir](IT-UO-Topic-movement#uo-getdir) — Legge la direzione del carattere dal modello client.
- [UO.GetDirection](IT-UO-Topic-movement#uo-getdirection) — Legge la direzione del carattere dal modello client.
- [UO.GetDistance](IT-UO-Topic-world-geometry#uo-getdistance) — Misura la distanza nelle celle in base alle differenze X/Y massime. Questa è una stima geometrica senza pathfinding.
- [UO.GetEasyUO](IT-UO-Topic-profiles-configuration#uo-geteasyuo) — Legge una stringa dal registro Windows dell'utente EasyUO.
- [UO.GetEnergyResist](IT-UO-Topic-character#uo-getenergyresist) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.GetEquipment](IT-UO-Topic-character-Part-2#uo-getequipment) — Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.
- [UO.GetFindedList](IT-UO-Topic-search-Part-2#uo-getfindedlist) — Crea una copia della lista ID dell'ultima ricerca normale.
- [UO.GetFireResist](IT-UO-Topic-character-Part-2#uo-getfireresist) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.GetFlags](IT-UO-Topic-items#uo-getflags) — Legge la maschera di bit Entity.Flags da un oggetto noto locale.
- [UO.GetFlying](IT-UO-Topic-character-Part-2#uo-getflying) — Controlla se il personaggio sta attualmente volando.
- [UO.GetFollowers](IT-UO-Topic-mobiles#uo-getfollowers) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetFollowersMax](IT-UO-Topic-mobiles#uo-getfollowersmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetFoundedText](IT-UO-Topic-journal#uo-getfoundedtext) — Restituisce il testo della voce di registro selezionata.
- [UO.GetFoundedTextColor](IT-UO-Topic-journal#uo-getfoundedtextcolor) — Restituisce il colore della voce di registro selezionata.
- [UO.GetFoundedTextID](IT-UO-Topic-journal#uo-getfoundedtextid) — Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
- [UO.GetFoundedTextIndex](IT-UO-Topic-journal#uo-getfoundedtextindex) — Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
- [UO.GetFoundedTextSerial](IT-UO-Topic-journal#uo-getfoundedtextserial) — Restituisce serial l'autore della registrazione a giornale selezionata.
- [UO.GetFoundedTextTimer](IT-UO-Topic-journal#uo-getfoundedtexttimer) — Restituisce il timestamp in millisecondi della voce di log selezionata.
- [UO.GetFoundItems](IT-UO-Topic-search-Part-2#uo-getfounditems) — Crea una copia della lista ID dell'ultima ricerca normale.
- [UO.GetFrozen](IT-UO-Topic-character-Part-2#uo-getfrozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetGlobal](IT-UO-Topic-profiles-configuration#uo-getglobal) — Legge per chiave un valore di testo condiviso fra script e profili.
- [UO.GetGlobalShared](IT-API-UO-GetGlobalShared) — Legge per chiave un valore di testo condiviso fra script e profili.
- [UO.GetGold](IT-UO-Topic-character-Part-2#uo-getgold) — Legge la quantità di oro dallo stato attuale del personaggio.
- [UO.GetGraphic](IT-UO-Topic-items#uo-getgraphic) — Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.
- [UO.GetGump](IT-UO-Topic-gumps#uo-getgump) — Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra.
- [UO.GetGumpButtonsDescription](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) — Restituisce le descrizioni dei normali pulsanti gump del server.
- [UO.GetGumpCount](IT-UO-Topic-gumps#uo-getgumpcount) — Versione breve GetGumpsCount: numero di gump del server attivi.
- [UO.GetGumpFullLines](IT-UO-Topic-gumps#uo-getgumpfulllines) — Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server nidificati.
- [UO.GetGumpID](IT-UO-Topic-gumps#uo-getgumpid) — Legge l'ID del tipo di finestra GumpID dall'indice Gump del server.
- [UO.GetGumpInfo](IT-UO-Topic-gumps#uo-getgumpinfo) — Restituisce un'istantanea coerente degli identificatori e degli elementi di un singolo server gump.
- [UO.GetGumpsCount](IT-UO-Topic-gumps#uo-getgumpscount) — Restituisce il numero di gump del server attivi.
- [UO.GetGumpSerial](IT-UO-Topic-gumps#uo-getgumpserial) — Legge il proprietario dell'istanza/finestra serial in base all'indice Gump del server.
- [UO.GetGumpShortLines](IT-UO-Topic-gumps#uo-getgumpshortlines) — Restituisce le descrizioni degli elementi di testo e dei pulsanti del server gump.
- [UO.GetGumpTextLines](IT-UO-Topic-gumps#uo-getgumptextlines) — Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori gump del server.
- [UO.GetHidden](IT-UO-Topic-character-Part-2#uo-gethidden) — Mette alla prova la furtività del personaggio.
- [UO.GetHP](IT-UO-Topic-character-Part-2#uo-gethp) — Legge l'integrità attuale dal modello locale.
- [UO.GetIgnoreList](IT-UO-Topic-search-Part-2#uo-getignorelist) — Mostra lo specifico ID aggiunto al filtro serial tramite Ignore.
- [UO.GetInfo](IT-UO-Topic-diagnostics-introspection#uo-getinfo) — Restituisce il nome del carattere solo per il selettore di caratteri esatto.
- [UO.GetInt](IT-UO-Topic-character-Part-2#uo-getint) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.GetIntelligence](IT-UO-Topic-character-Part-2#uo-getintelligence) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.GetJournal](IT-UO-Topic-journal#uo-getjournal) — Legge il testo di una riga all'indice corrente e seleziona quella voce per GetFoundedText/Line*.
- [UO.GetJournalColor](IT-UO-Topic-journal#uo-getjournalcolor) — Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
- [UO.GetJournalSerial](IT-UO-Topic-journal#uo-getjournalserial) — Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
- [UO.GetLandscapeTile](IT-UO-Topic-world-geometry#uo-getlandscapetile) — Legge la terra di una cella della carta corrente.
- [UO.GetLandTileAt](IT-UO-Topic-world-geometry#uo-getlandtileat) — Restituisce il record catastale esteso della cella selezionata.
- [UO.GetLandTileData](IT-UO-Topic-world-geometry#uo-getlandtiledata) — Legge il record di riferimento del terreno esteso da Tiledata.
- [UO.GetLandTilesArray](IT-UO-Topic-world-geometry#uo-getlandtilesarray) — Cerca le tessere terreno in graphic/type in un rettangolo.
- [UO.GetLandTilesArrayEx](IT-UO-Topic-world-geometry#uo-getlandtilesarrayex) — Cerca le tessere terreno in graphic/type in un rettangolo.
- [UO.GetLastMenuItems](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetLayer](IT-UO-Topic-items#uo-getlayer) — Legge il nome dello spazio di equipaggiamento occupato da un oggetto.
- [UO.GetLayerCount](IT-UO-Topic-world-geometry#uo-getlayercount) — Conta i record di geometria non terrestre in una cella.
- [UO.GetLife](IT-UO-Topic-character-Part-2#uo-getlife) — Legge l'integrità attuale dal modello locale.
- [UO.GetLocked](IT-UO-Topic-items#uo-getlocked) — Controlla la paralisi mobile.
- [UO.GetLuck](IT-UO-Topic-character-Part-2#uo-getluck) — Legge il contatore dello stato del tuo personaggio: punti fortuna.
- [UO.GetMana](IT-UO-Topic-character-Part-2#uo-getmana) — Legge il mana attuale dal modello locale.
- [UO.GetMapCell](IT-UO-Topic-world-geometry#uo-getmapcell) — Legge graphic, bandiere di altezza e terra in un quadrato della mappa.
- [UO.GetMaxHP](IT-UO-Topic-character-Part-2#uo-getmaxhp) — Legge l'integrità massima dal modello locale.
- [UO.GetMaxLife](IT-UO-Topic-character-Part-2#uo-getmaxlife) — Legge l'integrità massima dal modello locale.
- [UO.GetMaxMana](IT-UO-Topic-character-Part-2#uo-getmaxmana) — Legge il mana massimo dal modello locale.
- [UO.GetMaxStam](IT-UO-Topic-character-Part-2#uo-getmaxstam) — Legge la resistenza massima dal modello locale.
- [UO.GetMaxStamina](IT-UO-Topic-character-Part-2#uo-getmaxstamina) — Legge la resistenza massima dal modello locale.
- [UO.GetMaxWeight](IT-UO-Topic-character-Part-2#uo-getmaxweight) — Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.
- [UO.GetMenuItems](IT-UO-Topic-menus-context-menus#uo-getmenuitems) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetMenuItemsEx](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) — Legge le voci del menu del vecchio server già aperto.
- [UO.GetMobile](IT-UO-Topic-mobiles#uo-getmobile) — Raccoglie un record compatto di proprietà una per una ID.
- [UO.GetMobiles](IT-UO-Topic-mobiles#uo-getmobiles) — Ottiene un array ID di caratteri caricati corrispondenti/NPC.
- [UO.GetMultiAllParts](IT-UO-Topic-multis-houses#uo-getmultiallparts) — Legge i record di un componente di una casa.
- [UO.GetMultiPartsAtPosition](IT-UO-Topic-multis-houses#uo-getmultipartsatposition) — Legge i componenti delle case nella cella del mondo specificata.
- [UO.GetMultis](IT-UO-Topic-multis-houses#uo-getmultis) — Elenco degli oggetti caricati riconosciuti dal client come home/multi.
- [UO.GetName](IT-UO-Topic-items#uo-getname) — Legge il nome di un oggetto o di un personaggio noto al client.
- [UO.GetNextStepZ](IT-UO-Topic-world-geometry#uo-getnextstepz) — Calcola l'altezza stimata del passo successivo nella direzione specificata.
- [UO.GetNotoriety](IT-UO-Topic-mobiles#uo-getnotoriety) — Legge la reputazione del personaggio dal modello cliente.
- [UO.GetParalisa](IT-UO-Topic-character-Part-2#uo-getparalisa) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParalysed](IT-UO-Topic-character-Part-2#uo-getparalysed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParalyzed](IT-UO-Topic-character-Part-2#uo-getparalyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.GetParent](IT-UO-Topic-containers#uo-getparent) — Legge il genitore immediato dell'elemento.
- [UO.GetPathArray](IT-UO-Topic-movement#uo-getpatharray) — Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa.
- [UO.GetPathArray3D](IT-UO-Topic-movement#uo-getpatharray3d) — Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi.
- [UO.GetPauseScriptOnDisconnectStatus](IT-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Legge la regola di pausa alla disconnessione del proprietario dell'esecuzione C# corrente.
- [UO.GetPetsCurrent](IT-UO-Topic-mobiles#uo-getpetscurrent) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetPetsMax](IT-UO-Topic-mobiles#uo-getpetsmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.GetPhysicalResist](IT-UO-Topic-character-Part-2#uo-getphysicalresist) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetPing](IT-UO-Topic-client-connection#uo-getping) — Legge il ritardo di risposta del server di gioco. Senza discussione, utilizza l'ultima dimensione; con un timeout richiede una nuova risposta.
- [UO.GetPlayerStatusText](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) — Genera un breve testo con il nome e la salute dell'oggetto.
- [UO.GetPoisoned](IT-UO-Topic-character-Part-2#uo-getpoisoned) — Controlla l'avvelenamento del personaggio.
- [UO.GetPoisonResist](IT-UO-Topic-character-Part-2#uo-getpoisonresist) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.GetPrice](IT-UO-Topic-shops-vendors#uo-getprice) — Legge l'Item.Price noto al client per l'articolo serial.
- [UO.GetProfile](IT-UO-Topic-profiles-configuration#uo-getprofile) — Legge la descrizione del carattere pubblico che il server invia per la finestra Profilo.
- [UO.GetQuantity](IT-UO-Topic-items#uo-getquantity) — Legge il numero di unità in una pila di articoli.
- [UO.GetQuestArrow](IT-UO-Topic-quests-virtues#uo-getquestarrow) — Legge la posizione della freccia dell'attività del server. Consente allo script di sapere dove punta la freccia ricevuta dal server; non legge il comando Track.
- [UO.GetRace](IT-UO-Topic-character-Part-2#uo-getrace) — Legge la razza del personaggio dal modello client.
- [UO.GetResist](IT-UO-Topic-character-Part-2#uo-getresist) — Legge una delle resistenze del tuo personaggio utilizzando un selettore numerico o di stringa.
- [UO.GetResistCold](IT-UO-Topic-character-Part-2#uo-getresistcold) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.GetResistEnergy](IT-UO-Topic-character-Part-2#uo-getresistenergy) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.GetResistFire](IT-UO-Topic-character-Part-2#uo-getresistfire) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.GetResistPhysical](IT-UO-Topic-character-Part-2#uo-getresistphysical) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.GetResistPoison](IT-UO-Topic-character-Part-2#uo-getresistpoison) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.GetRun](IT-UO-Topic-movement#uo-getrun) — Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.
- [UO.GetRunMountTimer](IT-UO-Topic-movement#uo-getrunmounttimer) — Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetRunUnMountTimer](IT-UO-Topic-movement#uo-getrununmounttimer) — Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetScriptName](IT-UO-Topic-scripts-runtime#uo-getscriptname) — Legge il nome visualizzato della corsa attiva.
- [UO.GetScriptPath](IT-UO-Topic-scripts-runtime#uo-getscriptpath) — Legge il percorso del file di origine di avvio attivo.
- [UO.GetScriptsCount](IT-UO-Topic-scripts-runtime#uo-getscriptscount) — Conta le esecuzioni attive in questo client.
- [UO.GetScriptsList](IT-UO-Topic-scripts-runtime#uo-getscriptslist) — Restituisce gli indici degli script numerici correnti.
- [UO.GetScriptState](IT-UO-Topic-scripts-runtime#uo-getscriptstate) — Legge lo stato di esecuzione per indice.
- [UO.GetSerial](IT-UO-Topic-items#uo-getserial) — Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa esadecimale.
- [UO.GetSex](IT-UO-Topic-character-Part-3#uo-getsex) — Legge il sesso e il codice razziale dal modello client.
- [UO.GetShopList](IT-UO-Topic-shops-vendors#uo-getshoplist) — Legge i prodotti dell'ultima offerta attiva del venditore NPC. Ti consente di controllare il tipo, la quantità e il prezzo prima di acquistare o vendere.
- [UO.GetSkillCap](IT-UO-Topic-skills#uo-getskillcap) — Legge il limite di abilità ricevuto dal server.
- [UO.GetSkillCurrentValue](IT-UO-Topic-skills#uo-getskillcurrentvalue) — Legge il valore effettivo dell'abilità con i modificatori.
- [UO.GetSkillLockState](IT-UO-Topic-skills#uo-getskilllockstate) — Legge la modalità di cambio abilità locale.
- [UO.GetSkillValue](IT-UO-Topic-skills#uo-getskillvalue) — Legge il valore base dell'abilità senza modificatori.
- [UO.GetStam](IT-UO-Topic-character-Part-3#uo-getstam) — Legge la resistenza attuale dal modello locale.
- [UO.GetStamina](IT-UO-Topic-character-Part-3#uo-getstamina) — Legge la resistenza attuale dal modello locale.
- [UO.GetStaticArt](IT-UO-Topic-world-geometry#uo-getstaticart) — Ottiene una singola immagine grafica dai file grafici di Ultima Online installati e la restituisce in memoria nel formato BMP.
- [UO.GetStaticTileAt](IT-UO-Topic-world-geometry#uo-getstatictileat) — Restituisce un record esteso di un record sopra il suolo della cella selezionata.
- [UO.GetStaticTileData](IT-UO-Topic-world-geometry#uo-getstatictiledata) — Legge la voce di riferimento esteso statico graphic da Tiledata.
- [UO.GetStaticTiles](IT-UO-Topic-world-geometry#uo-getstatictiles) — Legge le voci sopra il suolo in una cella della mappa corrente.
- [UO.GetStaticTilesArray](IT-UO-Topic-world-geometry#uo-getstatictilesarray) — Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.
- [UO.GetStaticTilesArrayEx](IT-UO-Topic-world-geometry#uo-getstatictilesarrayex) — Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.
- [UO.GetStatLockState](IT-UO-Topic-character-Part-3#uo-getstatlockstate) — Legge la modalità di modifica delle caratteristiche locali.
- [UO.GetStatus](IT-UO-Topic-character-Part-3#uo-getstatus) — Invia una richiesta al server per lo stato del mobile specificato.
- [UO.GetStr](IT-UO-Topic-character-Part-3#uo-getstr) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.GetStrength](IT-UO-Topic-character-Part-3#uo-getstrength) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.GetSurfaceZ](IT-UO-Topic-world-geometry#uo-getsurfacez) — Legge l'altezza media della superficie del terreno in una cella.
- [UO.GetTileFlags](IT-UO-Topic-world-geometry#uo-gettileflags) — Legge la maschera di bit della proprietà graphic dalla voce Tiledata.
- [UO.GetTileHeight](IT-UO-Topic-world-geometry#uo-gettileheight) — Legge l'altezza graphic dalla voce Tiledata.
- [UO.GetTileLayer](IT-UO-Topic-world-geometry#uo-gettilelayer) — Legge il numero del livello dell'apparecchiatura dalla voce Tiledata.
- [UO.GetTileName](IT-UO-Topic-world-geometry#uo-gettilename) — Legge il nome graphic dalla voce Tiledata.
- [UO.GetTileXYM](IT-UO-Topic-world-geometry#uo-gettilexym) — Legge il graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata.
- [UO.GetTitle](IT-UO-Topic-character-Part-3#uo-gettitle) — Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
- [UO.GetTooltip](IT-UO-Topic-items#uo-gettooltip) — Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.
- [UO.GetTooltipRec](IT-UO-Topic-items#uo-gettooltiprec) — Legge le proprietà strutturate: cliloc ID e i parametri di ciascuna voce OPL.
- [UO.GetTradeContainer](IT-UO-Topic-trade#uo-gettradecontainer) — Restituisce il numerico serial di uno dei due contenitori di scambio.
- [UO.GetTradeOpponent](IT-UO-Topic-trade#uo-gettradeopponent) — Restituisce il numero serial del carattere partner.
- [UO.GetTradeOpponentName](IT-UO-Topic-trade#uo-gettradeopponentname) — Restituisce il nome del partner ricevuto insieme alla finestra di scambio.
- [UO.GetType](IT-UO-Topic-items#uo-gettype) — Legge il numerico graphic di un elemento o body di un carattere.
- [UO.GetUserCodepage](IT-UO-Topic-localization#uo-getusercodepage) — Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
- [UO.GetUserStatic](IT-UO-Topic-world-geometry#uo-getuserstatic) — Legge un record statico dell'utente salvato.
- [UO.GetUserStatics](IT-UO-Topic-world-geometry#uo-getuserstatics) — Legge lo stato.UserStatics.
- [UO.GetWalkMountTimer](IT-UO-Topic-movement#uo-getwalkmounttimer) — Mostra l'intervallo configurato di un passo della camminata a cavallo in millisecondi.
- [UO.GetWalkUnmountTimer](IT-UO-Topic-movement#uo-getwalkunmounttimer) — Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.
- [UO.GetWeaponAbilities](IT-UO-Topic-combat#uo-getweaponabilities) — Bridge legge Player.Abilities, applica il valore ((byte) e 0x7F), memorizza il positivo ID nell'ordine originale.
- [UO.GetWeight](IT-UO-Topic-character-Part-3#uo-getweight) — Legge il contatore dello stato del tuo personaggio: peso attuale in pietre.
- [UO.GetWord](IT-UO-Topic-files-json-data#uo-getword) — Ottiene una singola parola o campo dal testo. Utile per analizzare coordinate, un elenco di priorità o impostazioni di script salvate.
- [UO.GetWordCount](IT-UO-Topic-files-json-data#uo-getwordcount) — Conta i campi di testo non vuoti. Consente di verificare il numero di coordinate prima dell'analisi e di determinare i limiti di enumerazione dell'elenco.
- [UO.GetWorldCell](IT-UO-Topic-world-geometry#uo-getworldcell) — Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.
- [UO.GetWorldItems](IT-UO-Topic-search-Part-2#uo-getworlditems) — Restituisce un array ID di elementi del mondo o il contenitore selezionato.
- [UO.GetWorldNum](IT-UO-Topic-world-geometry#uo-getworldnum) — Legge il numero della carta corrente dal modello client.
- [UO.GetWorldTilesArray](IT-UO-Topic-world-geometry#uo-getworldtilesarray) — Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.
- [UO.GetX](IT-UO-Topic-world-geometry#uo-getx) — Legge il campo X dell'oggetto caricato o del carattere corrente.
- [UO.GetY](IT-UO-Topic-world-geometry#uo-gety) — Legge il campo Y dell'oggetto caricato o del carattere corrente.
- [UO.GetYellowBar](IT-UO-Topic-character-Part-3#uo-getyellowbar) — Controlla il flag giallo della barra della salute mobile.
- [UO.GetZ](IT-UO-Topic-world-geometry-Part-2#uo-getz) — Legge il campo Z dell'oggetto caricato o del carattere corrente.
- [UO.GListClear](IT-UO-Topic-profiles-configuration#uo-glistclear) — Cancella l'intero elenco temporaneo prima di una nuova serie di azioni.
- [UO.GListGet](IT-UO-Topic-profiles-configuration#uo-glistget) — Legge un valore da un elenco temporaneo in base al nome della regola o del contatore.
- [UO.GListPosName](IT-UO-Topic-profiles-configuration#uo-glistposname) — Legge il nome del record in base alla sua posizione per enumerare le regole.
- [UO.GListPosValue](IT-UO-Topic-profiles-configuration#uo-glistposvalue) — Legge il valore di una voce per posizione, ad esempio graphic, da un elenco precompilato.
- [UO.GListSet](IT-UO-Topic-profiles-configuration#uo-glistset) — Scrive un valore denominato in un elenco temporaneo: ad esempio, graphic regole di bottino o contatore di oggetti elaborati.
- [UO.GListSize](IT-UO-Topic-profiles-configuration#uo-glistsize) — Conta le voci denominate in un elenco temporaneo per verificare la presenza di vuoti o limitare la forza bruta.
- [UO.GlobalChatActiveChannel](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) — Legge ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) — Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).
- [UO.GlobalChatJoinChannel](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) — Richiede l'ingresso nel canale di chat globale.
- [UO.GlobalChatLeaveChannel](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) — Richieste di lasciare il canale di chat globale.
- [UO.GlobalChatSendMsg](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) — Invia un messaggio alla chat globale.
- [UO.Gold](IT-UO-Topic-character-Part-3#uo-gold) — Legge la quantità di oro dallo stato attuale del personaggio.
- [UO.Grab](IT-UO-Topic-items#uo-grab) — Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
- [UO.Ground](IT-UO-Topic-containers#uo-ground) — Restituisce un designatore di terreno speciale per il parametro del contenitore di ricerca o la destinazione del trasferimento.
- [UO.GumpAutoCheckBox](IT-UO-Topic-gumps#uo-gumpautocheckbox) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpAutoRadiobutton](IT-UO-Topic-gumps#uo-gumpautoradiobutton) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpAutoTextEntry](IT-UO-Topic-gumps#uo-gumpautotextentry) — Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.
- [UO.GumpExists](IT-UO-Topic-gumps#uo-gumpexists) — Verifica la presenza di un server Gump utilizzando un selettore o la coppia esatta serial/GumpID.
- [UO.GumpObject](IT-UO-Topic-gumps#uo-gumpobject) — Seleziona un server gump esistente per le chiamate successive.

<a name="uo-letter-h"></a>

## H

- [UO.Help](IT-UO-Topic-diagnostics-introspection#uo-help) — Mostra un suggerimento locale su C# Scripts IDE.
- [UO.HelpRequest](IT-UO-Topic-client-ui#uo-helprequest) — Richiede il menu di aiuto del server.
- [UO.Hex2Int](IT-UO-Topic-conversion-compatibility#uo-hex2int) — Converte un valore numerico o un testo numerico in un int.
- [UO.Hidden](IT-UO-Topic-character-Part-3#uo-hidden) — Mette alla prova la furtività del personaggio.
- [UO.Hide](IT-UO-Topic-client-ui#uo-hide) — Hide nasconde localmente un oggetto caricato senza usare Hiding.
- [UO.HighJournal](IT-UO-Topic-journal#uo-highjournal) — Restituisce l'indice di log massimo disponibile.
- [UO.HP](IT-UO-Topic-character-Part-3#uo-hp) — Legge l'integrità attuale dal modello locale.
- [UO.HTTP_Body](IT-UO-Topic-http#uo-http_body) — Legge il testo dell'ultima risposta HTTP di questo script.
- [UO.HTTP_Get](IT-UO-Topic-http#uo-http_get) — Carica i dati su HTTP/HTTPS. Adatto per leggere le impostazioni del tuo servizio o ricevere un file; non gestisce la connessione del gioco né esegue il codice scaricato.
- [UO.HTTP_Header](IT-UO-Topic-http#uo-http_header) — Legge le intestazioni dell'ultima risposta HTTP di questo script: ad esempio Content-Type, per scoprire il formato dati dichiarato.
- [UO.HTTP_Post](IT-UO-Topic-http#uo-http_post) — Invia un testo al suo servizio HTTP utilizzando il metodo POST e restituisce il testo di risposta.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](IT-UO-Topic-search-Part-2#uo-ignore) — Aggiunge o rimuove serial dalla normale lista di ricerca ignorata.
- [UO.IgnoreDistanceCheck](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Leggere senza argomenti; modificare con un argomento — esclusione del controllo locale della distanza.
- [UO.IgnoreOff](IT-UO-Topic-search-Part-2#uo-ignoreoff) — Rimuove un serial dalla normale lista da ignorare.
- [UO.IgnoreReset](IT-UO-Topic-search-Part-2#uo-ignorereset) — Cancella l'elenco normale di serial ignorati.
- [UO.IgnoreStaminaCheck](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Leggere senza argomenti; modificare con un argomento — esclusione della soglia locale di resistenza.
- [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info) — Mostra i dati di un oggetto o di una creatura caricati. Lo script riceve il rapporto come testo.
- [UO.InfoColor](IT-UO-Topic-diagnostics-introspection#uo-infocolor) — Mostra il colore di un oggetto o personaggio. Senza argomenti, la chat chiede il bersaglio e lo script usa l’ultimo.
- [UO.InfoFindList](IT-UO-Topic-search-Part-2#uo-infofindlist) — Mostra le voci dell’elenco di ricerca e il loro numero.
- [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uo-infogump) — Legge una finestra di gioco aperta per ID o indice. Senza argomenti seleziona l’ultima.
- [UO.InfoGumps](IT-UO-Topic-diagnostics-introspection#uo-infogumps) — Elenca le finestre di gioco aperte.
- [UO.InfoTile](IT-UO-Topic-diagnostics-introspection#uo-infotile) — Mostra i dati di una casella. Senza argomenti, lo script legge la casella sotto il personaggio.
- [UO.Inj2EUO](IT-UO-Topic-conversion-compatibility#uo-inj2euo) — Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
- [UO.InJournal](IT-UO-Topic-journal#uo-injournal) — Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
- [UO.InJournalBetweenTimes](IT-UO-Topic-journal#uo-injournalbetweentimes) — Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.
- [UO.InParty](IT-UO-Topic-party#uo-inparty) — Verifica la presenza di un gruppo corrente in base allo stato Party del client.
- [UO.Int](IT-UO-Topic-character-Part-3#uo-int) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.Int2Hex](IT-UO-Topic-conversion-compatibility#uo-int2hex) — Formatta int come una stringa esadecimale serial.
- [UO.Intelligence](IT-UO-Topic-character-Part-3#uo-intelligence) — Legge l'intelligenza attuale (Intelligence, INT) del personaggio.
- [UO.InviteToParty](IT-UO-Topic-party#uo-invitetoparty) — Richiede un invito per un personaggio a unirsi al gruppo.
- [UO.IsActiveSpellAbility](IT-UO-Topic-magic#uo-isactivespellability) — Controlla se il server ha segnalato lo stato attivo dell'abilità/incantesimo selezionato.
- [UO.IsAlive](IT-UO-Topic-character-Part-3#uo-isalive) — Verifica la presenza di un oggetto senza segno di morte.
- [UO.IsContainer](IT-UO-Topic-containers#uo-iscontainer) — Controlla il flag Contenitore nei Tiledata del tipo grafico dell'oggetto caricato.
- [UO.IsDead](IT-UO-Topic-character-Part-3#uo-isdead) — Controlla la morte del personaggio.
- [UO.IsFemale](IT-UO-Topic-character-Part-3#uo-isfemale) — Controlla il segno del genere femminile mobile.
- [UO.IsFlying](IT-UO-Topic-character-Part-3#uo-isflying) — Controlla se il personaggio sta attualmente volando.
- [UO.IsFrozen](IT-UO-Topic-character-Part-3#uo-isfrozen) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsGump](IT-UO-Topic-gumps#uo-isgump) — Controlla se c'è almeno un server gump attivo.
- [UO.IsGumpCanBeClosed](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) — Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.
- [UO.IsHidden](IT-UO-Topic-character-Part-3#uo-ishidden) — Mette alla prova la furtività del personaggio.
- [UO.IsHouse](IT-UO-Topic-multis-houses#uo-ishouse) — Controlla il multi flag per un oggetto caricato: una casa, una nave o un'altra struttura multi-tile.
- [UO.IsMineTile](IT-UO-Topic-world-geometry-Part-2#uo-isminetile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsMovable](IT-UO-Topic-items#uo-ismovable) — Controlla i segni locali di portabilità di un oggetto noto utilizzando le regole di selezione Classic UO.
- [UO.IsMoving](IT-UO-Topic-movement#uo-ismoving) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.IsNPC](IT-UO-Topic-mobiles#uo-isnpc-explicit) — Controlla se l’ID indica una creatura o un giocatore caricato.
- [UO.IsNpc](IT-UO-Topic-mobiles#uo-isnpc) — Controlla se una creatura o un giocatore è caricato. Senza argomenti controlla il proprio personaggio.
- [UO.IsObjectExists](IT-UO-Topic-items#uo-isobjectexists) — Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
- [UO.IsOnline](IT-UO-Topic-client-connection#uo-isonline) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.IsParalysed](IT-UO-Topic-character-Part-3#uo-isparalysed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsParalyzed](IT-UO-Topic-character-Part-3#uo-isparalyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.IsPoisoned](IT-UO-Topic-character-Part-3#uo-ispoisoned) — Controlla l'avvelenamento del personaggio.
- [UO.IsRunning](IT-UO-Topic-movement#uo-isrunning) — Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.
- [UO.IsTrade](IT-UO-Topic-trade#uo-istrade) — Verifica la presenza di una finestra di scambio sicura aperta.
- [UO.IsTreeTile](IT-UO-Topic-world-geometry-Part-2#uo-istreetile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsWaitTargetActive](IT-UO-Topic-targeting#uo-iswaittargetactive) — Controlla se le risposte preparate rimangono nella coda di destinazione.
- [UO.IsWarMode](IT-UO-Topic-combat#uo-iswarmode) — Controlla la posizione di combattimento mobile.
- [UO.IsWaterTile](IT-UO-Topic-world-geometry-Part-2#uo-iswatertile) — Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
- [UO.IsWorldCellPassable](IT-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Controlla una transizione verso una cella del mondo adiacente e restituisce la bandiera passabile insieme all'altezza.
- [UO.IsYellowHits](IT-UO-Topic-character-Part-3#uo-isyellowhits) — Controlla il flag giallo della barra della salute mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](IT-UO-Topic-journal#uo-journal) — Legge il testo di una riga all'indice corrente e seleziona quella voce per GetFoundedText/Line*.
- [UO.JournalColor](IT-UO-Topic-journal#uo-journalcolor) — Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
- [UO.JournalSerial](IT-UO-Topic-journal#uo-journalserial) — Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
- [UO.JournalTimer](IT-UO-Topic-journal#uo-journaltimer) — Legge il campo timestamp di una riga all'indice corrente senza modificare la voce selezionata.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.KeyPress](IT-UO-Topic-mouse-keyboard#uo-keypress) — Sintetizza una o più pressioni di tasti virtuali.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](IT-UO-Topic-combat#uo-lastattack) — Legge serial dell'ultimo bersaglio dell'attacco.
- [UO.LastContainer](IT-UO-Topic-containers#uo-lastcontainer) — Legge serial dell'ultimo contenitore.
- [UO.LastGump](IT-UO-Topic-gumps#uo-lastgump) — Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o l'ultimo elemento dell'elenco corrente.
- [UO.LastJournalMessage](IT-UO-Topic-journal#uo-lastjournalmessage) — Legge il testo della voce di registro locale più recente.
- [UO.LastMessage](IT-UO-Topic-journal#uo-lastmessage) — Legge il testo della voce di registro locale più recente.
- [UO.LastObject](IT-UO-Topic-items#uo-lastobject) — Legge serial dell'ultimo oggetto utilizzato.
- [UO.LastStatus](IT-UO-Topic-character-Part-3#uo-laststatus) — Restituisce serial dell'ultimo oggetto per il quale il client ha accettato lo stato.
- [UO.LastStatusX](IT-UO-Topic-character-Part-3#uo-laststatusx) — Restituisce la coordinata X memorizzata dell'ultimo oggetto di stato accettato.
- [UO.LastStatusY](IT-UO-Topic-character-Part-3#uo-laststatusy) — Restituisce la coordinata Y memorizzata dell'ultimo oggetto di stato accettato.
- [UO.LastStepQUsedDoor](IT-UO-Topic-movement#uo-laststepquseddoor) — Legge o modifica manualmente il flag di tentativo di apertura della porta dell'ultimo comando StepQ.
- [UO.LastTarget](IT-UO-Topic-targeting#uo-lasttarget) — Legge serial dell'ultimo oggetto target salvato.
- [UO.LastTargetX](IT-UO-Topic-targeting#uo-lasttargetx) — Legge la coordinata X salvata quando è stato selezionato l'ultimo target.
- [UO.LastTargetY](IT-UO-Topic-targeting#uo-lasttargety) — Legge la coordinata Y salvata quando è stato selezionato l'ultimo target.
- [UO.LastTile](IT-UO-Topic-targeting#uo-lasttile) — Legge l'ultima destinazione riquadro salvata.
- [UO.Launch](IT-UO-Topic-scripts-runtime#uo-launch) — Avvia un programma esterno o apre un documento tramite Windows.
- [UO.LClick](IT-UO-Topic-mouse-keyboard#uo-lclick) — Sintetizza un singolo clic del mouse: pulsante sinistro.
- [UO.LDblClick](IT-UO-Topic-mouse-keyboard#uo-ldblclick) — Sintetizza un doppio clic del mouse: pulsante sinistro.
- [UO.Life](IT-UO-Topic-character-Part-3#uo-life) — Legge l'integrità attuale dal modello locale.
- [UO.Light](IT-UO-Topic-sound-visual-environment#uo-light) — Imposta localmente l'illuminazione generale del client.
- [UO.LimitMove](IT-API-UO-LimitMove) — UO.LimitMove() restituisce la distanza massima dalla destinazione in caselle.
- [UO.LineCount](IT-UO-Topic-journal#uo-linecount) — Legge il numero di righe corrispondenti dall'ultima ricerca.
- [UO.LineID](IT-UO-Topic-journal#uo-lineid) — Restituisce il numero serial dell'autore della registrazione a giornale selezionata.
- [UO.LineIndex](IT-UO-Topic-journal#uo-lineindex) — Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
- [UO.LineMsgType](IT-UO-Topic-journal#uo-linemsgtype) — Restituisce il tipo di messaggio di rete della voce di registro selezionata.
- [UO.LineName](IT-UO-Topic-journal#uo-linename) — Restituisce il nome dell'autore della voce di diario selezionata.
- [UO.LineTextColor](IT-UO-Topic-journal#uo-linetextcolor) — Restituisce il colore numerico della voce di registro selezionata.
- [UO.LineTextFont](IT-UO-Topic-journal#uo-linetextfont) — Restituisce il carattere della voce di registro selezionata.
- [UO.LineTime](IT-UO-Topic-journal#uo-linetime) — Restituisce il timestamp del calendario della voce di registro selezionata.
- [UO.LineType](IT-UO-Topic-journal#uo-linetype) — Restituisce la categoria di testo della voce di registro selezionata.
- [UO.LoadHotkeys](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) — Carica macro e tasti di scelta rapida salvati.
- [UO.LOSOptions](IT-UO-Topic-world-geometry-Part-2#uo-losoptions) — Legge o salva la maschera dei parametri locali LOS runtime.
- [UO.LowJournal](IT-UO-Topic-journal#uo-lowjournal) — Restituisce l'indice di log minimo disponibile.
- [UO.Luck](IT-UO-Topic-character-Part-3#uo-luck) — Legge il contatore dello stato del tuo personaggio: punti fortuna.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](IT-UO-Topic-items#uo-makefakeitem) — Crea o modifica solo un elemento client locale.
- [UO.Mana](IT-UO-Topic-character-Part-3#uo-mana) — Legge il mana attuale dal modello locale.
- [UO.MassMove](IT-UO-Topic-items#uo-massmove) — Abilita un trasferimento di massa una tantum di elementi del tipo selezionato.
- [UO.MassPriceMove](IT-UO-Topic-shops-vendors#uo-masspricemove) — Abilita il trasferimento di massa di articoli di un TYPE con prezzi automatici nell'inventario del tuo fornitore.
- [UO.MaxHP](IT-UO-Topic-character-Part-3#uo-maxhp) — Legge l'integrità massima dal modello locale.
- [UO.MaxLife](IT-UO-Topic-character-Part-3#uo-maxlife) — Legge l'integrità massima dal modello locale.
- [UO.MaxMana](IT-UO-Topic-character-Part-3#uo-maxmana) — Legge il mana massimo dal modello locale.
- [UO.MaxStam](IT-UO-Topic-character-Part-3#uo-maxstam) — Legge la resistenza massima dal modello locale.
- [UO.MaxStamina](IT-UO-Topic-character-Part-4#uo-maxstamina) — Legge la resistenza massima dal modello locale.
- [UO.MaxWeight](IT-UO-Topic-character-Part-4#uo-maxweight) — Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.
- [UO.MenuHookPresent](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.
- [UO.MenuPresent](IT-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent chiama direttamente WaitingMenu.
- [UO.Messenger](IT-UO-Topic-http#uo-messenger) — Crea un oggetto per le notifiche di testo e la ricezione di messaggi Telegram, Discord o Viber.
- [UO.MFGI](IT-UO-Topic-search-Part-2#uo-mfgi) — Stampa l'elenco corrente dei risultati della ricerca.
- [UO.MobileCanBeRenamed](IT-UO-Topic-mobiles#uo-mobilecanberenamed) — Controlla il segno noto del client della capacità di rinominare mobile.
- [UO.Morph](IT-UO-Topic-client-ui#uo-morph) — Cambia localmente il graphic del personaggio corrente.
- [UO.Mount](IT-UO-Topic-character-Part-4#uo-mount) — Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo.
- [UO.Move](IT-UO-Topic-movement#uo-move) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.moveBetweenTwoCorners](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Risoluzione diagonale con due quadrati laterali bloccati.
- [UO.MoveBoat](IT-UO-Topic-boats#uo-moveboat) — Richiede la direzione e la velocità della barca.
- [UO.moveCheckStamina](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) — resistenza minima di movimento di questa esecuzione.
- [UO.moveExitOnDisconnect](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Arresta/rifiuta il movimento quando la connessione viene interrotta.
- [UO.moveHeuristicMult](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) — Moltiplicatore euristico di Pathfinder come percentuale.
- [UO.moveHiddenObstacleRadius](IT-API-UO-moveHiddenObstacleRadius) — Legge o imposta il raggio di aggiramento degli ostacoli invisibili per l’esecuzione corrente. Il valore iniziale è 10 caselle.
- [UO.MoveItem](IT-UO-Topic-items-Part-2#uo-moveitem) — Trasporta un oggetto/pila specifico tramite serial: catturato e lasciato cadere in un contenitore o a terra.
- [UO.MoveItems](IT-UO-Topic-items-Part-2#uo-moveitems) — Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra.
- [UO.MoveOff](IT-UO-Topic-movement#uo-moveoff) — Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- [UO.MoveOn](IT-UO-Topic-movement#uo-moveon) — Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- [UO.moveOpenDoor](IT-UO-Topic-movement-Part-2#uo-moveopendoor) — Tentativi di aprire le porte nella direzione di marcia.
- [UO.MoverStop](IT-UO-Topic-movement#uo-moverstop) — Interrompe il percorso automatico di Pathfinder.
- [UO.moveThroughCorner](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) — Risoluzione della diagonale tra le celle con una cella laterale bloccata.
- [UO.moveThroughNPC](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) — Consentire tentativi di passaggio attraverso i personaggi.
- [UO.moveTurnCost](IT-UO-Topic-movement-Part-2#uo-moveturncost) — Costo aggiuntivo per cambiare direzione quando si trova un percorso.
- [UO.MoveXY](IT-UO-Topic-movement#uo-movexy) — Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato. Dopo i cinque argomenti obbligatori si possono passare fino a otto argomenti facoltativi nell’ordine indicato.
- [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz) — Sposta il personaggio in un punto del mondo con tolleranze orizzontali e verticali separate.
- [UO.Moving](IT-UO-Topic-movement#uo-moving) — Legge lo spostamento attuale del personaggio sulla mappa del client.
- [UO.Msg](IT-UO-Topic-speech-chat#uo-msg) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-letter-n"></a>

## N

- [UO.Name](IT-UO-Topic-items-Part-2#uo-name) — Legge il nome del personaggio.
- [UO.Notoriety](IT-UO-Topic-mobiles#uo-notoriety) — Legge la reputazione del personaggio dal modello cliente.
- [UO.NumGumpButton](IT-UO-Topic-gumps#uo-numgumpbutton) — Attiva un pulsante gump del server esistente in base all'indice rigoroso della finestra e all'esatto ButtonID.
- [UO.NumGumpCheckBox](IT-UO-Topic-gumps#uo-numgumpcheckbox) — Imposta lo stato del flag nel server gump per indice.
- [UO.NumGumpRadiobutton](IT-UO-Topic-gumps#uo-numgumpradiobutton) — Imposta lo stato di un pulsante di opzione in un server gump per indice.
- [UO.NumGumpTextEntry](IT-UO-Topic-gumps#uo-numgumptextentry) — Imposta il testo del campo di input nel server gump per indice.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](IT-UO-Topic-character-Part-4#uo-objatlayer) — Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.
- [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-4#uo-objatlayerex) — Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.
- [UO.ObstacleLookAhead](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Leggere senza argomenti; modificare con un argomento — controllo anticipato del percorso.
- [UO.ObstacleScanDistance](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) — Leggere senza argomenti; modificare con un argomento — budget laterale di aggiramento.
- [UO.Online](IT-UO-Topic-client-connection#uo-online) — Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.
- [UO.OpenContainer](IT-UO-Topic-containers#uo-opencontainer) — Richieste di apertura di un contenitore.
- [UO.OpenDoor](IT-UO-Topic-movement-Part-2#uo-opendoor) — Richiede che la porta venga aperta per il personaggio.
- [UO.OpenIDE](IT-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama BadNewbieScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](IT-UO-Topic-character-Part-4#uo-paralyzed) — Controlla il flag di paralisi del personaggio noto al client.
- [UO.PartyAcceptInvite](IT-UO-Topic-party#uo-partyacceptinvite) — Accetta l'invito salvato al gruppo.
- [UO.PartyCanLootMe](IT-UO-Topic-party#uo-partycanlootme) — Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
- [UO.PartyDeclineInvite](IT-UO-Topic-party#uo-partydeclineinvite) — Rifiuta un invito di gruppo salvato.
- [UO.PartyLeave](IT-UO-Topic-party#uo-partyleave) — Richiede al personaggio corrente di lasciare il gruppo.
- [UO.PartyMembersList](IT-UO-Topic-party#uo-partymemberslist) — Bridge filtra le voci Party.Members non vuote e le memorizza serial nell'ordine dell'elenco.
- [UO.PartyPrivateMessageTo](IT-UO-Topic-party#uo-partyprivatemessageto) — Invia un messaggio privato a un membro del gruppo.
- [UO.PartySay](IT-UO-Topic-party#uo-partysay) — Invia un messaggio all'intero gruppo.
- [UO.PauseResumeScript](IT-UO-Topic-scripts-runtime#uo-pauseresumescript) — Attiva/disattiva la pausa manuale di una corsa attiva. Utilizzare per interrompere temporaneamente l'estrazione o un'altra procedura senza perdere i progressi attuali.
- [UO.PauseScriptsOnDisconnect](IT-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Leggere senza argomenti; modificare con un argomento — pausa dopo la perdita di connessione.
- [UO.PetsCurrent](IT-UO-Topic-mobiles#uo-petscurrent) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.PetsMax](IT-UO-Topic-mobiles#uo-petsmax) — Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata.
- [UO.PhysicalResist](IT-UO-Topic-character-Part-4#uo-physicalresist) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.Picking](IT-UO-Topic-items-Part-2#uo-picking) — Controlla se il cursore del client è occupato da un oggetto prelevato.
- [UO.PlayWav](IT-UO-Topic-sound-visual-environment#uo-playwav) — Riproduce un file audio locale.
- [UO.Poison](IT-UO-Topic-character-Part-4#uo-poison) — Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.
- [UO.Poisoned](IT-UO-Topic-character-Part-4#uo-poisoned) — Controlla l'avvelenamento del personaggio.
- [UO.PoisonResist](IT-UO-Topic-character-Part-4#uo-poisonresist) — Legge il campo di resistenza del personaggio attuale: veleno.
- [UO.PredictedDirection](IT-UO-Topic-movement-Part-2#uo-predicteddirection) — Legge il lato della direzione prevista dopo i passi già in coda del personaggio.
- [UO.PredictedX](IT-UO-Topic-movement-Part-2#uo-predictedx) — Legge la coordinata X prevista dopo i passi già in coda del personaggio.
- [UO.PredictedY](IT-UO-Topic-movement-Part-2#uo-predictedy) — Legge la coordinata Y prevista dopo i passi già in coda del personaggio.
- [UO.PredictedZ](IT-UO-Topic-movement-Part-2#uo-predictedz) — Legge l'altezza Z prevista dopo i passi già in coda del personaggio.
- [UO.Press](IT-UO-Topic-mouse-keyboard#uo-press) — Sintetizza una o più pressioni di tasti virtuali.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.PrivateGetTile](IT-UO-Topic-world-geometry-Part-2#uo-privategettile) — Cerca il primo graphic nell'intervallo specificato nella cella locale.
- [UO.ProfileName](IT-UO-Topic-profiles-configuration#uo-profilename) — Legge il nome del profilo corrente.
- [UO.ProfileShardName](IT-UO-Topic-profiles-configuration#uo-profileshardname) — Legge il nome del frammento.
- [UO.ProxyIP](IT-UO-Topic-proxy#uo-proxyip) — Legge l'indirizzo proxy del profilo corrente per verificare il percorso selezionato prima di connettersi.
- [UO.ProxyPort](IT-UO-Topic-proxy#uo-proxyport) — Legge la porta proxy del profilo corrente per verificare la coppia indirizzo/porta.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](IT-UO-Topic-quests-virtues#uo-questrequest) — Richiede il menu delle attività del server.

<a name="uo-letter-r"></a>

## R

- [UO.Race](IT-UO-Topic-character-Part-4#uo-race) — Legge la razza del personaggio dal modello client.
- [UO.Random](IT-UO-Topic-files-json-data#uo-random) — Restituisce un numero intero casuale. Il nuovo modulo UO.Random(min, max) seleziona il numero DAL min AL max compreso.
- [UO.RClick](IT-UO-Topic-mouse-keyboard#uo-rclick) — Sintetizza un singolo clic del mouse: pulsante destro.
- [UO.RDblClick](IT-UO-Topic-mouse-keyboard#uo-rdblclick) — Sintetizza un doppio clic del mouse: pulsante destro.
- [UO.ReadStaticsXY](IT-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Legge i record statici flat della carta corrente nella cella.
- [UO.ReceiveObjectName](IT-UO-Topic-items-Part-2#uo-receiveobjectname) — Richiede il nome di un oggetto con una richiesta con un solo clic.
- [UO.RemoveEarrings](IT-UO-Topic-character-Part-4#uo-removeearrings) — Richiede la rimozione di un elemento dal livello Ear.
- [UO.RemoveFigure](IT-UO-Topic-client-ui#uo-removefigure) — Elimina una figura sulla mappa locale tramite il suo ID.
- [UO.RemoveFromParty](IT-UO-Topic-party#uo-removefromparty) — Richiede la rimozione di un membro del gruppo entro serial.
- [UO.RemoveHat](IT-UO-Topic-character-Part-4#uo-removehat) — Richiede la rimozione di un elemento dal livello Hat.
- [UO.RemoveNeckless](IT-UO-Topic-character-Part-4#uo-removeneckless) — Richiede la rimozione di un elemento dal livello Collo.
- [UO.RemoveRing](IT-UO-Topic-character-Part-4#uo-removering) — Richiede la rimozione di un elemento dal livello Anello.
- [UO.RemoveUserStatic](IT-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Elimina il record statico dell'utente su ID.
- [UO.Rename](IT-UO-Topic-mobiles#uo-rename) — Richiede la modifica del nome del personaggio/animale domestico.
- [UO.RenameMobile](IT-UO-Topic-mobiles#uo-renamemobile) — Richiede la modifica del nome del personaggio/animale domestico.
- [UO.ReqProfile](IT-UO-Topic-profiles-configuration#uo-reqprofile) — Stampa il testo del profilo conosciuto del personaggio.
- [UO.RequestContextMenu](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) — Richiede il menu contestuale dell'oggetto.
- [UO.RequestStats](IT-UO-Topic-character-Part-4#uo-requeststats) — Richiede lo stato del personaggio tramite serial.
- [UO.ReqVirtuesGump](IT-UO-Topic-quests-virtues#uo-reqvirtuesgump) — Richiede la finestra delle virtù di un personaggio.
- [UO.Resend](IT-UO-Topic-client-connection#uo-resend) — Invia una richiesta per risincronizzare il mondo.
- [UO.ResetProfile](IT-UO-Topic-profiles-configuration#uo-resetprofile) — Ripristina il profilo attivo ai valori predefiniti.
- [UO.ResistCold](IT-UO-Topic-character-Part-4#uo-resistcold) — Legge il campo di resistenza del personaggio attuale: freddo.
- [UO.ResistEnergy](IT-UO-Topic-character-Part-4#uo-resistenergy) — Legge il campo di resistenza del personaggio attuale: energia.
- [UO.ResistFire](IT-UO-Topic-character-Part-4#uo-resistfire) — Legge il campo di resistenza del personaggio attuale: fuoco.
- [UO.ResistPhysical](IT-UO-Topic-character-Part-4#uo-resistphysical) — Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.
- [UO.ResistPoison](IT-UO-Topic-character-Part-4#uo-resistpoison) — Legge il campo di resistenza del personaggio attuale: veleno.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](IT-UO-Topic-speech-chat#uo-salute) — Richiede un'animazione di saluto.
- [UO.SaveConfig](IT-UO-Topic-profiles-configuration#uo-saveconfig) — Salva il profilo ClassicUO corrente.
- [UO.SaveHotkeys](IT-UO-Topic-profiles-configuration#uo-savehotkeys) — Salva macro e tasti di scelta rapida.
- [UO.Say](IT-UO-Topic-speech-chat#uo-say) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.SayU](IT-UO-Topic-speech-chat#uo-sayu) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.ScanInt](IT-UO-Topic-conversion-compatibility#uo-scanint) — Trova il primo numero con segno double/hex nella stringa, a partire dalla posizione.
- [UO.SelectGump](IT-UO-Topic-gumps#uo-selectgump) — Seleziona un server gump esistente per le chiamate successive.
- [UO.SelectIgnoreList](IT-UO-Topic-search-Part-2#uo-selectignorelist) — Attiva/disattiva il filtro di ricerca denominato attivo.
- [UO.Self](IT-UO-Topic-character-Part-4#uo-self) — Restituisce ID del carattere corrente.
- [UO.Sell](IT-UO-Topic-shops-vendors#uo-sell) — Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione.
- [UO.SendGumpSelect](IT-UO-Topic-gumps#uo-sendgumpselect) — Invia il ButtonID per il server gump selezionato.
- [UO.SendShopReply](IT-UO-Topic-shops-vendors#uo-sendshopreply) — Invia la selezione del prodotto all'ultima offerta attiva del venditore NPC. La direzione della transazione è determinata dall'offerta: acquistare da NPC o vendergli.
- [UO.ServerPrint](IT-UO-Topic-client-ui#uo-serverprint) — Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.
- [UO.Set](IT-UO-Topic-profiles-configuration#uo-set) — Modifica una delle tre impostazioni legacy.
- [UO.SetARExtParams](IT-UO-Topic-character-Part-4#uo-setarextparams) — Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.
- [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) — Ricorda l'arma e lo scudo attuali in un set con nome.
- [UO.SetARStatus](IT-UO-Topic-character-Part-4#uo-setarstatus) — Abilita o disabilita la riconnessione automatica.
- [UO.SetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-setautobuydelay) — ritardo degli acquisti automatici.
- [UO.SetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-setautoselldelay) — ritardo delle vendite automatiche.
- [UO.SetBadLocation](IT-UO-Topic-search-Part-2#uo-setbadlocation) — Aggiunge X/Y all'elenco delle celle proibite per i seguenti percorsi MoveXY, MoveXYZ e richiede GetPathArray/GetPathArray3D.
- [UO.SetBadObject](IT-UO-Topic-search-Part-2#uo-setbadobject) — Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.
- [UO.SetCatchBag](IT-UO-Topic-containers#uo-setcatchbag) — Sceglie il contenitore di destinazione degli oggetti spostati da `Grab`.
- [UO.SetClassMask](IT-UO-Topic-combat#uo-setclassmask) — Crea o sostituisce una classe di equipaggiamento personalizzata per classMask in UO.AttackNearest. Scegli un nome e cose graphic/type; i titoli di lavoro incorporati non sono richiesti.
- [UO.SetContextMenuHook](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Registra una selezione una tantum di una voce del menu contestuale.
- [UO.SetDefault](IT-UO-Topic-profiles-configuration#uo-setdefault) — Salva l'alias denominato serial nello stato di runtime.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) — Ricorda gli indumenti e le armature attualmente indossati per il successivo restauro.
- [UO.SetDressSpeed](IT-UO-Topic-character-Part-4#uo-setdressspeed) — Imposta una pausa tra le richieste di cambio d'abito.
- [UO.SetEasyUO](IT-UO-Topic-profiles-configuration#uo-seteasyuo) — Scrive un valore stringa nel registro di Windows EasyUO.
- [UO.SetEvent](IT-UO-Topic-scripts-runtime#uo-setevent) — Abilita o disabilita il monitoraggio dei cambiamenti nello stato del personaggio e ti consente di selezionare una reazione una tantum o ripetuta.
- [UO.SetEventProc](IT-UO-Topic-scripts-runtime#uo-seteventproc) — Designa una procedura che il client eseguirà quando uno stato osservato cambia: ad esempio, quando si perde la salute, il mana cambia o appare un nuovo mobile.
- [UO.SetGlobal](IT-UO-Topic-profiles-configuration#uo-setglobal) — Salva un valore di testo per chiave nello spazio condiviso fra script e profili.
- [UO.SetGlobalShared](IT-API-UO-SetGlobalShared) — Salva un valore di testo per chiave nello spazio condiviso fra script e profili.
- [UO.SetGump](IT-UO-Topic-gumps#uo-setgump) — Modifica il campo di un server gump esistente.
- [UO.SetJournalLine](IT-UO-Topic-journal#uo-setjournalline) — Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.
- [UO.SetMulPath](IT-UO-Topic-profiles-configuration#uo-setmulpath) — Salva la stringa del percorso mulPath in fase di esecuzione.
- [UO.SetPauseScriptOnDisconnectStatus](IT-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Modifica la regola di pausa alla disconnessione del proprietario dell'esecuzione C# corrente.
- [UO.SetRec](IT-UO-Topic-record-playback#uo-setrec) — Prepara la registrazione del prossimo comando legacy UO.
- [UO.SetReceivingContainer](IT-UO-Topic-containers#uo-setreceivingcontainer) — Imposta il contenitore di ricezione per il futuro Grab.
- [UO.SetRunMountTimer](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) — Imposta l'intervallo di passi per correre a cavallo.
- [UO.SetRunUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) — Imposta l'intervallo del passo di camminata.
- [UO.SetScriptName](IT-UO-Topic-scripts-runtime#uo-setscriptname) — Modifica il nome visualizzato di una corsa attiva. Aiuta a distinguere tra le attività in esecuzione nell'elenco e tramite GetScriptName.
- [UO.SetSeason](IT-UO-Topic-sound-visual-environment#uo-setseason) — Cambia localmente la stagione visualizzata.
- [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz) — Cambia il flag locale showZ runtime.
- [UO.SetSilentMode](IT-UO-Topic-client-ui#uo-setsilentmode) — Cambia il flag locale SilentMode runtime.
- [UO.SetSkillLockState](IT-UO-Topic-skills#uo-setskilllockstate) — Richiede una modifica alla modalità abilità.
- [UO.SetStatLockState](IT-UO-Topic-character-Part-4#uo-setstatlockstate) — Richiede una modifica alla modalità caratteristica.
- [UO.SetStatState](IT-UO-Topic-character-Part-4#uo-setstatstate) — Richiede una modifica alla modalità caratteristica.
- [UO.SetWalkMountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Imposta l'intervallo dei passi per camminare a cavallo.
- [UO.SetWalkUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Imposta l'intervallo del passo di camminata.
- [UO.SetWarMode](IT-UO-Topic-combat#uo-setwarmode) — Richiede la modalità di combattimento o pacifica del personaggio.
- [UO.Sex](IT-UO-Topic-character-Part-4#uo-sex) — Legge il sesso e il codice razziale dal modello client.
- [UO.ShardName](IT-UO-Topic-client-connection#uo-shardname) — Legge il nome del frammento.
- [UO.ShardPath](IT-UO-Topic-client-connection#uo-shardpath) — Legge il percorso del profilo corrente.
- [UO.Shop](IT-UO-Topic-shops-vendors#uo-shop) — Stampa un elenco locale delle linee commerciali.
- [UO.ShowJournal](IT-UO-Topic-client-ui#uo-showjournal) — Apre una finestra di registro del client locale.
- [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) — Rifiuta sempre un tentativo di arresto di Windows da uno script.
- [UO.SingleProcedureExecution](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Leggere senza argomenti; modificare con un argomento — ammissione di una sola procedura.
- [UO.SingleProcedurePerFile](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Leggere senza argomenti; modificare con un argomento — esecuzione sequenziale delle procedure di un file.
- [UO.SkillLockState](IT-UO-Topic-skills#uo-skilllockstate) — Richiede una modifica alla modalità abilità.
- [UO.SkillVal](IT-UO-Topic-skills#uo-skillval) — Legge il valore ereditato di un'abilità o la sua modalità/crescita.
- [UO.Snap](IT-UO-Topic-client-ui#uo-snap) — Salva un'istantanea della finestra grafica del client.
- [UO.Snoop](IT-UO-Topic-skills#uo-snoop) — Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
- [UO.Sound](IT-UO-Topic-sound-visual-environment#uo-sound) — Riproduce l'audio su ID dalle risorse client.
- [UO.Specmove](IT-UO-Topic-combat#uo-specmove) — Invia una richiesta di passaggio direttamente al bridge.
- [UO.Stam](IT-UO-Topic-character-Part-4#uo-stam) — Legge la resistenza attuale dal modello locale.
- [UO.Stamina](IT-UO-Topic-character-Part-4#uo-stamina) — Legge la resistenza attuale dal modello locale.
- [UO.StartScript](IT-UO-Topic-scripts-runtime#uo-startscript) — Avvia uno script C# dal suo percorso e restituisce il numero di esecuzioni attive o un codice di errore.
- [UO.StealthCnt](IT-UO-Topic-skills#uo-stealthcnt) — Legge il contatore dello spostamento furtivo locale del personaggio.
- [UO.Step](IT-UO-Topic-movement-Part-2#uo-step) — Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.
- [UO.StepQ](IT-UO-Topic-movement-Part-2#uo-stepq) — Richiede un passaggio nella coda; il modulo aggiuntivo potrà attendere che la coda si liberi e venga confermato.
- [UO.StopAllScripts](IT-UO-Topic-scripts-runtime#uo-stopallscripts) — Funziona solo con le esecuzioni della sessione corrente. Una scheda aperta senza esecuzione non è un avvio attivo. L'arresto non elimina il file originale né interrompe la connessione al server.
- [UO.StopBoat](IT-UO-Topic-boats#uo-stopboat) — Richiede alla barca di fermarsi.
- [UO.StopScript](IT-UO-Topic-scripts-runtime#uo-stopscript) — Richiede l'annullamento di un lancio attivo, incluso uno in pausa. Utilizzare quando è necessario completare questa esecuzione anziché continuare in seguito.
- [UO.Str](IT-UO-Topic-character-Part-4#uo-str) — Legge la forza attuale (Strength) del personaggio.
- [UO.Strength](IT-UO-Topic-character-Part-4#uo-strength) — Legge la potenza attuale (Strength, Str) del carattere.
- [UO.SubExists](IT-UO-Topic-scripts-runtime#uo-subexists) — Controlla se il delegato C# con il nome specificato è registrato con l'esecuzione corrente.

<a name="uo-letter-t"></a>

## T

- [UO.Target](IT-UO-Topic-targeting#uo-target) — Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.
- [UO.TargetByResource](IT-UO-Topic-targeting#uo-targetbyresource) — Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
- [UO.TargetID](IT-UO-Topic-targeting#uo-targetid) — Legge l'ID del cursore di destinazione corrente.
- [UO.Targeting](IT-UO-Topic-targeting#uo-targeting) — Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
- [UO.TargetPresent](IT-UO-Topic-targeting#uo-targetpresent) — Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
- [UO.TargetToObject](IT-UO-Topic-targeting#uo-targettoobject) — Risponde immediatamente a un oggetto serial di destinazione del server già attivo.
- [UO.TargetToTile](IT-UO-Topic-targeting#uo-targettotile) — Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
- [UO.TargetToXYZ](IT-UO-Topic-targeting#uo-targettoxyz) — Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
- [UO.Terminate](IT-UO-Topic-scripts-runtime#uo-terminate) — Chiede di arrestare l’esecuzione indicata, l’ultima o tutte le esecuzioni.
- [UO.TerminateAll](IT-UO-Topic-scripts-runtime#uo-terminateall) — Chiede di arrestare tutte le esecuzioni della sessione.
- [UO.TextClear](IT-UO-Topic-client-ui#uo-textclear) — Cancella il buffer della finestra di testo locale.
- [UO.TextClose](IT-UO-Topic-client-ui#uo-textclose) — Chiude la finestra di testo locale, salvando il buffer.
- [UO.TextOpen](IT-UO-Topic-client-ui#uo-textopen) — Apre una finestra di testo locale.
- [UO.TextPrint](IT-UO-Topic-client-ui#uo-textprint) — Aggiunge una riga a una finestra di testo locale e la apre.
- [UO.TicksAnim](IT-UO-Topic-sound-visual-environment#uo-ticksanim) — Legge il contrassegno salvato TicksAnim.
- [UO.TicksDead](IT-UO-Topic-character-Part-4#uo-ticksdead) — Legge o segnala una morte notata per la prima volta.
- [UO.TicksSkill](IT-UO-Topic-skills#uo-ticksskill) — Legge il contrassegno salvato TicksSkill.
- [UO.TicksSpell](IT-UO-Topic-magic#uo-ticksspell) — Legge il contrassegno salvato TicksSpell.
- [UO.TicksTarget](IT-UO-Topic-targeting#uo-tickstarget) — Legge l'ultimo timestamp di provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.
- [UO.TicksUse](IT-UO-Topic-items-Part-2#uo-ticksuse) — Legge il contrassegno salvato TicksUse.
- [UO.Time](IT-UO-Topic-scripts-runtime#uo-time) — Legge l'ora locale del giorno del computer utilizzando il numero HHMMSS. Comodo per selezionare il tempo di funzionamento consentito, non per misurare la durata.
- [UO.Timer](IT-UO-Topic-scripts-runtime#uo-timer) — Legge il tempo di esecuzione del runtime corrente in decimi di secondo. Adatto per i tuoi ritardi e segni di azione.
- [UO.ToggleFly](IT-UO-Topic-character-Part-4#uo-togglefly) — Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra.
- [UO.Track](IT-UO-Topic-skills#uo-track) — Crea o rimuove una freccia locale alle coordinate. Aiuta a segnare il luogo del ritorno. Non attiva l'abilità Tracciamento, non cerca creature e non muove il personaggio.
- [UO.TradeCheck](IT-UO-Topic-trade#uo-tradecheck) — Legge i flag di consenso; il modulo a tre parametri modifica anche la propria casella di controllo.
- [UO.TradeContainer](IT-UO-Topic-trade#uo-tradecontainer) — Restituisce serial del suo contenitore di scambio come stringa esadecimale.
- [UO.TradeCount](IT-UO-Topic-trade#uo-tradecount) — Restituisce il numero di finestre di scambio aperte.
- [UO.TradeName](IT-UO-Topic-trade#uo-tradename) — Restituisce il nome del partner dalla finestra di scambio in base all'indice da zero.
- [UO.TradeOpponent](IT-UO-Topic-trade#uo-tradeopponent) — Restituisce serial del contenitore partner come stringa esadecimale; questo non è un carattere ID.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](IT-UO-Topic-character-Part-5#uo-undress) — Rimuove vestiti e armature dagli strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Mani, capelli, barba, zaino, cavalcatura e sponda non sono interessati.
- [UO.Unequip](IT-UO-Topic-character-Part-5#uo-unequip) — Rimuove il suo oggetto dallo strato specificato nel suo zaino.
- [UO.UnequipItems](IT-UO-Topic-character-Part-5#uo-unequipitems) — Ripone nello zaino gli oggetti personali elencati. ID dell'oggetto di qualcun altro non rimuove il tuo oggetto dallo stesso livello.
- [UO.UnsetArm](IT-UO-Topic-character-Part-5#uo-unsetarm) — Rimuove una voce per un set di armi con nome senza disarmare il personaggio.
- [UO.UnsetCatchBag](IT-UO-Topic-containers#uo-unsetcatchbag) — Cancella il contenitore di ricezione per Grab.
- [UO.UnsetDress](IT-UO-Topic-character-Part-5#uo-unsetdress) — Elimina una voce per un set di vestiti con nome senza rimuovere gli articoli.
- [UO.UnsetReceivingContainer](IT-UO-Topic-containers#uo-unsetreceivingcontainer) — Cancella il contenitore di ricezione salvato.
- [UO.UOAMessage](IT-UO-Topic-speech-chat#uo-uoamessage) — Stampa un messaggio locale su ClassicUO con hue impostato su UO.FontColor. Adatto per notifiche di script sull'inventario, sullo stato del percorso o sul completamento della fase.
- [UO.UOSay](IT-UO-Topic-speech-chat#uo-uosay) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.UOSayColor](IT-UO-Topic-speech-chat#uo-uosaycolor) — Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.
- [UO.UpdateFigure](IT-UO-Topic-client-ui#uo-updatefigure) — Sostituisce la descrizione di una figura esistente sulla mappa locale.
- [UO.UpdateObject](IT-UO-Topic-items-Part-2#uo-updateobject) — Richiede un aggiornamento a un oggetto già caricato.
- [UO.UseAbility](IT-UO-Topic-combat#uo-useability) — Richiede l'abilità disponibile per l'arma attuale.
- [UO.UseFromGround](IT-UO-Topic-items-Part-2#uo-usefromground) — Cerca un oggetto del graphic dato sul terreno/nel mondo e richiama immediatamente la sua applicazione.
- [UO.UseItemOnMobile](IT-UO-Topic-items-Part-2#uo-useitemonmobile) — Prepara il bersaglio del personaggio e usa l'oggetto.
- [UO.UseObject](IT-UO-Topic-items-Part-2#uo-useobject) — Richiede l'utilizzo di un oggetto da serial. Chiamate del bridge GameActions.DoubleClick; L'elemento non è stato cercato type.
- [UO.UseOtherPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Utilizza il serial specificato tramite bridge.UseObject, solitamente aprendo la bambola di carta del personaggio.
- [UO.UsePrimaryAbility](IT-UO-Topic-combat#uo-useprimaryability) — Evoca l'abilità primaria dell'arma.
- [UO.UseProxy](IT-UO-Topic-proxy#uo-useproxy) — Controlla se questa sessione è configurata per la connessione tramite un proxy.
- [UO.UseRec](IT-UO-Topic-record-playback#uo-userec) — Ripete il comando legacy salvato UO.
- [UO.UserObject](IT-UO-Topic-items-Part-2#uo-userobject) — Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.
- [UO.UserStaticExists](IT-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Verifica la presenza di ID nei record statici dell'utente.
- [UO.UseSecondaryAbility](IT-UO-Topic-combat#uo-usesecondaryability) — Evoca un'abilità aggiuntiva dell'arma.
- [UO.UseSelfPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.
- [UO.UseSkill](IT-UO-Topic-skills#uo-useskill) — Chiede al server di utilizzare l'abilità per nome.
- [UO.UseType](IT-UO-Topic-items-Part-2#uo-usetype) — Trova un elemento del graphic/type desiderato e lo applica.
- [UO.UseVirtue](IT-UO-Topic-quests-virtues#uo-usevirtue) — Richiede l'applicazione della virtù.
- [UO.UseWorldObject](IT-UO-Topic-items-Part-2#uo-useworldobject) — Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](IT-UO-Topic-shops-vendors#uo-vendormenu) — Utilizza un venditore o registra un hook di menu permanente.
- [UO.Version](IT-UO-Topic-diagnostics-introspection#uo-version) — Stampa il nome e la versione runtime del prodotto.
- [UO.ViewRange](IT-UO-Topic-gameplay-settings#uo-viewrange) — Leggere senza argomenti; modificare con un argomento — distanza di visibilità richiesta.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](IT-UO-Topic-scripts-runtime#uo-wait) — Mette in pausa lo script corrente per il numero specificato di millisecondi. Utile tra controlli di stato ripetuti per impedire l'esecuzione dello script in un ciclo continuo.
- [UO.WaitForClientTargetResponse](IT-UO-Topic-targeting#uo-waitforclienttargetresponse) — Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](IT-UO-Topic-targeting#uo-waitfortarget) — Attende la visualizzazione del cursore di destinazione attivo entro il timeout.
- [UO.WaitGump](IT-UO-Topic-gumps#uo-waitgump) — Registra una sequenza di risposte singole ai pulsanti. L'esecuzione dello script continua immediatamente; l'assenza di una finestra non causa un ritardo di 30 secondi.
- [UO.WaitGumpCheck](IT-UO-Topic-gumps#uo-waitgumpcheck) — Modifica fino a tre campi della casella di controllo del gump corrente.
- [UO.WaitGumpEntry](IT-UO-Topic-gumps#uo-waitgumpentry) — Modifica fino a tre campi di testo del gump corrente.
- [UO.Waiting](IT-UO-Topic-scripts-runtime#uo-waiting) — Controlla se le risposte preparate rimangono nella coda di destinazione.
- [UO.WaitingForJournalText](IT-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.
- [UO.WaitingForMenu](IT-UO-Topic-menus-context-menus#uo-waitingformenu) — Il numero richiesto di apparizioni del menu del server è limitato.
- [UO.WaitingMenu](IT-UO-Topic-menus-context-menus#uo-waitingmenu) — Legge _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](IT-UO-Topic-journal-Part-2#uo-waitjournalline) — Attende un messaggio adatto nel registro locale.
- [UO.WaitJournalLineSystem](IT-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Attende un messaggio opportuno con il nome dell'autore System.
- [UO.WaitMenu](IT-UO-Topic-menus-context-menus#uo-waitmenu) — Ogni coppia titolo/voce aggiunge una regola monouso; le forme con 2/4/6 argomenti creano rispettivamente 1/2/3 regole.
- [UO.WaitTarget](IT-UO-Topic-targeting#uo-waittarget) — Posiziona serial nella coda della richiesta di destinazione successiva o seleziona una destinazione utilizzando i filtri.
- [UO.WaitTargetGround](IT-UO-Topic-targeting#uo-waittargetground) — Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
- [UO.WaitTargetLast](IT-UO-Topic-targeting#uo-waittargetlast) — Prepara una risposta al server di destinazione successivo tramite l'alias lasttarget.
- [UO.WaitTargetObject](IT-UO-Topic-targeting#uo-waittargetobject) — Prepara una o due risposte serial consecutive alle visualizzazioni del server.
- [UO.WaitTargetObjectType](IT-UO-Topic-targeting#uo-waittargetobjecttype) — Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
- [UO.WaitTargetSelf](IT-UO-Topic-targeting#uo-waittargetself) — Prepara una risposta al server di destinazione successivo tramite l'alias self.
- [UO.WaitTargetTile](IT-UO-Topic-targeting#uo-waittargettile) — Prepara un target di coordinate con grafica a riquadri opzionale.
- [UO.WaitTargetType](IT-UO-Topic-targeting#uo-waittargettype) — Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
- [UO.WaitTargetXYZ](IT-UO-Topic-targeting#uo-waittargetxyz) — Prepara un bersaglio coordinato con graphic=0 per la prossima vista del server.
- [UO.WaitTextEntry](IT-UO-Topic-menus-context-menus#uo-waittextentry) — Cerca di scrivere il testo nella voce di testo del gump corrente.
- [UO.WarMode](IT-UO-Topic-combat#uo-warmode) — Legge o interroga la modalità di combattimento del personaggio.
- [UO.WarTargetID](IT-UO-Topic-combat#uo-wartargetid) — Legge serial dell'ultimo bersaglio dell'attacco.
- [UO.WearItem](IT-UO-Topic-character-Part-5#uo-wearitem) — Equipaggia l'oggetto selezionato sul livello numerico del tuo personaggio.
- [UO.Weight](IT-UO-Topic-character-Part-5#uo-weight) — Legge il contatore dello stato del tuo personaggio: peso attuale in pietre.
- [UO.WorldNum](IT-UO-Topic-world-geometry-Part-2#uo-worldnum) — Legge il numero della carta corrente dal modello client.

<a name="uo-letter-x"></a>

## X

- [UO.X](IT-UO-Topic-world-geometry-Part-2#uo-x) — Legge la coordinata X dal modello client.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](IT-UO-Topic-world-geometry-Part-2#uo-y) — Legge la coordinata Y dal modello client.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](IT-UO-Topic-world-geometry-Part-2#uo-z) — Legge l'altezza Z dal modello client.

<!-- GAMEPLAY-API -->

## Stato di esecuzione e impostazioni di gioco

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
