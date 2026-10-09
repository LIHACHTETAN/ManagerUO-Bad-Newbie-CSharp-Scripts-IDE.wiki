# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient. À utiliser lorsqu'un type ou un hue spécifique doit être autorisé à nouveau dans la recherche, tout en conservant les autres exclusions.

## Syntaxe exacte

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Paramètres

- `list` — Un nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'article, ni serial du conteneur, ni le nom de FindList.
- `type` — Article Graphic/type ou body mobile. Par exemple, 0x0EED est de l'or, 0x0191 est un corps humain féminin. Nombre ou chaîne numérique ("0x0EED", "3821") ; -1/autre négatif/0xFFFF - tout type. Les valeurs supérieures à 65535 ne sont pas autorisées. Pour plusieurs type, ajoutez plusieurs règles. S'il n'est pas transféré, supprimez toute la liste ; si transmis sans color - toutes les règles de ce type particulier.
- `color` — Hue : 0 – non peint uniquement, 0x0044 – exemple de couleur exacte ; négatif ou 0xFFFF - n'importe lequel. Les valeurs supérieures à 65535 ne sont pas autorisées. Dans Add, la valeur par défaut est -1. Type et hue au sein d'une même règle sont connectés par une condition ET ; règles différentes - OU. Lors de la suppression, définit le masque de règle exact ; -1 supprime la règle « n’importe quelle couleur » plutôt que toutes les couleurs individuelles.

## Retour

Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

## Comportement

- Le nombre 3821 et la chaîne "0x0EED" désignent un type. Supprimer une règle inexistante ne change rien. Le nom de la liste sélectionnée est conservé même si la liste elle-même est supprimée ; il devient vide.
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient les serial spécifiques. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles directement UseObject/MoveItem ; Ce n'est pas Hide et ce n'est pas une interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement default. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, là où il est fourni, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments et l'énumération verbale FindMobile(human,near,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) efface une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

Analyse le nom de la liste et les arguments numériques ; appelle Add/Remove/Clear ou modifie SelectedIgnoreList.

Unit : aucune valeur. N'interroge pas le serveur et ne déplace pas les éléments.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

La recherche obtient une fois un instantané immuable de la liste sélectionnée.

L'ensemble serial ne s'agrandit pas lorsque de nouveaux éléments sont chargés. Un nom vide désactive le filtre nommé.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Vérifie exactement les type/hue et les masques de tous les type/hue.

Les paires de nombres sont vérifiées sans analyser les chaînes sur chaque objet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Combine les règles de la liste sélectionnée avec le filtre serial et d'autres conditions de recherche.

L'objet exclu n'est pas inclus dans le nouveau résultat/compteur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Applique un instantané du filtre du même nom aux lignes du FindList sélectionné.

Le mode includeIgnored contourne à la fois les règles nommées et les exceptions serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

Les exemples séparent la configuration de liste de l'inclusion de liste et de la recherche. Les noms des listes sont arbitraires ; 0x0EED est un graphic d'or, et non un ID d'une pile séparée.


## Exemples

### Supprimer l'ensemble entier

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Désormais, le résultat dépend du monde et des exceptions habituelles serial.
END SUB
```

**Explication des paramètres et du déroulement:**

- Seul temporary est supprimé. Les autres listes et Ignore(serial) sont conservées.

### Autoriser toutes les colorations d'un type

```vb
SUB Main()
    # Les deux règles vestimentaires ont été supprimées, mais la règle d’or demeure. Une règle générale -1,type-any d'un autre type, si elle est ajoutée, n'est pas elle-même supprimée.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux règles vestimentaires ont été supprimées, mais la règle d’or demeure. Une règle générale -1,type-any d'un autre type, si elle est ajoutée, n'est pas elle-même supprimée.

### Supprimez uniquement la règle de couleur exacte

```vb
SUB Main()
    # 68 = 0x0044 : les formes numériques sont les mêmes. Les robes non teintes restent exclues. S'il existe également une règle pour ce type avec hue=-1, elle continuera à exclure la couleur 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Explication des paramètres et du déroulement:**

- 68 = 0x0044 : les formes numériques sont les mêmes. Les robes non teintes restent exclues. S'il existe également une règle pour ce type avec hue=-1, elle continuera à exclure la couleur 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
