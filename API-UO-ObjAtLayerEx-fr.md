# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

## Syntaxe exacte

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Paramètres

- `LayerType` — Numéro de couche numérique 1..29. Accepte un entier ou une chaîne numérique, telle que 26 ou "0x1A". Les noms de chaîne Rhand/ShopBuyRestock et les constantes de couche bare ne sont pas convertis en nombres ici. Utilisez un numéro.
- `PlayerID` — Caractère Serial/mobile, un nombre, une chaîne hex ou un nom d'objet résolvable, tel que "self"/"lasttarget". Les Graphic/type de l'article ou les ID du conteneur lui-même ne conviennent pas.

## Retour

Integer : serial de l'élément/conteneur sur le calque ou 0 lorsque le calque est vide/inconnu, le numéro n'est pas valide ou aucun Mobile n'est chargé. Ce n'est pas Boolean ou le numéro de couche.

## Comportement

- La lecture est locale, sans target, sans achat, sans ouverture de conteneur et sans demande de réseau.
- La plage 1..29 est cochée. La conversion d'un paramètre de chaîne inapproprié peut provoquer une erreur ; Un nom de calque arbitraire ne doit pas être transmis à la place d'un numéro.
- Pour votre propre personnage avec un nom de calque de chaîne, un UO.ObjAtLayer distinct est disponible. Ne confondez pas layer avec world Z, l'index statique ou la coordonnée gump.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Grâce au Arg local, il résout PlayerID et le LayerType numérique.

Il s'agit d'un convertisseur de nombres général/serial, pas de ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

Sur le flux du jeu, il vérifie la couche 1..29 et recherche Mobile par ID. FindItemByLayer lit l'emplacement de ce mobile.

Renvoie serial à partir de l'emplacement, sinon 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

Les exemples montrent différentes couches de magasin et la gestion sûre d'un résultat manquant.


## Exemples

### Recevez un conteneur de magasin et listez les articles

```vb
SUB Main()
    # ShopBuyRestock : vendor layer 26 (0x1A). Il n'achète rien lui-même.
    # lasttarget doit contenir ID du vendeur NPC sélectionné.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # Un numéro numérique est transmis à ObjAtLayerEx, pas la chaîne ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Uniquement le contenu chargé directement. Il n’y a aucun coût pour la nidification.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- LayerType=26; PlayerID=vendor; shop - Conteneur serial. Pour GetContent, shop est transmis, pas le numéro de couche.
- Le tableau est indexé de 0 à la longueur moins 1. Chaque élément est serial. Un tableau vide signifie qu’aucun élément immédiat n’est chargé ; l'achat n'est pas honoré.

### Sélectionnez les produits du graphic souhaité et comptez les unités

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Tissu de démonstration graphic. Remplacez le graphic/type requis.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity lit le nombre d'unités dans une pile particulière.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Explication des paramètres et du déroulement:**

- wantedType est graphic et item est ID d'un article distinct. stacks compte les enregistrements/piles ; units y ajoute la quantité.
- Il s'agit d'un relevé de la quantité déjà reçue et non du solde garanti par un prochain achat. Il n'y a pas de prix spécifié ici.

### Comparez trois couches de magasins tout au long de la procédure

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Chaque couche est lue séparément. Les noms ci-dessous sont des signatures, les numéros sont des paramètres API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- ShowVendorLayer est déclaré dans son intégralité. vendor - ID NPC, layerNumber - 26/27/28, caption - signature uniquement.
- Les conteneurs peuvent être inconnus du client. 0 est vérifié avant GetContent : un GetContent(0) explicite reviendrait à demander des objets au sol, ce qui n'est pas obligatoire ici.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
