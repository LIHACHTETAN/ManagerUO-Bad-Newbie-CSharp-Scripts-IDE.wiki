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

Lit les enregistrements d'un composant d'une maison.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](FR-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Lit les composants des maisons dans la cellule mondiale spécifiée.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](FR-UO-Topic-multis-houses#uo-getmultis)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Liste des objets chargés reconnus par le client comme home/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](FR-UO-Topic-world-geometry#uo-getworldcell)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](FR-UO-Topic-search-Part-2#uo-getworlditems)

[Rechercher](FR-UO-Topic-search)

Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](FR-UO-Topic-items-Part-2#uo-useworldobject)

[Objets](FR-UO-Topic-items)

Active serialOrName à GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas le nom graphic/type.
