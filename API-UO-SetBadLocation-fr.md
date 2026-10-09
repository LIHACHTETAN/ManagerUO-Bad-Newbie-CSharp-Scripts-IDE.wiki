# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ, PMove et demande GetPathArray/GetPathArray3D.

## Syntaxe exacte

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Paramètres

- `X` — Cellule exclue du monde X.
- `Y` — Cellule exclue du monde Y.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- La clé se compose de X/Y, sans carte et Z. Les coordonnées doivent être des nombres entiers compris entre 0..65535 ; sortir de portée provoque une erreur de script.
- Les interdictions s'appliquent à runtime du script appelant. La nouvelle route ou demande en reçoit un instantané. Un itinéraire déjà en cours d'exécution enregistre son instantané, y compris le recalcul interne. Après avoir modifié la liste, démarrez un nouvel itinéraire.
- Il ne s'agit pas d'un changement de carte : les mouvements manuels normaux et les autres itinéraires de runtime ne reçoivent pas cette interdiction. Vous pouvez quitter la case d'origine, même si elle est marquée comme interdite.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ, PMove et demande GetPathArray/GetPathArray3D.

Formulaires enregistrés :
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

La clé se compose de X/Y, sans carte et Z. Les coordonnées doivent être des nombres entiers compris entre 0..65535 ; sortir de portée provoque une erreur de script.

Fragment testé C# :
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Exclure la cellule adjacente du calcul

```vb
# Exclure la cellule adjacente du calcul
#
# Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ,
# PMove et demande GetPathArray/GetPathArray3D.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # X/Y - cellule à l'est du personnage.
    # Si un parcours est possible, un autre chemin complet est renvoyé ; le personnage ne bouge pas.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- X/Y - cellule à l'est du personnage.
- Si un parcours est possible, un autre chemin complet est renvoyé ; le personnage ne bouge pas.

### Ajouter deux cellules

```vb
# Ajouter deux cellules
#
# Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ,
# PMove et demande GetPathArray/GetPathArray3D.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Chaque appel ajoute une paire X/Y.
    # La répétition d’une paire ne crée pas une seconde interdiction distincte ; Z n'est pas un paramètre.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque appel ajoute une paire X/Y.
- La répétition d’une paire ne crée pas une seconde interdiction distincte ; Z n'est pas un paramètre.

### Effacer les interdictions d'application avant un nouvel itinéraire

```vb
# Effacer les interdictions d'application avant un nouvel itinéraire
#
# Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ,
# PMove et demande GetPathArray/GetPathArray3D.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # ClearBadLocationList supprime toutes les paires enregistrées.
    # Les obstacles naturels de la carte sont toujours pris en compte.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- ClearBadLocationList supprime toutes les paires enregistrées.
- Les obstacles naturels de la carte sont toujours pris en compte.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
