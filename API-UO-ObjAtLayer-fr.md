# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.

## Syntaxe exacte

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Paramètres

- `layer` — Un argument obligatoire : numéro de couche 1..29 ou un nom de chaîne dans la liste ci-dessous. Le numéro 0 et le nom Invalid donnent 0. La casse et les espaces de fin du nom sont ignorés. Un nom de chaîne inconnu provoque une erreur de script ; la chaîne numérique "1" ne remplace pas le numéro 1.
- `LayerType` — Un argument obligatoire : numéro de couche 1..29 ou un nom de chaîne dans la liste ci-dessous. Le numéro 0 et le nom Invalid donnent 0. La casse et les espaces de fin du nom sont ignorés. Un nom de chaîne inconnu provoque une erreur de script ; la chaîne numérique "1" ne remplace pas le numéro 1.

## Retour

La forme numérique renvoie Integer - serial pour l'élément, ou 0 pour un calque vide/invalide. La forme chaîne renvoie String de la forme "0x40001001" si l'élément est trouvé, sinon Integer 0. Il s'agit du ID de l'article, pas du numéro de couche, du graphic/type ou de la quantité. Les métadonnées du formulaire de chaîne Any reflètent deux types de résultats possibles.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Les données de l'équipement self sont en cours de vérification. L’équipe n’ouvre pas le sac, n’enfile pas l’article et n’envoie pas de demande d’inspection.
- Les nombres en dehors de 1..29 donnent 0 sans conversion modulo en 256 ; par exemple, 257 ne peut pas sélectionner la main droite.
- Toutes les couches numériques et noms de chaînes pris en charge :
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ObjAtLayer

Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.

Formulaires enregistrés :
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 3. GetObject

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les données de l'équipement self sont en cours de vérification. L’équipe n’ouvre pas le sac, n’enfile pas l’article et n’envoie pas de demande d’inspection.

Fragment testé C# :
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 4. GetObject

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les nombres en dehors de 1..29 donnent 0 sans conversion modulo en 256 ; par exemple, 257 ne peut pas sélectionner la main droite.

Fragment testé C# :
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 5. GetObject

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Toutes les couches numériques et noms de chaînes pris en charge :

Fragment testé C# :
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 6. GetObject

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

1 OneHanded/Rhand/RightHand ; 2 TwoHanded/Lhand/LeftHand ; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat ; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Fragment testé C# :
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; fonction `GetObject`.

#### 7. ObjAtLayer

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace ; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear ; 19 Arms; 20 Cloak.

Fragment testé C# :
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ObjAtLayer`.

La forme numérique renvoie Integer - serial pour l'élément, ou 0 pour un calque vide/invalide. La forme chaîne renvoie String de la forme "0x40001001" si l'élément est trouvé, sinon Integer 0. Il s'agit du ID de l'article, pas du numéro de couche, du graphic/type ou de la quantité. Les métadonnées du formulaire de chaîne Any reflètent deux types de résultats possibles.


## Exemples

### Élément dans la main droite par nom de calque

```vb
# Élément dans la main droite par nom de calque
#
# Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.
#
# La forme numérique renvoie Integer - serial pour l'élément, ou 0 pour un calque vide/invalide.
# La forme chaîne renvoie String de la forme "0x40001001" si l'élément est trouvé, sinon Integer 0. Ceci
# ID de l'article, pas le numéro de couche, graphic/type ou la quantité. Forme de chaîne de métadonnées Any
# reflètent deux types de résultats possibles.

SUB Main()
    # Rhand sélectionne le calque 1. En cas de succès, hand — chaîne hex ; en cas d'absence, le numéro 0.
    # STR permet d'afficher les deux types possibles. Le résultat ne peut pas être confondu avec les armes graphic.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Rhand sélectionne le calque 1. En cas de succès, hand — chaîne hex ; en cas d'absence, le numéro 0.
- STR permet d'afficher les deux types possibles. Le résultat ne peut pas être confondu avec les armes graphic.

### Propriétés des couches numériques et des éléments

```vb
# Propriétés des couches numériques et des éléments
#
# Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.
#
# La forme numérique renvoie Integer - serial pour l'élément, ou 0 pour un calque vide/invalide.
# La forme chaîne renvoie String de la forme "0x40001001" si l'élément est trouvé, sinon Integer 0. Ceci
# ID de l'article, pas le numéro de couche, graphic/type ou la quantité. Forme de chaîne de métadonnées Any
# reflètent deux types de résultats possibles.

SUB Main()
    # Le numéro 2 sélectionne TwoHanded. Ce formulaire renvoie toujours Integer.
    # Exists vérifie que les propriétés de l'élément peuvent être lues. GetGraphic renvoie un
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le numéro 2 sélectionne TwoHanded. Ce formulaire renvoie toujours Integer.
- Exists vérifie que les propriétés de l'élément peuvent être lues. GetGraphic renvoie un type distinct.

### Obtenez un sac à dos et vérifiez la couche invalide

```vb
# Obtenez un sac à dos et vérifiez la couche invalide
#
# Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.
#
# La forme numérique renvoie Integer - serial pour l'élément, ou 0 pour un calque vide/invalide.
# La forme chaîne renvoie String de la forme "0x40001001" si l'élément est trouvé, sinon Integer 0. Ceci
# ID de l'article, pas le numéro de couche, graphic/type ou la quantité. Forme de chaîne de métadonnées Any
# reflètent deux types de résultats possibles.

SUB Main()
    # 21 - couche Backpack ; Le résultat 0 est possible avant le chargement de l'équipement.
    # 257 est en dehors de la liste et donne toujours 0. Il ne s'agit pas d'une désignation alternative pour la couche 1.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Explication des paramètres et du déroulement:**

- 21 - couche Backpack ; Le résultat 0 est possible avant le chargement de l'équipement.
- 257 est en dehors de la liste et donne toujours 0. Il ne s'agit pas d'une désignation alternative pour la couche 1.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
