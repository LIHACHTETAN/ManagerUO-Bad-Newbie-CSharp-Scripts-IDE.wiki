# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.

## Syntaxe exacte

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## Paramètres

- `object` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `ObjID` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `count` — Le nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de piles qui limite MassMove. En abrégé, sans count est égal à 0.
- `Count` — Le nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de piles qui limite MassMove. En abrégé, sans count est égal à 0.
- `destination` — Uniquement sous la forme à trois arguments : conteneur Serial ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le conteneur correct. ground ou 0 sélectionne clairement le terrain ; -1 est le précédent sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `X` — Uniquement sous forme de cinq arguments : monde X destination sur terre.
- `Y` — Monde Y pour une forme à cinq arguments.
- `Z` — Hauteur du monde pour une forme à cinq arguments.

## Retour

Integer 1 - la demande de transfert complète a été acceptée par le client ; 0 - échec. Le formulaire compatible à cinq arguments a les métadonnées Any, mais renvoie en réalité également Integer 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris : utilisez DropItem pour cela.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Formulaires enregistrés avec les arguments 1, 2, 3 et 5. Il n’existe pas de formulaire à quatre arguments.
- Drop(item) transfère la totalité de la pile au sol en dessous ; Drop(item,count) spécifie les unités ; Drop(item,count,destination) autorise le conteneur.
- Drop(item,count,X,Y,Z) signifie toujours terre. Pour un conteneur avec des coordonnées Gump, utilisez MoveItem.
- Les restrictions de levée, DropCheckCoord et les contrôles de serveur s'appliquent. L'équipe n'attend pas de confirmation séparée de livraison.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage. Formulaires enregistrés avec les arguments 1, 2, 3 et 5. Il n’existe pas de formulaire à quatre arguments. Drop(item) transfère la totalité de la pile au sol en dessous ; Drop(item,count) spécifie les unités ; Drop(item,count,destination) autorise le conteneur. Drop(item,count,X,Y,Z) signifie toujours terre. Pour un conteneur avec des coordonnées Gump, utilisez MoveItem. Les restrictions de levée, DropCheckCoord et les contrôles de serveur s'appliquent. L'équipe n'attend pas de confirmation séparée de livraison.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

La méthode `ExecuteClientApiCompatibility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

La méthode `MoveItemChecked` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetX`, `GetY`, `MoveItem` sont appelés. L'état du `DropCheckCoord` est lu ou modifié.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveItemChecked`.

#### 4. GetX

La méthode `GetX` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 5. GetY

La méthode `GetY` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 6. MoveItem

La méthode `MoveItem` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MoveItem`.

#### 7. MoveItem

La méthode `MoveItem` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `GrabDelay` est lu ou modifié.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MoveItem`.

#### 8. MoveItem

La méthode `MoveItem` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `GrabDelay` est lu ou modifié.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MoveItem`.

Résultat de la commande externe : Integer 1 - la demande de transfert complète a été acceptée par le client ; 0 - échec. Le formulaire compatible à cinq arguments a les métadonnées Any, mais renvoie en réalité également Integer 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris : utilisez DropItem pour cela.


## Exemples

### Toute la pile est sous vos pieds

```vb
# Toute la pile est sous vos pieds
#
# Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.
#
# Integer 1 - la demande de transfert complète a été acceptée par le client ; 0 - échec. Le
# formulaire compatible à cinq arguments a les métadonnées Any, mais renvoie en réalité
# également Integer 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris :
# utilisez DropItem pour cela.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # object=loot via AddObject, count=0 par défaut.
    # Destination - le point actuel du personnage au sol.

    # object=loot via AddObject, count=0 par défaut.
    VAR ok = UO.Drop('loot')
END SUB
```

**Explication des paramètres et du déroulement:**

- object=loot via AddObject, count=0 par défaut.
- Destination - le point actuel du personnage au sol.

### Cinq unités dans un sac à dos

```vb
# Cinq unités dans un sac à dos
#
# Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.
#
# Integer 1 - la demande de transfert complète a été acceptée par le client ; 0 - échec. Le
# formulaire compatible à cinq arguments a les métadonnées Any, mais renvoie en réalité
# également Integer 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris :
# utilisez DropItem pour cela.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # count=5 unités d'une pile ; destination=backpack.
    # Le troisième argument ici est un conteneur, pas X.

    # count=5 unités d'une pile ; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**Explication des paramètres et du déroulement:**

- count=5 unités d'une pile ; destination=backpack.
- Le troisième argument ici est un conteneur, pas X.

### Un point clair sur le terrain

```vb
# Un point clair sur le terrain
#
# Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.
#
# Integer 1 - la demande de transfert complète a été acceptée par le client ; 0 - échec. Le
# formulaire compatible à cinq arguments a les métadonnées Any, mais renvoie en réalité
# également Integer 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris :
# utilisez DropItem pour cela.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
    # Pour ce formulaire, la troisième valeur est X. Aucun Drag préliminaire n’est nécessaire.

    # Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
- Pour ce formulaire, la troisième valeur est X. Aucun Drag préliminaire n’est nécessaire.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
