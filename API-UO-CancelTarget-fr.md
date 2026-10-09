# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Annule le curseur actif et efface les réponses préparées en forme de croix.

## Syntaxe exacte

```text
UO.CancelTarget() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- La portée locale callback est annulée ; Pour une cible de serveur active, une annulation de cible est envoyée.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. CancelTarget

Annule le curseur actif et efface les réponses préparées en forme de croix. Les branches d'erreur lancent NativeSubrutineException : les conditions sont données dans le code. Les réponses déjà envoyées au serveur ne sont pas rappelées. Le viseur local callback est annulé ; Pour une cible de serveur active, une annulation de cible est envoyée. La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CancelTarget`.

#### 2. CancelTarget

La méthode `CancelTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetWaitTargetQueue`, `IsTargeting`, `CancelTarget` sont appelés.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CancelTarget`.

#### 3. GetWaitTargetQueue

La méthode `GetWaitTargetQueue` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetPendingTargetSerials` sont appelés.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWaitTargetQueue`.

#### 4. IsTargeting

La méthode `IsTargeting` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsTargeting`.

#### 5. CancelTarget

La méthode `CancelTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `ClearPendingTargets` sont appelés.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CancelTarget`.

Résultat de la commande externe : Unit - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Supprimer la préparation

```vb
# Supprimer la préparation
#
# Annule le curseur actif et efface les réponses préparées en forme de croix.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

SUB Main()
    # Il n'y a pas d'arguments.
    # La réponse en attente à self est supprimée.

    # Il n'y a pas d'arguments.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

### Remplacer un point préalablement préparé

```vb
# Remplacer un point préalablement préparé
#
# Annule le curseur actif et efface les réponses préparées en forme de croix.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

SUB Main()
    # 1445/1690/0 est un exemple de nouveau point dans le monde.
    # Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

    # 1445/1690/0 est un exemple de nouveau point dans le monde.
    UO.CancelTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- 1445/1690/0 est un exemple de nouveau point dans le monde.
- Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

### Refuser après expiration du délai

```vb
# Refuser après expiration du délai
#
# Annule le curseur actif et efface les réponses préparées en forme de croix.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

SUB Main()
    # WAIT=1000 ms est une limitation de cet exemple.
    # La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de
    # réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

    # WAIT=1000 ms est une limitation de cet exemple.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
