[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Laufzeit API – Welt und Client

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](DE-UO-Topic-client-ui#uo-activatehandle)

[Client UI](DE-UO-Topic-client-ui)

Fordert Windows/SDL auf, das aktuelle Clientfenster in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](DE-UO-Topic-multis-houses#uo-getmultiallparts)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](DE-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Durchsucht jedes aktuell geladene ClassicUO-Haus/Multi und gibt Komponenten zurück, die sich auf der angeforderten world-Kachel befinden. Jede Komponente verwendet dasselbe Layout wie `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](DE-UO-Topic-multis-houses#uo-getmultis)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Gibt ein Array serial geladener Weltobjekte zurück, für die der Client IsHouse definiert. Dies ist ein Array numerischer Bezeichner, keine Pascal TMultiItem-Einträge. Für bestimmte Multikomponenten verwenden Sie GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](DE-UO-Topic-world-geometry#uo-getworldcell)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt ein Array von Datensätzen von Land-, statischen und geladenen Weltelementen in Zelle x,y zurück. Ohne Karte wird die aktuelle Karte verwendet. Jeder Eintrag beschreibt den Layertyp, serial, graphic, Koordinaten, Farbe und Kacheldateneigenschaften; Es handelt sich um ein Array von Datensätzen, nicht um eine Zeichenfolge serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](DE-UO-Topic-search-Part-2#uo-getworlditems)

[Suchen](DE-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](DE-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](DE-UO-Topic-items-Part-2#uo-useworldobject)

[Gegenstände](DE-UO-Topic-items)

Löst serial oder den gespeicherten Namen auf und wendet dann das Objekt über UseObject an (Doppelklick). UseWorldObject ist ein Alias ​​von UserObject. Dies ist nicht die Schaffung eines neuen Weltobjekts.
