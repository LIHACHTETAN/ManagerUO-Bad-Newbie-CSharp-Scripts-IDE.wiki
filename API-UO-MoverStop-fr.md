# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Arrête l'itinéraire automatique Pathfinder.

## Syntaxe exacte

```text
UO.MoverStop() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Supprime le mouvement automatique local. Les étapes déjà envoyées et les confirmations du serveur ne sont pas rappelées.
- Ce n'est pas TerminateAll : l'exécution des lignes restantes du script et des autres procédures se poursuit.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Arrête l'itinéraire automatique Pathfinder.

Formulaires enregistrés :
```text
UO.MoverStop() -> Unit
```

Supprime le mouvement automatique local. Les étapes déjà envoyées et les confirmations du serveur ne sont pas rappelées.

Fragment testé C# :
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StopMoving

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Il ne s'agit pas de TerminateAll : l'exécution des lignes restantes du script et des autres procédures se poursuit.

Fragment testé C# :
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StopMoving`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Supprimer l'itinéraire

```vb
# Supprimer l'itinéraire
#
# Arrête l'itinéraire automatique Pathfinder.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Il n'y a pas d'arguments.
    # La commande ne renvoie pas de code de réussite.

    UO.MoverStop()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- La commande ne renvoie pas de code de réussite.

### Arrêtez-vous uniquement lorsque l'itinéraire est actif

```vb
# Arrêtez-vous uniquement lorsque l'itinéraire est actif
#
# Arrête l'itinéraire automatique Pathfinder.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Move() lit le mouvement automatique.
    # Print — message de script local ; ce n'est pas une confirmation du serveur.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Move() lit le mouvement automatique.
- Print — message de script local ; ce n'est pas une confirmation du serveur.

### Arrêtez de bouger et vérifiez la position

```vb
# Arrêtez de bouger et vérifiez la position
#
# Arrête l'itinéraire automatique Pathfinder.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # WAIT=100 ms permet au client de traiter les prochains événements.
    # Après l'arrêt, les coordonnées sont lues séparément ; le délai ne garantit pas la réception de tous les réseaux
    # confirmations.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT=100 ms permet au client de traiter les prochains événements.
- Après l'arrêt, les coordonnées sont lues séparément ; le délai ne garantit pas la réception de tous les accusés de réception du réseau.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
