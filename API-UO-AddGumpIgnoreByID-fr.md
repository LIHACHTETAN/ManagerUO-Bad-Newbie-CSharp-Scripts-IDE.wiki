# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute le numérique ID gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.

## Syntaxe exacte

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Paramètres

- `ID` — numérique ID gump, qui renvoie `UO.GetGumpInfo`.

## Retour

`Unit`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

## Comportement

- La liste est stockée dans l'état actuel BASIC runtime. Si le ID du gump actuel correspond, le `UO.GetGumpInfo(index)` suivant renvoie un tableau vide. La commande ne ferme pas gump et ne modifie pas la liste des fenêtres visibles. `UO.ClearGumpsIgnore()` efface les exceptions pour ID et serial.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute le numérique ID gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`. L'état de `IgnoredGumpIds` est lu ou modifié. La liste est stockée dans l'état actuel BASIC runtime. Si le ID du gump actuel correspond, le `UO.GetGumpInfo(index)` suivant renvoie un tableau vide. La commande ne ferme pas gump et ne modifie pas la liste des fenêtres visibles. `UO.ClearGumpsIgnore()` efface les exceptions pour ID et serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : `Unit`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.


## Exemples

### Excluez gump avec ID 123 du résultat de UO.GetGumpInfo.

```vb
# Excluez gump avec ID 123 du résultat de UO.GetGumpInfo.
#
# Ajoute le numérique ID gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

SUB Main()
    # Excluez gump avec ID 123 du résultat de UO.GetGumpInfo.

    # Excluez gump avec ID 123 du résultat de UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Explication des paramètres et du déroulement:**

- Excluez gump avec ID 123 du résultat de UO.GetGumpInfo.

### Stockez ID dans une variable avant d'ajouter une exception.

```vb
# Stockez ID dans une variable avant d'ajouter une exception.
#
# Ajoute le numérique ID gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

SUB Main()
    # Stockez ID dans une variable avant d'ajouter une exception.

    # Stockez ID dans une variable avant d'ajouter une exception.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Explication des paramètres et du déroulement:**

- Stockez ID dans une variable avant d'ajouter une exception.

### Ajoutez du ID ; chaque exception affecte GetGumpInfo.

```vb
# Ajoutez du ID ; chaque exception affecte GetGumpInfo.
#
# Ajoute le numérique ID gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

SUB Main()
    # Ajoutez du ID ; chaque exception affecte GetGumpInfo.

    # Ajoutez du ID ; chaque exception affecte GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Explication des paramètres et du déroulement:**

- Ajoutez du ID ; chaque exception affecte GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
