# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime le nom de l'objet stocké de la table runtime.

## Syntaxe exacte

```text
UO.DeleteObject(name:String) -> Unit
```

## Paramètres

- `name` — Nom String dans la table Objects ; Seule cette entrée est supprimée.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Lorsqu'un nom est trouvé, supprime l'entrée et imprime une confirmation ; si le nom est manquant, imprime le message not found. L'objet serveur et son contenu ne sont pas supprimés.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. DeleteObject

Supprime le nom de l'objet stocké de la table runtime. A ce stade, `TryGet`, `Remove` sont appelés. Lorsqu'un nom est trouvé, supprime l'entrée et imprime une confirmation ; si le nom est manquant, imprime le message not found. L'objet serveur et son contenu ne sont pas supprimés.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `DeleteObject`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Supprimer le nom créé

```vb
# Supprimer le nom créé
#
# Supprime le nom de l'objet stocké de la table runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Seule la connexion entre temporary et serial du personnage est supprimée.

    # Seule la connexion entre temporary et serial du personnage est supprimée.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Explication des paramètres et du déroulement:**

- Seule la connexion entre temporary et serial du personnage est supprimée.

### Nom manquant

```vb
# Nom manquant
#
# Supprime le nom de l'objet stocké de la table runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un nom manquant provoque un message de diagnostic.

    # Un nom manquant provoque un message de diagnostic.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Explication des paramètres et du déroulement:**

- Un nom manquant provoque un message de diagnostic.

### Nom du magasin dans la variable

```vb
# Nom du magasin dans la variable
#
# Supprime le nom de l'objet stocké de la table runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La variable String spécifie l'entrée exacte à supprimer.

    # La variable String spécifie l'entrée exacte à supprimer.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- La variable String spécifie l'entrée exacte à supprimer.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
