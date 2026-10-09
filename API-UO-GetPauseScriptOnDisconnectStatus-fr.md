# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le paramètre de pause du script lorsque le gestionnaire est désactivé.

## Syntaxe exacte

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 — PauseScriptsOnDisconnect activé ; 0 - désactivé.

## Comportement

- Lit l'indicateur du gestionnaire, pas la pause actuelle d'un script individuel. L'appel lui-même ne se met pas en pause ou ne reprend pas la pause.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le paramètre de pause du script lorsque le gestionnaire est désactivé. A ce stade, les `GetPauseScriptOnDisconnectStatus` sont appelés. Lit l'indicateur du gestionnaire, pas la pause actuelle d'un script individuel. L'appel lui-même ne se met pas en pause ou ne reprend pas la pause.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

La méthode `GetPauseScriptOnDisconnectStatus` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetPauseScriptOnDisconnectStatus`.

Résultat de la commande externe : Integer 1 - PauseScriptsOnDisconnect activé ; 0 - désactivé.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Lit le paramètre de pause du script lorsque le gestionnaire est désactivé.
#
# Integer 1 — PauseScriptsOnDisconnect activé ; 0 - désactivé.

SUB Main()
    # La valeur décrit le paramètre du gestionnaire.

    # La valeur décrit le paramètre du gestionnaire.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur décrit le paramètre du gestionnaire.

### Vérifiez la connexion séparément

```vb
# Vérifiez la connexion séparément
#
# Lit le paramètre de pause du script lorsque le gestionnaire est désactivé.
#
# Integer 1 — PauseScriptsOnDisconnect activé ; 0 - désactivé.

SUB Main()
    # L'indicateur de configuration et la connexion sont lus indépendamment.

    # L'indicateur de configuration et la connexion sont lus indépendamment.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'indicateur de configuration et la connexion sont lus indépendamment.

### Enregistrer de la valeur

```vb
# Enregistrer de la valeur
#
# Lit le paramètre de pause du script lorsque le gestionnaire est désactivé.
#
# Integer 1 — PauseScriptsOnDisconnect activé ; 0 - désactivé.

SUB Main()
    # La variable contient un instantané du paramètre au moment de la lecture.

    # La variable contient un instantané du paramètre au moment de la lecture.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Explication des paramètres et du déroulement:**

- La variable contient un instantané du paramètre au moment de la lecture.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
