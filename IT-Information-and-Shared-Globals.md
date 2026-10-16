[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Le query Info restituiscono dati allo script e, con la finestra di gioco collegata, aprono anche una tabella con campi e valori separati, divisori, selezione, Ctrl+C e scorrimento. Senza renderer non vengono creati controlli grafici. Sono disponibili soltanto dati noti al client.

Info analizza oggetti o personaggi; InfoTile terreno e statici; InfoGump una finestra server; InfoGumps tutte le finestre server attive. Senza argomenti Info e InfoTile richiedono un bersaglio grafico. Senza finestra indicare serial o coordinate; il testo senza argomenti è l’invito al bersaglio.

Hide nasconde localmente un oggetto caricato senza usare l’abilità Hiding. Il personaggio del giocatore è escluso. Senza parametri appare un bersaglio; serial agisce direttamente; type e coordinate scelgono un oggetto corrispondente.

Mount e Dismount inviano l’uso dell’oggetto senza doppio clic manuale o attacco in modalità guerra. int è il serial attuale dell’oggetto sul layer Mount, non un successo. La risposta server è asincrona: Mount può restituire ancora 0 e Dismount il serial prima della rimozione. Controllare poi ObjAtLayer("Mount").

SetGlobal e GetGlobal condividono valori tra tutti gli script, profili e processi Full Client/Client. I valori sono stringhe; una chiave assente dà "N/A". Le maiuscole contano; le forme region usano region/name. Manager/Game Manager/CSharp/globals.json persiste e viene riletto con blocco fra processi. Le forme Shared usano lo stesso archivio.

Configurare il prefisso in C# Scripts IDE; # è un esempio. Separare i parametri con spazi e racchiudere il testo fra virgolette. id significa serial, type significa graphic. xy x y [z] seleziona il primo oggetto caricato nel punto; type da solo il primo risultato. Il terzo argomento di InfoTile(x,y,map) è la mappa, non Z.

InfoGump() e InfoGump last / Info Gump Last Gump leggono l’ultima finestra server attiva. Un ID seleziona una finestra precisa. L’ispettore non sostituisce l’ultimo gump server. InfoGumps restituisce l’elenco e lo mostra quando il renderer è collegato.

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
