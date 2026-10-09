# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le nom de la capacité d'une arme depuis son répertoire ID.

## Syntaxe exacte

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Paramètres

- `abilityId` — Integer : l'indexation ID commence à partir de 1 ; bridge lit AbilityData.Abilities[abilityId-1].

## Retour

Nom du répertoire String. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une chaîne vide est renvoyée.

## Comportement

- La lecture est locale et n'active pas la capacité. ID du catalogue ne signifie pas que la capacité est présente dans l'arme actuelle.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetAbilityName

Renvoie le nom de la capacité d'une arme depuis son répertoire ID. A ce stade, les `GetAbilityName` sont appelés. La lecture est locale et n'active pas la capacité. ID du catalogue ne signifie pas que la capacité est présente dans l'arme actuelle.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetAbilityName`.

#### 2. GetAbilityName

La méthode `GetAbilityName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetAbilityName`.

Résultat de la commande externe : Nom du répertoire String. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une chaîne vide est renvoyée.


## Exemples

### Prénom

```vb
# Prénom
#
# Renvoie le nom de la capacité d'une arme depuis son répertoire ID.
#
# Nom du répertoire String. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une
# chaîne vide est renvoyée.

SUB Main()
    # ID 1 correspond au premier élément du répertoire.

    # ID 1 correspond au premier élément du répertoire.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- ID 1 correspond au premier élément du répertoire.

### Résolution inversée

```vb
# Résolution inversée
#
# Renvoie le nom de la capacité d'une arme depuis son répertoire ID.
#
# Nom du répertoire String. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une
# chaîne vide est renvoyée.

SUB Main()
    # Le nom est renvoyé en fonction de ID trouvé par le résolveur.

    # Le nom est renvoyé en fonction de ID trouvé par le résolveur.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom est renvoyé en fonction de ID trouvé par le résolveur.

### ID invalide

```vb
# ID invalide
#
# Renvoie le nom de la capacité d'une arme depuis son répertoire ID.
#
# Nom du répertoire String. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une
# chaîne vide est renvoyée.

SUB Main()
    # ID 0 renvoie une chaîne de longueur 0.

    # ID 0 renvoie une chaîne de longueur 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Explication des paramètres et du déroulement:**

- ID 0 renvoie une chaîne de longueur 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
