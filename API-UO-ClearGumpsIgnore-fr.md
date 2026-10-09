# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface les deux ensembles de gump ID et gump serial runtime ignorés.

## Syntaxe exacte

```text
UO.ClearGumpsIgnore() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Ne ferme pas les fenêtres. Après l'effacement, GetGumpInfo peut à nouveau renvoyer un instantané du gump précédemment ignoré.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Efface les deux ensembles de gump ID et gump serial runtime ignorés. L'état de `IgnoredGumpIds`, `IgnoredGumpSerials` est lu ou modifié. Ne ferme pas les fenêtres. Après l'effacement, GetGumpInfo peut à nouveau renvoyer un instantané du gump précédemment ignoré.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Efface les deux ensembles de gump ID et gump serial runtime ignorés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Efface les deux ensembles de gump ID et gump serial runtime ignorés.

    # Efface les deux ensembles de gump ID et gump serial runtime ignorés.
    UO.ClearGumpsIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Efface les deux ensembles de gump ID et gump serial runtime ignorés.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Efface les deux ensembles de gump ID et gump serial runtime ignorés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprimez la règle d'ignorance ajoutée.

    # Supprimez la règle d'ignorance ajoutée.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprimez la règle d'ignorance ajoutée.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Efface les deux ensembles de gump ID et gump serial runtime ignorés.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
