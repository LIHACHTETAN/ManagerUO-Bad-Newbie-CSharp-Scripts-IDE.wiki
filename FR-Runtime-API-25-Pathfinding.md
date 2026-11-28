[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Recherche d'itinéraire

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](FR-UO-Topic-movement#uo-movexy)

[Mouvement](FR-UO-Topic-movement)

Déplace le personnage vers X/Y avec cinq paramètres requis et attend le résultat. Après les cinq arguments obligatoires, jusqu’à huit arguments facultatifs peuvent être ajoutés dans l’ordre indiqué.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](FR-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit le chemin du fichier source de démarrage actif.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Enregistre la chaîne de chemin mulPath au moment de l'exécution.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](FR-UO-Topic-client-connection#uo-shardpath)

[Client et connexion](FR-UO-Topic-client-connection)

Lit le chemin du profil actuel.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](FR-UO-Topic-profiles-configuration#uo-clientpath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie le répertoire d'installation/exécutable du client.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](FR-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie le répertoire du profil client actuel.


<a id="api-uo-track"></a>
### [UO.Track](FR-UO-Topic-skills#uo-track)

[Compétences](FR-UO-Topic-skills)

Crée ou supprime une flèche locale vers les coordonnées. Aide à marquer le lieu de retour. Ne déclenche pas la compétence Pistage, ne recherche pas de créatures et ne déplace pas le personnage.

[UO.LimitMove](FR-API-UO-LimitMove) — Limite de distance du déplacement. UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
