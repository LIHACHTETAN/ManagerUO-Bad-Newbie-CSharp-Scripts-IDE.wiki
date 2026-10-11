[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Laufzeit API – Listen und Globals

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](DE-API-UO-ClearBadLocationList)

[Suchen](DE-UO-Topic-search)

Löscht die vom Pathfinder verwendete Liste der unpassierbaren Punkte.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](DE-API-UO-ClearBadObjectList)

[Suchen](DE-UO-Topic-search)

Löscht die Liste der vom Pathfinder verwendeten unpassierbaren Objekte.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](DE-API-UO-GetGlobal)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Wert der globalen Variablen VarName aus dem angegebenen GlobalRegion zurück.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](DE-API-UO-GListClear)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Löscht die lokale Liste der Name/Wert-Paare für die angegebene Laufzeit. Löscht keine Spielcontainer oder globalen Variablen anderer Prozesse.

<a id="api-uo-glistget"></a>
### [UO.GListGet](DE-API-UO-GListGet)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt einen Wert anhand des Namens aus der lokalen GList zurück und vergleicht Namen ohne Berücksichtigung der Groß-/Kleinschreibung. Wenn kein Name vorhanden ist, wird 0 zurückgegeben.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](DE-API-UO-GListPosName)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Namen des GList-Elements am Index von 0 zurück. Ein nicht erreichbarer Index gibt eine leere Zeichenfolge zurück.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](DE-API-UO-GListPosValue)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Wert des GList-Elements am Index von 0 zurück. Ein nicht erreichbarer Index gibt 0 zurück.

<a id="api-uo-glistset"></a>
### [UO.GListSet](DE-API-UO-GListSet)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Fügt der lokalen GList ein Name/Wert-Paar hinzu oder ersetzt den Wert eines vorhandenen Namens. Beim Namensvergleich wird die Groß-/Kleinschreibung nicht beachtet.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](DE-API-UO-GListSize)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt die Anzahl der Name/Wert-Paare in der lokalen GList zurück.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](DE-API-UO-PartyMembersList)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](DE-API-UO-SetGlobal)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Legt den Wert einer globalen Variablen im angegebenen Bereich fest.
