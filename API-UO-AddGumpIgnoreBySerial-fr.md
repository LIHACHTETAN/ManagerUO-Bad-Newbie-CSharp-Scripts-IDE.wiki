# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute serial gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.

## Syntaxe exacte

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Paramètres

- `Serial` — numérique serial gump, qui renvoie `UO.GetGumpInfo`.

## Retour

`Unit`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

## Comportement

- La liste est stockée dans l'état actuel BASIC runtime. Si le serial du gump actuel correspond, le `UO.GetGumpInfo(index)` suivant renvoie un tableau vide. La commande ne ferme pas gump et ne modifie pas la liste des fenêtres visibles. `UO.ClearGumpsIgnore()` efface les exceptions pour serial et ID.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute serial gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`. L'état de `IgnoredGumpSerials` est lu ou modifié. La liste est stockée dans l'état actuel BASIC runtime. Si le serial du gump actuel correspond, le `UO.GetGumpInfo(index)` suivant renvoie un tableau vide. La commande ne ferme pas gump et ne modifie pas la liste des fenêtres visibles. `UO.ClearGumpsIgnore()` efface les exceptions pour serial et ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : `Unit`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.


## Exemples

### Excluez gump avec serial 1073741824 du résultat de UO.GetGumpInfo.

```vb
# Excluez gump avec serial 1073741824 du résultat de UO.GetGumpInfo.
#
# Ajoute serial gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a
# traité.

SUB Main()
    # Excluez gump avec serial 1073741824 du résultat de UO.GetGumpInfo.

    # Excluez gump avec serial 1073741824 du résultat de UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Explication des paramètres et du déroulement:**

- Excluez gump avec serial 1073741824 du résultat de UO.GetGumpInfo.

### Passez serial à partir de la variable.

```vb
# Passez serial à partir de la variable.
#
# Ajoute serial gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a
# traité.

SUB Main()
    # Passez serial à partir de la variable.

    # Passez serial à partir de la variable.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Explication des paramètres et du déroulement:**

- Passez serial à partir de la variable.

### Exclure deux serial gump de l'émission de GetGumpInfo.

```vb
# Exclure deux serial gump de l'émission de GetGumpInfo.
#
# Ajoute serial gump à la liste d'exclusion locale utilisée par `UO.GetGumpInfo`.
#
# `Unit`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a
# traité.

SUB Main()
    # Exclure deux serial gump de l'émission de GetGumpInfo.

    # Exclure deux serial gump de l'émission de GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Explication des paramètres et du déroulement:**

- Exclure deux serial gump de l'émission de GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
