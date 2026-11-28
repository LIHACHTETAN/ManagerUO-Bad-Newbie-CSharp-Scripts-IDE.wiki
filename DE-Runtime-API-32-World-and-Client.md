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

Liest Aufzeichnungen einer Komponente eines Hauses.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](DE-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Liest die Komponenten von Häusern in der angegebenen Weltzelle.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](DE-UO-Topic-multis-houses#uo-getmultis)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Liste der geladenen Objekte, die vom Client als Home/Multi erkannt wurden.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](DE-UO-Topic-world-geometry#uo-getworldcell)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](DE-UO-Topic-search-Part-2#uo-getworlditems)

[Suchen](DE-UO-Topic-search)

Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](DE-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Überprüft einen Übergang zu einer angrenzenden Weltzelle und gibt die passable Flagge zusammen mit der Höhe zurück.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](DE-UO-Topic-items-Part-2#uo-useworldobject)

[Gegenstände](DE-UO-Topic-items)

Aktiviert serialOrName bis GetObject und ruft UseObject auf. Der Stringname ist ein Objektalias, nicht der Name graphic/type.
