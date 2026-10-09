# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le masque de bits de la propriété graphic à partir de l'entrée tiledata.

## Syntaxe exacte

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Paramètres

- `group` — 0 - table des terres (land) ; 1 - tableau des graphic statiques. L'implémentation considère tout group différent de zéro comme une deuxième table ; utilisez 0 ou 1.
- `tileId` — Graphic/type enregistre dans tiledata, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

## Retour

Integer — bits 32 de poids faible des indicateurs tiledata. L’ensemble de bits le plus significatif donne un nombre de signe négatif. 0 signifie l'absence de ces indicateurs ou tileId invalide ; Il ne s'agit pas d'un signe indépendant d'une erreur et non d'un Boolean. Plusieurs propriétés peuvent être définies en même temps.

## Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetTileFlags

Lit le masque de bits de la propriété graphic à partir de l'entrée tiledata. A ce stade, les `GetTileFlags` sont appelés. Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique. La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetTileFlags`.

#### 2. GetTileFlags

La méthode `GetTileFlags` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileFlags`.

Résultat de la commande externe : Integer - bits de poids faible 32 des drapeaux tiledata. L’ensemble de bits le plus significatif donne un nombre de signe négatif. 0 signifie l'absence de ces indicateurs ou tileId invalide ; Il ne s'agit pas d'un signe indépendant d'une erreur et non d'un Boolean. Plusieurs propriétés peuvent être définies en même temps.


## Exemples

### Lisez la propriété du célèbre static graphic

```vb
# Lisez la propriété du célèbre static graphic
#
# Lit le masque de bits de la propriété graphic à partir de l'entrée tiledata.
#
# Integer — bits 32 de poids faible des indicateurs tiledata. L’ensemble de bits le plus
# significatif donne un nombre de signe négatif. 0 signifie l'absence de ces indicateurs ou
# tileId invalide ; Il ne s'agit pas d'un signe indépendant d'une erreur et non d'un Boolean.
# Plusieurs propriétés peuvent être définies en même temps.

SUB Main()
    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    # value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas
    # avec serial.

    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

### Lire la propriété graphic de l'élément trouvé

```vb
# Lire la propriété graphic de l'élément trouvé
#
# Lit le masque de bits de la propriété graphic à partir de l'entrée tiledata.
#
# Integer — bits 32 de poids faible des indicateurs tiledata. L’ensemble de bits le plus
# significatif donne un nombre de signe négatif. 0 signifie l'absence de ces indicateurs ou
# tileId invalide ; Il ne s'agit pas d'un signe indépendant d'une erreur et non d'un Boolean.
# Plusieurs propriétés peuvent être définies en même temps.

SUB Main()
    # FindType renvoie serial. GetType le transforme en graphic numérique.
    # group=1 est utilisé pour les éléments ; dans tileId, graphic est transmis, pas item.

    # FindType renvoie serial. GetType le transforme en graphic numérique.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId, graphic est transmis, pas item.

### Lire la propriété du terrain sous le caractère

```vb
# Lire la propriété du terrain sous le caractère
#
# Lit le masque de bits de la propriété graphic à partir de l'entrée tiledata.
#
# Integer — bits 32 de poids faible des indicateurs tiledata. L’ensemble de bits le plus
# significatif donne un nombre de signe négatif. 0 signifie l'absence de ces indicateurs ou
# tileId invalide ; Il ne s'agit pas d'un signe indépendant d'une erreur et non d'un Boolean.
# Plusieurs propriétés peuvent être définies en même temps.

SUB Main()
    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la
    # carte actuelle.
    # land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour
    # GetTileLayer/GetTileHeight, le sol donne 0.

    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour GetTileLayer/GetTileHeight, le sol donne 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
