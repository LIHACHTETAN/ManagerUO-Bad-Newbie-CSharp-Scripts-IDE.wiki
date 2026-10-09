# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise l'élément de coloration transféré ; avec le deuxième argument, prédéfinit l'objet wait-target.

## Syntaxe exacte

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Paramètres

- `dyeObject` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.
- `target` — Objet facultatif/serial de la cible suivante. Sans le deuxième argument, aucun nouvel objectif n’est fixé.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- La forme à deux arguments appelle d'abord WaitTargetObject(target), puis UseObject(dyeObject). La forme à un argument utilise uniquement le sujet. Il s'agit d'envoyer des actions ; la couleur, le droit de coloration et le total sont déterminés par le serveur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Utilise l'élément de coloration transféré ; avec le deuxième argument, prédéfinit l'objet wait-target. A ce stade, `WaitTargetObject`, `UseObject`, `GetLastObject` sont appelés. La forme à deux arguments appelle d'abord WaitTargetObject(target), puis UseObject(dyeObject). La forme à un argument utilise uniquement le sujet. Il s'agit d'envoyer des actions ; la couleur, le droit de coloration et le total sont déterminés par le serveur.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `QueueTarget` sont appelés.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

#### 3. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `QueueTarget` sont appelés.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

#### 4. UseObject

La méthode `UseObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

#### 5. GetLastObject

La méthode `GetLastObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastObject`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Utiliser un objet à colorier

```vb
# Utiliser un objet à colorier
#
# Utilise l'élément de coloration transféré ; avec le deuxième argument, prédéfinit l'objet
# wait-target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un appel à un argument ne spécifie pas de cible.

    # Un appel à un argument ne spécifie pas de cible.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Un appel à un argument ne spécifie pas de cible.

### Colorie la cible sélectionnée

```vb
# Colorie la cible sélectionnée
#
# Utilise l'élément de coloration transféré ; avec le deuxième argument, prédéfinit l'objet
# wait-target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Target est placé avant de double-cliquer sur dye.

    # Target est placé avant de double-cliquer sur dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Target est placé avant de double-cliquer sur dye.

### Noms enregistrés

```vb
# Noms enregistrés
#
# Utilise l'élément de coloration transféré ; avec le deuxième argument, prédéfinit l'objet
# wait-target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'exemple utilise les noms précédemment enregistrés dye et cloth.

    # L'exemple utilise les noms précédemment enregistrés dye et cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'exemple utilise les noms précédemment enregistrés dye et cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
