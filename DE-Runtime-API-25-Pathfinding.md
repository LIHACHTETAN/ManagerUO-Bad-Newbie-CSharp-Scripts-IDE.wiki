[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Laufzeit API – Routensuche

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](DE-UO-Topic-scripts-runtime#uo-getscriptpath)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt den vollständigen Pfad zur Skriptdatei mit dem Index ScriptIndex zurück.

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](DE-UO-Topic-movement-Part-2#uo-newmovexy)

[Bewegung](DE-UO-Topic-movement)

Verwendet die gleiche A*-Suche wie MoveXY und gibt 1 nur zurück, wenn ein Punkt innerhalb der angegebenen Toleranz erreicht wird. Optional StepCallback – eine Zeichenfolge mit dem Namen der Prozedur/Funktion oder 0; aufgerufen, nachdem sich die Koordinaten tatsächlich geändert haben, stoppt die Rückgabe von 0 die Bewegung. Zusätzliche Parameter: Timeout in ms, maxSteps, maxDistance (0 – ohne zusätzliche Einschränkung), AccuracyZ (Standard 255), avoidMobiles und openDoors (wenn weggelassen, gelten Laufzeiteinstellungen), stopOnStuck (Standard 0). Die Toleranz XY ist begrenzt auf 0–20, Z auf 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uo-setmulpath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Speichert die Zeichenfolge mulPath in diesem Laufzeitzustand. Dieses Feld wird nicht zum Umschalten der Spieldaten verwendet: Der Befehl lädt MUL nicht neu und ändert auch nicht die Datei „settings.json“. Konfigurieren Sie den Pfad zum Spiel über die Client-Konfiguration.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](DE-UO-Topic-client-connection#uo-shardpath)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt den Dateisystempfad zum Anwendungsdatenverzeichnis für den Shard zurück.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](DE-UO-Topic-profiles-configuration#uo-clientpath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Ein kompatibler Name für den Installationspfad des aktuellen ClassicUO-Clients (bridge.ClientPath). Der Pfad wird vom aktuellen Client gelesen.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](DE-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Ein kompatibler Name für das Verzeichnis des aktuellen ClassicUO-Profils (bridge.CurrentProfilePath). Der Pfad bezieht sich auf das aktive ClassicUO-Profil.

<a id="api-uo-track"></a>
### [UO.Track](DE-UO-Topic-skills#uo-track)

[Fähigkeiten](DE-UO-Topic-skills)

Enthält einen Questpfeil im Client an den angegebenen Koordinaten.
