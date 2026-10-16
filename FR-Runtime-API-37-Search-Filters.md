[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Filtres de recherche

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](FR-UO-Topic-speech-chat#uo-addchatuserignore)

[Discours et discussion](FR-UO-Topic-speech-chat)

Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](FR-UO-Topic-gumps#uo-addgumpignorebyid)

[Fenêtres Gump](FR-UO-Topic-gumps)

Ajoute le Gump numérique ID à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](FR-UO-Topic-gumps#uo-addgumpignorebyserial)

[Fenêtres Gump](FR-UO-Topic-gumps)

Ajoute serial gump à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](FR-UO-Topic-search#uo-addignorelist)

[Rechercher](FR-UO-Topic-search)

Prépare un ensemble nommé d'éléments qui doivent être ignorés lors de la recherche : par exemple, ne sélectionnez pas l'or ou ne sélectionnez pas les éléments d'une certaine couleur. La règle est spécifiée par type et hue, elle s'applique donc à tous les objets appropriés, y compris ceux qui sont apparus plus tard. Après le réglage, activez la numérotation via SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](FR-UO-Topic-journal#uo-addjournalignore)

[Journal](FR-UO-Topic-journal)

Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](FR-UO-Topic-speech-chat#uo-clearchatuserignore)

[Discours et discussion](FR-UO-Topic-speech-chat)

Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](FR-UO-Topic-gumps#uo-cleargumpsignore)

[Fenêtres Gump](FR-UO-Topic-gumps)

Efface les deux ensembles de runtime gump ID et gump serial ignorés.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](FR-UO-Topic-search#uo-clearignorelist)

[Rechercher](FR-UO-Topic-search)

Réinitialise les exceptions de recherche. Avec un nom - un seul ensemble type/hue. Aucun argument - tous les ensembles nommés et tous les serial ajoutés via Ignore. Il est utile de démarrer un nouveau tri avec des règles claires.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](FR-UO-Topic-journal#uo-clearjournalignore)

[Journal](FR-UO-Topic-journal)

Supprime tous les filtres de texte JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](FR-UO-Topic-search#uo-deleteignorelist)

[Rechercher](FR-UO-Topic-search)

Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient. À utiliser lorsqu'un type ou un hue particulier doit être autorisé à nouveau dans la recherche, en conservant les autres exceptions.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](FR-UO-Topic-search-Part-2#uo-getignorelist)

[Rechercher](FR-UO-Topic-search)

Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de AddIgnoreList ne sont pas incluses dans ce tableau.


<a id="api-uo-ignore"></a>
### [UO.Ignore](FR-UO-Topic-search-Part-2#uo-ignore)

[Rechercher](FR-UO-Topic-search)

Ajoute ou supprime serial de la liste des ignorés de recherche normale.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](FR-UO-Topic-search-Part-2#uo-ignoreoff)

[Rechercher](FR-UO-Topic-search)

Supprime un serial de la liste des ignorés normaux.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](FR-UO-Topic-search-Part-2#uo-ignorereset)

[Rechercher](FR-UO-Topic-search)

Efface la liste normale des serial ignorés.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](FR-UO-Topic-search-Part-2#uo-selectignorelist)

[Rechercher](FR-UO-Topic-search)

Active/désactive le filtre de recherche nommé actif. Il est utile de modifier l'ensemble des exceptions entre l'exploration, le tri et le ciblage sans supprimer les règles enregistrées. Cette commande n'effectue pas la recherche elle-même.
