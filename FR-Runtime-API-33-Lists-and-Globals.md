[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Listes et globales

## Variables globales partagées et persistantes


Les deux formes de `UO.SetGlobal` et `UO.GetGlobal` utilisent un stockage persistant commun entre processus. Les scripts, macros C# et commandes de chat de tous les profils Manager, Full_Client et Client voient les mêmes valeurs.

Manager le conserve dans `Manager/Game Manager/CSharp/globals.json`. Un client autonome utilise le dossier `Manager` voisin s'il existe, sinon `<dossier client>/Game Manager/CSharp/globals.json`. Les écritures sont atomiques et chaque lecture obtient des données récentes.

La casse des clés est significative. La forme courte et `(globalRegion, varName)` sont des clés distinctes dans le même stockage. Une clé absente renvoie `"N/A"` dans les deux formes ; un checkpoint ne peut pas annuler une valeur plus récente d'un autre profil.


[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](FR-UO-Topic-search#uo-clearbadlocationlist)

[Rechercher](FR-UO-Topic-search)

Supprime toutes les paires enregistrées par SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](FR-UO-Topic-search#uo-clearbadobjectlist)

[Rechercher](FR-UO-Topic-search)

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie la valeur de la variable globale VarName à partir du GlobalRegion spécifié.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](FR-UO-Topic-profiles-configuration#uo-glistclear)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Efface toute la liste temporaire avant une nouvelle série d'actions.


<a id="api-uo-glistget"></a>
### [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Lit une valeur dans une liste temporaire par nom de règle ou de compteur.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](FR-UO-Topic-profiles-configuration#uo-glistposname)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Lit le nom de l'enregistrement par sa position pour énumérer les règles.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](FR-UO-Topic-profiles-configuration#uo-glistposvalue)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Lit la valeur d'une entrée par position, telle que graphic, à partir d'une liste pré-remplie.


<a id="api-uo-glistset"></a>
### [UO.GListSet](FR-UO-Topic-profiles-configuration#uo-glistset)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](FR-UO-Topic-profiles-configuration#uo-glistsize)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](FR-UO-Topic-party#uo-partymemberslist)

[Groupe](FR-UO-Topic-party)

Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Définit la valeur d'une variable globale dans la portée spécifiée.


[UO.SetGlobalShared](FR-API-UO-SetGlobalShared)


[UO.GetGlobalShared](FR-API-UO-GetGlobalShared)
