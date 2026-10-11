[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Listes et globales

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](FR-UO-Topic-search#uo-clearbadlocationlist)

[Rechercher](FR-UO-Topic-search)

Efface la liste des points infranchissables utilisés par Pathfinder.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](FR-UO-Topic-search#uo-clearbadobjectlist)

[Rechercher](FR-UO-Topic-search)

Efface la liste des objets infranchissables utilisés par Pathfinder.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie la valeur de la variable globale VarName à partir du GlobalRegion spécifié.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](FR-UO-Topic-profiles-configuration#uo-glistclear)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Efface la liste locale des paires nom/valeur pour le runtime donné. N'efface pas les conteneurs de jeu ou les variables globales d'autres processus.

<a id="api-uo-glistget"></a>
### [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie une valeur par nom à partir de la GList locale, en comparant les noms sans tenir compte de la casse. S'il n'y a pas de nom, renvoie 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](FR-UO-Topic-profiles-configuration#uo-glistposname)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie le nom de l'élément GList à l'index de 0. Un index inaccessible renvoie une chaîne vide.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](FR-UO-Topic-profiles-configuration#uo-glistposvalue)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie la valeur de l'élément GList à l'index de 0. Un index inaccessible renvoie 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](FR-UO-Topic-profiles-configuration#uo-glistset)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Ajoute une paire nom/valeur à la GList locale ou remplace la valeur d'un nom existant. La comparaison de noms ne respecte pas la casse.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](FR-UO-Topic-profiles-configuration#uo-glistsize)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie le nombre de paires nom/valeur dans la GList locale.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](FR-UO-Topic-party#uo-partymemberslist)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Définit la valeur d'une variable globale dans la portée spécifiée.
