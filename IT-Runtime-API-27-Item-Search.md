[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Oggetti nascosti

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](IT-UO-Topic-search#uo-addfindlist)

[Cerca](IT-UO-Topic-search)

Aggiunge la regola type/hue all'insieme denominato per UO.FindList. Il set consente di cercare ripetutamente diversi tipi di oggetti o cellulari e di impostare la priorità dei tipi in base all'ordine di aggiunta.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](IT-UO-Topic-search#uo-clearfindlist)

[Cerca](IT-UO-Topic-search)

Rimuove le definizioni di un set di ricerca denominato o di tutti i set AddFindList del runtime corrente. Utilizzato prima di riconfigurare i filtri per evitare che le regole si accumulino.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](IT-UO-Topic-search#uo-deletefindlist)

[Cerca](IT-UO-Topic-search)

Rimuove tutte le definizioni che corrispondono al prefisso list, list/type o list/type/color specificato. Ti permette di rimuovere un tipo di oggetto o uno specifico hue, mantenendo il resto delle regole impostate.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](IT-UO-Topic-search#uo-findanytype)

[Cerca](IT-UO-Topic-search)

Trova il mobile caricato più vicino con uno dei corpi graphic indicati. Utilizzato per cercare un tipo specifico di creatura. Questa squadra non cerca oggetti nel baule o per terra: richiedono FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](IT-UO-Topic-search#uo-findatcoord)

[Cerca](IT-UO-Topic-search)

Cerca gli oggetti del mondo caricati su un esatto riquadro X/Y della mappa corrente.


<a id="api-uo-findcount"></a>
### [UO.FindCount](IT-UO-Topic-search#uo-findcount)

[Cerca](IT-UO-Topic-search)

Legge il numero di uno nello stack specificato se viene passato ID. La forma senza argomenti mantiene un significato separato: il numero di oggetti dell'ultima ricerca.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](IT-UO-Topic-search#uo-findfullquantity)

[Cerca](IT-UO-Topic-search)

Legge il numero totale di unità nell'ultima istantanea di ricerca.


<a id="api-uo-findlist"></a>
### [UO.FindList](IT-UO-Topic-search#uo-findlist)

[Cerca](IT-UO-Topic-search)

Cerca elementi scaricati o cellulari su più type/hue. Restituisce il primo serial come stringa e memorizza l'intero risultato ordinato per FindItem, FindCount e GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](IT-UO-Topic-search-Part-2#uo-findman)

[Cerca](IT-UO-Topic-search)

Trova uno serial per notorietà, distanza, altezza, corpo e hue. Utilizzato per preselezionare un bersaglio senza attacco automatico.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](IT-UO-Topic-search-Part-2#uo-findnotoriety)

[Cerca](IT-UO-Topic-search)

Cerca un altro mobile uno per uno body/type e notorietà consentita. Adatto quando serve un certo tipo di carattere con l'atteggiamento giusto; le forme avanzate ti consentono di vincolare raggio, altezza e hue. Questa è solo una selezione di oggetti, non un attacco.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](IT-UO-Topic-search-Part-2#uo-findquantity)

[Cerca](IT-UO-Topic-search)

Legge la quantità corrente nel primo risultato della ricerca.


<a id="api-uo-findtype"></a>
### [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype)

[Cerca](IT-UO-Topic-search)

Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è la stringa esadecimale serial dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. Il comando stesso non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](IT-UO-Topic-search-Part-2#uo-findtypeex)

[Cerca](IT-UO-Topic-search)

Cerca un grafico e un colore in un contenitore o per terra e restituisce quello trovato ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](IT-UO-Topic-search-Part-2#uo-findvertical)

[Cerca](IT-UO-Topic-search)

Legge o modifica il dislivello consentito nella ricerca predefinita.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](IT-UO-Topic-search-Part-2#uo-getfindedlist)

[Cerca](IT-UO-Topic-search)

Crea una copia della lista ID dell'ultima ricerca normale.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](IT-UO-Topic-search-Part-2#uo-infofindlist)

[Cerca](IT-UO-Topic-search)

Stampa il contenuto della lista locale AddFindList separato da |. Non avvia la ricerca di oggetti nascosti.
