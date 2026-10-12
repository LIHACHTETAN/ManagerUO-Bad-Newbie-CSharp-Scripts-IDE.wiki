[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Oggetti nascosti

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](IT-UO-Topic-search#uo-addfindlist)

[Cerca](IT-UO-Topic-search)

Aggiunge le proprietà dell'elemento da cercare all'elenco specificato.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](IT-UO-Topic-search#uo-clearfindlist)

[Cerca](IT-UO-Topic-search)

Cancella il set di ricerca specificato.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](IT-UO-Topic-search#uo-deletefindlist)

[Cerca](IT-UO-Topic-search)

Rimuove le proprietà specificate dal set di ricerca specificato.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](IT-UO-Topic-search#uo-findanytype)

[Cerca](IT-UO-Topic-search)

Searches for the nearest loaded CHARACTER (mobile) by one or more body/graphic. This implementation does not sort through items, gold, and container contents. Returns serial, or 0 if there is no result. Accepts 2 to 32 arguments: distance and up to 31 values ​​type; è supportata una maschera combinata in una stringa/array. Distance and Ignore are taken into account, results are sorted by distance and serial; il tuo personaggio non viene automaticamente escluso. Questa non è una serie di risultati.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](IT-UO-Topic-search#uo-findatcoord)

[Cerca](IT-UO-Topic-search)

Cerca tutti gli oggetti alle coordinate mondiali specificate ( X , Y ) e restituisce ID dell'ultimo oggetto trovato.

<a id="api-uo-findcount"></a>
### [UO.FindCount](IT-UO-Topic-search#uo-findcount)

[Cerca](IT-UO-Topic-search)

Restituisce il numero di elementi trovati dall'ultima chiamata a FindType , FindTypeEx o FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](IT-UO-Topic-search#uo-findfullquantity)

[Cerca](IT-UO-Topic-search)

Restituisce il numero totale di elementi trovati dall'ultima ricerca, incluso il contenuto degli stack.

<a id="api-uo-findlist"></a>
### [UO.FindList](IT-UO-Topic-search#uo-findlist)

[Cerca](IT-UO-Topic-search)

Risolve l'elenco denominato creato nello stato di runtime, quindi esegue lo stesso Search Core utilizzato da FindType/FindNotoriety. Il nome dell'elenco non viene trattato come un numero type string.

<a id="api-uo-findman"></a>
### [UO.FindMan](IT-UO-Topic-search-Part-2#uo-findman)

[Cerca](IT-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](IT-UO-Topic-search-Part-2#uo-findnotoriety)

[Cerca](IT-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](IT-UO-Topic-search-Part-2#uo-findquantity)

[Cerca](IT-UO-Topic-search)

Restituisce la dimensione dello stack (conteggio) dell'ultimo elemento trovato.

<a id="api-uo-findtype"></a>
### [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype)

[Cerca](IT-UO-Topic-search)

Esegue il Search Core condiviso rispetto al type/colore/contenitore richiesto e ai filtri opzionali distanza/notorietà/più vicino. Ignore, FindDistance e FindVertical vengono rispettati quando il sovraccarico non li sostituisce esplicitamente.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](IT-UO-Topic-search-Part-2#uo-findtypeex)

[Cerca](IT-UO-Topic-search)

Cerca oggetti con il tipo specificato ObjType e il colore Color nel contenitore specificato.

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](IT-UO-Topic-search-Part-2#uo-findvertical)

[Cerca](IT-UO-Topic-search)

Ottiene o imposta la tolleranza verticale condivisa utilizzata dalle operazioni Search Core basate su ground come `FindType`, `FindTypeEx` e `FindTypesArrayEx` quando un sovraccarico non fornisce il proprio limite Z esplicito. Il valore predefinito del profilo/runtime è **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](IT-UO-Topic-search-Part-2#uo-getfindedlist)

[Cerca](IT-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](IT-UO-Topic-search-Part-2#uo-infofindlist)

[Cerca](IT-UO-Topic-search)

Stampa il contenuto della lista locale AddFindList separato da |. Non avvia la ricerca di oggetti nascosti.
