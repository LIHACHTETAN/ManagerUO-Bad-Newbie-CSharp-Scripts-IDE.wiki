# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute la valeur transmise à la liste legacy `AddRecall` de l'état BASIC runtime. Dans l'implémentation actuelle, l'appel n'utilise pas le livre et ne déclenche pas de téléportation.

## Syntaxe exacte

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Paramètres

- `bookSerial` — une valeur d'identifiant qu'un script compatible enregistre en tant qu'entrée de liste legacy. Runtime sérialise la valeur transmise dans une chaîne.

## Retour

`Unit`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

## Comportement

- La valeur est ajoutée à la liste `AddRecall` de l'état actuel runtime. Dans ClassicUO, ce compatibility-list lui-même n'envoie pas de commandes de jeu et n'a pas de getter public documenté à lire.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Ajoute la valeur transmise à la liste legacy `AddRecall` de l'état BASIC runtime. Dans l'implémentation actuelle, l'appel n'utilise pas le livre et ne déclenche pas de téléportation. La valeur est ajoutée à la liste `AddRecall` de l'état actuel runtime. Dans ClassicUO, ce compatibility-list n'envoie pas lui-même de commandes de jeu et n'a pas de getter public documenté à lire.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : `Unit`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.


## Exemples

### Enregistrez la valeur sous forme de données compatibility, n'exécutez pas Recall.

```vb
# Enregistrez la valeur sous forme de données compatibility, n'exécutez pas Recall.
#
# Ajoute la valeur transmise à la liste legacy `AddRecall` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel n'utilise pas le livre et ne déclenche pas de
# téléportation.
#
# `Unit`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

SUB Main()
    # Enregistrez la valeur sous forme de données compatibility, n'exécutez pas Recall.

    # Enregistrez la valeur sous forme de données compatibility, n'exécutez pas Recall.
    UO.AddRecall('0x40012345')
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez la valeur sous forme de données compatibility, n'exécutez pas Recall.

### Passez l'identifiant via une variable chaîne.

```vb
# Passez l'identifiant via une variable chaîne.
#
# Ajoute la valeur transmise à la liste legacy `AddRecall` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel n'utilise pas le livre et ne déclenche pas de
# téléportation.
#
# `Unit`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

SUB Main()
    # Passez l'identifiant via une variable chaîne.

    # Passez l'identifiant via une variable chaîne.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Explication des paramètres et du déroulement:**

- Passez l'identifiant via une variable chaîne.

### Chaque appel ajoute une entrée distincte au AddRecall du runtime actuel.

```vb
# Chaque appel ajoute une entrée distincte au AddRecall du runtime actuel.
#
# Ajoute la valeur transmise à la liste legacy `AddRecall` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel n'utilise pas le livre et ne déclenche pas de
# téléportation.
#
# `Unit`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

SUB Main()
    # Chaque appel ajoute une entrée distincte au AddRecall du runtime actuel.

    # Chaque appel ajoute une entrée distincte au AddRecall du runtime actuel.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque appel ajoute une entrée distincte au AddRecall du runtime actuel.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
