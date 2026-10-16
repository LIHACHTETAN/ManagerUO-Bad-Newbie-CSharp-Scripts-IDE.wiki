[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Laufzeit API – Listen und Globals

## Gemeinsame persistente Globals


Beide Formen von `UO.SetGlobal` und `UO.GetGlobal` verwenden einen gemeinsamen dauerhaften prozessübergreifenden Speicher. Skripte, C#-Makros und Chat-Befehle aller Manager-, Full_Client- und Client-Profile sehen dieselben Werte.

Manager speichert ihn unter `Manager/Game Manager/CSharp/globals.json`. Ein eigenständiger Client verwendet bei Vorhandensein den benachbarten Ordner `Manager`, sonst `<Client-Ordner>/Game Manager/CSharp/globals.json`. Schreiben sind atomar, jeder Lesevorgang erhält aktuelle Daten.

Bei Schlüsseln zählt Groß-/Kleinschreibung. Kurzform und `(globalRegion, varName)` sind verschiedene Schlüssel im selben Speicher. Ein fehlender Schlüssel liefert in beiden Formen `"N/A"`; ein Checkpoint kann keinen neueren Wert eines anderen Profils zurücksetzen.


[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](DE-UO-Topic-search#uo-clearbadlocationlist)

[Suchen](DE-UO-Topic-search)

Löscht alle von SetBadLocation gespeicherten Paare.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](DE-UO-Topic-search#uo-clearbadobjectlist)

[Suchen](DE-UO-Topic-search)

Entfernt alle type/hue/Radiusregeln, die von SetBadObject in der aktuellen Laufzeit hinzugefügt wurden.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](DE-UO-Topic-profiles-configuration#uo-getglobal)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Wert der globalen Variablen VarName aus dem angegebenen GlobalRegion zurück.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](DE-UO-Topic-profiles-configuration#uo-glistclear)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Löscht die gesamte temporäre Liste vor einer neuen Reihe von Aktionen.


<a id="api-uo-glistget"></a>
### [UO.GListGet](DE-UO-Topic-profiles-configuration#uo-glistget)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Liest einen Wert aus einer temporären Liste nach Regel- oder Zählernamen.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](DE-UO-Topic-profiles-configuration#uo-glistposname)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Liest den Datensatznamen anhand seiner Position, um die Regeln aufzuzählen.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](DE-UO-Topic-profiles-configuration#uo-glistposvalue)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Liest den Wert eines Eintrags nach Position, z. B. graphic, aus einer vorab ausgefüllten Liste.


<a id="api-uo-glistset"></a>
### [UO.GListSet](DE-UO-Topic-profiles-configuration#uo-glistset)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Schreibt einen benannten Wert in eine temporäre Liste: zum Beispiel graphic Beuteregeln oder Zähler für verarbeitete Gegenstände.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](DE-UO-Topic-profiles-configuration#uo-glistsize)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Zählt benannte Einträge in einer temporären Liste, um zu prüfen, ob sie leer sind oder Brute-Force einzuschränken.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](DE-UO-Topic-party#uo-partymemberslist)

[Gruppe](DE-UO-Topic-party)

Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](DE-UO-Topic-profiles-configuration#uo-setglobal)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Legt den Wert einer globalen Variablen im angegebenen Bereich fest.


[UO.SetGlobalShared](DE-API-UO-SetGlobalShared)


[UO.GetGlobalShared](DE-API-UO-GetGlobalShared)
