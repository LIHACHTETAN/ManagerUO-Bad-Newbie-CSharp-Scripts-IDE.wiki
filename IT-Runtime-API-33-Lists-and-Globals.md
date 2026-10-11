[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Elenchi e globali

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](IT-API-UO-ClearBadLocationList)

[Cerca](IT-UO-Topic-search)

Cancella l'elenco dei punti invalicabili utilizzati da Pathfinder.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](IT-API-UO-ClearBadObjectList)

[Cerca](IT-UO-Topic-search)

Cancella l'elenco degli oggetti invalicabili utilizzati da Pathfinder.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](IT-API-UO-GetGlobal)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il valore della variabile globale VarName dal GlobalRegion specificato.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](IT-API-UO-GListClear)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Cancella l'elenco locale delle coppie nome/valore per il runtime specificato. Non cancella i contenitori di gioco o le variabili globali di altri processi.

<a id="api-uo-glistget"></a>
### [UO.GListGet](IT-API-UO-GListGet)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce un valore per nome dalla GList locale, confrontando i nomi senza distinzione tra maiuscole e minuscole. Se non è presente alcun nome, restituisce 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](IT-API-UO-GListPosName)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il nome dell'elemento GList all'indice da 0. Un indice irraggiungibile restituisce una stringa vuota.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](IT-API-UO-GListPosValue)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il valore dell'elemento GList all'indice da 0. Un indice irraggiungibile restituisce 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](IT-API-UO-GListSet)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Aggiunge una coppia nome/valore alla GList locale o sostituisce il valore di un nome esistente. Il confronto dei nomi non fa distinzione tra maiuscole e minuscole.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](IT-API-UO-GListSize)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il numero di coppie nome/valore nella GList locale.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](IT-API-UO-PartyMembersList)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](IT-API-UO-SetGlobal)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Imposta il valore di una variabile globale nell'ambito specificato.
