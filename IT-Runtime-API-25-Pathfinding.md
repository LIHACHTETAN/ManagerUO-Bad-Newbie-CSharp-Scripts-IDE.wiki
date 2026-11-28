[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Ricerca percorso

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](IT-UO-Topic-movement#uo-movexy)

[Movimento](IT-UO-Topic-movement)

Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato. Dopo i cinque argomenti obbligatori si possono passare fino a otto argomenti facoltativi nell’ordine indicato.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](IT-UO-Topic-scripts-runtime#uo-getscriptpath)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge il percorso del file di origine di avvio attivo.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](IT-UO-Topic-profiles-configuration#uo-setmulpath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Salva la stringa del percorso mulPath in fase di esecuzione.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](IT-UO-Topic-client-connection#uo-shardpath)

[Cliente e connessione](IT-UO-Topic-client-connection)

Legge il percorso del profilo corrente.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](IT-UO-Topic-profiles-configuration#uo-clientpath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce la directory di installazione/eseguibile del client.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](IT-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce la directory del profilo client corrente.


<a id="api-uo-track"></a>
### [UO.Track](IT-UO-Topic-skills#uo-track)

[Abilità](IT-UO-Topic-skills)

Crea o rimuove una freccia locale alle coordinate. Aiuta a segnare il luogo del ritorno. Non attiva l'abilità Tracciamento, non cerca creature e non muove il personaggio.

[UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento. UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
