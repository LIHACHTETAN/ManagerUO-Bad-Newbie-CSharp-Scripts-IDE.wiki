[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Recherche d'itinéraire

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](FR-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie le chemin complet du fichier de script avec l'index ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](FR-UO-Topic-movement-Part-2#uo-newmovexy)

[Mouvement](FR-UO-Topic-movement)

Utilise la même recherche A* que MoveXY et renvoie 1 uniquement lorsqu'un point dans la tolérance spécifiée est atteint. Facultatif StepCallback - une chaîne avec le nom de la procédure/fonction ou 0 ; appelé après que les coordonnées ont réellement changé, le retour de 0 arrête le mouvement. Paramètres supplémentaires : délai d'attente en ms, maxSteps, maxDistance (0 - sans limitation supplémentaire), AccuracyZ (par défaut 255), avoidMobiles et openDoors (en cas d'omission, les paramètres d'exécution s'appliquent), stopOnStuck (par défaut 0). La tolérance XY est limitée à 0–20, Z à 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Stocke la chaîne mulPath dans cet état d'exécution. Ce champ n'est pas utilisé pour basculer les données du jeu : la commande ne recharge pas MUL et ne modifie pas settings.json. Configurez le chemin d'accès au jeu via la configuration du client.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](FR-UO-Topic-client-connection#uo-shardpath)

[Client et connexion](FR-UO-Topic-client-connection)

Renvoie le chemin du système de fichiers vers le répertoire de données d'application pour la partition.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](FR-UO-Topic-profiles-configuration#uo-clientpath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Un nom compatible pour le chemin d'installation du client ClassicUO actuel (bridge.ClientPath). Le chemin est lu à partir du client actuel.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](FR-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Un nom compatible pour le répertoire du profil ClassicUO actuel (bridge.CurrentProfilePath). Le chemin fait référence au profil ClassicUO actif.

<a id="api-uo-track"></a>
### [UO.Track](FR-UO-Topic-skills#uo-track)

[Compétences](FR-UO-Topic-skills)

Inclut une flèche de quête dans le client aux coordonnées spécifiées.
