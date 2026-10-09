# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active ou désactive le filtre vocal du client.

## Syntaxe exacte

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```

## Paramètres

- `enabled` — Valeur facultative : sans argument, le filtre est activé ; 0 s'éteint, Integer non nul s'allume.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Écrit l'indicateur normalisé dans runtime state et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Active ou désactive le filtre vocal du client. A ce stade, les `SetSpeechFilter` sont appelés. L'état de `SpeechFilter` est lu ou modifié. Écrit l'indicateur normalisé dans runtime state et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

La méthode `SetSpeechFilter` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `SetSpeechFilter` sont appelés.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetSpeechFilter`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Activer sans argument

```vb
# Activer sans argument
#
# Active ou désactive le filtre vocal du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un nombre nul d’arguments signifie inclure et non lire.

    # Un nombre nul d’arguments signifie inclure et non lire.
    UO.FilterSpeech()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un nombre nul d’arguments signifie inclure et non lire.

### Éteindre

```vb
# Éteindre
#
# Active ou désactive le filtre vocal du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # 0 explicite désactive le filtre client.

    # 0 explicite désactive le filtre client.
    UO.FilterSpeech(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 explicite désactive le filtre client.

### Allumez puis éteignez

```vb
# Allumez puis éteignez
#
# Active ou désactive le filtre vocal du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le filtre s'allume et revient clairement à l'état éteint.

    # Le filtre s'allume et revient clairement à l'état éteint.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le filtre s'allume et revient clairement à l'état éteint.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
