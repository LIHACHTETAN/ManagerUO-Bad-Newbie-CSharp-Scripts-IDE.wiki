[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Runtime API - Gestion des clients

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-click"></a>
### [UO.Click](FR-UO-Topic-mouse-keyboard#uo-click)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Effectue un simple clic (à ne pas confondre avec l'utilisation d'un réticule) sur un objet, ce qui fait généralement apparaître le nom de l'objet.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](FR-UO-Topic-items#uo-clickonobject)

[Objets](FR-UO-Topic-items)

Envoie un simple clic sur un objet avec l'ObjID spécifié.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](FR-UO-Topic-client-ui#uo-clienthide)

[Client UI](FR-UO-Topic-client-ui)

Entraîne le masquage local du serial spécifié via le pont client. Renvoie 1 après l'appel, donc ce résultat ne prouve pas que l'objet existait ou était masqué. Pour une sélection interactive, utilisez Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](FR-UO-Topic-client-ui#uo-hide)

[Client UI](FR-UO-Topic-client-ui)

Sans argument, permet à un réticule de masquer localement un élément ou un personnage. Hide(serial) masque l'objet chargé spécifié côté client. Vous ne pouvez pas vous cacher. L'objet serveur n'est pas supprimé, la compétence Masquage n'est pas appliquée ; les mises à jour du serveur peuvent rendre l'objet à nouveau visible.

<a id="api-uo-lclick"></a>
### [UO.LClick](FR-UO-Topic-mouse-keyboard#uo-lclick)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Déplace le pointeur vers x,y et émule un simple/double clic gauche/droite en fonction du nom de la commande. Les coordonnées font référence à la fenêtre client et non aux cellules du monde du jeu.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](FR-UO-Topic-mouse-keyboard#uo-ldblclick)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Déplace le pointeur vers x,y et émule un simple/double clic gauche/droite en fonction du nom de la commande. Les coordonnées font référence à la fenêtre client et non aux cellules du monde du jeu.

<a id="api-uo-rclick"></a>
### [UO.RClick](FR-UO-Topic-mouse-keyboard#uo-rclick)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Déplace le pointeur vers x,y et émule un simple/double clic gauche/droite en fonction du nom de la commande. Les coordonnées font référence à la fenêtre client et non aux cellules du monde du jeu.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](FR-UO-Topic-mouse-keyboard#uo-rdblclick)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Déplace le pointeur vers x,y et émule un simple/double clic gauche/droite en fonction du nom de la commande. Les coordonnées font référence à la fenêtre client et non aux cellules du monde du jeu.
