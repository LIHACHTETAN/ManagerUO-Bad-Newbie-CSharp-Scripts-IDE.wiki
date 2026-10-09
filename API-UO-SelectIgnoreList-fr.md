# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active/désactive le filtre de recherche nommé actif. Il est utile de modifier l'ensemble des exceptions entre l'exploration, le tri et le ciblage sans supprimer les règles enregistrées. Cette commande n'effectue pas la recherche elle-même.

## Syntaxe exacte

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## Paramètres

- `list` — Un nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'article, ni le serial du conteneur, ni le nom de FindList. Une chaîne vide est également acceptable ici "" : désactivez les règles nommées.

## Retour

Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

## Comportement

- Un nom inexistant sélectionne un filtre vide. Le regretté AddIgnoreList portant ce nom commencera à agir dans les prochaines recherches. Les Ignore réguliers (serial) continuent de fonctionner quel que soit votre choix.
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient les serial spécifiques. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles directement UseObject/MoveItem ; Ce n'est pas Hide et ce n'est pas une interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement default. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, là où il est fourni, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments et l'énumération verbale FindMobile(human,near,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) efface une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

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

### Changer de mode de tri

```vb
# Changer de mode de tri
#
# Active/désactive le filtre de recherche nommé actif. Il est utile de modifier l'ensemble des exceptions entre les productions,
# trier et sélectionner une cible sans supprimer les règles enregistrées. La recherche elle-même n'est pas
# effectue.
#
# Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True.
# La commande modifie le filtre local ; ne renvoie pas le nombre d'articles et n'envoie rien
# serveur.

SUB Main()
    # SORT et sort forment une seule liste. La recherche sélectionne le premier objet sac à dos autorisé ; enregistrer le nom
    # je ne peux pas le supporter.

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- SORT et sort forment une seule liste. La recherche sélectionne le premier objet sac à dos autorisé ; enregistrer le nom ne le transfère pas.

### Désactivez les règles type, en enregistrant les ensembles eux-mêmes

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # L'or est à nouveau acceptable tant que son serial n'est pas ignoré séparément.
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une ligne vide désactive uniquement le filtre nommé. Pour le restaurer ultérieurement, transmettez à nouveau le nom défini.

### Préparez un filtre après avoir choisi un nom

```vb
# Préparez un filtre après avoir choisi un nom
#
# Active/désactive le filtre de recherche nommé actif. Il est utile de modifier l'ensemble des exceptions entre les productions,
# trier et sélectionner une cible sans supprimer les règles enregistrées. La recherche elle-même n'est pas
# effectue.
#
# Unit - aucune valeur. Utiliser comme ligne distincte sans VAR result = et sans cocher =True.
# La commande modifie le filtre local ; ne renvoie pas le nombre d'articles et n'envoie rien
# serveur.

SUB Main()
    # Avant d'ajouter la règle, later est vide. Après l'ajout, aucune pile d'or ne dépasse la suivante
    # recherche, même s'il vient d'apparaître.

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Avant d'ajouter la règle, later est vide. Une fois ajoutée, aucune pile d’or ne passe la recherche suivante, même si elle vient d’apparaître.

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
