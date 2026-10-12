[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API - Monde et client

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](FR-UO-Topic-client-ui#uo-activatehandle)

[Client UI](FR-UO-Topic-client-ui)

Demande à Windows/SDL d'amener la fenêtre client actuelle au premier plan. Il n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément, d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de fenêtres.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](FR-UO-Topic-multis-houses#uo-getmultiallparts)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](FR-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Recherche tous les ClassicUO house/multi actuellement chargés et renvoie les composants situés sur la tuile world demandée. Chaque composant utilise la même disposition que `GetMultiAllParts` :

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](FR-UO-Topic-multis-houses#uo-getmultis)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Renvoie un tableau serial d'objets du monde chargés pour lesquels le client définit IsHouse. Il s'agit d'un tableau d'identifiants numériques, pas d'entrées Pascal TMultiItem. Pour des multi-composants spécifiques, utilisez GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](FR-UO-Topic-world-geometry#uo-getworldcell)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie un tableau d'enregistrements d'éléments du monde terrestres, statiques et chargés dans la cellule x, y. Sans carte, la carte actuelle est utilisée. Chaque entrée décrit le type de calque, les propriétés serial, graphic, les coordonnées, la couleur et les données de tuile ; c'est un tableau d'enregistrements, pas une chaîne serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](FR-UO-Topic-search-Part-2#uo-getworlditems)

[Rechercher](FR-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](FR-UO-Topic-items-Part-2#uo-useworldobject)

[Objets](FR-UO-Topic-items)

Résout serial ou le nom enregistré, puis applique l'objet via UseObject (double-clic). UseWorldObject est un alias de UserObject. Il ne s’agit pas de la création d’un nouvel objet mondial.
