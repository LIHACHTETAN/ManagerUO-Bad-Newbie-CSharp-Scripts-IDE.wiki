# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active ou désactive le filtre météo client.

## Syntaxe exacte

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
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

Active ou désactive le filtre météo client. A ce stade, les `SetWeatherFilter` sont appelés. L'état de `WeatherFilter` est lu ou modifié. Écrit l'indicateur normalisé dans runtime state et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

La méthode `SetWeatherFilter` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `SetWeatherFilter` sont appelés.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetWeatherFilter`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Activer sans argument

```vb
# Activer sans argument
#
# Active ou désactive le filtre météo client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un nombre nul d’arguments signifie inclure et non lire.

    # Un nombre nul d’arguments signifie inclure et non lire.
    UO.FilterWeather()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un nombre nul d’arguments signifie inclure et non lire.

### Éteindre

```vb
# Éteindre
#
# Active ou désactive le filtre météo client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # 0 explicite désactive le filtre client.

    # 0 explicite désactive le filtre client.
    UO.FilterWeather(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 explicite désactive le filtre client.

### Allumez puis éteignez

```vb
# Allumez puis éteignez
#
# Active ou désactive le filtre météo client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le filtre s'allume et revient clairement à l'état éteint.

    # Le filtre s'allume et revient clairement à l'état éteint.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le filtre s'allume et revient clairement à l'état éteint.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
