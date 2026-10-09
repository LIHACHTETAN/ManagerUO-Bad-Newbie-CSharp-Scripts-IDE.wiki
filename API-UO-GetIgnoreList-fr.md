# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de AddIgnoreList ne sont pas incluses dans ce tableau.

## Syntaxe exacte

```text
UO.GetIgnoreList() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array<Integer> — serial de la liste Ignore par ordre numérique croissant ID. Videz Array lorsque la liste est vide. ID n’existe peut-être plus dans le monde ; Il s'agit de règles de recherche et non d'une liste d'éléments visibles.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Dans le client, l'ensemble appartient à l'état général des scripts de profil. Le tableau est une copie de : IgnoreOff(serial) efface une exception, IgnoreReset efface tous les serial. Ils ne désactivent pas les règles type/hue sélectionnées ; ils nécessitent SelectIgnoreList, DeleteIgnoreList ou ClearIgnoreList. GetContent/GetEquipment et GetWorldItems sans arguments n'appliquent pas eux-mêmes ce filtre.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de AddIgnoreList ne sont pas incluses dans ce tableau. A ce stade, les `GetIgnoreList` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Dans le client, l'ensemble appartient à l'état général des scripts de profil. Le tableau est une copie : IgnoreOff(serial) efface une exception, IgnoreReset efface tous les serial. Ils ne désactivent pas les règles type/hue sélectionnées ; ils nécessitent SelectIgnoreList, DeleteIgnoreList ou ClearIgnoreList. Les GetContent/GetEquipment et GetWorldItems sans arguments n'appliquent pas eux-mêmes ce filtre.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

La méthode `GetIgnoreList` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `IgnoredSerials` est lu ou modifié.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetIgnoreList`.

Résultat de la commande externe : Array<Integer> - serial de la liste Ignore par ordre numérique croissant ID. Videz Array lorsque la liste est vide. ID n’existe peut-être plus dans le monde ; Il s'agit de règles de recherche et non d'une liste d'éléments visibles.


## Exemples

### Obtenir la taille de la liste

```vb
# Obtenir la taille de la liste
#
# Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments
# ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de
# AddIgnoreList ne sont pas incluses dans ce tableau.
#
# Array<Integer> — serial de la liste Ignore par ordre numérique croissant ID. Videz Array
# lorsque la liste est vide. ID n’existe peut-être plus dans le monde ; Il s'agit de règles de
# recherche et non d'une liste d'éléments visibles.

SUB Main()
    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau
    # vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    # Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste
    # vide donne 0.

    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste vide donne 0.

### Contourner tous les éléments trouvés ID

```vb
# Contourner tous les éléments trouvés ID
#
# Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments
# ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de
# AddIgnoreList ne sont pas incluses dans ce tableau.
#
# Array<Integer> — serial de la liste Ignore par ordre numérique croissant ID. Videz Array
# lorsque la liste est vide. ID n’existe peut-être plus dans le monde ; Il s'agit de règles de
# recherche et non d'une liste d'éléments visibles.

SUB Main()
    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau
    # vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    # items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas
    # au dernier index.

    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
- items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

### Vérifiez la première entrée avant de lire

```vb
# Vérifiez la première entrée avant de lire
#
# Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments
# ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de
# AddIgnoreList ne sont pas incluses dans ce tableau.
#
# Array<Integer> — serial de la liste Ignore par ordre numérique croissant ID. Videz Array
# lorsque la liste est vide. ID n’existe peut-être plus dans le monde ; Il s'agit de règles de
# recherche et non d'une liste d'éléments visibles.

SUB Main()
    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau
    # vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    # Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence
    # actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

    # Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
    VAR items = UO.GetIgnoreList()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas qu'il n'y a pas de règles nommées type/hue.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
