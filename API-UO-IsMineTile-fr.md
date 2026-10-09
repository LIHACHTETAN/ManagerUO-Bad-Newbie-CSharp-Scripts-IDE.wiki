# UO.IsMineTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

## Syntaxe exacte

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```

## Paramètres

- `x` — Cellules Integer X de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — Cellules Integer Y de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

## Retour

Integer Boolean : 1 — un objet correspondant à la condition a été trouvé ; 0 : un tel objet n'existe pas ou la cellule/carte est inaccessible.

## Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Static/Multi avec StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.
- La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. IsMineTile

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Static/Multi avec StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsMineTile`.

#### 2. IsMineTile

AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Static/Multi avec StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.

La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsMineTile`.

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
    UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt contourne la chaîne TNext de la cellule chargée. État IsMineTile : Static/Multi avec
    # StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.

    # AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Static/Multi avec StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsMineTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Static/Multi avec StaticFilters.IsRock ou un nom contenant cave, mountain ou rock n'est pas sensible à la casse.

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
    Dim before = UO.IsMineTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsMineTile(x, y))
End Sub
```

**Explication des paramètres et du déroulement:**

- La vérification décrit les tiledata/filtres locaux. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

---

[ru](API-UO-IsMineTile) · [en](API-UO-IsMineTile-en) · [uk](API-UO-IsMineTile-uk) · [de](API-UO-IsMineTile-de) · [fr](API-UO-IsMineTile-fr) · [it](API-UO-IsMineTile-it) · [es](API-UO-IsMineTile-es) · [zh-tw](API-UO-IsMineTile-zh-tw) · [ja](API-UO-IsMineTile-ja) · [ko](API-UO-IsMineTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
