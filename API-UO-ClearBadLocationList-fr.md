# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime toutes les paires enregistrées par SetBadLocation.

## Syntaxe exacte

```text
UO.ClearBadLocationList() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Ne change pas la carte, les personnages ou les obstacles sur le serveur. Seule la liste d'applications runtime est effacée.
- Le tableau de chemins déjà reçu et l'instantané des interdictions de l'itinéraire en cours ne sont pas modifiés. Pour un nouveau résultat, répétez la demande de chemin ou recommencez le mouvement. La liste SetBadObject est effacée séparément.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime toutes les paires enregistrées par SetBadLocation. L'état de `BadLocations` est lu ou modifié. Ne change pas la carte, les personnages ou les obstacles sur le serveur. Seule la liste d'applications runtime est effacée. Le tableau de chemins déjà reçu et l'instantané des interdictions de l'itinéraire en cours ne sont pas modifiés. Pour un nouveau résultat, répétez la demande de chemin ou recommencez le mouvement. La liste SetBadObject est effacée séparément.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Unit - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Effacer la liste

```vb
# Effacer la liste
#
# Supprime toutes les paires enregistrées par SetBadLocation.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # Il n'y a pas de paramètres.
    # Il n'y a pas de valeur de retour.

    # Il n'y a pas de paramètres.
    UO.ClearBadLocationList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres.
- Il n'y a pas de valeur de retour.

### Commencer une nouvelle série d'interdictions

```vb
# Commencer une nouvelle série d'interdictions
#
# Supprime toutes les paires enregistrées par SetBadLocation.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
    # Il ne s’agit pas d’un obstacle physique ni d’un changement de carte client.

    # Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
- Il ne s’agit pas d’un obstacle physique ni d’un changement de carte client.

### Répéter le calcul après le nettoyage

```vb
# Répéter le calcul après le nettoyage
#
# Supprime toutes les paires enregistrées par SetBadLocation.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # L'objectif est quatre cellules à l'est, Optimized=TRUE, Accuracy=0.
    # Un tableau vide après l'effacement peut être dû à une obstruction courante ou à une limite de
    # recherche.

    # L'objectif est quatre cellules à l'est, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'objectif est quatre cellules à l'est, Optimized=TRUE, Accuracy=0.
- Un tableau vide après l'effacement peut être dû à une obstruction courante ou à une limite de recherche.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
