# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de secondes 30.

## Syntaxe exacte

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Paramètres

- `targetX` — Monde cible X.
- `x` — Monde cible X.
- `targetY` — Monde cible Y.
- `y` — Monde cible Y.
- `z` — Le troisième argument compatible est accepté mais ignoré. Pour le contrôle de la hauteur, utilisez MoveXYZ.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Il s'agit d'un simple mouvement vers la cible avec une pause 75 ms entre les tentatives, sans recherche complète d'un détour. Pour les nouveaux scénarios avec obstacles, utilisez NewMoveXY.
- Si la valeur exacte X/Y n'est pas atteinte dans les secondes 30, un message s'affiche. Le succès ne peut pas être dérivé du résultat Unit ; comparer les coordonnées.
- MoveOff désactive les étapes clés de cette commande, MoveOn la réactive. PMove avec le mouvement désactivé peut encore attendre jusqu'à la limite.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. PMove

Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de secondes 30.

Formulaires enregistrés :
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

Il s'agit d'un simple mouvement vers la cible avec une pause de 75 ms entre les tentatives, sans recherche à part entière d'un détour. Pour les nouveaux scénarios avec obstacles, utilisez NewMoveXY.

Fragment testé C# :
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `PMove`.

#### 2. PMove

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Si la valeur exacte X/Y n’est pas atteinte dans les secondes 30, un message s’affiche. Le succès ne peut pas être dérivé du résultat Unit ; comparer les coordonnées.

Fragment testé C# :
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `PMove`.

#### 3. MakeStepByKey

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

MoveOff désactive les étapes clés de cette commande, MoveOn la réactive. PMove avec le mouvement désactivé peut encore attendre jusqu'à la limite.

Fragment testé C# :
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MakeStepByKey`.

#### 4. Wait

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

MoveOff désactive les étapes clés de cette commande, MoveOn la réactive. PMove avec le mouvement désactivé peut encore attendre jusqu'à la limite.

Fragment testé C# :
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

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Passez la prochaine place

```vb
# Passez la prochaine place
#
# Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de secondes 30.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # x/y définit la destination. MoveOn active les étapes du clavier.
    # PMove ne renvoie pas de nombre : la position est lue séparément.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y définit la destination. MoveOn active les étapes du clavier.
- PMove ne renvoie pas de nombre : la position est lue séparément.

### Vérifiez le résultat par coordonnées

```vb
# Vérifiez le résultat par coordonnées
#
# Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de secondes 30.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Remplacez 1445/1690 par votre point accessible.
    # Le contrôle compare les deux coordonnées ; Unit ne convient pas à IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Remplacez 1445/1690 par votre point accessible.
- Le contrôle compare les deux coordonnées ; Unit ne convient pas à IF UO.PMove(...).

### Forme compatible avec le troisième argument

```vb
# Forme compatible avec le troisième argument
#
# Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de secondes 30.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # X/Y coïncident avec les actuels, il n'est donc pas nécessaire d'y aller.
    # z=20 est ignoré et n'atteint pas l'étage supérieur. Pour cela vous avez besoin de MoveXYZ avec un vrai point
    # escaliers.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Explication des paramètres et du déroulement:**

- X/Y coïncident avec les actuels, il n'est donc pas nécessaire d'y aller.
- z=20 est ignoré et n'atteint pas l'étage supérieur. Pour cela, vous avez besoin du MoveXYZ avec un véritable point d'échelle.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
