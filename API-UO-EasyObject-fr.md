# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Stocke le nom de l'objet sans requête interactive target.

## Syntaxe exacte

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Paramètres

- `name` — Le nom de l'enregistrement est runtime Objects, qui est converti en String.
- `object` — serial/lien en option. Sans cela, GetLastObject est enregistré.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- State.Objects.Set remplace l'entrée de nom. Le formulaire à un argument utilise le dernier objet utilisé plutôt que LastTarget. La présence d'un objet dans le monde n'est pas vérifiée séparément par cette branche.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Stocke le nom de l'objet sans requête interactive target. A ce stade, les `GetLastObject` sont appelés. L'état de `Objects` est lu ou modifié. State.Objects.Set remplace l'entrée de nom. Le formulaire à un argument utilise le dernier objet utilisé plutôt que LastTarget. La présence d'un objet dans le monde n'est pas vérifiée séparément par cette branche.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

La méthode `GetLastObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastObject`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Enregistrer le dernier objet

```vb
# Enregistrer le dernier objet
#
# Stocke le nom de l'objet sans requête interactive target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le nom est donné au LastObject actuel.

    # Le nom est donné au LastObject actuel.
    UO.EasyObject('last-used')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom est donné au LastObject actuel.

### Sauvez-vous

```vb
# Sauvez-vous
#
# Stocke le nom de l'objet sans requête interactive target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La forme à deux arguments préserve le serial transmis.

    # La forme à deux arguments préserve le serial transmis.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Explication des paramètres et du déroulement:**

- La forme à deux arguments préserve le serial transmis.

### Supprimer l'entrée temporaire

```vb
# Supprimer l'entrée temporaire
#
# Stocke le nom de l'objet sans requête interactive target.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Forget supprime uniquement l'association de nom enregistrée.

    # Forget supprime uniquement l'association de nom enregistrée.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Explication des paramètres et du déroulement:**

- Forget supprime uniquement l'association de nom enregistrée.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
