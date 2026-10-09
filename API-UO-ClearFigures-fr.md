# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime toutes les formes de carte personnalisées et leurs entrées runtime.

## Syntaxe exacte

```text
UO.ClearFigures() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Efface WorldMapGump.ClearYokoMapFigures et state.MapFigures. La carte de base et UserStatics ne sont pas modifiés.
- ClearYokoMapFigures efface la collection statique WorldMapGump au cours du processus, puis la commande efface MapFigures de son runtime state. Cette étendue de nettoyage est déterminée par la collection globale de clients, et pas seulement par le nom du script appelant.
- Les repères personnels ordinaires de la carte (userMarkers.usr) sont conservés.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime toutes les formes de carte personnalisées et leurs entrées runtime. A ce stade, les `ClearMapFigures` sont appelés. L'état de `MapFigures` est lu ou modifié. Nettoie les WorldMapGump.ClearYokoMapFigures et state.MapFigures. La carte de base et UserStatics ne sont pas modifiés. Les repères personnels ordinaires de la carte (userMarkers.usr) sont conservés.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

La méthode `ClearMapFigures` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearMapFigures`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Supprime toutes les formes de carte personnalisées et leurs entrées runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprime toutes les formes de carte personnalisées et leurs entrées runtime.

    # Supprime toutes les formes de carte personnalisées et leurs entrées runtime.
    UO.ClearFigures()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime toutes les formes de carte personnalisées et leurs entrées runtime.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Supprime toutes les formes de carte personnalisées et leurs entrées runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes
    # personnalisées.

    # Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes personnalisées.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Explication des paramètres et du déroulement:**

- Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes personnalisées.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Supprime toutes les formes de carte personnalisées et leurs entrées runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
