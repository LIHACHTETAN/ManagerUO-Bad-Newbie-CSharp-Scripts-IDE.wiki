# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime toutes les définitions qui correspondent au préfixe spécifié list, list/type ou list/type/color. Vous permet de supprimer un type d'élément ou un hue spécifique, tout en conservant le reste des règles définies.

## Syntaxe exacte

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "loot". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` — Le Graphic/type d'un article est soit body mobile, plutôt que son serial. Généralement Integer 0..65535, y compris 0x0EED ; -1 ou 0xFFFF désigne n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés. Pour supprimer, le texte du champ est comparé ; sauter supprime toutes les entrées de nom.
- `color` — Hue d'un objet/corps, pas RGB. Integer 0..65535 ; 0 - hue régulier 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, l'omission de color signifie tout hue lors de la recherche. Pour la suppression, il s'agit d'un champ littéral, et non de wildcard : -1 supprime uniquement les enregistrements avec -1 explicitement enregistré. Ignorer color supprime toutes les entrées list/type, indépendamment de hue.

## Retour

Unit : aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas par rapport à TRUE/1. L'état des définitions peut être déduit par UO.InfoFindList(); la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- Les définitions sont dans l'état de script donné runtime. Indépendant autre runtime a son propre ensemble ; La fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre poste, appelez d'abord ClearFindList("name"). La modification des définitions n’efface pas les FindItem/FindCount/GetFoundItems déjà reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare exactement le texte enregistré. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- DeleteFindList(list,type,-1) ne supprime pas l'enregistrement à deux paramètres AddFindList(list,type) : il ne possède pas de troisième champ. Les doublons correspondants sont tous supprimés ; une correspondance inexistante ne change rien.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

Dans la branche deletefindlist appelle RemoveAll pour le groupe AddFindList.

N'affecte pas les derniers résultats de recherche.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Divise une entrée enregistrée par | et compare autant de premiers champs que d'arguments passés.

Comparaison de chaînes insensible à la casse ; les représentations numériques ne sont pas normalisées.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Les règles sont supprimées, les objets ne sont pas trouvés ; le déplacement d'éléments nécessite un appel séparé.


## Exemples

### Élimine toutes les couleurs du même type

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot reste 0x0F7A ; la recherche par nom est toujours valable.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Deux arguments suppriment les deux entrées gold : any hue et hue 0x0044.

### Supprimez un seul hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Nous supprimons uniquement la règle hue 0x0044, laissant la règle hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Trois arguments : colors, graphic gold, spécifique hue. Il ne reste que hue 0. Dans d'autres ensembles, un tel graphic n'est pas supprimé.

### Supprimer un ensemble entier et créer un remplacement

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # On ne l'appelle plus FindList("old") : c'est déjà un nom inconnu.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un argument supprime toutes les entrées old. Si les règles ont été spécifiées par la ligne "0x0190", supprimez-les avec la même ligne ou supprimez l'ensemble par son nom.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
