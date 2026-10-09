# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.

## Syntaxe exacte

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## Paramètres

- `CurrX` — Monde initial X, généralement UO.GetX().
- `CurrY` — Monde initial Y, généralement UO.GetY().
- `DestX` — Destination X. Pour vérifier une étape spécifique, passez une cellule adjacente.
- `DestY` — Destination Y ; avec DestX spécifie la direction d'un pas, plutôt que d'un itinéraire complet.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.
- `CurrZ` — Hauteur initiale Z, généralement UO.GetZ(); le calcul géométrique utilise la plage -128..127.

## Retour

Integer — Z calculé pour l'étape suivante ; 0 et les nombres négatifs sont des hauteurs valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le composant de vérification Z même s'il n'est pas transmissible ; le numéro lui-même ne constitue pas une confirmation de passage. Pour le drapeau et la hauteur, utilisez IsWorldCellPassable et lisez [0]/[1].

## Comportement

- La commande lit la carte locale et ne déclenche aucun mouvement ni target. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- Le calcul ne fait pas un pas et n’ouvre pas la porte. Il vérifie la géométrie locale ; le serveur peut rejeter le mouvement réel. Si bridge ne renvoie pas Z, CurrZ est utilisé.

### Fonctions internes : de l'appel au résultat

Il s'agit d'une chaîne de véritables méthodes client C#. Les noms des méthodes internes ne sont pas des commandes UO supplémentaires. Le code à exécuter et toutes les procédures de support sont indiqués ci-dessous.

#### 1. ExecuteClientApiCompatibility

La branche GetNextStepZ analyse six arguments ; s'il n'y a pas de connexion ou si une autre carte renvoie 0.

Transfère CurrX/CurrY/CurrZ/DestX/DestY/WorldNum vers CheckWorldStep. Sélectionne [1], et non [0] ; si le résultat est court, il renvoie CurrZ.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

Sur le flux de jeu, il vérifie la carte/Pathfinder, détermine la direction en fonction des signes de différence de coordonnées et limite le Z d'origine à la plage sbyte.

CanWalkForQuery calcule la cellule voisine et Z ; renvoie [passable, z]. La carte manquante/Pathfinder donne [0,CurrZ], correspondant à X/Y - [1,CurrZ].

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

Teste une seule transition par rapport aux règles de géométrie locales sans exécuter de chemin automatique.

Renvoie la passabilité et modifie X/Y/Z par référence. La vérification n'hérite pas du filtre de route de script actif de quelqu'un d'autre.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

Obtient X/Y du bloc de carte et l'indicateur load. Vérifie les deux axes avant de calculer l'index linéaire ; des coordonnées négatives et trop grandes donnent null.

Renvoie le Chunk ou null chargé/réutilisé. Lorsque load=true peut lire un bloc à partir des ressources ; la lecture à froid n'a pas de garantie de temps stricte.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lecture ne déplace pas le personnage et n'envoie pas de commandes au serveur. La géométrie change entre les requêtes ; le tableau résultant est le résultat de cette lecture, et non un abonnement aux modifications.


## Exemples

### Découvrez la hauteur estimée de la marche est

```vb
# Découvrez la hauteur estimée de la marche est
#
# Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.
#
# Integer — Z calculé pour l'étape suivante ; 0 et les nombres négatifs sont des hauteurs
# valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le
# composant de vérification Z même s'il n'est pas transmissible ; le numéro lui-même ne
# constitue pas une confirmation de passage. Pour le drapeau et la hauteur, utilisez
# IsWorldCellPassable et lisez [0]/[1].

SUB Main()
    # Six paramètres : X/Y d'origine, X/Y voisin, carte et Z d'origine. nextZ - hauteur, pas
    # TRUE/FALSE.

    # Six paramètres : X/Y d'origine, X/Y voisin, carte et Z d'origine. nextZ - hauteur, pas TRUE/FALSE.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**Explication des paramètres et du déroulement:**

- Six paramètres : X/Y d'origine, X/Y voisin, carte et Z d'origine. nextZ - hauteur, pas TRUE/FALSE.

### Rassemblez le drapeau de terrain et l'altitude

```vb
# Rassemblez le drapeau de terrain et l'altitude
#
# Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.
#
# Integer — Z calculé pour l'étape suivante ; 0 et les nombres négatifs sont des hauteurs
# valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le
# composant de vérification Z même s'il n'est pas transmissible ; le numéro lui-même ne
# constitue pas une confirmation de passage. Pour le drapeau et la hauteur, utilisez
# IsWorldCellPassable et lisez [0]/[1].

SUB Main()
    # IsWorldCellPassable a un ordre différent de sept arguments :
    # CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    # Logique 1/0 - uniquement stepResult[0]. stepResult[1] et le résultat GetNextStepZ restent la
    # hauteur.

    # IsWorldCellPassable a un ordre différent de sept arguments : CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsWorldCellPassable a un ordre différent de sept arguments : CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
- Logique 1/0 - uniquement stepResult[0]. stepResult[1] et le résultat GetNextStepZ restent la hauteur.

### Arrêt séparé de l'altitude réelle 0

```vb
# Arrêt séparé de l'altitude réelle 0
#
# Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.
#
# Integer — Z calculé pour l'étape suivante ; 0 et les nombres négatifs sont des hauteurs
# valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le
# composant de vérification Z même s'il n'est pas transmissible ; le numéro lui-même ne
# constitue pas une confirmation de passage. Pour le drapeau et la hauteur, utilisez
# IsWorldCellPassable et lisez [0]/[1].

SUB Main()
    # L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification
    # et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.

    # L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
