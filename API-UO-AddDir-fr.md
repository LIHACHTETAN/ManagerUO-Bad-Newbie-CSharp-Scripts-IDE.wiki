# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute une entrée de chaîne à la liste legacy `AddDir` de l'état BASIC runtime. Dans l'implémentation actuelle, il ne s'agit pas d'une commande de déplacement ou d'un changement de direction du personnage.

## Syntaxe exacte

```text
UO.AddDir(directions:Any) -> Unit
```

## Paramètres

- `directions` — une chaîne stockée dans la liste legacy. La signification et le format de la valeur dépendent du script compatible qui l'utilise.

## Retour

`Unit`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

## Comportement

- La valeur est ajoutée à la liste `AddDir` de l'état actuel runtime. L'appel lui-même ne transmet pas de paquet de mouvement, ne déplace pas le personnage et ne dispose pas d'un getter public documenté pour lire cette liste.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Ajoute une entrée de chaîne à la liste legacy `AddDir` de l'état BASIC runtime. Dans l'implémentation actuelle, il ne s'agit pas d'une commande de déplacement ou d'un changement de direction du personnage. La valeur est ajoutée à la liste `AddDir` de l'état actuel runtime. L'appel lui-même ne transmet pas de paquet de mouvement, ne déplace pas le personnage et ne dispose pas d'un getter public documenté pour lire cette liste.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : `Unit`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.


## Exemples

### Enregistrez la direction en tant qu'entrée legacy compatible sans déplacer le caractère.

```vb
# Enregistrez la direction en tant qu'entrée legacy compatible sans déplacer le caractère.
#
# Ajoute une entrée de chaîne à la liste legacy `AddDir` de l'état BASIC runtime. Dans
# l'implémentation actuelle, il ne s'agit pas d'une commande de déplacement ou d'un changement
# de direction du personnage.
#
# `Unit`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

SUB Main()
    # Enregistrez la direction en tant qu'entrée legacy compatible sans déplacer le caractère.

    # Enregistrez la direction en tant qu'entrée legacy compatible sans déplacer le caractère.
    UO.AddDir('E')
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez la direction en tant qu'entrée legacy compatible sans déplacer le caractère.

### Transmettez la valeur de la variable à la liste legacy AddDir.

```vb
# Transmettez la valeur de la variable à la liste legacy AddDir.
#
# Ajoute une entrée de chaîne à la liste legacy `AddDir` de l'état BASIC runtime. Dans
# l'implémentation actuelle, il ne s'agit pas d'une commande de déplacement ou d'un changement
# de direction du personnage.
#
# `Unit`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

SUB Main()
    # Transmettez la valeur de la variable à la liste legacy AddDir.

    # Transmettez la valeur de la variable à la liste legacy AddDir.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**Explication des paramètres et du déroulement:**

- Transmettez la valeur de la variable à la liste legacy AddDir.

### Chaque appel ajoute une autre entrée de chaîne à l'état runtime.

```vb
# Chaque appel ajoute une autre entrée de chaîne à l'état runtime.
#
# Ajoute une entrée de chaîne à la liste legacy `AddDir` de l'état BASIC runtime. Dans
# l'implémentation actuelle, il ne s'agit pas d'une commande de déplacement ou d'un changement
# de direction du personnage.
#
# `Unit`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

SUB AddLegacyDirection(entry AS String)
    # Chaque appel ajoute une autre entrée de chaîne à l'état runtime.
    UO.AddDir(entry)
END SUB

SUB Main()
    # Chaque appel ajoute une autre entrée de chaîne à l'état runtime.
    # La procédure auxiliaire n'envoie pas non plus de commande de mouvement.

    # La procédure auxiliaire n'envoie pas non plus de commande de mouvement.
    AddLegacyDirection('W')
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque appel ajoute une autre entrée de chaîne à l'état runtime.
- La procédure auxiliaire n'envoie pas non plus de commande de mouvement.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
