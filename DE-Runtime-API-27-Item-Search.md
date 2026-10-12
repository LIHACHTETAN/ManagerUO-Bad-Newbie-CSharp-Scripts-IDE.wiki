[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Laufzeit API – Versteckte Objekte

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](DE-UO-Topic-search#uo-addfindlist)

[Suchen](DE-UO-Topic-search)

Fügt die Eigenschaften des zu durchsuchenden Elements zur angegebenen Liste hinzu.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](DE-UO-Topic-search#uo-clearfindlist)

[Suchen](DE-UO-Topic-search)

Löscht den angegebenen Suchsatz.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](DE-UO-Topic-search#uo-deletefindlist)

[Suchen](DE-UO-Topic-search)

Entfernt die angegebenen Eigenschaften aus dem angegebenen Suchsatz.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype)

[Suchen](DE-UO-Topic-search)

Sucht nach dem nächstgelegenen geladenen ZEICHEN (mobile) durch ein oder mehrere body/graphic. Diese Implementierung sortiert keine Gegenstände, Gold und Containerinhalte. Gibt serial oder 0 zurück, wenn kein Ergebnis vorliegt. Akzeptiert 2 bis 32 Argumente: Distanz und bis zu 31 Werte type; Eine kombinierte Maske in einem String/Array wird unterstützt. Distanz und Ignore werden berücksichtigt, Ergebnisse werden nach Distanz und serial sortiert; Ihr Charakter wird nicht automatisch ausgeschlossen. Dies ist kein Array von Ergebnissen.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](DE-UO-Topic-search#uo-findatcoord)

[Suchen](DE-UO-Topic-search)

Sucht nach allen Objekten an den angegebenen Weltkoordinaten (X, Y) und gibt ID des zuletzt gefundenen Objekts zurück.

<a id="api-uo-findcount"></a>
### [UO.FindCount](DE-UO-Topic-search#uo-findcount)

[Suchen](DE-UO-Topic-search)

Gibt die Anzahl der seit dem letzten Aufruf von FindType , FindTypeEx oder FindTypesArrayEx gefundenen Elemente zurück.

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](DE-UO-Topic-search#uo-findfullquantity)

[Suchen](DE-UO-Topic-search)

Gibt die Gesamtzahl der seit der letzten Suche gefundenen Elemente zurück, einschließlich des Inhalts der Stapel.

<a id="api-uo-findlist"></a>
### [UO.FindList](DE-UO-Topic-search#uo-findlist)

[Suchen](DE-UO-Topic-search)

Löst die im Laufzeitzustand erstellte benannte Liste auf und führt dann denselben Suchkern aus, der von FindType/FindNotoriety verwendet wird. Der Listenname wird nicht als numerischer Wert type string behandelt.

<a id="api-uo-findman"></a>
### [UO.FindMan](DE-UO-Topic-search-Part-2#uo-findman)

[Suchen](DE-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](DE-UO-Topic-search-Part-2#uo-findnotoriety)

[Suchen](DE-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](DE-UO-Topic-search-Part-2#uo-findquantity)

[Suchen](DE-UO-Topic-search)

Gibt die Stapelgröße (Anzahl) des zuletzt gefundenen Elements zurück.

<a id="api-uo-findtype"></a>
### [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype)

[Suchen](DE-UO-Topic-search)

Führt den gemeinsamen Suchkern für die angeforderten type/Farbe/Container- und optionalen Entfernungs-/Bekanntheits-/Nächstgelegenheitsfilter aus. Ignore, FindDistance und FindVertical werden berücksichtigt, wenn die Überladung sie nicht explizit ersetzt.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex)

[Suchen](DE-UO-Topic-search)

Sucht nach Objekten mit dem angegebenen Typ ObjType und der Farbe Color im angegebenen Container .

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](DE-UO-Topic-search-Part-2#uo-findvertical)

[Suchen](DE-UO-Topic-search)

Ruft die gemeinsame vertikale Toleranz ab, die von ground-basierten Suchkernoperationen wie `FindType`, `FindTypeEx` und `FindTypesArrayEx` verwendet wird, oder legt diese fest, wenn eine Überladung keinen eigenen expliziten Z-Grenzwert bereitstellt. Der Standardprofil-/Laufzeitwert ist **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](DE-UO-Topic-search-Part-2#uo-getfindedlist)

[Suchen](DE-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](DE-UO-Topic-search-Part-2#uo-infofindlist)

[Suchen](DE-UO-Topic-search)

Druckt den Inhalt der lokalen Liste AddFindList getrennt durch |. Startet keine Wimmelbildsuche.
