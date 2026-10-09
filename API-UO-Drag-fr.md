# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans la fenêtre Windows.

## Syntaxe exacte

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Paramètres

- `id` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `amount` — Le nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de piles qui limite MassMove. Si absent, égal à 0.
- `timeout` — Troisième argument facultatif : attendez Picking observable jusqu'au nombre de millisecondes spécifié ; par défaut 0. Une valeur négative est égale à 0.
- `fromX` — Uniquement sous la forme de quatre Integer : le X initial de la souris dans les pixels de la fenêtre client.
- `fromY` — Souris initiale Y en pixels de la fenêtre client.
- `toX` — Le X final de la souris en pixels.
- `toY` — Le Y final de la souris en pixels.

## Retour

Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec timeout>0, un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un article ID.

## Comportement

- Pour le transfert de jeu, la forme préférée est id[,amount[,timeout]] et le DropItem suivant ou un seul MoveItem.
- Le formulaire fromX/fromY/toX/toY utilise les événements de souris Windows : déplacer, appuyer, déplacer, relâcher. Il n'y a pas de confirmation du serveur et dépend du contenu/focus réel de la fenêtre.
- Un curseur occupé n'équivaut pas à un transfert réussi vers la destination. La capture et la libération sont des actions distinctes.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Drag

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans la fenêtre Windows. Pour le transfert de jeu, la forme préférée est id[,amount[,timeout]] et le DropItem suivant ou un seul MoveItem. Le formulaire fromX/fromY/toX/toY utilise les événements de souris Windows : déplacer, appuyer, déplacer, relâcher. Il n'y a pas de confirmation du serveur et dépend du contenu/focus réel de la fenêtre. Un curseur occupé n'équivaut pas à un transfert réussi vers la destination. La capture et la libération sont des actions distinctes.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Drag`.

#### 2. Drag

La méthode `Drag` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Drag`.

#### 3. Drag

La méthode `Drag` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `DragItem`, `Picking`, `Wait` sont appelés.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Drag`.

#### 4. Drag

La méthode `Drag` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Drag` sont appelés.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Drag`.

#### 5. DragItem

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

#### 6. Picking

La méthode `Picking` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Picking`.

#### 7. Wait

La méthode `Wait` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Wait`.

#### 8. Drag

La méthode `Drag` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Drag`.

Résultat de la commande externe : Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec timeout>0 un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un article ID.


## Exemples

### Ramassez la pile entière et mettez-la dans votre sac à dos

```vb
# Ramassez la pile entière et mettez-la dans votre sac à dos
#
# Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait
# glisser la souris dans la fenêtre Windows.
#
# Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec
# timeout>0, un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai
# d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un
# article ID.

SUB Main()
    # loot - serial via AddObject. amount=0 signifie la pile entière ; -1/-1 définit une place
    # automatique dans le Gump.
    # DropItem termine la capture du même runtime. La première signifie que la demande a été
    # envoyée, pas la confirmation du serveur.

    # loot - serial via AddObject. amount=0 signifie la pile entière ; -1/-1 définit une place automatique dans le Gump.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- loot - serial via AddObject. amount=0 signifie la pile entière ; -1/-1 définit une place automatique dans le Gump.
- DropItem termine la capture du même runtime. La première signifie que la demande a été envoyée, pas la confirmation du serveur.

### Faites partie de la pile avec une attente limitée

```vb
# Faites partie de la pile avec une attente limitée
#
# Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait
# glisser la souris dans la fenêtre Windows.
#
# Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec
# timeout>0, un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai
# d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un
# article ID.

SUB Main()
    # amount=10 - jusqu'à dix unités d'une pile ; timeout=500 ms.
    # 44/55 - coordonnées à l'intérieur du sac à dos, pas une carte. Si l'élément ne peut pas être
    # récupéré, DropItem n'est pas appelé.

    # amount=10 - jusqu'à dix unités d'une pile ; timeout=500 ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- amount=10 - jusqu'à dix unités d'une pile ; timeout=500 ms.
- 44/55 - coordonnées à l'intérieur du sac à dos, pas une carte. Si l'élément ne peut pas être récupéré, DropItem n'est pas appelé.

### Vérifiez les mains occupées avant de saisir

```vb
# Vérifiez les mains occupées avant de saisir
#
# Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait
# glisser la souris dans la fenêtre Windows.
#
# Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec
# timeout>0, un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai
# d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un
# article ID.

SUB Main()
    # Un argument Drag signifie la pile entière et timeout=0.
    # Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en
    # même temps.

    # Un argument Drag signifie la pile entière et timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

### Quatre coordonnées de souris

```vb
# Quatre coordonnées de souris
#
# Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait
# glisser la souris dans la fenêtre Windows.
#
# Avec les arguments 1..3 Integer : 1 - la demande de levage a été acceptée par le client (avec
# timeout>0, un curseur occupé a également été observé) ; 0 : ascenseur rejeté ou délai
# d'attente expiré. Avec quatre arguments Unit : aucune valeur de retour. Il ne s'agit pas d'un
# article ID.

SUB Main()
    # Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n’existe pas de serial,
    # amount ou timeout.
    # À utiliser uniquement lorsque les éléments requis se trouvent à ces endroits ; Pour les
    # articles, l'adressage par serial est plus fiable.

    # Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n’existe pas de serial, amount ou timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Explication des paramètres et du déroulement:**

- Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n’existe pas de serial, amount ou timeout.
- À utiliser uniquement lorsque les éléments requis se trouvent à ces endroits ; Pour les articles, l'adressage par serial est plus fiable.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
