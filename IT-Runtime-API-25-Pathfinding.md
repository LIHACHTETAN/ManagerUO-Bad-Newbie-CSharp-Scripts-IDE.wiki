[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Ricerca percorso

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](IT-UO-Topic-scripts-runtime#uo-getscriptpath)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce il percorso completo del file di script con indice ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](IT-UO-Topic-movement-Part-2#uo-newmovexy)

[Movimento](IT-UO-Topic-movement)

Utilizza la stessa ricerca A* di MoveXY e restituisce 1 solo quando viene raggiunto un punto all'interno della tolleranza specificata. Opzionale StepCallback - una stringa con il nome della procedura/funzione oppure 0; chiamato dopo che le coordinate sono effettivamente cambiate, ritornando 0 si ferma il movimento. Parametri aggiuntivi: timeout in ms, maxSteps, maxDistance (0 - senza limitazioni aggiuntive), AccuracyZ (default 255), avoidMobiles e openDoors (se omesso, si applicano le impostazioni di runtime), stopOnStuck (default 0). La tolleranza XY è limitata a 0–20, da Z a 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](IT-UO-Topic-profiles-configuration#uo-setmulpath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Memorizza la stringa mulPath in questo stato di runtime. Questo campo non viene utilizzato per attivare/disattivare i dati di gioco: il comando non ricarica MUL né modifica settings.json. Configura il percorso del gioco tramite la configurazione del client.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](IT-UO-Topic-client-connection#uo-shardpath)

[Cliente e connessione](IT-UO-Topic-client-connection)

Restituisce il percorso del file system alla directory dei dati dell'applicazione per lo shard.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](IT-UO-Topic-profiles-configuration#uo-clientpath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Un nome compatibile per il percorso di installazione dell'attuale client ClassicUO (bridge.ClientPath). Il percorso viene letto dal client corrente.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](IT-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Un nome compatibile per la directory del profilo ClassicUO corrente (bridge.CurrentProfilePath). Il percorso si riferisce al profilo ClassicUO attivo.

<a id="api-uo-track"></a>
### [UO.Track](IT-UO-Topic-skills#uo-track)

[Abilità](IT-UO-Topic-skills)

Include una Quest Arrow nel client alle coordinate specificate.
