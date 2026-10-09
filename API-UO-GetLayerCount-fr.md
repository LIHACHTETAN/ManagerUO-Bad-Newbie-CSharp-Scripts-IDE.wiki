# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Compte les enregistrements de géométrie non terrestre dans une cellule.

## Syntaxe exacte

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule de carte actuelle.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

## Retour

Integer — le nombre de triplets graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel, Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont comptés séparément. Une case vide/une autre carte donne 0. Ce n'est pas le numéro de la couche d'équipement, ni le nombre d'étages, ni le nombre de hauteurs uniques, ni Boolean.

## Comportement

- La commande lit la carte locale et ne déclenche aucun mouvement ni target. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- La composition correspond à ReadStaticsXY, pas à GetLayer ou ObjAtLayer. Ce client comprend des éléments et pièces dynamiques Multi ; L'ouvrage de référence original Stealth décrit le compteur statique.

### Fonctions internes : de l'appel au résultat

Il s'agit d'une chaîne de véritables méthodes client C#. Les noms des méthodes internes ne sont pas des commandes UO supplémentaires. Le code à exécuter et toutes les procédures de support sont indiqués ci-dessous.

#### 1. ExecuteClientApiCompatibility

La branche GetLayerCount transmet X/Y/WorldNum à GetStaticTiles.

Divise la longueur du plat int[] par 3 et renvoie Integer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Obtient X/Y/map sur le thread de jeu, puis parcourt la liste des objets cellulaires via Map.GetTile.

Renvoie les triples plats graphic/Z/hue pour Static, Multi et Item. Il s'agit d'une extension du client actuel : l'échantillon comprend des parties chargées de maisons et des éléments au sol, mais ni Land ni Mobile. Une incompatibilité de carte entraîne un tableau vide.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

Obtient X/Y du bloc de carte et l'indicateur load. Vérifie les deux axes avant de calculer l'index linéaire ; des coordonnées négatives et trop grandes donnent null.

Renvoie le Chunk ou null chargé/réutilisé. Lorsque load=true peut lire un bloc à partir des ressources ; la lecture à froid n'a pas de garantie de temps stricte.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lecture ne déplace pas le personnage et n'envoie pas de commandes au serveur. La géométrie change entre les requêtes ; le tableau résultant est le résultat de cette lecture, et non un abonnement aux modifications.


## Exemples

### Compter les enregistrements sous le caractère

```vb
# Compter les enregistrements sous le caractère
#
# Compte les enregistrements de géométrie non terrestre dans une cellule.
#
# Integer — le nombre de triplets graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel,
# Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont
# comptés séparément. Une case vide/une autre carte donne 0. Ce n'est pas le numéro de la couche
# d'équipement, ni le nombre d'étages, ni le nombre de hauteurs uniques, ni Boolean.

SUB Main()
    # count — nombre d'enregistrements de cellules ; 1 signifie une entrée, pas un succès logique.

    # count — nombre d'enregistrements de cellules ; 1 signifie une entrée, pas un succès logique.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- count — nombre d'enregistrements de cellules ; 1 signifie une entrée, pas un succès logique.

### Lire les triplés et compter à partir d'une image

```vb
# Lire les triplés et compter à partir d'une image
#
# Compte les enregistrements de géométrie non terrestre dans une cellule.
#
# Integer — le nombre de triplets graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel,
# Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont
# comptés séparément. Une case vide/une autre carte donne 0. Ce n'est pas le numéro de la couche
# d'équipement, ni le nombre d'étages, ni le nombre de hauteurs uniques, ni Boolean.

SUB Main()
    # ReadStaticsXY renvoie un Array plat : graphic, Z, hue, puis les trois suivants.
    # En divisant la longueur par 3, on compte les enregistrements d'un instantané. Un GetLayerCount
    # distinct peut donner ultérieurement un numéro différent si le monde a changé.

    # ReadStaticsXY renvoie un Array plat : graphic, Z, hue, puis les trois suivants.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadStaticsXY renvoie un Array plat : graphic, Z, hue, puis les trois suivants.
- En divisant la longueur par 3, on compte les enregistrements d'un instantané. Un GetLayerCount distinct peut donner ultérieurement un numéro différent si le monde a changé.

### Vérifiez la cellule adjacente

```vb
# Vérifiez la cellule adjacente
#
# Compte les enregistrements de géométrie non terrestre dans une cellule.
#
# Integer — le nombre de triplets graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel,
# Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont
# comptés séparément. Une case vide/une autre carte donne 0. Ce n'est pas le numéro de la couche
# d'équipement, ni le nombre d'étages, ni le nombre de hauteurs uniques, ni Boolean.

SUB Main()
    # L'absence de registres ne prouve pas le passage des terres. La présence d’un enregistrement ne
    # prouve pas non plus qu’il s’agit d’un mur.

    # L'absence de registres ne prouve pas le passage des terres. La présence d’un enregistrement ne prouve pas non plus qu’il s’agit d’un mur.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'absence de registres ne prouve pas le passage des terres. La présence d’un enregistrement ne prouve pas non plus qu’il s’agit d’un mur.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
