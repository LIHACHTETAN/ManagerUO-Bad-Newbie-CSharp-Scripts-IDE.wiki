[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Catalogues : que peut-on préciser dans les paramètres

[Accueil](FR-Home) · [API par tâche](FR-UO-API-by-Topic) · [Toutes les commandes A–Z](FR-Runtime-API-Alphabetical-Index)

Choisissez ce que vous voulez faire. Le catalogue contient de vrais noms et significations ; suivez le lien vers la commande - sa syntaxe, ses paramètres, son résultat et ses exemples complets.

| Problème | Où aller | Que trouverez-vous |
| --- | --- | --- |
| Lancer un sort | [Tous les sorts](FR-Spell-Catalog) | 182 enregistrements de huit écoles, noms exacts, ID global, mots, réactifs et appel Cast |
| Choisissez une école de magie | [Magie](FR-Spells-Magery) · [Nécromancie](FR-Spells-Necromancy) · [Chevalerie](FR-Spells-Chivalry) · [Bushido](FR-Spells-Bushido) · [Ninjitsu](FR-Spells-Ninjitsu) · [Tissage de sorts](FR-Spells-Spellweaving) · [Mysticisme](FR-Spells-Mysticism) · [Maîtrise](FR-Spells-Mastery) | Liste séparée des écoles sélectionnées |
| Utiliser ou tester la compétence | [Compétences](FR-Skill-Catalog) | Tous les noms de dictionnaires UseSkill, les différences d'activation et de lecture, les index et les exemples |
| Acheter ou vendre des biens | [Listes des boutiques](FR-Shop-Lists) | Comment établir des règles, ouvrir un magasin et traiter une offre ; en quoi les règles diffèrent-elles de GetShopList |
| Sélectionnez un article ou un conteneur | [Objets](FR-UO-Topic-items) · [Objectifs](FR-UO-Topic-targeting) | Série, type, conteneurs et actions ciblées |
| Comprendre la constante ou la couche | [Constantes et valeurs spéciales](FR-Constants-and-Special-Values) | Couches d'équipement, noms d'objets, directions et valeurs spéciales |

## Des situations souvent incompréhensibles

- **Je veux me cacher :** [UseSkill("Masquage")](FR-UO-Topic-skills#uouseskill-1). Pour ce faire, n'ajoutez pas self, distance ou notoriété.
- **Je souhaite diriger la compétence vers un personnage :** [UseSkill](FR-UO-Topic-skills#uouseskill-1) prend un nom ; la cible prépare WaitTargetObject séparément.
- **Je souhaite utiliser un sort de mouvement :** [Cast](FR-UO-Topic-magic#uocast-1) prend le nom de [catalogue de sorts](FR-Spell-Catalog); Pour la rune, définissez [target](FR-UO-Topic-targeting#uowaittargetobject-1) séparément.
- **Je veux vérifier le vol :** [Flying](FR-UO-Topic-character#uoflying) lit le statut ; [ToggleFly](FR-UO-Topic-character-Part-4#uotogglefly) demande la commutation.
- **Je veux plusieurs notoriétés en même temps :** [FindNotoriety](FR-UO-Topic-search-Part-2#uofindnotoriety) explique le masque 5|6; Cast n'accepte pas de tels filtres.


[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)
