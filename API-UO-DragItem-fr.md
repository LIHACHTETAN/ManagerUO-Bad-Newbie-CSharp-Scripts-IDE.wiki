# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ramasse un élément spécifique et s'en souvient pour DropItem ce runtime.

## Syntaxe exacte

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Paramètres

- `ObjID` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `Count` — Le nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de piles qui limite MassMove.

## Retour

Integer 1 — le client a accepté l'augmentation ; 0 - élément introuvable ou échec du PickUp. Les métadonnées de compatibilité Any ne signifient pas un type de résultat arbitraire. Ce n'est pas serial.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Les deux arguments sont requis. Il n'y a pas d'attente de confirmation intégrée ; la forme Drag(id,amount,timeout) ajoute l'attente d'un Picking local.
- Après une capture réussie, terminez l'action DropItem. Un élément récupéré manuellement par la souris ne définit pas la mémoire DragItem du runtime donné.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ramasse un élément spécifique et s'en souvient pour DropItem ce runtime. A ce stade, les `DragItem` sont appelés. Les deux arguments sont requis. Il n'y a pas d'attente de confirmation intégrée ; la forme Drag(id,amount,timeout) ajoute l'attente d'un Picking local. Après une capture réussie, terminez l'action DropItem. Un élément récupéré manuellement par la souris ne définit pas la mémoire DragItem du runtime donné.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. DragItem

La méthode `DragItem` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DragItem`.

Résultat de la commande externe : Integer 1 - le client a accepté la hausse ; 0 - élément introuvable ou échec du PickUp. Les métadonnées de compatibilité Any ne signifient pas un type de résultat arbitraire. Ce n'est pas serial.


## Exemples

### Augmenter la pile entière

```vb
# Augmenter la pile entière
#
# Ramasse un élément spécifique et s'en souvient pour DropItem ce runtime.
#
# Integer 1 — le client a accepté l'augmentation ; 0 - élément introuvable ou échec du PickUp.
# Les métadonnées de compatibilité Any ne signifient pas un type de résultat arbitraire. Ce
# n'est pas serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # ObjID=loot à AddObject, Count=0 - la pile entière.
    # La deuxième équipe laisse tomber le même objet ramassé.

    # ObjID=loot à AddObject, Count=0 - la pile entière.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=loot à AddObject, Count=0 - la pile entière.
- La deuxième équipe laisse tomber le même objet ramassé.

### Lever cinq unités

```vb
# Lever cinq unités
#
# Ramasse un élément spécifique et s'en souvient pour DropItem ce runtime.
#
# Integer 1 — le client a accepté l'augmentation ; 0 - élément introuvable ou échec du PickUp.
# Les métadonnées de compatibilité Any ne signifient pas un type de résultat arbitraire. Ce
# n'est pas serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
    # L'emplacement 44/55 se trouve à l'intérieur du sac à dos.

    # Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
- L'emplacement 44/55 se trouve à l'intérieur du sac à dos.

### Afficher l'échec de la capture

```vb
# Afficher l'échec de la capture
#
# Ramasse un élément spécifique et s'en souvient pour DropItem ce runtime.
#
# Integer 1 — le client a accepté l'augmentation ; 0 - élément introuvable ou échec du PickUp.
# Les métadonnées de compatibilité Any ne signifient pas un type de résultat arbitraire. Ce
# n'est pas serial.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # picked — Integer 1/0.
    # N'appelez pas DropItem après un échec de capture : le curseur peut appartenir à une autre
    # activité.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- picked — Integer 1/0.
- N'appelez pas DropItem après un échec de capture : le curseur peut appartenir à une autre activité.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
