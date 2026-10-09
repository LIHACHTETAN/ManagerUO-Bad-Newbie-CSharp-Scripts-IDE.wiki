# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Réinitialise un élément précédemment pris avec succès par Drag/DragItem dans le même runtime.

## Syntaxe exacte

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Paramètres

- `MoveIntoID` — destination Serial, backpack ou nom de set AddObject. Le nombre 0 signifie terre. Utilisez backpack plutôt que self : cet argument de bas niveau résout self en un caractère serial.
- `X` — Pour un conteneur - une place à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde X.
- `Y` — Pour un conteneur - une place à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde Y.
- `Z` — Hauteur de chute ; dans le conteneur, généralement 0, au sol, le point réel est Z.

## Retour

Integer 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Aucun DragItem n'a réussi, le curseur a changé/n'est pas disponible ou l'affectation n'est pas valide. Les métadonnées de compatibilité Any ne modifient pas ce résultat. Il ne s'agit pas d'une quantité ou d'un serial.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Les quatre arguments sont requis. Cette option ne reprend pas l'élément ; Drop et MoveItem effectuent un transfert complet sur serial.
- On vérifie que c'est bien l'objet mémorisé par ce runtime qui est retenu. Un objet pris par quelqu’un d’autre ou pris à la main ne doit pas tomber accidentellement.
- Après l'envoi, la mémoire de capture est effacée. La définition de GrabDelay ajoute une pause au flux de script. Une panne de serveur est possible après le retour.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Réinitialise un élément précédemment pris avec succès par Drag/DragItem dans le même runtime. A ce stade, les `DropDraggedItem` sont appelés. Les quatre arguments sont requis. Cette option ne reprend pas l'élément ; Drop et MoveItem effectuent un transfert complet sur serial. On vérifie que c'est l'objet mémorisé par ce runtime qui est retenu. Un objet pris par quelqu’un d’autre ou pris à la main ne doit pas tomber accidentellement. Après l'envoi, la mémoire de capture est effacée. GrabDelay installé ajoute une pause dans le flux de script. Une panne de serveur est possible après le retour.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

La méthode `DropDraggedItem` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés. L'état de `GrabDelay` est lu ou modifié.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DropDraggedItem`.

Résultat de la commande externe : Integer 1 - la réinitialisation est envoyée et le curseur est marqué Dropped ; 0 - Aucun DragItem n'a réussi, le curseur a changé/n'est pas disponible ou l'affectation n'est pas valide. Les métadonnées de compatibilité Any ne modifient pas ce résultat. Il ne s'agit pas d'une quantité ou d'un serial.


## Exemples

### Place automatique dans le sac à dos

```vb
# Place automatique dans le sac à dos
#
# Réinitialise un élément précédemment pris avec succès par Drag/DragItem dans le même runtime.
#
# Integer 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Aucun
# DragItem n'a réussi, le curseur a changé/n'est pas disponible ou l'affectation n'est pas
# valide. Les métadonnées de compatibilité Any ne modifient pas ce résultat. Il ne s'agit pas
# d'une quantité ou d'un serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # La capture réussie est vérifiée avant la publication.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La capture réussie est vérifiée avant la publication.

### Espace à l'intérieur de la poitrine

```vb
# Espace à l'intérieur de la poitrine
#
# Réinitialise un élément précédemment pris avec succès par Drag/DragItem dans le même runtime.
#
# Integer 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Aucun
# DragItem n'a réussi, le curseur a changé/n'est pas disponible ou l'affectation n'est pas
# valide. Les métadonnées de compatibilité Any ne modifient pas ce résultat. Il ne s'agit pas
# d'une quantité ou d'un serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # chest est spécifié via AddObject. X=60/Y=70 - coordonnées dans son gump.
    # amount=10 fait référence à Drag, DropItem n'a pas sa propre quantité.

    # chest est spécifié via AddObject. X=60/Y=70 - coordonnées dans son gump.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- chest est spécifié via AddObject. X=60/Y=70 - coordonnées dans son gump.
- amount=10 fait référence à Drag, DropItem n'a pas sa propre quantité.

### Placer au sol sous le personnage

```vb
# Placer au sol sous le personnage
#
# Réinitialise un élément précédemment pris avec succès par Drag/DragItem dans le même runtime.
#
# Integer 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Aucun
# DragItem n'a réussi, le curseur a changé/n'est pas disponible ou l'affectation n'est pas
# valide. Les métadonnées de compatibilité Any ne modifient pas ce résultat. Il ne s'agit pas
# d'une quantité ou d'un serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # MoveIntoID=0 choisit clairement la terre.
    # X/Y/Z est un point mondial, pas des coordonnées de conteneur.

    # MoveIntoID=0 choisit clairement la terre.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- MoveIntoID=0 choisit clairement la terre.
- X/Y/Z est un point mondial, pas des coordonnées de conteneur.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
