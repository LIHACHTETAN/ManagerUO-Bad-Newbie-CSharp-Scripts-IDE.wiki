# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit graphic, les drapeaux de hauteur et de terre dans une cellule de carte.

## Syntaxe exacte

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule de carte actuelle.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

## Retour

Array sur trois Integer : [0] graphic/type atterrit, [1] bases mondiales Z land, [2] bits de drapeau mineurs 32 tiledata. Une cellule inaccessible ou une autre carte donne un Array vide. Ce n'est pas serial, Boolean ou Pascal record ; n'utilisez pas les champs .Tile/.Z. Pour le nombre de champs, appelez GetArrayLength(cell).

## Comportement

- La commande lit la carte locale et ne déclenche aucun mouvement ni target. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.

### Fonctions internes : de l'appel au résultat

Il s'agit d'une chaîne de véritables méthodes client C#. Les noms des méthodes internes ne sont pas des commandes UO supplémentaires. Le code à exécuter et toutes les procédures de support sont indiqués ci-dessous.

#### 1. ExecuteClientApiCompatibility

La branche GetMapCell prend trois arguments X/Y/WorldNum et les convertit en Integer.

Copie int[] de bridge.GetLandscapeTile vers les valeurs de script Array, en préservant l'ordre des trois champs.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Reçoit X/Y/carte via Invoke sur le flux du jeu. Si la carte ne correspond pas, renvoie un int[] vide ; sinon, recherche Land dans la liste de cellules.

Renvoie [graphic, Z, flags32] ou un tableau vide. Z est la base de land, flags32 est le 32 d'ordre inférieur du bit tiledata. GetSurfaceZ lit AverageZ séparément.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Obtient X/Y du bloc de carte et l'indicateur load. Vérifie les deux axes avant de calculer l'index linéaire ; des coordonnées négatives et trop grandes donnent null.

Renvoie le Chunk ou null chargé/réutilisé. Lorsque load=true peut lire un bloc à partir des ressources ; la lecture à froid n'a pas de garantie de temps stricte.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lecture ne déplace pas le personnage et n'envoie pas de commandes au serveur. La géométrie change entre les requêtes ; le tableau résultant est le résultat de cette lecture, et non un abonnement aux modifications.


## Exemples

### Lire le sol sous le personnage

```vb
# Lire le sol sous le personnage
#
# Lit graphic, les drapeaux de hauteur et de terre dans une cellule de carte.
#
# Array sur trois Integer : [0] graphic/type atterrit, [1] bases mondiales Z land, [2] bits de
# drapeau mineurs 32 tiledata. Une cellule inaccessible ou une autre carte donne un Array vide.
# Ce n'est pas serial, Boolean ou Pascal record ; n'utilisez pas les champs .Tile/.Z. Pour le
# nombre de champs, appelez GetArrayLength(cell).

SUB Main()
    # X/Y sont tirés de self, WorldNum est la carte actuelle. cell enregistre tous les champs d'un
    # appel.
    # Les indices commencent par 0. cell[1] est une hauteur, pas le signe d'une recherche réussie ;
    # un tableau vide est vérifié avant l'indexation.

    # X/Y sont tirés de self, WorldNum est la carte actuelle. cell enregistre tous les champs d'un appel.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- X/Y sont tirés de self, WorldNum est la carte actuelle. cell enregistre tous les champs d'un appel.
- Les indices commencent par 0. cell[1] est une hauteur, pas le signe d'une recherche réussie ; un tableau vide est vérifié avant l'indexation.

### Comparez deux cellules adjacentes

```vb
# Comparez deux cellules adjacentes
#
# Lit graphic, les drapeaux de hauteur et de terre dans une cellule de carte.
#
# Array sur trois Integer : [0] graphic/type atterrit, [1] bases mondiales Z land, [2] bits de
# drapeau mineurs 32 tiledata. Une cellule inaccessible ou une autre carte donne un Array vide.
# Ce n'est pas serial, Boolean ou Pascal record ; n'utilisez pas les champs .Tile/.Z. Pour le
# nombre de champs, appelez GetArrayLength(cell).

SUB Main()
    # Le deuxième appel lit la case à l’est, tous deux utilisant la même carte.
    # La différence de hauteur du sol ne prouve pas la praticabilité : les murs, la statique et
    # autres objets sont vérifiés séparément.

    # Le deuxième appel lit la case à l’est, tous deux utilisant la même carte.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le deuxième appel lit la case à l’est, tous deux utilisant la même carte.
- La différence de hauteur du sol ne prouve pas la praticabilité : les murs, la statique et autres objets sont vérifiés séparément.

### Comparez la base de la terre avec la surface moyenne

```vb
# Comparez la base de la terre avec la surface moyenne
#
# Lit graphic, les drapeaux de hauteur et de terre dans une cellule de carte.
#
# Array sur trois Integer : [0] graphic/type atterrit, [1] bases mondiales Z land, [2] bits de
# drapeau mineurs 32 tiledata. Une cellule inaccessible ou une autre carte donne un Array vide.
# Ce n'est pas serial, Boolean ou Pascal record ; n'utilisez pas les champs .Tile/.Z. Pour le
# nombre de champs, appelez GetArrayLength(cell).

SUB Main()
    # GetMapCell lit Land.Z ; GetSurfaceZ lit Land.AverageZ.
    # Les deux valeurs sont la hauteur. Sur terrain en pente, ils peuvent varier ; Ce n'est pas la
    # hauteur du sol de la maison.

    # GetMapCell lit Land.Z ; GetSurfaceZ lit Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetMapCell lit Land.Z ; GetSurfaceZ lit Land.AverageZ.
- Les deux valeurs sont la hauteur. Sur terrain en pente, ils peuvent varier ; Ce n'est pas la hauteur du sol de la maison.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
