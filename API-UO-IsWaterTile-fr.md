# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

## Syntaxe exacte

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Paramètres

- `x` — Cellules Integer X de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — Cellules Integer Y de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

## Retour

Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 : un tel objet n'existe pas ou la cellule/carte est inaccessible.

## Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Land avec TileData.IsWet ou un objet avec un static graphic valide et l'indicateur IsWet.
- La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. IsWaterTile

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Land avec TileData.IsWet ou un objet avec un static graphic valide et l'indicateur IsWet.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Land avec TileData.IsWet ou un objet avec un static graphic valide et l'indicateur IsWet.

La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsWaterTile`.

#### 3. AnyTileAt

La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 : un tel objet n'existe pas ou la cellule/carte est inaccessible.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AnyTileAt`.

La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
#
# Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'existe aucun objet de ce type ou
# portable/carte non disponible.

Sub Main()
    # Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

    # Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**Explication des paramètres et du déroulement:**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

### Option explicite

```vb
# Option explicite
#
# Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
#
# Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'existe aucun objet de ce type ou
# portable/carte non disponible.

Sub Main()
    # AnyTileAt contourne la chaîne TNext de la cellule chargée. État IsWaterTile : Land avec TileData.IsWet
    # ou un objet avec un static graphic valide et un indicateur IsWet.

    # AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Land avec TileData.IsWet ou un objet avec un static graphic valide et l'indicateur IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Land avec TileData.IsWet ou un objet avec un static graphic valide et l'indicateur IsWet.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
#
# Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'existe aucun objet de ce type ou
# portable/carte non disponible.

Sub Main()
    # La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite,
    # passabilité, portée ou autorisation du serveur pour l'exploitation minière.

    # La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Explication des paramètres et du déroulement:**

- La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
