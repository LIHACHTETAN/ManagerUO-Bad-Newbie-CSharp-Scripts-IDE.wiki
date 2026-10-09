# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie à Windows/SDL une demande pour amener la fenêtre du client actuel au premier plan. Il n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément, d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de fenêtres.

## Syntaxe exacte

```text
UO.ActivateHandle() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

`Unit`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le système de fenêtrage l'a mis au premier plan.

## Comportement

- Le client ouvre la fenêtre d'affichage du jeu via SDL. La commande n'envoie pas de paquet de jeu et n'effectue pas d'action dans le monde. Une fenêtre réduite ou des limitations du système de fenêtres peuvent empêcher la mise au point réelle.
- RequireGameView nécessite Client.Game. Si la fenêtre graphique ClassicUO n'est pas ouverte, bridge rejette InvalidOperationException. SDL_RaiseWindow demande l'élévation d'une fenêtre existante ; La décision concernant la mise au point est laissée au système de fenêtres.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ActivateHandle

Envoie à Windows/SDL une demande pour amener la fenêtre du client actuel au premier plan. Il n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément, d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de fenêtres. A ce stade, les `ActivateHandle` sont appelés. Le client ouvre la fenêtre d'affichage du jeu via SDL. La commande n'envoie pas de paquet de jeu et n'effectue pas d'action dans le monde. Une fenêtre réduite ou des limitations du système de fenêtres peuvent empêcher la mise au point réelle.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ActivateHandle`.

#### 2. ActivateHandle

La méthode `ActivateHandle` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ActivateHandle`.

#### 3. RequireGameView

RequireGameView nécessite Client.Game. Si la fenêtre graphique ClassicUO n'est pas ouverte, bridge rejette InvalidOperationException. SDL_RaiseWindow demande l'élévation d'une fenêtre existante ; La décision concernant la mise au point est laissée au système de fenêtres.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequireGameView`.

Résultat de la commande externe : `Unit`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le système de fenêtrage l'a mis au premier plan.


## Exemples

### Demander que la fenêtre client soit mise au premier plan.

```vb
# Demander que la fenêtre client soit mise au premier plan.
#
# Envoie à Windows/SDL une demande pour amener la fenêtre du client actuel au premier plan. Il
# n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément,
# d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de
# fenêtres.
#
# `Unit`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le
# système de fenêtrage l'a mis au premier plan.

SUB Main()
    # Demander que la fenêtre client soit mise au premier plan.

    # Demander que la fenêtre client soit mise au premier plan.
    UO.ActivateHandle()
END SUB
```

**Explication des paramètres et du déroulement:**

- Demander que la fenêtre client soit mise au premier plan.

### Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.

```vb
# Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.
#
# Envoie à Windows/SDL une demande pour amener la fenêtre du client actuel au premier plan. Il
# n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément,
# d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de
# fenêtres.
#
# `Unit`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le
# système de fenêtrage l'a mis au premier plan.

SUB Main()
    # Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.

    # Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.

### Enveloppez l’action de la fenêtre dans une procédure réutilisable.

```vb
# Enveloppez l’action de la fenêtre dans une procédure réutilisable.
#
# Envoie à Windows/SDL une demande pour amener la fenêtre du client actuel au premier plan. Il
# n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément,
# d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de
# fenêtres.
#
# `Unit`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le
# système de fenêtrage l'a mis au premier plan.

SUB RunAction()
    # Enveloppez l’action de la fenêtre dans une procédure réutilisable.
    UO.ActivateHandle()
END SUB

SUB Main()
    # Enveloppez l’action de la fenêtre dans une procédure réutilisable.
    # Exécutez la demande via une procédure auxiliaire.

    # Exécutez la demande via une procédure auxiliaire.
    RunAction()
END SUB
```

**Explication des paramètres et du déroulement:**

- Enveloppez l’action de la fenêtre dans une procédure réutilisable.
- Exécutez la demande via une procédure auxiliaire.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
