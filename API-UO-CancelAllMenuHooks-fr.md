# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime tous les anciens menus de serveur client hooks automatiques enregistrés.

## Syntaxe exacte

```text
UO.CancelAllMenuHooks() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Appelle le responsable ClearMenuHooks. Supprime les règles de sélection uniques et persistantes, notamment AutoMenu et WaitMenu. Cette commande ne ferme pas les menus déjà ouverts ; CloseMenu est utilisé pour cela.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime tous les anciens menus de serveur client hooks automatiques enregistrés. A ce stade, les `ClearMenuHooks` sont appelés. Appelle le responsable ClearMenuHooks. Supprime les règles de sélection uniques et persistantes, notamment AutoMenu et WaitMenu. Cette commande ne ferme pas les menus déjà ouverts ; CloseMenu est utilisé pour cela.

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

La méthode `ClearMenuHooks` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearMenuHooks`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Supprimer tous les hooks

```vb
# Supprimer tous les hooks
#
# Supprime tous les anciens menus de serveur client hooks automatiques enregistrés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La suppression s'applique à l'ensemble du client menu hooks.

    # La suppression s'applique à l'ensemble du client menu hooks.
    UO.CancelAllMenuHooks()
END SUB
```

**Explication des paramètres et du déroulement:**

- La suppression s'applique à l'ensemble du client menu hooks.

### Restreindre l'action AutoMenu

```vb
# Restreindre l'action AutoMenu
#
# Supprime tous les anciens menus de serveur client hooks automatiques enregistrés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Hook est immédiatement supprimé ; les futurs menus correspondants ne sont plus automatiquement
    # sélectionnés.

    # Hook est immédiatement supprimé ; les futurs menus correspondants ne sont plus automatiquement sélectionnés.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**Explication des paramètres et du déroulement:**

- Hook est immédiatement supprimé ; les futurs menus correspondants ne sont plus automatiquement sélectionnés.

### Arrêter la sélection automatique et fermer le menu

```vb
# Arrêter la sélection automatique et fermer le menu
#
# Supprime tous les anciens menus de serveur client hooks automatiques enregistrés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La première commande supprime hooks ; le second annule séparément les anciens menus ouverts.

    # La première commande supprime hooks ; le second annule séparément les anciens menus ouverts.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- La première commande supprime hooks ; le second annule séparément les anciens menus ouverts.

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
