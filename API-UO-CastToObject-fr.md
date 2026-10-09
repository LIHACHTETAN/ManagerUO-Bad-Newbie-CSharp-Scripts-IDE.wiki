# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Place une cible d'objet en attente et envoie un sort par nom ou numéro ID.

## Syntaxe exacte

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Paramètres

- `SpellName` — String avec le nom du sort, y compris underscore au lieu d'un espace, ou le numérique ID pour bridge.Cast.
- `ObjID` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Integer/résultat logique 1 - le client a accepté la demande Cast ; 0 - demande rejetée. La réussite du sort n'est pas confirmée par le serveur.

## Comportement

- La forme chaîne passe par CastAtTarget ; la forme numérique met WaitTargetObject, puis bridge.Cast. Si Cast échoue, la cible en attente est annulée. Après acceptation, ticksSpell est mis à jour.
- Bridge rejette spellId non positif, aucune connexion et caractère mort. Le minuteur marque l'envoi, pas la fin du casting ; le résultat de l'impact sur l'objet dépend du serveur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Place une cible d'objet en attente et envoie un sort par nom ou numéro ID. A ce stade, `Cast`, `CancelTarget` sont appelés. La forme chaîne passe par CastAtTarget ; la forme numérique met WaitTargetObject, puis bridge.Cast. Si Cast échoue, la cible en attente est annulée. Après acceptation, ticksSpell est mis à jour. Bridge rejette spellId non positif, aucune connexion et caractère mort. Le minuteur marque l'envoi, pas la fin du casting ; le résultat de l'impact sur l'objet dépend du serveur.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

La méthode `CastAtTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Cast` sont appelés.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CastAtTarget`.

#### 3. CastAtTarget

La méthode `CastAtTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `Cast`, `CancelTarget` sont appelés.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CastAtTarget`.

#### 4. Timer

La méthode `Timer` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Timer`.

#### 5. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObject`.

#### 6. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `WaitTargetObject` sont appelés.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObject`.

#### 7. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObject`.

#### 8. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `WaitTargetObject` sont appelés.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObject`.

#### 9. Cast

La méthode `Cast` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Cast`.

#### 10. CancelTarget

La méthode `CancelTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `ClearPendingTargets` sont appelés.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CancelTarget`.

#### 11. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `QueueTarget` sont appelés.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

#### 12. WaitTargetObject

La méthode `WaitTargetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `QueueTarget` sont appelés.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

Résultat de la commande externe : Integer/résultat logique 1 - le client a accepté la demande Cast ; 0 - demande rejetée. La réussite du sort n'est pas confirmée par le serveur.


## Exemples

### Offrez-vous

```vb
# Offrez-vous
#
# Place une cible d'objet en attente et envoie un sort par nom ou numéro ID.
#
# Integer/résultat logique 1 - le client a accepté la demande Cast ; 0 - demande rejetée. La
# réussite du sort n'est pas confirmée par le serveur.

SUB Main()
    # Heal fait de self la cible du prochain curseur du serveur.

    # Heal fait de self la cible du prochain curseur du serveur.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Explication des paramètres et du déroulement:**

- Heal fait de self la cible du prochain curseur du serveur.

### Numérique ID

```vb
# Numérique ID
#
# Place une cible d'objet en attente et envoie un sort par nom ou numéro ID.
#
# Integer/résultat logique 1 - le client a accepté la demande Cast ; 0 - demande rejetée. La
# réussite du sort n'est pas confirmée par le serveur.

SUB Main()
    # La forme numérique transmet ID 4 au client ; 1 signifie envoyer une demande.

    # La forme numérique transmet ID 4 au client ; 1 signifie envoyer une demande.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Explication des paramètres et du déroulement:**

- La forme numérique transmet ID 4 au client ; 1 signifie envoyer une demande.

### Vérifier l'objet sélectionné

```vb
# Vérifier l'objet sélectionné
#
# Place une cible d'objet en attente et envoie un sort par nom ou numéro ID.
#
# Integer/résultat logique 1 - le client a accepté la demande Cast ; 0 - demande rejetée. La
# réussite du sort n'est pas confirmée par le serveur.

SUB Main()
    # La vérification de l'existence locale permet d'éviter d'utiliser le lasttarget manquant.

    # La vérification de l'existence locale permet d'éviter d'utiliser le lasttarget manquant.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La vérification de l'existence locale permet d'éviter d'utiliser le lasttarget manquant.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
