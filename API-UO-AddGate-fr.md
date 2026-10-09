# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute la valeur transmise à la liste legacy `AddGate` de l'état BASIC runtime. Dans l’implémentation actuelle, l’appel n’ouvre pas la porte et ne déclenche pas la téléportation.

## Syntaxe exacte

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## Paramètres

- `bookSerial` — une valeur d'identifiant qu'un script compatible enregistre en tant qu'entrée de liste legacy. Dans le runtime actuel, la valeur est sérialisée en chaîne ; La commande ne vérifie pas l'existence d'un objet dans le monde.

## Retour

`Unit`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

## Comportement

- La valeur est ajoutée à la liste `AddGate` de l'état actuel runtime. Dans ClassicUO, ce compatibility-list ne déclenche pas d'action de jeu et n'a pas de getter public documenté à lire.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Ajoute la valeur transmise à la liste legacy `AddGate` de l'état BASIC runtime. Dans l’implémentation actuelle, l’appel n’ouvre pas la porte et ne déclenche pas la téléportation. La valeur est ajoutée à la liste `AddGate` de l'état actuel runtime. Dans ClassicUO, ce compatibility-list ne déclenche pas d'action de jeu et n'a pas de getter public documenté à lire.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : `Unit`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.


## Exemples

### Enregistrez l'ID sous forme de données legacy sans ouvrir le portail.

```vb
# Enregistrez l'ID sous forme de données legacy sans ouvrir le portail.
#
# Ajoute la valeur transmise à la liste legacy `AddGate` de l'état BASIC runtime. Dans
# l’implémentation actuelle, l’appel n’ouvre pas la porte et ne déclenche pas la téléportation.
#
# `Unit`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

SUB Main()
    # Enregistrez l'ID sous forme de données legacy sans ouvrir le portail.

    # Enregistrez l'ID sous forme de données legacy sans ouvrir le portail.
    UO.AddGate('0x40012345')
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez l'ID sous forme de données legacy sans ouvrir le portail.

### Utilisez la valeur de la chaîne transmise à un script compatible.

```vb
# Utilisez la valeur de la chaîne transmise à un script compatible.
#
# Ajoute la valeur transmise à la liste legacy `AddGate` de l'état BASIC runtime. Dans
# l’implémentation actuelle, l’appel n’ouvre pas la porte et ne déclenche pas la téléportation.
#
# `Unit`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

SUB Main()
    # Utilisez la valeur de la chaîne transmise à un script compatible.

    # Utilisez la valeur de la chaîne transmise à un script compatible.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**Explication des paramètres et du déroulement:**

- Utilisez la valeur de la chaîne transmise à un script compatible.

### Écrivez la valeur dans la liste runtime AddGate.

```vb
# Écrivez la valeur dans la liste runtime AddGate.
#
# Ajoute la valeur transmise à la liste legacy `AddGate` de l'état BASIC runtime. Dans
# l’implémentation actuelle, l’appel n’ouvre pas la porte et ne déclenche pas la téléportation.
#
# `Unit`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

SUB RememberGateBook(bookSerial AS String)
    # Écrivez la valeur dans la liste runtime AddGate.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # Écrivez la valeur dans la liste runtime AddGate.
    # L'appel stocke les données compatibility ; il n'utilise pas le livre dans le monde.

    # L'appel stocke les données compatibility ; il n'utilise pas le livre dans le monde.
    RememberGateBook('0x40012345')
END SUB
```

**Explication des paramètres et du déroulement:**

- Écrivez la valeur dans la liste runtime AddGate.
- L'appel stocke les données compatibility ; il n'utilise pas le livre dans le monde.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
