# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList. L'ensemble vous permet de rechercher à plusieurs reprises plusieurs types d'objets ou de corps mobiles et de définir la priorité des types par ordre d'ajout.

## Syntaxe exacte

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "loot". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` — Le Graphic/type d'un article est soit body mobile, plutôt que son serial. Généralement Integer 0..65535, y compris 0x0EED ; -1 ou 0xFFFF désigne n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `color` — Hue d'un objet/corps, pas RGB. Integer 0..65535 ; 0 - hue régulier 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, l'omission de color signifie tout hue lors de la recherche.

## Retour

Unit : aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas par rapport à TRUE/1. L'état des définitions peut être déduit par UO.InfoFindList(); la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- Les définitions sont dans l'état de script donné runtime. Indépendant autre runtime a son propre ensemble ; La fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre poste, appelez d'abord ClearFindList("name"). La modification des définitions n’efface pas les FindItem/FindCount/GetFoundItems déjà reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare exactement le texte enregistré. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Les arguments sont stockés immédiatement ; le numérique type/hue est vérifié à FindList. AddFindList ne recherche pas, ne transporte pas d'articles et n'ajoute pas serial à Ignore.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. RegisterLegacyManualAliases

Enregistre le nom et le nombre valide d'arguments.

Toutes les formes de cette commande renvoient Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Dans la branche addfindlist connecte les champs transférés via | et ajoute l'entrée à la fin de la liste.

Fonctionne avec le groupe AddFindList dans le state.LegacyLists du runtime actuel ; n'envoie pas de paquets de jeu.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Les exemples ci-dessous montrent l’utilisation réelle des définitions. Les noms internes C# ne sont pas appelés depuis BASIC.


## Exemples

### Préparez votre propre ensemble de butin et obtenez des résultats

```vb
SUB BuildLoot()
    # Effacer uniquement notre ensemble évite les doublons lors d’un nouvel appel.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground : objets du monde chargés ; 2 : rayon, -1 : n'importe quel notoriety.
    # FALSE : premier or, puis deuxième type ; maxZ=5; Ignore est valide.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0EED - or, 0x0F7A - deuxième graphic de l'ensemble. Si les données du serveur sont différentes, remplacez graphics. La procédure complète BuildLoot est donnée ci-dessus.
- FindCount(item) lit le nombre d'unités d'une pile particulière ; GetFoundItems contient distinct serial. Cet exemple n'effectue aucun transfert.

### Rechercher uniquement un article de la couleur souhaitée dans le sac à dos

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Remplacez type et hue par les valeurs de votre article.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Filtres 0x0044 hue ; ce n'est pas serial. backpack recherche le contenu direct du sac à dos. AddObject enregistre l'objet sélectionné sous un nom dans ce runtime.

### Types de corps et valeurs multiples notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE : la distance est plus importante que l’ordre de deux body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Dans chaque entrée, le color manquant signifie n'importe quel hue. La ligne "5|6" autorise deux codes notoriety ; ce filtre exclut le Item habituel. La recherche n'attaque ni ne lance Follow.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
