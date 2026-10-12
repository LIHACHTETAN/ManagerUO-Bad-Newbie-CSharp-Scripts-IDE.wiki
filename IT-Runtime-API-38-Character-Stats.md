[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Statistiche dei personaggi

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-armor"></a>
### [UO.Armor](IT-UO-Topic-character#uo-armor)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](IT-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](IT-UO-Topic-client-ui)

Aggiorna il target salvato dal client: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - entrambi. Altri valori segnalano un errore. L'aggiornamento dell'etichetta stesso non attacca né risponde al server di destinazione.

<a id="api-uo-dex"></a>
### [UO.Dex](IT-UO-Topic-character#uo-dex)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](IT-UO-Topic-character#uo-dexterity)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](IT-UO-Topic-character#uo-getarmor)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](IT-UO-Topic-character#uo-getarstatus)

[Carattere](IT-UO-Topic-character)

Restituisce lo stato di riconnessione automatica per il carattere corrente: true - abilitato, false - disabilitato.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](IT-UO-Topic-client-connection#uo-getcharslistforshard)

[Cliente e connessione](IT-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](IT-UO-Topic-character#uo-getdexterity)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](IT-UO-Topic-character-Part-2#uo-gethp)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](IT-UO-Topic-character-Part-2#uo-getintelligence)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](IT-UO-Topic-character-Part-2#uo-getlife)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](IT-UO-Topic-character-Part-2#uo-getluck)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getmana"></a>
### [UO.GetMana](IT-UO-Topic-character-Part-2#uo-getmana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](IT-UO-Topic-character-Part-2#uo-getmaxhp)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](IT-UO-Topic-character-Part-2#uo-getmaxlife)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](IT-UO-Topic-character-Part-2#uo-getmaxmana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](IT-UO-Topic-character-Part-2#uo-getmaxstam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](IT-UO-Topic-character-Part-2#uo-getmaxstamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](IT-UO-Topic-character-Part-2#uo-getmaxweight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](IT-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](IT-UO-Topic-character-Part-3#uo-getstam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](IT-UO-Topic-character-Part-3#uo-getstamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](IT-UO-Topic-character-Part-3#uo-getstatus)

[Carattere](IT-UO-Topic-character)

p>Invia una richiesta sullo stato della creatura.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](IT-UO-Topic-character-Part-3#uo-getstrength)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](IT-UO-Topic-character-Part-3#uo-getweight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](IT-UO-Topic-character-Part-3#uo-hp)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](IT-UO-Topic-character-Part-3#uo-intelligence)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](IT-UO-Topic-mobiles#uo-isnpc)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce true se l'oggetto specificato è un cellulare (NPC o un personaggio giocante), false altrimenti.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](IT-UO-Topic-character-Part-3#uo-laststatusx)

[Carattere](IT-UO-Topic-character)

Restituisce la coordinata X del gioco dell'oggetto memorizzato come LastStatus. Questa non è la coordinata della finestra di stato sullo schermo.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](IT-UO-Topic-character-Part-3#uo-laststatusy)

[Carattere](IT-UO-Topic-character)

Restituisce la coordinata Y del gioco dell'oggetto LastStatus; non la posizione della finestra di stato.

<a id="api-uo-life"></a>
### [UO.Life](IT-UO-Topic-character-Part-3#uo-life)

[Carattere](IT-UO-Topic-character)

Questa è in realtà una chiamata a GetHP con il parametro Self.

<a id="api-uo-luck"></a>
### [UO.Luck](IT-UO-Topic-character-Part-3#uo-luck)

[Carattere](IT-UO-Topic-character)

Restituisce il valore attuale di Fortuna del personaggio (Luck) (da informazioni estese sullo stato).

<a id="api-uo-mana"></a>
### [UO.Mana](IT-UO-Topic-character-Part-3#uo-mana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](IT-UO-Topic-character-Part-3#uo-maxhp)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](IT-UO-Topic-character-Part-3#uo-maxlife)

[Carattere](IT-UO-Topic-character)

cellulari, utilizzare GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](IT-UO-Topic-character-Part-3#uo-maxmana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](IT-UO-Topic-character-Part-3#uo-maxstam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](IT-UO-Topic-character-Part-4#uo-maxstamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](IT-UO-Topic-character-Part-4#uo-maxweight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](IT-UO-Topic-character-Part-4#uo-setarstatus)

[Carattere](IT-UO-Topic-character)

Abilita o disabilita la riconnessione automatica per il carattere corrente.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](IT-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](IT-UO-Topic-character-Part-4#uo-stam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](IT-UO-Topic-character-Part-4#uo-stamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](IT-UO-Topic-character-Part-4#uo-strength)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](IT-UO-Topic-character-Part-5#uo-weight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
