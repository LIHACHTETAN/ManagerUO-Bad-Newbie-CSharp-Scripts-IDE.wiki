# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.

## Syntaxe exacte

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## Paramètres

- `value` — Valeur facultative : 0 est désactivé, Integer non nul est activé. Sans argument, l'état est seulement lu.

## Retour

Integer 0/1 - état actuel après un éventuel enregistrement ; les deux formes renvoient un nombre.

## Comportement

- MoveItemChecked, lorsqu'il est attribué à un sol et que le drapeau est activé, rejette la distance Chebyshev X/Y plus que les cellules 2 du personnage. La vérification ne modifie pas les coordonnées et ne vérifie pas l'autorisation de transfert du serveur. Les affectations de conteneurs ne se limitent pas à cet indicateur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol. L'état de `DropCheckCoord` est lu ou modifié. MoveItemChecked, lorsqu'il est affecté à un sol et que le drapeau est activé, rejette la distance Chebyshev X/Y plus que les cellules 2 du personnage. La vérification ne modifie pas les coordonnées et ne vérifie pas l'autorisation de transfert du serveur. Les affectations de conteneurs ne se limitent pas à cet indicateur.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Integer 0/1 - état actuel après enregistrement éventuel ; les deux formes renvoient un nombre.


## Exemples

### Lire le drapeau

```vb
# Lire le drapeau
#
# Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.
#
# Integer 0/1 - état actuel après un éventuel enregistrement ; les deux formes renvoient un
# nombre.

SUB Main()
    # Read renvoie le paramètre normalisé actuel.

    # Read renvoie le paramètre normalisé actuel.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**Explication des paramètres et du déroulement:**

- Read renvoie le paramètre normalisé actuel.

### Activer la protection de la portée

```vb
# Activer la protection de la portée
#
# Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.
#
# Integer 0/1 - état actuel après un éventuel enregistrement ; les deux formes renvoient un
# nombre.

SUB Main()
    # Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.

    # Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.

### Restaurer les paramètres

```vb
# Restaurer les paramètres
#
# Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.
#
# Integer 0/1 - état actuel après un éventuel enregistrement ; les deux formes renvoient un
# nombre.

SUB Main()
    # La valeur d'origine est enregistrée et restaurée explicitement.

    # La valeur d'origine est enregistrée et restaurée explicitement.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur d'origine est enregistrée et restaurée explicitement.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
