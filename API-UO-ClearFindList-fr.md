# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.

## Syntaxe exacte

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "loot". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés. Si l'argument est manquant, TOUTES les définitions AddFindList de ce runtime sont supprimées.

## Retour

Unit : aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas par rapport à TRUE/1. L'état des définitions peut être déduit par UO.InfoFindList(); la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- Les définitions sont dans l'état de script donné runtime. Indépendant autre runtime a son propre ensemble ; La fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre poste, appelez d'abord ClearFindList("name"). La modification des définitions n’efface pas les FindItem/FindCount/GetFoundItems déjà reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare exactement le texte enregistré. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Un nom inexistant est en sécurité : rien n'est supprimé. La commande ne supprime pas les éléments du jeu, n'efface pas Ignore et n'annule pas le mouvement.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. RegisterLegacyManualAliases

Enregistre le nom et le nombre valide d'arguments.

Toutes les formes de cette commande renvoient Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Sans arguments, exécute Clear de l'ensemble du groupe ; avec list supprime les lignes avec un premier champ correspondant.

Fonctionne avec le groupe AddFindList dans le state.LegacyLists du runtime actuel ; n'envoie pas de paquets de jeu.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Les exemples ci-dessous montrent l’utilisation réelle des définitions. Les noms internes C# ne sont pas appelés depuis BASIC.


## Exemples

### Reconfiguration d'un ensemble

```vb
SUB BuildLoot()
    # Effacer uniquement notre ensemble évite les doublons lors d’un nouvel appel.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # Le deuxième appel remplacera les mêmes règles, plutôt que d’en ajouter deux supplémentaires.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- À l’intérieur de BuildLoot, seul loot est effacé. Les autres ensembles nommés de ce script sont conservés.

### Remplacer l'ensemble saisonnier, conserver des pièces de rechange

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # Le nom est comparé sans tenir compte de la casse ; reserve est enregistré.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Le registre SEASON n'est pas important. reserve reste ; dans season, il n'y a désormais que les nouveaux type/hue. Après le nettoyage, l'enregistrement est d'abord ajouté, puis la recherche par nom est autorisée.

### Réinitialisation complète avant le nouveau mode script

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Aucun argument : suppression intentionnelle des deux ensembles.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ClearFindList() affecte toutes les définitions du runtime actuel, donc un formulaire auto-nommé est généralement préférable pour une procédure de bibliothèque.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
