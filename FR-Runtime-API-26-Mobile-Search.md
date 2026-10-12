[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Runtime API - Recherche de caractères

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](FR-UO-Topic-search#uo-findbynotoriety)

[Rechercher](FR-UO-Topic-search)

Recherche un personnage chargé par distance et masque de notoriété. Renvoie serial ou 0. Accepte les arguments 2 à 32 : distance et jusqu'à 31 valeurs de notoriété. Le masque peut également être transmis sous forme de chaîne ou de tableau ; Des filtres de recherche généraux sont appliqués.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](FR-UO-Topic-search-Part-2#uo-findmobile)

Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.

Les recherches chargent les mobiles ClassicUO avec des filtres d'état/plage/vertical/direction/genre de plus en plus étroits. La forme sans argument est équivalente à tous les filtres définis sur « tous ». Renvoie le mobile serial ou 0 sélectionné lorsqu'aucun mobile ne correspond.
