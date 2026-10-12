[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Laufzeit API – Charakterstatistiken

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-armor"></a>
### [UO.Armor](DE-UO-Topic-character#uo-armor)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](DE-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](DE-UO-Topic-client-ui)

Aktualisiert das vom Client gespeicherte Ziel: actionIndex=1 – LastTarget, 2 – LastAttack, 3 – beide. Andere Werte melden einen Fehler. Das Label-Update selbst greift das Serverziel nicht an und reagiert nicht darauf.

<a id="api-uo-dex"></a>
### [UO.Dex](DE-UO-Topic-character#uo-dex)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](DE-UO-Topic-character#uo-dexterity)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](DE-UO-Topic-character#uo-getarmor)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](DE-UO-Topic-character#uo-getarstatus)

[Charakter](DE-UO-Topic-character)

Gibt den Status der automatischen Wiederverbindung für das aktuelle Zeichen zurück: true – aktiviert, false – deaktiviert.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](DE-UO-Topic-client-connection#uo-getcharslistforshard)

[Client & Verbindung](DE-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](DE-UO-Topic-character#uo-getdexterity)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](DE-UO-Topic-character-Part-2#uo-gethp)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](DE-UO-Topic-character-Part-2#uo-getintelligence)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](DE-UO-Topic-character-Part-2#uo-getlife)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](DE-UO-Topic-character-Part-2#uo-getluck)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getmana"></a>
### [UO.GetMana](DE-UO-Topic-character-Part-2#uo-getmana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](DE-UO-Topic-character-Part-2#uo-getmaxhp)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](DE-UO-Topic-character-Part-2#uo-getmaxlife)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](DE-UO-Topic-character-Part-2#uo-getmaxmana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](DE-UO-Topic-character-Part-2#uo-getmaxstam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](DE-UO-Topic-character-Part-2#uo-getmaxstamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](DE-UO-Topic-character-Part-2#uo-getmaxweight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](DE-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](DE-UO-Topic-character-Part-3#uo-getstam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](DE-UO-Topic-character-Part-3#uo-getstamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](DE-UO-Topic-character-Part-3#uo-getstatus)

[Charakter](DE-UO-Topic-character)

p>Sendet eine Anfrage über den Zustand der Kreatur.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](DE-UO-Topic-character-Part-3#uo-getstrength)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](DE-UO-Topic-character-Part-3#uo-getweight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](DE-UO-Topic-character-Part-3#uo-hp)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](DE-UO-Topic-character-Part-3#uo-intelligence)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](DE-UO-Topic-mobiles#uo-isnpc)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt true zurück, wenn das angegebene Objekt ein Mobilgerät (NPC oder Spielercharakter) ist, andernfalls false.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](DE-UO-Topic-character-Part-3#uo-laststatusx)

[Charakter](DE-UO-Topic-character)

Gibt die Spiel-X-Koordinate des als LastStatus gespeicherten Objekts zurück. Dies ist nicht die Koordinate des Statusfensters auf dem Bildschirm.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](DE-UO-Topic-character-Part-3#uo-laststatusy)

[Charakter](DE-UO-Topic-character)

Gibt die Spiel-Y-Koordinate des Objekts LastStatus zurück; nicht die Position des Statusfensters.

<a id="api-uo-life"></a>
### [UO.Life](DE-UO-Topic-character-Part-3#uo-life)

[Charakter](DE-UO-Topic-character)

Dies ist eigentlich ein Aufruf von GetHP mit dem Self-Parameter.

<a id="api-uo-luck"></a>
### [UO.Luck](DE-UO-Topic-character-Part-3#uo-luck)

[Charakter](DE-UO-Topic-character)

Gibt den aktuellen Glückswert des Charakters (Luck) zurück (aus erweiterten Statusinformationen).

<a id="api-uo-mana"></a>
### [UO.Mana](DE-UO-Topic-character-Part-3#uo-mana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](DE-UO-Topic-character-Part-3#uo-maxhp)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](DE-UO-Topic-character-Part-3#uo-maxlife)

[Charakter](DE-UO-Topic-character)

Für Mobiltelefone verwenden Sie GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](DE-UO-Topic-character-Part-3#uo-maxmana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](DE-UO-Topic-character-Part-3#uo-maxstam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](DE-UO-Topic-character-Part-4#uo-maxstamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](DE-UO-Topic-character-Part-4#uo-maxweight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](DE-UO-Topic-character-Part-4#uo-setarstatus)

[Charakter](DE-UO-Topic-character)

Aktiviert oder deaktiviert die automatische Wiederverbindung für den aktuellen Charakter.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](DE-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](DE-UO-Topic-character-Part-4#uo-stam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](DE-UO-Topic-character-Part-4#uo-stamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](DE-UO-Topic-character-Part-4#uo-strength)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](DE-UO-Topic-character-Part-5#uo-weight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
