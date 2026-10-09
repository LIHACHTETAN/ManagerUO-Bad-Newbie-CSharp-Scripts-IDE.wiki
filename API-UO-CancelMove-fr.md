# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Désactive l'autorisation de mouvements ultérieurs du script via MoveOff.

## Syntaxe exacte

```text
UO.CancelMove() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Appelle MoveOff, qui met runtime/manager dans l'état MoveEnabled=false. Pour réactiver le mouvement, MoveOn est nécessaire. La commande n'annule pas les étapes déjà envoyées.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Désactive l'autorisation de mouvements ultérieurs du script via MoveOff. Appelle MoveOff, qui met runtime/manager dans l'état MoveEnabled=false. Pour réactiver le mouvement, MoveOn est nécessaire. La commande n'annule pas les étapes déjà envoyées.

```csharp
case "cancelmove": MoveOff(); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. MoveOff

La méthode `MoveOff` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `EnableMove` sont appelés.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveOff`.

#### 3. EnableMove

La méthode `EnableMove` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `MoveEnabled` est lu ou modifié.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `EnableMove`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Refuser le mouvement

```vb
# Refuser le mouvement
#
# Désactive l'autorisation de mouvements ultérieurs du script via MoveOff.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Les commandes de mouvement suivantes respectent la résolution désactivée.

    # Les commandes de mouvement suivantes respectent la résolution désactivée.
    UO.CancelMove()
END SUB
```

**Explication des paramètres et du déroulement:**

- Les commandes de mouvement suivantes respectent la résolution désactivée.

### Autoriser à nouveau le mouvement

```vb
# Autoriser à nouveau le mouvement
#
# Désactive l'autorisation de mouvements ultérieurs du script via MoveOff.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # MoveOn restaure clairement la résolution.

    # MoveOn restaure clairement la résolution.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Explication des paramètres et du déroulement:**

- MoveOn restaure clairement la résolution.

### Arrêt de protection en cas d'absence de connexion

```vb
# Arrêt de protection en cas d'absence de connexion
#
# Désactive l'autorisation de mouvements ultérieurs du script via MoveOff.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Une connexion déconnectée est utilisée comme condition pour interdire les étapes ultérieures.

    # Une connexion déconnectée est utilisée comme condition pour interdire les étapes ultérieures.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une connexion déconnectée est utilisée comme condition pour interdire les étapes ultérieures.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
