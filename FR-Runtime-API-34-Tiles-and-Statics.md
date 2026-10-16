[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# Runtime API — Silencieux et statique

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](FR-UO-Topic-world-geometry#uo-adduserstatic)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est utilisé pour la vérification des obstacles locaux par Pathfinder ; l'objet n'est pas créé sur le serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs héritées et n'ajoute pas de statique au pathfinder.


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](FR-UO-Topic-world-geometry#uo-clearuserstatics)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](FR-UO-Topic-world-geometry#uo-getlandscapetile)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit le terrain d'une cellule de la carte actuelle.


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](FR-UO-Topic-world-geometry#uo-getlandtileat)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](FR-UO-Topic-world-geometry#uo-getlandtiledata)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit l'enregistrement de référence foncière étendu à partir des données de tuiles.


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](FR-UO-Topic-world-geometry#uo-getstaticart)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Obtient une seule image graphique à partir des fichiers graphiques Ultima Online installés et la renvoie en mémoire au format BMP. Utile pour vérifier vos ressources de jeu, la taille des icônes, lire la couleur des pixels et comparer les versions colorées d'un élément. La commande elle-même n'ouvre pas de fenêtre, n'enregistre pas de fichier et ne recherche pas d'éléments dans le monde.


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](FR-UO-Topic-world-geometry#uo-getstatictileat)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie un enregistrement étendu d'un enregistrement au-dessus du sol de la cellule sélectionnée.


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](FR-UO-Topic-world-geometry#uo-getstatictiledata)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit l'entrée de référence étendue statique graphic à partir de TileData.


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](FR-UO-Topic-world-geometry#uo-getstatictiles)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](FR-UO-Topic-world-geometry#uo-gettileflags)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit le masque de bits de propriété graphic à partir de l'entrée de données de tuile.


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](FR-UO-Topic-world-geometry#uo-gettileheight)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit la hauteur graphic à partir de l'entrée de données de tuile.


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](FR-UO-Topic-world-geometry#uo-gettilename)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit le nom graphic à partir de l'entrée de données de tuile.


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](FR-UO-Topic-world-geometry#uo-gettilexym)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée.


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](FR-UO-Topic-world-geometry#uo-getuserstatic)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit un enregistrement statique utilisateur enregistré.


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](FR-UO-Topic-world-geometry#uo-getuserstatics)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit l'état.UserStatics.


<a id="api-uo-infotile"></a>
### [UO.InfoTile](FR-UO-Topic-diagnostics-introspection#uo-infotile)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Sans arguments, permet la sélection d'une tuile terrestre ou statique et révèle des informations sur la tuile sélectionnée. Un objet ou un personnage n’est pas considéré comme une telle tuile. Le formulaire avec les coordonnées affiche des informations sur la cellule de la carte actuelle dans le journal ; sans sélection interactive, les coordonnées du personnage sont utilisées.

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](FR-UO-Topic-world-geometry-Part-2#uo-isminetile)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](FR-UO-Topic-world-geometry-Part-2#uo-istreetile)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](FR-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.


<a id="api-uo-lasttile"></a>
### [UO.LastTile](FR-UO-Topic-targeting#uo-lasttile)

[Targeting](FR-UO-Topic-targeting)

Lit la dernière cible de tuile enregistrée.


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](FR-UO-Topic-world-geometry-Part-2#uo-privategettile)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Recherche le premier graphic dans la plage donnée dans la cellule locale.


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](FR-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit les enregistrements statiques plats de la carte actuelle dans la cellule.


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](FR-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie la présence de ID dans les enregistrements statiques utilisateur.
