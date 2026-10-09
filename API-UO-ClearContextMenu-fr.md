# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime le modèle de menu contextuel local actuel.

## Syntaxe exacte

```text
UO.ClearContextMenu() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Appelle Dispose depuis ServerMenus.Context s'il existe un modèle ; un nouveau menu de serveur peut apparaître après la prochaine requête. Ce n'est pas CloseMenu.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime le modèle de menu contextuel local actuel. A ce stade, les `ClearContextMenu` sont appelés. Appelle Dispose depuis ServerMenus.Context s'il existe un modèle ; un nouveau menu de serveur peut apparaître après la prochaine requête. Ce n'est pas CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

La méthode `ClearContextMenu` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearContextMenu`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Supprime le modèle de menu contextuel local actuel.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprime le modèle de menu contextuel local actuel.

    # Supprime le modèle de menu contextuel local actuel.
    UO.ClearContextMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime le modèle de menu contextuel local actuel.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Supprime le modèle de menu contextuel local actuel.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprimez le menu contextuel local après avoir lu l'instantané.

    # Supprimez le menu contextuel local après avoir lu l'instantané.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprimez le menu contextuel local après avoir lu l'instantané.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Supprime le modèle de menu contextuel local actuel.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
