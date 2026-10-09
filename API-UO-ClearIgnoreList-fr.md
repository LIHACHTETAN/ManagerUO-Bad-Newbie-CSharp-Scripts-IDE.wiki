# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Réinitialise les exceptions de recherche. Avec le nom - un seul ensemble type/hue. Aucun argument - tous les ensembles nommés et tous les serial ajoutés via Ignore. Il est utile de démarrer un nouveau tri avec des règles claires.

## Syntaxe exacte

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Paramètres

- `list` — Un nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'article, ni serial du conteneur, ni le nom de FindList. Facultatif. Son absence signifie une réinitialisation générale, et pas seulement de la liste active.

## Retour

Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

## Comportement

- ClearIgnoreList("name") est équivalent en résultat à DeleteIgnoreList("name"). Une chaîne vide n'est pas autorisée ici ; pour désactiver sans supprimer, utilisez SelectIgnoreList("").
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

### Effacez l'ensemble temporaire en conservant le reste

```vb
SUB Main()
    # temporary supprimé, keep continue d'exclure les robes. La liste régulière serial n'est pas effacée.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Explication des paramètres et du déroulement:**

- temporary supprimé, keep continue d'exclure les robes. La liste régulière serial n'est pas effacée.

### Commencez la recherche sans exceptions précédentes

```vb
SUB Main()
    # Sans arguments, les deux types d'exceptions sont levées. Les anciennes variables/tableaux ne sont pas effacés. Le nouveau FindType régénère le résultat.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans arguments, les deux types d'exceptions sont levées. Les anciennes variables/tableaux ne sont pas effacés. Le nouveau FindType régénère le résultat.

### Remplacer le contenu d'un ensemble

```vb
SUB Main()
    # Les anciennes règles sorting ont été supprimées avant que de nouvelles soient ajoutées : tout en or et uniquement la coloration 0x0044 sur la robe. Entre des commandes distinctes, un autre script peut voir un état intermédiaire.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Explication des paramètres et du déroulement:**

- Les anciennes règles sorting ont été supprimées avant que de nouvelles soient ajoutées : tout en or et uniquement la coloration 0x0044 sur la robe. Entre des commandes distinctes, un autre script peut voir un état intermédiaire.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
