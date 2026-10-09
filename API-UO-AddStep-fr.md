# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute la valeur transmise à la liste legacy `AddStep` de l'état BASIC runtime. Dans l'implémentation actuelle, l'appel ne déplace pas le personnage ni ne change de direction.

## Syntaxe exacte

```text
UO.AddStep(directions:Any) -> Unit
```

## Paramètres

- `directions` — une valeur que runtime convertit en texte et ajoute à la liste compatibility `AddStep`. La direction elle-même n’est pas interprétable.

## Retour

`Unit`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

## Comportement

- Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état actuel runtime. Cette entrée legacy n'envoie pas de commande de mouvement et n'a pas de getter public dans l'implémentation actuelle.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Ajoute la valeur transmise à la liste legacy `AddStep` de l'état BASIC runtime. Dans l'implémentation actuelle, l'appel ne déplace pas le personnage ni ne change de direction. Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état actuel runtime. Cette entrée legacy n'envoie pas de commande de mouvement et n'a pas de getter public dans l'implémentation actuelle.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : `Unit`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.


## Exemples

### Écrivez la valeur dans la liste legacy ; le personnage ne bouge pas.

```vb
# Écrivez la valeur dans la liste legacy ; le personnage ne bouge pas.
#
# Ajoute la valeur transmise à la liste legacy `AddStep` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel ne déplace pas le personnage ni ne change de direction.
#
# `Unit`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

SUB Main()
    # Écrivez la valeur dans la liste legacy ; le personnage ne bouge pas.

    # Écrivez la valeur dans la liste legacy ; le personnage ne bouge pas.
    UO.AddStep(2)
END SUB
```

**Explication des paramètres et du déroulement:**

- Écrivez la valeur dans la liste legacy ; le personnage ne bouge pas.

### Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction.

```vb
# Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que
# exécutée sous forme de direction.
#
# Ajoute la valeur transmise à la liste legacy `AddStep` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel ne déplace pas le personnage ni ne change de direction.
#
# `Unit`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

SUB Main()
    # Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que
    # exécutée sous forme de direction.

    # Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**Explication des paramètres et du déroulement:**

- Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction.

### Chaque appel ajoute une entrée distincte au AddStep du runtime actuel.

```vb
# Chaque appel ajoute une entrée distincte au AddStep du runtime actuel.
#
# Ajoute la valeur transmise à la liste legacy `AddStep` de l'état BASIC runtime. Dans
# l'implémentation actuelle, l'appel ne déplace pas le personnage ni ne change de direction.
#
# `Unit`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

SUB Main()
    # Chaque appel ajoute une entrée distincte au AddStep du runtime actuel.

    # Chaque appel ajoute une entrée distincte au AddStep du runtime actuel.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque appel ajoute une entrée distincte au AddStep du runtime actuel.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
