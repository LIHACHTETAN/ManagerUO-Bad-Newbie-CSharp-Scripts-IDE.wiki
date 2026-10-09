# UO.GetMultiPartsAtPosition

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les composants des maisons dans la cellule mondiale spécifiée.

## Syntaxe exacte

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de carte actuelle, pas le décalage à l'intérieur de la maison.
- `Y` — Coordonnée mondiale Y de la cellule. Les composants de toutes les maisons chargées dans cette cellule, à toutes les hauteurs Z, sont renvoyés.

## Retour

Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial - serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants statiques individuels n'ont pas ici leur propre serial.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les composants HouseManager connus et non supprimés sont renvoyés. Les cartes statiques séparées et land ne sont pas incluses dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri par Z n'est pas promis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit les composants des maisons dans la cellule mondiale spécifiée. A ce stade, les `GetMultiPartsAtPosition` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Les composants HouseManager connus et non supprimés sont renvoyés. Les cartes statiques séparées et land ne sont pas incluses dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri par Z n'est pas promis.

```csharp
case "getmultipartsatposition":
                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetMultiPartsAtPosition

La méthode `GetMultiPartsAtPosition` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>
            _world.HouseManager.Houses
                .SelectMany(house => house.GetMultiAt(x, y)
                    .Where(component => component != null && !component.IsDestroyed)
                    .Select(component => new[]
                    {
                        (int)component.Graphic,
                        (int)component.Hue,
                        (int)component.X,
                        (int)component.Y,
                        (int)component.Z,
                        component.MultiOffsetX,
                        component.MultiOffsetY,
                        component.MultiOffsetZ,
                        unchecked((int)house.Serial)
                    }))
                .ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMultiPartsAtPosition`.

Résultat de la commande externe : Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial - serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants statiques individuels n'ont pas ici leur propre serial.


## Exemples

### Compter les composants

```vb
# Compter les composants
#
# Lit les composants des maisons dans la cellule mondiale spécifiée.
#
# Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1]
# hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à
# multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial -
# serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants
# statiques individuels n'ont pas ici leur propre serial.

SUB Main()
    # X/Y - la position actuelle du personnage.
    # La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

    # X/Y - la position actuelle du personnage.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Explication des paramètres et du déroulement:**

- X/Y - la position actuelle du personnage.
- La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

### Lire graphic et la position du premier composant

```vb
# Lire graphic et la position du premier composant
#
# Lit les composants des maisons dans la cellule mondiale spécifiée.
#
# Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1]
# hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à
# multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial -
# serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants
# statiques individuels n'ont pas ici leur propre serial.

SUB Main()
    # parts[0] est la première ligne du tableau. Son [0] - type, [2]/[3]/[4] - monde X/Y/Z.
    # Les index [5]/[6]/[7] contiennent à la place des décalages relatifs.

    # parts[0] est la première ligne du tableau. Son [0] - type, [2]/[3]/[4] - monde X/Y/Z.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- parts[0] est la première ligne du tableau. Son [0] - type, [2]/[3]/[4] - monde X/Y/Z.
- Les index [5]/[6]/[7] contiennent à la place des décalages relatifs.

### Contourner les composants et en déduire les propriétaires

```vb
# Contourner les composants et en déduire les propriétaires
#
# Lit les composants des maisons dans la cellule mondiale spécifiée.
#
# Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1]
# hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à
# multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial -
# serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants
# statiques individuels n'ont pas ici leur propre serial.

SUB Main()
    # [8] - serial à la maison, [7] - composants Z décalés.
    # Ne transmettez pas part[0] à une commande attendant serial à la maison : il s'agit de graphic
    # d'un composant distinct.

    # [8] - serial à la maison, [7] - composants Z décalés.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- [8] - serial à la maison, [7] - composants Z décalés.
- Ne transmettez pas part[0] à une commande attendant serial à la maison : il s'agit de graphic d'un composant distinct.

---

[ru](API-UO-GetMultiPartsAtPosition) · [en](API-UO-GetMultiPartsAtPosition-en) · [uk](API-UO-GetMultiPartsAtPosition-uk) · [de](API-UO-GetMultiPartsAtPosition-de) · [fr](API-UO-GetMultiPartsAtPosition-fr) · [it](API-UO-GetMultiPartsAtPosition-it) · [es](API-UO-GetMultiPartsAtPosition-es) · [zh-tw](API-UO-GetMultiPartsAtPosition-zh-tw) · [ja](API-UO-GetMultiPartsAtPosition-ja) · [ko](API-UO-GetMultiPartsAtPosition-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
