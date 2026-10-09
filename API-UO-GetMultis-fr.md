# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Liste des objets chargés reconnus par le client comme maisons/multi.

## Syntaxe exacte

```text
UO.GetMultis() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array<Integer> - Éléments du monde serial pour lesquels IsHouse renvoie 1. Videz Array s’il n’existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les données sont lues à partir des éléments du monde chargés. Pour les composants d'une maison, utilisez GetMultiAllParts(serial).

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Liste des objets chargés reconnus par le client comme home/multi. A ce stade, `GetWorldItems`, `IsHouse` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Les données sont lues à partir des éléments du monde chargés. Pour les composants d'une maison, utilisez GetMultiAllParts(serial).

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

La méthode `GetWorldItems` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWorldItems`.

#### 3. IsHouse

La méthode `IsHouse` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsHouse`.

Résultat de la commande externe : Array<Integer> - Objets du monde serial, pour lesquels IsHouse renvoie 1. Videz Array s’il n’existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.


## Exemples

### Obtenir la taille de la liste

```vb
# Obtenir la taille de la liste
#
# Liste des objets chargés reconnus par le client comme maisons/multi.
#
# Array<Integer> - Éléments du monde serial pour lesquels IsHouse renvoie 1. Videz Array s’il
# n’existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants
# graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.

SUB Main()
    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    # Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste
    # vide donne 0.

    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste vide donne 0.

### Contourner tous les éléments trouvés ID

```vb
# Contourner tous les éléments trouvés ID
#
# Liste des objets chargés reconnus par le client comme maisons/multi.
#
# Array<Integer> - Éléments du monde serial pour lesquels IsHouse renvoie 1. Videz Array s’il
# n’existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants
# graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.

SUB Main()
    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    # items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas
    # au dernier index.

    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
- items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

### Vérifiez la première entrée avant de lire

```vb
# Vérifiez la première entrée avant de lire
#
# Liste des objets chargés reconnus par le client comme maisons/multi.
#
# Array<Integer> - Éléments du monde serial pour lesquels IsHouse renvoie 1. Videz Array s’il
# n’existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants
# graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.

SUB Main()
    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    # Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence
    # actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

    # Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
    VAR items = UO.GetMultis()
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

- Il n'y a aucun paramètre ; les éléments chargés des maisons/multi sont sélectionnés.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
