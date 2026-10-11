[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Exécution API — Identification

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](FR-UO-Topic-character#uo-charactertitle)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-charname"></a>
### [UO.CharName](FR-UO-Topic-character#uo-charname)

[Personnage](FR-UO-Topic-character)

Renvoie le nom du personnage actuel.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](FR-UO-Topic-character#uo-chartitle)

[Personnage](FR-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](FR-UO-Topic-character-Part-2#uo-getrace)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getsex"></a>
### [UO.GetSex](FR-UO-Topic-character-Part-2#uo-getsex)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-info"></a>
### [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Sans argument, permet au ciblage local de sélectionner un élément ou un personnage chargé. Après la sélection, la fenêtre C# Object Information s'ouvre et affiche les informations dans le journal. Le formulaire Info(serial) affiche immédiatement le texte sur l'objet spécifié dans le journal et n'ouvre pas l'inspecteur. Si la sélection interactive n'est pas disponible, le formulaire sans argument utilise lasttarget. Pour les tuiles terrestres et statiques, utilisez InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](FR-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Enregistre la couleur de l'objet au format hexadécimal 0xHHHH. Sans argument, lasttarget est utilisé ; il n'y a pas de valeur de retour.

<a id="api-uo-race"></a>
### [UO.Race](FR-UO-Topic-character-Part-3#uo-race)

[Personnage](FR-UO-Topic-character)

Renvoie la race du personnage sous forme de valeur numérique (à partir des informations d'état étendues).

<a id="api-uo-sex"></a>
### [UO.Sex](FR-UO-Topic-character-Part-4#uo-sex)

[Personnage](FR-UO-Topic-character)

Renvoie le sexe du personnage actuel.
