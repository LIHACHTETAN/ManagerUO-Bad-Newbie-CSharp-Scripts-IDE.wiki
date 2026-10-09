# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare un ensemble nommé d'éléments qui doivent être ignorés lors de la recherche : par exemple, ne sélectionnez pas l'or ou ne sélectionnez pas les éléments d'une certaine couleur. La règle est définie par type et hue, elle s'applique donc à tous les objets appropriés, y compris ceux apparus ultérieurement. Après la configuration, activez la numérotation via SelectIgnoreList.

## Syntaxe exacte

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Paramètres

- `list` — Un nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'article, ni serial du conteneur, ni le nom de FindList.
- `type` — Article Graphic/type ou body mobile. Par exemple, 0x0EED est de l'or, 0x0191 est un corps humain féminin. Nombre ou chaîne numérique ("0x0EED", "3821") ; -1/autre négatif/0xFFFF - tout type. Les valeurs supérieures à 65535 ne sont pas autorisées. Pour plusieurs type, ajoutez plusieurs règles.
- `color` — Hue : 0 – non peint uniquement, 0x0044 – exemple de couleur exacte ; négatif ou 0xFFFF - n'importe lequel. Les valeurs supérieures à 65535 ne sont pas autorisées. Dans Add, la valeur par défaut est -1. Type et hue au sein d'une même règle sont connectés par une condition ET ; règles différentes - OU.

## Retour

Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

## Comportement

- S'ajoute à la liste spécifiée par le PREMIER argument, quelle que soit la liste actuellement sélectionnée. Les paires répétées numériquement identiques ne sont pas dupliquées.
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

### Évitez toutes les piles d'or lors de la recherche sur le terrain

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Nous recherchons tous les type restants, et non de l'or spécifique.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Explication des paramètres et du déroulement:**

- loot_skip est le nom de l'ensemble. Le color omis signifie n’importe quel hue. FindType renvoie hex - la chaîne ID ou la chaîne vide ; ici, le résultat est stocké sous next_loot et l'élément n'est pas déplacé. La recherche d'un terrain peut également trouver mobile.

### Exclure une seule couleur de la robe

```vb
SUB Main()
    # 0x1F03 - Peignoirs graphic ; 0x0044 est un exemple de couleur protégée. Robu permet une autre recherche hue. Il s'agit d'une protection contre la sélection par recherche filtrante, et non contre le MoveItem direct sur le célèbre ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x1F03 - Peignoirs graphic ; 0x0044 est un exemple de couleur protégée. Robu permet une autre recherche hue. Il s'agit d'une protection contre la sélection par recherche filtrante, et non contre le MoveItem direct sur le célèbre ID.

### Créez deux ensembles indépendants et incluez-en un

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Pour l’instant, seul l’or a été exclu. Il ne s’agit pas d’une union de deux listes.
    UO.SelectIgnoreList("skip_robes")
    # Les robes sont désormais exclues ; le filtre or n'est plus actif.
END SUB
```

**Explication des paramètres et du déroulement:**

- Les règles sont stockées dans les deux listes. Pour exclure à la fois l’or et les robes, ajoutez les deux type à une seule liste.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
