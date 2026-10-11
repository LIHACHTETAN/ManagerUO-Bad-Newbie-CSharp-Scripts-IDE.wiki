[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Statistiche dei personaggi

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-armor"></a>
### [UO.Armor](IT-API-UO-Armor)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](IT-API-UO-CharPrint)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](IT-API-UO-ClientMarkChar)

[Client UI](IT-UO-Topic-client-ui)

Aggiorna il target salvato dal client: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - entrambi. Altri valori segnalano un errore. L'aggiornamento dell'etichetta stesso non attacca né risponde al server di destinazione.

<a id="api-uo-dex"></a>
### [UO.Dex](IT-API-UO-Dex)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](IT-API-UO-Dexterity)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](IT-API-UO-GetArmor)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](IT-API-UO-GetARStatus)

[Carattere](IT-UO-Topic-character)

Restituisce lo stato di riconnessione automatica per il carattere corrente: true - abilitato, false - disabilitato.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](IT-API-UO-GetCharsListForShard)

[Cliente e connessione](IT-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](IT-API-UO-GetDexterity)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](IT-API-UO-GetHP)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](IT-API-UO-GetIntelligence)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](IT-API-UO-GetLife)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](IT-API-UO-GetLuck)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getmana"></a>
### [UO.GetMana](IT-API-UO-GetMana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](IT-API-UO-GetMaxHP)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](IT-API-UO-GetMaxLife)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](IT-API-UO-GetMaxMana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](IT-API-UO-GetMaxStam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](IT-API-UO-GetMaxStamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](IT-API-UO-GetMaxWeight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](IT-API-UO-GetPauseScriptOnDisconnectStatus)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](IT-API-UO-GetStam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](IT-API-UO-GetStamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](IT-API-UO-GetStatus)

[Carattere](IT-UO-Topic-character)

p>Invia una richiesta sullo stato della creatura.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](IT-API-UO-GetStrength)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](IT-API-UO-GetWeight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](IT-API-UO-HP)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](IT-API-UO-Intelligence)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](IT-API-UO-IsNpc)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce true se l'oggetto specificato è un cellulare (NPC o un personaggio giocante), false altrimenti.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](IT-API-UO-LastStatusX)

[Carattere](IT-UO-Topic-character)

Restituisce la coordinata X del gioco dell'oggetto memorizzato come LastStatus. Questa non è la coordinata della finestra di stato sullo schermo.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](IT-API-UO-LastStatusY)

[Carattere](IT-UO-Topic-character)

Restituisce la coordinata Y del gioco dell'oggetto LastStatus; non la posizione della finestra di stato.

<a id="api-uo-life"></a>
### [UO.Life](IT-API-UO-Life)

[Carattere](IT-UO-Topic-character)

Questa è in realtà una chiamata a GetHP con il parametro Self.

<a id="api-uo-luck"></a>
### [UO.Luck](IT-API-UO-Luck)

[Carattere](IT-UO-Topic-character)

Restituisce il valore attuale di Fortuna del personaggio (Luck) (da informazioni estese sullo stato).

<a id="api-uo-mana"></a>
### [UO.Mana](IT-API-UO-Mana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](IT-API-UO-MaxHP)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](IT-API-UO-MaxLife)

[Carattere](IT-UO-Topic-character)

cellulari, utilizzare GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](IT-API-UO-MaxMana)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](IT-API-UO-MaxStam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](IT-API-UO-MaxStamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](IT-API-UO-MaxWeight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](IT-API-UO-SetARStatus)

[Carattere](IT-UO-Topic-character)

Abilita o disabilita la riconnessione automatica per il carattere corrente.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](IT-API-UO-SetPauseScriptOnDisconnectStatus)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](IT-API-UO-Stam)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](IT-API-UO-Stamina)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](IT-API-UO-Strength)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](IT-API-UO-Weight)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
