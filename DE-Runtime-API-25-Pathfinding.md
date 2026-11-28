[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Laufzeit API – Routensuche

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](DE-UO-Topic-movement#uo-movexy)

[Bewegung](DE-UO-Topic-movement)

Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis. Nach den fünf Pflichtargumenten können bis zu acht optionale Argumente in der angegebenen Reihenfolge folgen.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](DE-UO-Topic-scripts-runtime#uo-getscriptpath)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest den Pfad der aktiven Startquelldatei.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uo-setmulpath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Speichert die Pfadzeichenfolge mulPath zur Laufzeit.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](DE-UO-Topic-client-connection#uo-shardpath)

[Client & Verbindung](DE-UO-Topic-client-connection)

Liest den Pfad des aktuellen Profils.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](DE-UO-Topic-profiles-configuration#uo-clientpath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](DE-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt das aktuelle Clientprofilverzeichnis zurück.


<a id="api-uo-track"></a>
### [UO.Track](DE-UO-Topic-skills#uo-track)

[Fähigkeiten](DE-UO-Topic-skills)

Erstellt oder entfernt einen lokalen Pfeil zu Koordinaten. Hilft, den Ort der Rückkehr zu markieren. Löst nicht die Fähigkeit „Tracking“ aus, sucht nicht nach Kreaturen und bewegt den Charakter nicht.

[UO.LimitMove](DE-API-UO-LimitMove) — Reichweite der Bewegung. UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
