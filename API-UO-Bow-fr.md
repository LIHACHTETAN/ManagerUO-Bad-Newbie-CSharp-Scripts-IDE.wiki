# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie l'action du personnage bow via GameActions.EmoteAction.

## Syntaxe exacte

```text
UO.Bow() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- C'est l'animation/action du personnage. La commande ne renvoie pas de confirmation du serveur et n'attend pas la fin de l'animation.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Envoie l'action du personnage bow via GameActions.EmoteAction. A ce stade, les `Bow` sont appelés. C'est l'animation/action du personnage. La commande ne renvoie pas de confirmation du serveur et n'attend pas la fin de l'animation.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. Bow

La méthode `Bow` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Bow`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Arc

```vb
# Arc
#
# Envoie l'action du personnage bow via GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Envoyez un arc.

    # Envoyez un arc.
    UO.Bow()
END SUB
```

**Explication des paramètres et du déroulement:**

- Envoyez un arc.

### Inclinez-vous à la connexion

```vb
# Inclinez-vous à la connexion
#
# Envoie l'action du personnage bow via GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La vérification de la connexion précède l'envoi de l'action.

    # La vérification de la connexion précède l'envoi de l'action.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La vérification de la connexion précède l'envoi de l'action.

### Procédure de bienvenue

```vb
# Procédure de bienvenue
#
# Envoie l'action du personnage bow via GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Greet()
    # Envoie un arc sans attendre l'animation.
    UO.Bow()
END SUB

SUB Main()
    # La procédure entièrement déclarée envoie la même action.

    Greet()
END SUB
```

**Explication des paramètres et du déroulement:**

- La procédure entièrement déclarée envoie la même action.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
