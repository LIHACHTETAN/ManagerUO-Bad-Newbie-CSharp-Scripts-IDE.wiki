[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Laufzeit API – Charakterstatistiken

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-armor"></a>
### [UO.Armor](DE-API-UO-Armor)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](DE-API-UO-CharPrint)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](DE-API-UO-ClientMarkChar)

[Client UI](DE-UO-Topic-client-ui)

Aktualisiert das vom Client gespeicherte Ziel: actionIndex=1 – LastTarget, 2 – LastAttack, 3 – beide. Andere Werte melden einen Fehler. Das Label-Update selbst greift das Serverziel nicht an und reagiert nicht darauf.

<a id="api-uo-dex"></a>
### [UO.Dex](DE-API-UO-Dex)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](DE-API-UO-Dexterity)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](DE-API-UO-GetArmor)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](DE-API-UO-GetARStatus)

[Charakter](DE-UO-Topic-character)

Gibt den Status der automatischen Wiederverbindung für das aktuelle Zeichen zurück: true – aktiviert, false – deaktiviert.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](DE-API-UO-GetCharsListForShard)

[Client & Verbindung](DE-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](DE-API-UO-GetDexterity)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](DE-API-UO-GetHP)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](DE-API-UO-GetIntelligence)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](DE-API-UO-GetLife)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](DE-API-UO-GetLuck)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getmana"></a>
### [UO.GetMana](DE-API-UO-GetMana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](DE-API-UO-GetMaxHP)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](DE-API-UO-GetMaxLife)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](DE-API-UO-GetMaxMana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](DE-API-UO-GetMaxStam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](DE-API-UO-GetMaxStamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](DE-API-UO-GetMaxWeight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](DE-API-UO-GetPauseScriptOnDisconnectStatus)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](DE-API-UO-GetStam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](DE-API-UO-GetStamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](DE-API-UO-GetStatus)

[Charakter](DE-UO-Topic-character)

p>Sendet eine Anfrage über den Zustand der Kreatur.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](DE-API-UO-GetStrength)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](DE-API-UO-GetWeight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](DE-API-UO-HP)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](DE-API-UO-Intelligence)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](DE-API-UO-IsNpc)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt true zurück, wenn das angegebene Objekt ein Mobilgerät (NPC oder Spielercharakter) ist, andernfalls false.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](DE-API-UO-LastStatusX)

[Charakter](DE-UO-Topic-character)

Gibt die Spiel-X-Koordinate des als LastStatus gespeicherten Objekts zurück. Dies ist nicht die Koordinate des Statusfensters auf dem Bildschirm.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](DE-API-UO-LastStatusY)

[Charakter](DE-UO-Topic-character)

Gibt die Spiel-Y-Koordinate des Objekts LastStatus zurück; nicht die Position des Statusfensters.

<a id="api-uo-life"></a>
### [UO.Life](DE-API-UO-Life)

[Charakter](DE-UO-Topic-character)

Dies ist eigentlich ein Aufruf von GetHP mit dem Self-Parameter.

<a id="api-uo-luck"></a>
### [UO.Luck](DE-API-UO-Luck)

[Charakter](DE-UO-Topic-character)

Gibt den aktuellen Glückswert des Charakters (Luck) zurück (aus erweiterten Statusinformationen).

<a id="api-uo-mana"></a>
### [UO.Mana](DE-API-UO-Mana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](DE-API-UO-MaxHP)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](DE-API-UO-MaxLife)

[Charakter](DE-UO-Topic-character)

Für Mobiltelefone verwenden Sie GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](DE-API-UO-MaxMana)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](DE-API-UO-MaxStam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](DE-API-UO-MaxStamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](DE-API-UO-MaxWeight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](DE-API-UO-SetARStatus)

[Charakter](DE-UO-Topic-character)

Aktiviert oder deaktiviert die automatische Wiederverbindung für den aktuellen Charakter.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](DE-API-UO-SetPauseScriptOnDisconnectStatus)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](DE-API-UO-Stam)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](DE-API-UO-Stamina)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](DE-API-UO-Strength)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](DE-API-UO-Weight)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
