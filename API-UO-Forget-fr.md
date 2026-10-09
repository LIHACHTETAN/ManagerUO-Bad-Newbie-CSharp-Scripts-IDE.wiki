# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Sans message, supprime le nom stocké de runtime Objects.

## Syntaxe exacte

```text
UO.Forget(name:Any) -> Unit
```

## Paramètres

- `name` — Nom de l'enregistrement converti en String.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Le fil appelle state.Objects.Remove. Contrairement à DeleteObject, ce formulaire n'imprime pas de confirmation ni ne signale un nom manquant. L'objet du monde du jeu n'est pas supprimé.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Sans message, supprime le nom stocké de runtime Objects. L'état de `Objects` est lu ou modifié. Le fil appelle state.Objects.Remove. Contrairement à DeleteObject, ce formulaire n'imprime pas de confirmation ni ne signale un nom manquant. L'objet du monde du jeu n'est pas supprimé.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Supprimer le nom temporaire

```vb
# Supprimer le nom temporaire
#
# Sans message, supprime le nom stocké de runtime Objects.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Seule l'association du nom avec serial est supprimée.

    # Seule l'association du nom avec serial est supprimée.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Explication des paramètres et du déroulement:**

- Seule l'association du nom avec serial est supprimée.

### Nom manquant

```vb
# Nom manquant
#
# Sans message, supprime le nom stocké de runtime Objects.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un nom manquant est autorisé sans message.

    # Un nom manquant est autorisé sans message.
    UO.Forget('missing-example-name')
END SUB
```

**Explication des paramètres et du déroulement:**

- Un nom manquant est autorisé sans message.

### Nom de la variable

```vb
# Nom de la variable
#
# Sans message, supprime le nom stocké de runtime Objects.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La suppression s'applique à la ligne exacte name.

    # La suppression s'applique à la ligne exacte name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- La suppression s'applique à la ligne exacte name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
