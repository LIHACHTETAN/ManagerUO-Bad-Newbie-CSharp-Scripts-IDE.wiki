# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande à l'application client actuelle de quitter via Client.Game.Exit.

## Syntaxe exacte

```text
UO.CloseHandle() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- CloseUO est envoyé au même bridge.CloseHandle. Exit s'exécute sur le thread du jeu ; si Client.Game est manquant, il n'y a aucune action. La commande ne ferme pas un gump distinct.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. CloseHandle

Demande à l'application client actuelle de quitter via Client.Game.Exit. A ce stade, les `CloseHandle` sont appelés. CloseUO est envoyé au même bridge.CloseHandle. Exit s'exécute sur le thread du jeu ; si Client.Game est manquant, il n'y a aucune action. La commande ne ferme pas un gump distinct.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CloseHandle`.

#### 2. CloseHandle

La méthode `CloseHandle` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CloseHandle`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Terminer le client

```vb
# Terminer le client
#
# Demande à l'application client actuelle de quitter via Client.Game.Exit.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'appel demande la résiliation de l'application client.

    # L'appel demande la résiliation de l'application client.
    UO.CloseHandle()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel demande la résiliation de l'application client.

### Condition de résiliation explicite

```vb
# Condition de résiliation explicite
#
# Demande à l'application client actuelle de quitter via Client.Game.Exit.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'exemple montre une condition contrôlée ; la valeur 0 maintient le client ouvert.

    # L'exemple montre une condition contrôlée ; la valeur 0 maintient le client ouvert.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'exemple montre une condition contrôlée ; la valeur 0 maintient le client ouvert.

### Procédure d'achèvement

```vb
# Procédure d'achèvement
#
# Demande à l'application client actuelle de quitter via Client.Game.Exit.
#
# Unit - Il n'y a pas de valeur de retour.

SUB FinishClient(enabled)
    # La sortie est envoyée uniquement lorsque enabled est différent de zéro.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # Un helper entièrement déclaré permet d'activer explicitement la sortie.

    FinishClient(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- Un helper entièrement déclaré permet d'activer explicitement la sortie.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
