[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Il contesto determina la visualizzazione: i comandi della chat grafica aprono una tabella con campi, valori, Ctrl+C e scorrimento. Gli script C# ricevono testo senza finestre o mirino, anche con il gioco aperto. Sono disponibili solo i dati noti al client.

Info e InfoTile senza argomenti attivano il mirino nella chat grafica. In uno script Info() legge l’ultimo oggetto bersaglio o il giocatore; InfoTile() il terreno sotto il giocatore. serial, type e coordinate selezionano un elemento preciso. Il terzo argomento di InfoTile(x,y,map) è la mappa.

Hide nasconde localmente un oggetto caricato senza usare Hiding. Resend/Resync annulla questa modifica e ripristina la precedente visualizzazione, anche dopo più Hide. I dati e il flag Hidden del server non cambiano.

Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo. La risposta server è asincrona: Mount può restituire ancora 0 e Dismount il serial prima della rimozione. Controllare poi ObjAtLayer("Mount").

`UO.SetGlobal` e `UO.GetGlobal` condividono uno spazio di nomi tra tutti gli script e i profili della stessa installazione portatile, comprese le sessioni online Manager/Full Client/Client e l’IDE offline. Variabili locali, campi e costanti C# restano nel proprio ambito e nella propria esecuzione; non diventano automaticamente chiavi condivise. I valori memorizzati sono stringhe; una chiave assente restituisce `"N/A"`. Le maiuscole contano; le forme `region` usano la coppia `region/name`. Il file comune `Manager/Game Manager/CSharp/globals.json` viene riletto con blocco fra processi e persiste dopo il riavvio. Le forme Shared indicano esplicitamente lo stesso archivio. La vista `Globals` aggiorna i valori condivisi indipendentemente dall’avvio degli script, anche nell’IDE offline.

Questo esempio completo `shared-status.csx` scrive una chiave condivisa e la rilegge. La variabile `status` appartiene a questo codice C#; la chiave `manual.example.status` è disponibile per altri script e profili.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Configurare il prefisso in C# Scripts IDE; # è un esempio. Separare i parametri con spazi e racchiudere il testo fra virgolette. id significa serial, type significa graphic. xy x y [z] seleziona il primo oggetto caricato nel punto; type da solo il primo risultato. Il terzo argomento di InfoTile(x,y,map) è la mappa, non Z.

InfoGump() legge l’ultima finestra attiva del server o del client. ID o indice seleziona una finestra; last, LastGump e Last Gump indicano l’ultima. InfoGumps restituisce l’elenco senza gli ispettori. Solo i comandi grafici aprono la tabella.

- [UO.Info](IT-API-UO-Info)
- [UO.InfoTile](IT-API-UO-InfoTile)
- [UO.InfoGump](IT-API-UO-InfoGump)
- [UO.InfoGumps](IT-API-UO-InfoGumps)
- [UO.InfoColor](IT-API-UO-InfoColor)
- [UO.InfoFindList](IT-API-UO-InfoFindList)
- [UO.Hide](IT-API-UO-Hide)
- [UO.Mount](IT-API-UO-Mount)
- [UO.Dismount](IT-API-UO-Dismount)
- [UO.SetGlobal](IT-API-UO-SetGlobal)
- [UO.GetGlobal](IT-API-UO-GetGlobal)
- [UO.SetGlobalShared](IT-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](IT-API-UO-GetGlobalShared)
