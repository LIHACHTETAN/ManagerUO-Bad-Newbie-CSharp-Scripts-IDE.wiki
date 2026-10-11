[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Statistiques des personnages

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-armor"></a>
### [UO.Armor](FR-API-UO-Armor)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](FR-API-UO-CharPrint)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](FR-API-UO-ClientMarkChar)

[Client UI](FR-UO-Topic-client-ui)

Cible enregistrée par le client des mises à jour : actionIndex=1 - LastTarget, 2 - LastAttack, 3 - les deux. D'autres valeurs signalent une erreur. La mise à jour de l'étiquette elle-même n'attaque ni ne répond à la cible du serveur.

<a id="api-uo-dex"></a>
### [UO.Dex](FR-API-UO-Dex)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](FR-API-UO-Dexterity)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](FR-API-UO-GetArmor)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](FR-API-UO-GetARStatus)

[Personnage](FR-UO-Topic-character)

Renvoie l'état de reconnexion automatique pour le caractère actuel : true - activé, false - désactivé.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](FR-API-UO-GetCharsListForShard)

[Client et connexion](FR-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](FR-API-UO-GetDexterity)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](FR-API-UO-GetHP)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](FR-API-UO-GetIntelligence)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](FR-API-UO-GetLife)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](FR-API-UO-GetLuck)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getmana"></a>
### [UO.GetMana](FR-API-UO-GetMana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](FR-API-UO-GetMaxHP)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](FR-API-UO-GetMaxLife)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](FR-API-UO-GetMaxMana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](FR-API-UO-GetMaxStam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](FR-API-UO-GetMaxStamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](FR-API-UO-GetMaxWeight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](FR-API-UO-GetPauseScriptOnDisconnectStatus)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](FR-API-UO-GetStam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](FR-API-UO-GetStamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](FR-API-UO-GetStatus)

[Personnage](FR-UO-Topic-character)

p>Envoie une requête sur l'état de la créature.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](FR-API-UO-GetStrength)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](FR-API-UO-GetWeight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](FR-API-UO-HP)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](FR-API-UO-Intelligence)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](FR-API-UO-IsNpc)

[Personnages et créatures](FR-UO-Topic-mobiles)

Renvoie true si l'objet spécifié est un mobile (NPC ou un personnage joueur), false sinon.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](FR-API-UO-LastStatusX)

[Personnage](FR-UO-Topic-character)

Renvoie la coordonnée X du jeu de l'objet stocké sous LastStatus. Ce n'est pas la coordonnée de la fenêtre d'état sur l'écran.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](FR-API-UO-LastStatusY)

[Personnage](FR-UO-Topic-character)

Renvoie la coordonnée Y du jeu de l'objet LastStatus ; pas la position de la fenêtre d'état.

<a id="api-uo-life"></a>
### [UO.Life](FR-API-UO-Life)

[Personnage](FR-UO-Topic-character)

Il s'agit en fait d'un appel à GetHP avec le paramètre Self.

<a id="api-uo-luck"></a>
### [UO.Luck](FR-API-UO-Luck)

[Personnage](FR-UO-Topic-character)

Renvoie la valeur de chance actuelle du personnage (Luck) (à partir des informations d'état étendues).

<a id="api-uo-mana"></a>
### [UO.Mana](FR-API-UO-Mana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](FR-API-UO-MaxHP)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](FR-API-UO-MaxLife)

[Personnage](FR-UO-Topic-character)

mobiles, utilisez GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](FR-API-UO-MaxMana)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](FR-API-UO-MaxStam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](FR-API-UO-MaxStamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](FR-API-UO-MaxWeight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](FR-API-UO-SetARStatus)

[Personnage](FR-UO-Topic-character)

Active ou désactive la reconnexion automatique pour le personnage actuel.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](FR-API-UO-SetPauseScriptOnDisconnectStatus)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](FR-API-UO-Stam)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](FR-API-UO-Stamina)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](FR-API-UO-Strength)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](FR-API-UO-Weight)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
