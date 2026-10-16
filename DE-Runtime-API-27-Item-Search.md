[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Laufzeit API – Versteckte Objekte

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](DE-UO-Topic-search#uo-addfindlist)

[Suchen](DE-UO-Topic-search)

Fügt die Regel type/hue zum benannten Satz für UO.FindList hinzu. Mit dem Set können Sie wiederholt nach mehreren Arten von Objekten oder Mobilgeräten suchen und die Priorität der Typen in der Reihenfolge der Hinzufügung festlegen.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](DE-UO-Topic-search#uo-clearfindlist)

[Suchen](DE-UO-Topic-search)

Entfernt die Definitionen eines benannten Suchsatzes oder aller Sätze AddFindList der aktuellen Laufzeit. Wird vor der Neukonfiguration von Filtern verwendet, um eine Anhäufung von Regeln zu verhindern.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](DE-UO-Topic-search#uo-deletefindlist)

[Suchen](DE-UO-Topic-search)

Entfernt alle Definitionen, die mit dem angegebenen Listen-, list/type- oder list/type/color-Präfix übereinstimmen. Ermöglicht das Entfernen eines Elementtyps oder eines bestimmten hue, während die übrigen festgelegten Regeln beibehalten werden.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype)

[Suchen](DE-UO-Topic-search)

Findet den am nächsten geladenen mobile mit einem der angegebenen graphic-Körper. Wird verwendet, um nach einer bestimmten Art von Kreatur zu suchen. Dieses Team sucht nicht nach Gegenständen in der Truhe oder auf dem Boden: Sie benötigen FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](DE-UO-Topic-search#uo-findatcoord)

[Suchen](DE-UO-Topic-search)

Sucht nach geladenen Weltobjekten auf einer exakten X/Y-Kachel der aktuellen Karte.


<a id="api-uo-findcount"></a>
### [UO.FindCount](DE-UO-Topic-search#uo-findcount)

[Suchen](DE-UO-Topic-search)

Liest die Anzahl der Einsen im angegebenen Stapel, wenn ID übergeben wird. Die Form ohne Argumente behält eine eigene Bedeutung: die Anzahl der Objekte der letzten Suche.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](DE-UO-Topic-search#uo-findfullquantity)

[Suchen](DE-UO-Topic-search)

Liest die Gesamtzahl der Einheiten im letzten Such-Snapshot.


<a id="api-uo-findlist"></a>
### [UO.FindList](DE-UO-Topic-search#uo-findlist)

[Suchen](DE-UO-Topic-search)

Sucht nach heruntergeladenen Artikeln oder Mobiltelefonen in mehreren type/hue. Gibt das erste serial als Zeichenfolge zurück und speichert das gesamte geordnete Ergebnis für FindItem, FindCount und GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](DE-UO-Topic-search-Part-2#uo-findman)

[Suchen](DE-UO-Topic-search)

Findet einen serial nach Bekanntheit, Entfernung, Größe, Körper und hue. Wird zur Vorauswahl eines Ziels ohne automatischen Angriff verwendet.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](DE-UO-Topic-search-Part-2#uo-findnotoriety)

[Suchen](DE-UO-Topic-search)

Sucht nacheinander nach einem anderen mobile body/type und erlaubt Bekanntheit. Geeignet, wenn Sie einen bestimmten Charakter mit der richtigen Einstellung benötigen; Mit erweiterten Formen können Sie Radius, Höhe und hue einschränken. Hierbei handelt es sich lediglich um eine Objektauswahl, nicht um einen Angriff.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](DE-UO-Topic-search-Part-2#uo-findquantity)

[Suchen](DE-UO-Topic-search)

Liest die aktuelle Menge im ersten Suchergebnis.


<a id="api-uo-findtype"></a>
### [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype)

[Suchen](DE-UO-Topic-search)

Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist der Hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift das gefundene Ziel nicht an.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex)

[Suchen](DE-UO-Topic-search)

Sucht nach einer Grafik und Farbe in einem Behälter oder auf dem Boden und gibt eine gefundene Grafik zurück ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](DE-UO-Topic-search-Part-2#uo-findvertical)

[Suchen](DE-UO-Topic-search)

Liest oder ändert den zulässigen Höhenunterschied in der Standardsuche.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](DE-UO-Topic-search-Part-2#uo-getfindedlist)

[Suchen](DE-UO-Topic-search)

Erstellt eine Kopie der Liste ID der letzten normalen Suche.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](DE-UO-Topic-search-Part-2#uo-infofindlist)

[Suchen](DE-UO-Topic-search)

Druckt den Inhalt der lokalen Liste AddFindList getrennt durch |. Startet keine Wimmelbildsuche.
