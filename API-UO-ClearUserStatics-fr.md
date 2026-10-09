# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique local.

## Syntaxe exacte

```text
UO.ClearUserStatics() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- State.UserStatics et les objets gestionnaires sont effacés. Les fichiers de carte téléchargés et les éléments réels du serveur ne sont pas supprimés.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique local. A ce stade, les `ClearUserStatics` sont appelés. L'état de `UserStatics` est lu ou modifié. State.UserStatics et les objets gestionnaires sont effacés. Les fichiers de carte téléchargés et les éléments réels du serveur ne sont pas supprimés.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

La méthode `ClearUserStatics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearUserStatics`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique
# local.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique
    # local.

    # Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique local.
    UO.ClearUserStatics()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique local.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique
# local.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Ajoutez une statique locale sur la cellule actuelle, puis supprimez toutes les statiques
    # personnalisées.

    # Ajoutez une statique locale sur la cellule actuelle, puis supprimez toutes les statiques personnalisées.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Explication des paramètres et du déroulement:**

- Ajoutez une statique locale sur la cellule actuelle, puis supprimez toutes les statiques personnalisées.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Supprime toutes les entrées utilisateur static runtime et les objets du gestionnaire statique
# local.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
