# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre un menu hook permanent : lorsqu'un menu du serveur avec une signature appropriée apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne l'attend pas de manière synchrone.

## Syntaxe exacte

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## Paramètres

- `prompt` — sous-chaîne du titre du menu du serveur.
- `choice` — sous-chaîne de la signature de l’élément de menu.

## Retour

`Unit`. L'appel enregistre uniquement hook et n'indique pas si le menu a été trouvé ou si l'élément a été sélectionné avec succès.

## Comportement

- A chaque mise à jour du client, hook recherche un menu serveur non encore fermé dont le titre contient `prompt`. Si un élément est trouvé dont la signature contient `choice`, le client le sélectionne. Hook reste enregistré après la sélection, il fonctionnera donc sur les menus correspondants suivants. Vous pouvez supprimer hooks via `UO.CancelMenu()`.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Enregistre un menu hook permanent : lorsqu'un menu du serveur avec une signature appropriée apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne l'attend pas de manière synchrone. A ce stade, les `AddMenuHook` sont appelés. A chaque mise à jour du client, hook recherche un menu serveur non encore fermé dont le titre contient `prompt`. Si un élément est trouvé dont la signature contient `choice`, le client le sélectionne. Hook reste enregistré après la sélection, il fonctionnera donc sur les menus appropriés suivants. Vous pouvez supprimer hooks via `UO.CancelMenu()`.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

La méthode `AddMenuHook` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `AddMenuHook` sont appelés.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddMenuHook`.

Résultat de la commande externe : `Unit`. L'appel enregistre uniquement hook et n'indique pas si le menu a été trouvé ou si l'élément a été sélectionné avec succès.


## Exemples

### Attendez un menu avec le titre "Choose material" et sélectionnez l'élément avec le texte "Copper".

```vb
# Attendez un menu avec le titre "Choose material" et sélectionnez l'élément avec le texte
# "Copper".
#
# Enregistre un menu hook permanent : lorsqu'un menu du serveur avec une signature appropriée
# apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne
# l'attend pas de manière synchrone.
#
# `Unit`. L'appel enregistre uniquement hook et n'indique pas si le menu a été trouvé ou si
# l'élément a été sélectionné avec succès.

SUB Main()
    # Attendez un menu avec le titre "Choose material" et sélectionnez l'élément avec le texte
    # "Copper".

    # Attendez un menu avec le titre "Choose material" et sélectionnez l'élément avec le texte "Copper".
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**Explication des paramètres et du déroulement:**

- Attendez un menu avec le titre "Choose material" et sélectionnez l'élément avec le texte "Copper".

### Les sous-chaînes sont comparées sans tenir compte de la casse ; hook s'applique également aux menus correspondants suivants.

```vb
# Les sous-chaînes sont comparées sans tenir compte de la casse ; hook s'applique également aux
# menus correspondants suivants.
#
# Enregistre un menu hook permanent : lorsqu'un menu du serveur avec une signature appropriée
# apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne
# l'attend pas de manière synchrone.
#
# `Unit`. L'appel enregistre uniquement hook et n'indique pas si le menu a été trouvé ou si
# l'élément a été sélectionné avec succès.

SUB Main()
    # Les sous-chaînes sont comparées sans tenir compte de la casse ; hook s'applique également aux
    # menus correspondants suivants.

    # Les sous-chaînes sont comparées sans tenir compte de la casse ; hook s'applique également aux menus correspondants suivants.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**Explication des paramètres et du déroulement:**

- Les sous-chaînes sont comparées sans tenir compte de la casse ; hook s'applique également aux menus correspondants suivants.

### Enregistrez hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.

```vb
# Enregistrez hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.
#
# Enregistre un menu hook permanent : lorsqu'un menu du serveur avec une signature appropriée
# apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne
# l'attend pas de manière synchrone.
#
# `Unit`. L'appel enregistre uniquement hook et n'indique pas si le menu a été trouvé ou si
# l'élément a été sélectionné avec succès.

SUB Main()
    # Enregistrez hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.
    # D'autres actions de script peuvent être effectuées avant que le menu n'apparaisse.

    # Enregistrez hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.
    UO.AutoMenu('Choose material', 'Iron')
    # D'autres actions de script peuvent être effectuées avant que le menu n'apparaisse.
    UO.CancelMenu()
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.
- D'autres actions de script peuvent être effectuées avant que le menu n'apparaisse.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
