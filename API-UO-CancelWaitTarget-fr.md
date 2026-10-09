# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface les réponses préparées en forme de croix.

## Syntaxe exacte

```text
UO.CancelWaitTarget() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- Le curseur ouvert reste actif ; il peut être traité manuellement ultérieurement.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Efface les réponses préparées en forme de croix. A ce stade, les `CancelWaitTarget` sont appelés. Les réponses déjà envoyées au serveur ne sont pas rappelées. Le curseur ouvert reste actif ; il peut être traité manuellement ultérieurement. La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

La méthode `CancelWaitTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CancelWaitTarget`.

Résultat de la commande externe : Unit - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Supprimer la préparation

```vb
# Supprimer la préparation
#
# Efface les réponses préparées en forme de croix.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

SUB Main()
    # Il n'y a pas d'arguments.
    # La réponse en attente à self est supprimée.

    # Il n'y a pas d'arguments.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

### Remplacer un point préalablement préparé

```vb
# Remplacer un point préalablement préparé
#
# Efface les réponses préparées en forme de croix.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

SUB Main()
    # 1445/1690/0 est un exemple de nouveau point dans le monde.
    # Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

    # 1445/1690/0 est un exemple de nouveau point dans le monde.
    UO.CancelWaitTarget()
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
# Efface les réponses préparées en forme de croix.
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
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
