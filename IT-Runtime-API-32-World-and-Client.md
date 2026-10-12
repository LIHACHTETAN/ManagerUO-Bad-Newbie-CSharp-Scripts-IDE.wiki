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

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](IT-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multi e case](IT-UO-Topic-multis-houses)

Cerca ogni ClassicUO house/multi attualmente caricato e restituisce i componenti posizionati nel riquadro world richiesto. Ogni componente utilizza lo stesso layout di `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](IT-UO-Topic-multis-houses#uo-getmultis)

[Multi e case](IT-UO-Topic-multis-houses)

Restituisce un array serial di oggetti del mondo caricati per i quali il client definisce IsHouse. Questo è un array di identificatori numerici, non voci Pascal TMultiItem. Per componenti multipli specifici, utilizzare GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](IT-UO-Topic-world-geometry#uo-getworldcell)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce una serie di record di oggetti del mondo terrestri, statici e caricati nella cella x,y. Senza mappa, viene utilizzata la mappa corrente. Ogni voce descrive il tipo di layer, serial, graphic, coordinate, colore e proprietà dei dati delle tessere; è un array di record, non una stringa serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](IT-UO-Topic-search-Part-2#uo-getworlditems)

[Cerca](IT-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](IT-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](IT-UO-Topic-items-Part-2#uo-useworldobject)

[Oggetti](IT-UO-Topic-items)

Risolve serial o il nome salvato, quindi applica l'oggetto tramite UseObject (doppio clic). UseWorldObject è un alias di UserObject. Questa non è la creazione di un nuovo oggetto mondiale.
