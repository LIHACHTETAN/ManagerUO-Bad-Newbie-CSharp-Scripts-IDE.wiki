[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Statistiques des personnages

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-armor"></a>
### [UO.Armor](FR-UO-Topic-character#uo-armor)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](FR-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](FR-UO-Topic-client-ui)

Cible enregistrée par le client des mises à jour : actionIndex=1 - LastTarget, 2 - LastAttack, 3 - les deux. D'autres valeurs signalent une erreur. La mise à jour de l'étiquette elle-même n'attaque ni ne répond à la cible du serveur.

<a id="api-uo-dex"></a>
### [UO.Dex](FR-UO-Topic-character#uo-dex)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](FR-UO-Topic-character#uo-dexterity)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](FR-UO-Topic-character#uo-getarmor)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](FR-UO-Topic-character#uo-getarstatus)

[Personnage](FR-UO-Topic-character)

Renvoie l'état de reconnexion automatique pour le caractère actuel : true - activé, false - désactivé.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](FR-UO-Topic-client-connection#uo-getcharslistforshard)

[Client et connexion](FR-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](FR-UO-Topic-character#uo-getdexterity)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](FR-UO-Topic-character-Part-2#uo-gethp)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](FR-UO-Topic-character-Part-2#uo-getintelligence)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](FR-UO-Topic-character-Part-2#uo-getlife)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](FR-UO-Topic-character-Part-2#uo-getluck)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getmana"></a>
### [UO.GetMana](FR-UO-Topic-character-Part-2#uo-getmana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](FR-UO-Topic-character-Part-2#uo-getmaxhp)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](FR-UO-Topic-character-Part-2#uo-getmaxlife)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](FR-UO-Topic-character-Part-2#uo-getmaxmana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](FR-UO-Topic-character-Part-2#uo-getmaxstam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](FR-UO-Topic-character-Part-2#uo-getmaxstamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](FR-UO-Topic-character-Part-2#uo-getmaxweight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](FR-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](FR-UO-Topic-character-Part-3#uo-getstam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](FR-UO-Topic-character-Part-3#uo-getstamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](FR-UO-Topic-character-Part-3#uo-getstatus)

[Personnage](FR-UO-Topic-character)

p>Envoie une requête sur l'état de la créature.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](FR-UO-Topic-character-Part-3#uo-getstrength)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](FR-UO-Topic-character-Part-3#uo-getweight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](FR-UO-Topic-character-Part-3#uo-hp)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](FR-UO-Topic-character-Part-3#uo-intelligence)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](FR-UO-Topic-mobiles#uo-isnpc)

[Personnages et créatures](FR-UO-Topic-mobiles)

Renvoie true si l'objet spécifié est un mobile (NPC ou un personnage joueur), false sinon.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](FR-UO-Topic-character-Part-3#uo-laststatusx)

[Personnage](FR-UO-Topic-character)

Renvoie la coordonnée X du jeu de l'objet stocké sous LastStatus. Ce n'est pas la coordonnée de la fenêtre d'état sur l'écran.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](FR-UO-Topic-character-Part-3#uo-laststatusy)

[Personnage](FR-UO-Topic-character)

Renvoie la coordonnée Y du jeu de l'objet LastStatus ; pas la position de la fenêtre d'état.

<a id="api-uo-life"></a>
### [UO.Life](FR-UO-Topic-character-Part-3#uo-life)

[Personnage](FR-UO-Topic-character)

Il s'agit en fait d'un appel à GetHP avec le paramètre Self.

<a id="api-uo-luck"></a>
### [UO.Luck](FR-UO-Topic-character-Part-3#uo-luck)

[Personnage](FR-UO-Topic-character)

Renvoie la valeur de chance actuelle du personnage (Luck) (à partir des informations d'état étendues).

<a id="api-uo-mana"></a>
### [UO.Mana](FR-UO-Topic-character-Part-3#uo-mana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](FR-UO-Topic-character-Part-3#uo-maxhp)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](FR-UO-Topic-character-Part-3#uo-maxlife)

[Personnage](FR-UO-Topic-character)

mobiles, utilisez GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](FR-UO-Topic-character-Part-3#uo-maxmana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](FR-UO-Topic-character-Part-3#uo-maxstam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](FR-UO-Topic-character-Part-4#uo-maxstamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](FR-UO-Topic-character-Part-4#uo-maxweight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](FR-UO-Topic-character-Part-4#uo-setarstatus)

[Personnage](FR-UO-Topic-character)

Active ou désactive la reconnexion automatique pour le personnage actuel.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](FR-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](FR-UO-Topic-character-Part-4#uo-stam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](FR-UO-Topic-character-Part-4#uo-stamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](FR-UO-Topic-character-Part-4#uo-strength)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](FR-UO-Topic-character-Part-5#uo-weight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
