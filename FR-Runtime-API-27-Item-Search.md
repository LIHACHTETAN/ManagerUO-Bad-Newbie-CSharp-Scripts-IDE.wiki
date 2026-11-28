[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Objets cachés

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](FR-UO-Topic-search#uo-addfindlist)

[Rechercher](FR-UO-Topic-search)

Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList. L'ensemble permet de rechercher à plusieurs reprises plusieurs types d'objets ou de mobiles et de définir la priorité des types par ordre d'addition.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](FR-UO-Topic-search#uo-clearfindlist)

[Rechercher](FR-UO-Topic-search)

Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](FR-UO-Topic-search#uo-deletefindlist)

[Rechercher](FR-UO-Topic-search)

Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié. Vous permet de supprimer un type d'élément ou un hue spécifique, tout en conservant le reste des règles définies.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype)

[Rechercher](FR-UO-Topic-search)

Trouve le mobile chargé le plus proche avec l'un des corps graphic donnés. Utilisé pour rechercher un type spécifique de créature. Cette équipe ne recherche pas d'objets dans le coffre ou au sol : elle nécessite FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord)

[Rechercher](FR-UO-Topic-search)

Recherche les objets du monde chargés sur une tuile X/Y exacte de la carte actuelle.


<a id="api-uo-findcount"></a>
### [UO.FindCount](FR-UO-Topic-search#uo-findcount)

[Rechercher](FR-UO-Topic-search)

Lit le nombre de un dans la pile spécifiée si ID est passé. La forme sans arguments conserve une signification particulière : le nombre d'objets de la dernière recherche.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](FR-UO-Topic-search#uo-findfullquantity)

[Rechercher](FR-UO-Topic-search)

Lit le nombre total d'unités dans le dernier instantané de recherche.


<a id="api-uo-findlist"></a>
### [UO.FindList](FR-UO-Topic-search#uo-findlist)

[Rechercher](FR-UO-Topic-search)

Recherche des éléments téléchargés ou des mobiles sur plusieurs type/hue. Renvoie le premier serial sous forme de chaîne et stocke l'intégralité du résultat ordonné pour FindItem, FindCount et GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](FR-UO-Topic-search-Part-2#uo-findman)

[Rechercher](FR-UO-Topic-search)

Trouve un serial par notoriété, distance, hauteur, corps et hue. Utilisé pour présélectionner une cible sans attaque automatique.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](FR-UO-Topic-search-Part-2#uo-findnotoriety)

[Rechercher](FR-UO-Topic-search)

Recherche un autre mobile un par un body/type et une notoriété autorisée. Convient lorsque vous avez besoin d’un certain type de personnage avec la bonne attitude ; les formes avancées vous permettent de contraindre le rayon, la hauteur et hue. Il ne s'agit que d'une sélection d'objet, pas d'une attaque.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](FR-UO-Topic-search-Part-2#uo-findquantity)

[Rechercher](FR-UO-Topic-search)

Lit la quantité actuelle dans le premier résultat de recherche.


<a id="api-uo-findtype"></a>
### [UO.FindType](FR-UO-Topic-search-Part-2#uo-findtype)

[Rechercher](FR-UO-Topic-search)

Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le résultat est la chaîne hexadécimale serial de l'objet sélectionné ; une chaîne vide signifie aucune correspondance. La commande elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et n'attaque pas la cible trouvée.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](FR-UO-Topic-search-Part-2#uo-findtypeex)

[Rechercher](FR-UO-Topic-search)

Recherche un graphique et une couleur dans un conteneur ou au sol et renvoie celui trouvé ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](FR-UO-Topic-search-Part-2#uo-findvertical)

[Rechercher](FR-UO-Topic-search)

Lit ou modifie la différence de hauteur autorisée dans la recherche par défaut.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](FR-UO-Topic-search-Part-2#uo-getfindedlist)

[Rechercher](FR-UO-Topic-search)

Crée une copie de la liste ID de la dernière recherche normale.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](FR-UO-Topic-search-Part-2#uo-infofindlist)

[Rechercher](FR-UO-Topic-search)

Imprime le contenu de la liste locale AddFindList séparé par |. Ne lance pas de recherche d'objets cachés.
