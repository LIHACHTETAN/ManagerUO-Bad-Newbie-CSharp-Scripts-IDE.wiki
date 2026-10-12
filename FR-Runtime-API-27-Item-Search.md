[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Objets cachés

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](FR-UO-Topic-search#uo-addfindlist)

[Rechercher](FR-UO-Topic-search)

Ajoute les propriétés de l'élément à rechercher à la liste spécifiée.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](FR-UO-Topic-search#uo-clearfindlist)

[Rechercher](FR-UO-Topic-search)

Efface l'ensemble de recherche spécifié.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](FR-UO-Topic-search#uo-deletefindlist)

[Rechercher](FR-UO-Topic-search)

Supprime les propriétés spécifiées du jeu de recherche spécifié.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype)

[Rechercher](FR-UO-Topic-search)

Recherche le CARACTÈRE chargé le plus proche (mobile) par un ou plusieurs body/graphic. Cette implémentation ne trie pas les objets, l'or et le contenu des conteneurs. Renvoie serial, ou 0 s'il n'y a aucun résultat. Accepte les arguments 2 à 32 : distance et jusqu'à 31 valeurs type ; un masque combiné dans une chaîne/un tableau est pris en charge. La distance et Ignore sont pris en compte, les résultats sont triés par distance et serial ; votre personnage n'est pas automatiquement exclu. Il ne s’agit pas d’un tableau de résultats.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord)

[Rechercher](FR-UO-Topic-search)

Recherche tous les objets aux coordonnées mondiales spécifiées ( X , Y ) et renvoie ID du dernier objet trouvé.

<a id="api-uo-findcount"></a>
### [UO.FindCount](FR-UO-Topic-search#uo-findcount)

[Rechercher](FR-UO-Topic-search)

Renvoie le nombre d'éléments trouvés depuis le dernier appel à FindType , FindTypeEx ou FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](FR-UO-Topic-search#uo-findfullquantity)

[Rechercher](FR-UO-Topic-search)

Renvoie le nombre total d'éléments trouvés depuis la dernière recherche, y compris le contenu des piles.

<a id="api-uo-findlist"></a>
### [UO.FindList](FR-UO-Topic-search#uo-findlist)

[Rechercher](FR-UO-Topic-search)

Résout la liste nommée créée dans l'état d'exécution, puis exécute le même Search Core utilisé par FindType/FindNotoriety. Le nom de la liste n'est pas traité comme un type string numérique.

<a id="api-uo-findman"></a>
### [UO.FindMan](FR-UO-Topic-search-Part-2#uo-findman)

[Rechercher](FR-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](FR-UO-Topic-search-Part-2#uo-findnotoriety)

[Rechercher](FR-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](FR-UO-Topic-search-Part-2#uo-findquantity)

[Rechercher](FR-UO-Topic-search)

Renvoie la taille de la pile (nombre) du dernier élément trouvé.

<a id="api-uo-findtype"></a>
### [UO.FindType](FR-UO-Topic-search-Part-2#uo-findtype)

[Rechercher](FR-UO-Topic-search)

Exécute le noyau de recherche partagé par rapport aux filtres type/couleur/conteneur demandés et aux filtres facultatifs de distance/notoriété/le plus proche. Ignore, FindDistance et FindVertical sont respectés lorsque la surcharge ne les remplace pas explicitement.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](FR-UO-Topic-search-Part-2#uo-findtypeex)

[Rechercher](FR-UO-Topic-search)

Recherche des objets avec le type ObjType et la couleur Color spécifiés dans le Container donné.

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](FR-UO-Topic-search-Part-2#uo-findvertical)

[Rechercher](FR-UO-Topic-search)

Obtient ou définit la tolérance verticale partagée utilisée par les opérations Search Core basées sur ground telles que `FindType`, `FindTypeEx` et `FindTypesArrayEx` lorsqu'une surcharge ne fournit pas sa propre limite Z explicite. La valeur de profil/d'exécution par défaut est **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](FR-UO-Topic-search-Part-2#uo-getfindedlist)

[Rechercher](FR-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](FR-UO-Topic-search-Part-2#uo-infofindlist)

[Rechercher](FR-UO-Topic-search)

Imprime le contenu de la liste locale AddFindList séparé par |. Ne lance pas de recherche d'objets cachés.
