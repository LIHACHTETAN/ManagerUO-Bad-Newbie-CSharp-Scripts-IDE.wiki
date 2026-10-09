# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la hauteur moyenne de la surface du sol dans une cellule.

## Syntaxe exacte

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule de carte actuelle.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

## Retour

Integer - Land.AverageZ, y compris hauteur négative et 0. S'il n'y a pas de non-concordance carte/sol ou carte, 0 est renvoyé, cette valeur ne distingue donc pas les données manquantes de la hauteur réelle de 0. Ce n'est pas Boolean, le sol ou la hauteur du statique le plus proche.

## Comportement

- La commande lit la carte locale et ne déclenche aucun mouvement ni target. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.

### Fonctions internes : de l'appel au résultat

Il s'agit d'une chaîne de véritables méthodes client C#. Les noms des méthodes internes ne sont pas des commandes UO supplémentaires. Le code à exécuter et toutes les procédures de support sont indiqués ci-dessous.

#### 1. ExecuteClientApiCompatibility

La branche GetSurfaceZ accepte les X/Y/WorldNum.

Renvoie Integer à partir de la méthode bridge du même nom.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

Transfère la lecture vers le flux de jeu, vérifie la carte actuelle et recherche Land via Map.GetTile.

Renvoie AverageZ du premier terrain ; lorsque les données 0 ne sont pas disponibles. Les hauteurs Item/Multi/Static ne sont pas sélectionnées ici.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

Obtient X/Y du bloc de carte et l'indicateur load. Vérifie les deux axes avant de calculer l'index linéaire ; des coordonnées négatives et trop grandes donnent null.

Renvoie le Chunk ou null chargé/réutilisé. Lorsque load=true peut lire un bloc à partir des ressources ; la lecture à froid n'a pas de garantie de temps stricte.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lecture ne déplace pas le personnage et n'envoie pas de commandes au serveur. La géométrie change entre les requêtes ; le tableau résultant est le résultat de cette lecture, et non un abonnement aux modifications.


## Exemples

### Taille moyenne sous caractère

```vb
# Taille moyenne sous caractère
#
# Lit la hauteur moyenne de la surface du sol dans une cellule.
#
# Integer - Land.AverageZ, y compris hauteur négative et 0. S'il n'y a pas de non-concordance
# carte/sol ou carte, 0 est renvoyé, cette valeur ne distingue donc pas les données manquantes
# de la hauteur réelle de 0. Ce n'est pas Boolean, le sol ou la hauteur du statique le plus
# proche.

SUB Main()
    # Les trois paramètres concernent la cellule actuelle de la carte. z est une hauteur numérique
    # et non le résultat d'un mouvement.

    # Les trois paramètres concernent la cellule actuelle de la carte. z est une hauteur numérique et non le résultat d'un mouvement.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les trois paramètres concernent la cellule actuelle de la carte. z est une hauteur numérique et non le résultat d'un mouvement.

### Vérifiez la disponibilité des terrains avant de lire

```vb
# Vérifiez la disponibilité des terrains avant de lire
#
# Lit la hauteur moyenne de la surface du sol dans une cellule.
#
# Integer - Land.AverageZ, y compris hauteur négative et 0. S'il n'y a pas de non-concordance
# carte/sol ou carte, 0 est renvoyé, cette valeur ne distingue donc pas les données manquantes
# de la hauteur réelle de 0. Ce n'est pas Boolean, le sol ou la hauteur du statique le plus
# proche.

SUB Main()
    # GetMapCell est nécessaire pour distinguer les données manquantes de la hauteur de 0. La carte
    # peut encore changer entre deux appels.

    # GetMapCell est nécessaire pour distinguer les données manquantes de la hauteur de 0. La carte peut encore changer entre deux appels.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetMapCell est nécessaire pour distinguer les données manquantes de la hauteur de 0. La carte peut encore changer entre deux appels.

### Afficher le changement de hauteur moyenne vers l'est

```vb
# Afficher le changement de hauteur moyenne vers l'est
#
# Lit la hauteur moyenne de la surface du sol dans une cellule.
#
# Integer - Land.AverageZ, y compris hauteur négative et 0. S'il n'y a pas de non-concordance
# carte/sol ou carte, 0 est renvoyé, cette valeur ne distingue donc pas les données manquantes
# de la hauteur réelle de 0. Ce n'est pas Boolean, le sol ou la hauteur du statique le plus
# proche.

SUB Main()
    # La différence montre la pente de la terre. Cet exemple ne déplace rien et ne calcule pas
    # l'itinéraire.

    # La différence montre la pente de la terre. Cet exemple ne déplace rien et ne calcule pas l'itinéraire.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La différence montre la pente de la terre. Cet exemple ne déplace rien et ne calcule pas l'itinéraire.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
