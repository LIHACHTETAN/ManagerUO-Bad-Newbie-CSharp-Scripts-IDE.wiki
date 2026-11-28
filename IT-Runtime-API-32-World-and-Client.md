[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API - Mondo e client

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](IT-UO-Topic-client-ui#uo-activatehandle)

[Client UI](IT-UO-Topic-client-ui)

Richiede a Windows/SDL di portare in primo piano la finestra del client corrente. Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto, un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema di finestre.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](IT-UO-Topic-multis-houses#uo-getmultiallparts)

[Multi e case](IT-UO-Topic-multis-houses)

Legge i record di un componente di una casa.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](IT-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multi e case](IT-UO-Topic-multis-houses)

Legge i componenti delle case nella cella del mondo specificata.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](IT-UO-Topic-multis-houses#uo-getmultis)

[Multi e case](IT-UO-Topic-multis-houses)

Elenco degli oggetti caricati riconosciuti dal client come home/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](IT-UO-Topic-world-geometry#uo-getworldcell)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](IT-UO-Topic-search-Part-2#uo-getworlditems)

[Cerca](IT-UO-Topic-search)

Restituisce un array ID di elementi del mondo o il contenitore selezionato.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](IT-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Controlla una transizione verso una cella del mondo adiacente e restituisce la bandiera passabile insieme all'altezza.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](IT-UO-Topic-items-Part-2#uo-useworldobject)

[Oggetti](IT-UO-Topic-items)

Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.
