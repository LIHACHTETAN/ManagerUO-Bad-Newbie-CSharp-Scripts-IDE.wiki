# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.

## Syntaxe exacte

```text
UO.ClearBadObjectList() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Il n'y a pas de paramètres. Rappeler lorsque la liste est vide est sûr.
- Ne nettoie pas le SetBadLocation et n’élimine pas les obstructions naturelles. Une nouvelle demande de mouvement ou de chemin utilise la liste effacée ; l'itinéraire précédemment démarré enregistre son propre instantané.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel. L'état de `BadObjects` est lu ou modifié. Il n'y a pas de paramètres. Rappeler lorsque la liste est vide est sûr. Ne nettoie pas le SetBadLocation et n’élimine pas les obstructions naturelles. Une nouvelle demande de mouvement ou de chemin utilise la liste effacée ; l'itinéraire précédemment démarré enregistre son propre instantané.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Unit - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Réinitialiser les règles des articles

```vb
# Réinitialiser les règles des articles
#
# Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
    # Il n'y a aucun résultat true/false et il n'y a pas de nombre de règles supprimées.

    # Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
    UO.ClearBadObjectList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
- Il n'y a aucun résultat true/false et il n'y a pas de nombre de règles supprimées.

### Remplacer l'ensemble de règles

```vb
# Remplacer l'ensemble de règles
#
# Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
    # Radius=2 élimine le carré 5×5 autour des éléments appropriés dans l'itinéraire suivant.

    # Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**Explication des paramètres et du déroulement:**

- Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
- Radius=2 élimine le carré 5×5 autour des éléments appropriés dans l'itinéraire suivant.

### Recalculer le chemin après avoir complètement réinitialisé les restrictions de l'application

```vb
# Recalculer le chemin après avoir complètement réinitialisé les restrictions de l'application
#
# Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas
# true/false ni le nombre d'étapes.

SUB Main()
    # Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les
    # deux.
    # Les trois carrés à l’est sont un exemple de cible. La praticabilité de la carte, l'altitude et
    # la limite de recherche sont préservées ; un tableau vide est toujours un résultat valide.

    # Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les deux.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les deux.
- Les trois carrés à l’est sont un exemple de cible. La praticabilité de la carte, l'altitude et la limite de recherche sont préservées ; un tableau vide est toujours un résultat valide.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
