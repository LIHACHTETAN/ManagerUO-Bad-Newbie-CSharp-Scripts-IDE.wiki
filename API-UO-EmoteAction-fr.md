# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie le nom de chaîne de l'action/animation du personnage à GameActions.EmoteAction.

## Syntaxe exacte

```text
UO.EmoteAction(action:Any) -> Unit
```

## Paramètres

- `action` — Nom de l'action, tel que bow ou salute ; converti en String. La reconnaissance des actions est effectuée par GameActions.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Il s'agit d'une action de personnage, et non d'une phrase imprimée dans un magazine. La commande ne renvoie pas de confirmation du serveur et n'attend pas l'animation.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Envoie le nom de chaîne de l'action/animation du personnage à GameActions.EmoteAction. A ce stade, les `EmoteAction` sont appelés. Il s'agit d'une action de personnage, et non d'une phrase imprimée dans un magazine. La commande ne renvoie pas de confirmation du serveur et n'attend pas l'animation.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

La méthode `EmoteAction` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `EmoteAction`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Arc

```vb
# Arc
#
# Envoie le nom de chaîne de l'action/animation du personnage à GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le nom de l'action bow est transmis.

    # Le nom de l'action bow est transmis.
    UO.EmoteAction('bow')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom de l'action bow est transmis.

### Salutations

```vb
# Salutations
#
# Envoie le nom de chaîne de l'action/animation du personnage à GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le nom de l'action salute est transmis.

    # Le nom de l'action salute est transmis.
    UO.EmoteAction('salute')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom de l'action salute est transmis.

### Nom de la variable

```vb
# Nom de la variable
#
# Envoie le nom de chaîne de l'action/animation du personnage à GameActions.EmoteAction.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La chaîne action est transmise sans attribuer de cible d'objet.

    # La chaîne action est transmise sans attribuer de cible d'objet.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Explication des paramètres et du déroulement:**

- La chaîne action est transmise sans attribuer de cible d'objet.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
