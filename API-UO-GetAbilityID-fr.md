# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.

## Syntaxe exacte

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Paramètres

- `abilityName` — String : nom AbilityData, nom enum Ability ou décimal ID. Les espaces/ponctuations sont supprimés lors de la comparaison des noms et ne sont pas sensibles à la casse.

## Retour

Integer 1..AbilityData.Abilities.Length - capacité connue ; 0 - nom inconnu, chaîne normalisée vide ou ID numérique hors répertoire.

## Comportement

- ResolveClassicUOAbilityId analyse d'abord la décimale int, puis compare les noms de répertoire normalisés et enum. La commande n'active pas la capacité et ne vérifie pas la compatibilité avec l'arme actuelle.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetAbilityID

Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID. A ce stade, les `ResolveAbility` sont appelés. ResolveClassicUOAbilityId analyse d'abord la décimale int, puis compare les noms de répertoire normalisés et enum. La commande n'active pas la capacité et ne vérifie pas la compatibilité avec l'arme actuelle.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetAbilityID`.

#### 2. ResolveAbility

La méthode `ResolveAbility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

La méthode `ResolveClassicUOAbilityId` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveClassicUOAbilityId`.

Résultat de la commande externe : Integer 1..AbilityData.Abilities.Length - capacité connue ; 0 - nom inconnu, chaîne normalisée vide ou ID numérique hors répertoire.


## Exemples

### Résoudre le nom

```vb
# Résoudre le nom
#
# Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.
#
# Integer 1..AbilityData.Abilities.Length - capacité connue ; 0 - nom inconnu, chaîne normalisée
# vide ou ID numérique hors répertoire.

SUB Main()
    # Le numéro représente ID du catalogue, pas l'utilisation de la capacité.

    # Le numéro représente ID du catalogue, pas l'utilisation de la capacité.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le numéro représente ID du catalogue, pas l'utilisation de la capacité.

### Chaîne numérique

```vb
# Chaîne numérique
#
# Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.
#
# Integer 1..AbilityData.Abilities.Length - capacité connue ; 0 - nom inconnu, chaîne normalisée
# vide ou ID numérique hors répertoire.

SUB Main()
    # La chaîne 1 passe par le chemin numérique du résolveur.

    # La chaîne 1 passe par le chemin numérique du résolveur.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Explication des paramètres et du déroulement:**

- La chaîne 1 passe par le chemin numérique du résolveur.

### Nom inconnu

```vb
# Nom inconnu
#
# Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.
#
# Integer 1..AbilityData.Abilities.Length - capacité connue ; 0 - nom inconnu, chaîne normalisée
# vide ou ID numérique hors répertoire.

SUB Main()
    # Un nom manquant renvoie 0.

    # Un nom manquant renvoie 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un nom manquant renvoie 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
