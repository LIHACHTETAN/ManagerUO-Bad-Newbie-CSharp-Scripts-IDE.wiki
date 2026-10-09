# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les enregistrements d'un composant d'une maison.

## Syntaxe exacte

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Paramètres

- `MultiID` — Serial/ID d'un objet spécifique : Integer, chaîne décimale/hex ou alias établi self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Il doit y avoir du ID chargé à la maison dans HouseManager.

## Retour

Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial - serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants statiques individuels n'ont pas ici leur propre serial.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les composants HouseManager connus et non supprimés sont renvoyés. Les cartes statiques séparées et land ne sont pas incluses dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri par Z n'est pas promis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit les enregistrements d'un composant d'une maison. A ce stade, les `GetMultiAllParts` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Les composants HouseManager connus et non supprimés sont renvoyés. Les cartes statiques séparées et land ne sont pas incluses dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri par Z n'est pas promis.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

La méthode `GetMultiAllParts` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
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
                    multiId
                })
                .ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMultiAllParts`.

Résultat de la commande externe : Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial - serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants statiques individuels n'ont pas ici leur propre serial.


## Exemples

### Compter les composants

```vb
# Compter les composants
#
# Lit les enregistrements d'un composant d'une maison.
#
# Array<Array<Integer>>. Chaque ligne contient des champs 9 : [0] composants graphic/type, [1]
# hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage de X par rapport à
# multi, [6] multiOffsetY - décalage de Y, [7] multiOffsetZ - décalage de Z, [8] multiSerial -
# serial à à la maison. Aucun composant - Array vide. Graphic n’est pas ID ; Les composants
# statiques individuels n'ont pas ici leur propre serial.

SUB Main()
    # Tout d'abord, une maison chargée est sélectionnée.
    # La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

    # Tout d'abord, une maison chargée est sélectionnée.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout d'abord, une maison chargée est sélectionnée.
- La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

### Lire graphic et la position du premier composant

```vb
# Lire graphic et la position du premier composant
#
# Lit les enregistrements d'un composant d'une maison.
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
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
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
# Lit les enregistrements d'un composant d'une maison.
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
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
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

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
