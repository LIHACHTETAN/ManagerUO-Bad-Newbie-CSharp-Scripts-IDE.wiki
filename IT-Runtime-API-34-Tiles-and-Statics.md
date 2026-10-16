[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# Runtime API — Silenzioso e statico

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](IT-UO-Topic-world-geometry#uo-adduserstatic)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic viene utilizzato per il controllo degli ostacoli locali da parte del pathfinder; l'oggetto non viene creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori legacy e non aggiunge elettricità statica al pathfinder.


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](IT-UO-Topic-world-geometry#uo-clearuserstatics)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Rimuove tutte le voci di runtime statiche dell'utente e gli oggetti del gestore statico locale.


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](IT-UO-Topic-world-geometry#uo-getlandscapetile)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge la terra di una cella della carta corrente.


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](IT-UO-Topic-world-geometry#uo-getlandtileat)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce il record catastale esteso della cella selezionata.


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](IT-UO-Topic-world-geometry#uo-getlandtiledata)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge il record di riferimento del terreno esteso da Tiledata.


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](IT-UO-Topic-world-geometry#uo-getstaticart)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Ottiene una singola immagine grafica dai file grafici di Ultima Online installati e la restituisce in memoria nel formato BMP. Utile per controllare le risorse di gioco, le dimensioni delle icone, leggere il colore dei pixel e confrontare le versioni colorate di un oggetto. Il comando in sé non apre una finestra, salva un file o cerca elementi nel mondo.


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](IT-UO-Topic-world-geometry#uo-getstatictileat)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce un record esteso di un record sopra il suolo della cella selezionata.


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](IT-UO-Topic-world-geometry#uo-getstatictiledata)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge la voce di riferimento esteso statico graphic da Tiledata.


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](IT-UO-Topic-world-geometry#uo-getstatictiles)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge le voci sopra il suolo in una cella della mappa corrente.


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](IT-UO-Topic-world-geometry#uo-gettileflags)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge la maschera di bit della proprietà graphic dalla voce Tiledata.


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](IT-UO-Topic-world-geometry#uo-gettileheight)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge l'altezza graphic dalla voce Tiledata.


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](IT-UO-Topic-world-geometry#uo-gettilename)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge il nome graphic dalla voce Tiledata.


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](IT-UO-Topic-world-geometry#uo-gettilexym)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge il graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata.


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](IT-UO-Topic-world-geometry#uo-getuserstatic)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge un record statico dell'utente salvato.


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](IT-UO-Topic-world-geometry#uo-getuserstatics)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge lo stato.UserStatics.


<a id="api-uo-infotile"></a>
### [UO.InfoTile](IT-UO-Topic-diagnostics-introspection#uo-infotile)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Senza argomenti, consente la selezione di un terreno o di una tessera statica e rivela informazioni sulla tessera selezionata. Un oggetto o un personaggio non è considerato una tessera di questo tipo. Il modulo con le coordinate visualizza nel registro le informazioni sulla cella della mappa corrente; senza selezione interattiva, vengono utilizzate le coordinate del personaggio.

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](IT-UO-Topic-world-geometry-Part-2#uo-isminetile)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](IT-UO-Topic-world-geometry-Part-2#uo-istreetile)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](IT-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.


<a id="api-uo-lasttile"></a>
### [UO.LastTile](IT-UO-Topic-targeting#uo-lasttile)

[Targeting](IT-UO-Topic-targeting)

Legge l'ultima destinazione riquadro salvata.


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](IT-UO-Topic-world-geometry-Part-2#uo-privategettile)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Cerca il primo graphic nell'intervallo specificato nella cella locale.


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](IT-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge i record statici flat della carta corrente nella cella.


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](IT-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Verifica la presenza di ID nei record statici dell'utente.
