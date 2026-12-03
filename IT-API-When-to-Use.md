# Quando usare i comandi UO

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](IT-Runtime-API-Alphabetical-Index)

## Personaggi e oggetti

| Comando | Situazione |
| --- | --- |
| [UO.GetHP](IT-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](IT-UO-Topic-character-Part-2#uo-getmaxhp) | Confronta salute attuale e massima con la soglia prima di curarti o ritirarti. |
| [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](IT-UO-Topic-search-Part-2#uo-getfounditems) | Cerca un tipo di oggetto noto con FindType. Chiama subito GetFoundItems per leggere tutte le corrispondenze della stessa ricerca. |
| [UO.GetWorldItems](IT-UO-Topic-search-Part-2#uo-getworlditems) | Chiama GetWorldItems una volta per un elenco filtrato degli oggetti caricati e riutilizza il risultato. |

## Movimento e bersagli

| Comando | Situazione |
| --- | --- |
| [UO.MoveXY](IT-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz) | Usa MoveXY per la destinazione X/Y. Se serve un piano o un’altezza specifica, usa MoveXYZ. |
| [UO.GetPathArray3D](IT-UO-Topic-movement#uo-getpatharray3d) | Calcola il tragitto senza muoverti per confrontare il numero di passi o verificare se una destinazione è raggiungibile. |
| [UO.Follow](IT-UO-Topic-movement#uo-follow) · [UO.FollowState](IT-API-UO-FollowState) · [UO.MoverStop](IT-UO-Topic-movement#uo-moverstop) | Follow permette di eseguire altro codice durante il movimento. Leggi lo stato con FollowState o interrompi con MoverStop. Verifica separatamente le coordinate di arrivo. |
| [UO.moveHiddenObstacleRadius](IT-API-UO-moveHiddenObstacleRadius) | Imposta il raggio prima di muoverti se serve più spazio per aggirare un passo rifiutato dal server. Muri e porte normali seguono le regole ordinarie. |
| [UO.WaitTargetObject](IT-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](IT-UO-Topic-targeting#uo-canceltarget) | Usa WaitTargetObject per preparare l’oggetto noto come prossimo bersaglio. Usa CancelTarget per rimuovere un cursore rimasto dopo l’azione. |

## Messaggi, finestre e sessioni

| Comando | Situazione |
| --- | --- |
| [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](IT-UO-Topic-speech-chat#uo-uosay) | Usate `Print` per mostrare lo stato dello script in basso a sinistra nella finestra di gioco e nel registro. `CharPrint` mostra il testo sopra un oggetto visibile. `UOSay` invia una frase al server di gioco. |
| [UO.WaitJournalLine](IT-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](IT-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Se un’azione deve produrre una riga di registro, annotate l’ora di partenza prima di eseguirla e usate `WaitJournalLine`. Per cercare nelle righe di sistema usate `WaitJournalLineSystem`. Un timeout positivo in millisecondi limita l’attesa, mentre 0 la rende illimitata. |
| [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](IT-UO-Topic-diagnostics-introspection#uo-infotile) | Usate `Info` per i dati di un oggetto, `InfoColor` per la tonalità e `InfoTile` per una casella della mappa. Nel client grafico la chiamata senza argomenti apre la selezione del bersaglio. Negli script passate il seriale o le coordinate note e usate il testo restituito. |
| [UO.WaitForTarget](IT-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](IT-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](IT-UO-Topic-targeting#uo-cancelwaittarget) | Dopo un’azione che richiede il cursore di puntamento, attendetelo con `WaitForTarget` e un limite in millisecondi. Verificate il risultato prima di selezionare. Se il cursore rimane aperto, `CancelTarget` lo chiude e svuota la coda. `CancelWaitTarget` svuota solo la coda. |
| [UO.WaitMenu](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](IT-UO-Topic-menus-context-menus#uo-cancelmenu) | Per scegliere una voce in un menu classico, registrate il titolo e il testo dell’opzione con `WaitMenu` prima di aprirlo. Questo prepara una risposta automatica. Quando non serve più, rimuovete l’attesa con `CancelMenu`. |
| [UO.GetGumpsCount](IT-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](IT-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](IT-UO-Topic-gumps#uo-numgumpbutton) | Quando si apre un gump, contate le finestre con `GetGumpsCount` e identificate quella giusta con `GetGumpInfo`. Passate il suo indice attuale e l’ID del pulsante a `NumGumpButton`. Cercate di nuovo l’indice se cambiano le finestre aperte. |
| [UO.Connect](IT-UO-Topic-client-connection#uo-connect) · [UO.Connected](IT-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect) | Chiamate `Connect` per richiedere l’accesso manuale. Prima di agire nel mondo di gioco verificate `Connected`, perché l’accesso avviene dopo la richiesta. `Disconnect` chiude la connessione di gioco, che può riaprirsi se è attiva la riconnessione automatica. |
| [UO.SetARStatus](IT-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](IT-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Usate `SetARStatus(1)` per consentire la riconnessione automatica. Se gli script devono fermarsi durante l’interruzione, impostate anche `SetPauseScriptOnDisconnectStatus(1)`. La riconnessione e la pausa hanno impostazioni separate. |
| [UO.StartScript](IT-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](IT-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](IT-UO-Topic-scripts-runtime#uo-getscriptstate) | Usate `StartScript` per avviare un file salvato indicando il percorso. `0xFFFF` indica un avvio fallito. Se riesce, il comando restituisce il numero degli script. Ottenete gli indici attuali per `GetScriptState` tramite `GetScriptsList`. |
| [UO.SetGlobalShared](IT-API-UO-SetGlobalShared) · [UO.GetGlobalShared](IT-API-UO-GetGlobalShared) | Per condividere un’informazione di stato fra profili con lo stesso archivio, scrivetela con `SetGlobalShared` e leggetela tramite `GetGlobalShared`. Una chiave mancante restituisce `N/A`. Scrivete quando il valore cambia per evitare scritture ripetute su file. |
