# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Annule tous les anciens menus actifs du serveur via CancelForYoko.

## Syntaxe exacte

```text
UO.CloseMenu() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Parcourt l'instantané ServerMenus et supprime chaque modèle. Ne supprime pas les fenêtres automatiques menu hooks et ne ferme pas les fenêtres aléatoires gump/interface.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Annule tous les anciens menus du serveur actifs via CancelForYoko. A ce stade, les `CloseMenu` sont appelés. Parcourt l'instantané ServerMenus et supprime chaque modèle. Ne supprime pas les fenêtres automatiques menu hooks et ne ferme pas les fenêtres aléatoires gump/interface.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

La méthode `CloseMenu` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CloseMenu`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Annuler les menus ouverts

```vb
# Annuler les menus ouverts
#
# Annule tous les anciens menus actifs du serveur via CancelForYoko.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'annulation s'applique aux anciens menus MenuGump/serveur.

    # L'annulation s'applique aux anciens menus MenuGump/serveur.
    UO.CloseMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'annulation s'applique aux anciens menus MenuGump/serveur.

### Supprimer hooks et annuler le menu

```vb
# Supprimer hooks et annuler le menu
#
# Annule tous les anciens menus actifs du serveur via CancelForYoko.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La sélection automatique et l'ouverture des menus sont gérées par des commandes distinctes.

    # La sélection automatique et l'ouverture des menus sont gérées par des commandes distinctes.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- La sélection automatique et l'ouverture des menus sont gérées par des commandes distinctes.

### Annuler après la visualisation

```vb
# Annuler après la visualisation
#
# Annule tous les anciens menus actifs du serveur via CancelForYoko.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un instantané de la liste est enregistré dans items même après l'annulation du menu.

    # Un instantané de la liste est enregistré dans items même après l'annulation du menu.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un instantané de la liste est enregistré dans items même après l'annulation du menu.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
