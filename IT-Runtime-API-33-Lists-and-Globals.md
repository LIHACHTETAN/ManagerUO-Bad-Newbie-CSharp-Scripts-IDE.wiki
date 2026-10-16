[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Elenchi e globali

## Variabili globali condivise e persistenti


Entrambe le forme di `UO.SetGlobal` e `UO.GetGlobal` usano un archivio persistente condiviso tra processi. Script, macro C# e comandi chat di tutti i profili Manager, Full_Client e Client vedono gli stessi valori.

Manager lo salva in `Manager/Game Manager/CSharp/globals.json`. Un client autonomo usa la cartella `Manager` adiacente se presente, altrimenti `<cartella client>/Game Manager/CSharp/globals.json`. Le scritture sono atomiche e ogni lettura ottiene dati aggiornati.

Le maiuscole/minuscole nelle chiavi contano. La forma breve e `(globalRegion, varName)` sono chiavi distinte nello stesso archivio. Una chiave assente restituisce `"N/A"` in entrambe le forme; un checkpoint non può annullare un valore più recente di un altro profilo.


[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](IT-UO-Topic-search#uo-clearbadlocationlist)

[Cerca](IT-UO-Topic-search)

Cancella tutte le coppie salvate da SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](IT-UO-Topic-search#uo-clearbadobjectlist)

[Cerca](IT-UO-Topic-search)

Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nel runtime corrente.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](IT-UO-Topic-profiles-configuration#uo-getglobal)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il valore della variabile globale VarName dal GlobalRegion specificato.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](IT-UO-Topic-profiles-configuration#uo-glistclear)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Cancella l'intero elenco temporaneo prima di una nuova serie di azioni.


<a id="api-uo-glistget"></a>
### [UO.GListGet](IT-UO-Topic-profiles-configuration#uo-glistget)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Legge un valore da un elenco temporaneo in base al nome della regola o del contatore.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](IT-UO-Topic-profiles-configuration#uo-glistposname)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Legge il nome del record in base alla sua posizione per enumerare le regole.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](IT-UO-Topic-profiles-configuration#uo-glistposvalue)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Legge il valore di una voce per posizione, ad esempio graphic, da un elenco precompilato.


<a id="api-uo-glistset"></a>
### [UO.GListSet](IT-UO-Topic-profiles-configuration#uo-glistset)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Scrive un valore denominato in un elenco temporaneo: ad esempio, graphic regole di bottino o contatore di oggetti elaborati.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](IT-UO-Topic-profiles-configuration#uo-glistsize)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Conta le voci denominate in un elenco temporaneo per verificare la presenza di vuoti o limitare la forza bruta.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](IT-UO-Topic-party#uo-partymemberslist)

[Gruppo](IT-UO-Topic-party)

Bridge filtra le voci Party.Members non vuote e le memorizza serial nell'ordine dell'elenco.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](IT-UO-Topic-profiles-configuration#uo-setglobal)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Imposta il valore di una variabile globale nell'ambito specificato.


[UO.SetGlobalShared](IT-API-UO-SetGlobalShared)


[UO.GetGlobalShared](IT-API-UO-GetGlobalShared)
