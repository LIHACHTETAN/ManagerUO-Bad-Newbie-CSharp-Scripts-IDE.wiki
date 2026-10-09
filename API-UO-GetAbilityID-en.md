# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resolves a weapon ability name or number string in the ID client directory.

## Exact syntax

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Parameters

- `abilityName` — String: name AbilityData, name enum Ability or decimal ID. Spaces/punctuation are removed when comparing names and are not case sensitive.

## Returns

Integer 1..AbilityData.Abilities.Length - known ability; 0 - unknown name, empty normalized string, or numeric ID out of directory.

## Behavior

- ResolveClassicUOAbilityId first parses the decimal int, then compares the normalized directory names and enum. The command does not activate the ability or check for compatibility with the current weapon.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetAbilityID

Resolves a weapon ability name or number string in the ID client directory. At this stage `ResolveAbility` are called. ResolveClassicUOAbilityId first parses the decimal int, then compares the normalized directory names and enum. The command does not activate the ability or check for compatibility with the current weapon.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetAbilityID`.

#### 2. ResolveAbility

The `ResolveAbility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

The `ResolveClassicUOAbilityId` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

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

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResolveClassicUOAbilityId`.

Result of the external command: Integer 1..AbilityData.Abilities.Length - known ability; 0 - unknown name, empty normalized string, or numeric ID out of directory.


## Examples

### Resolve name

```vb
# Resolve name
#
# Resolves a weapon ability name or number string in the ID client directory.
#
# Integer 1..AbilityData.Abilities.Length - known ability; 0 - unknown name, empty normalized
# string, or numeric ID out of directory.

SUB Main()
    # The number represents ID of the catalog, not the use of the ability.

    # The number represents ID of the catalog, not the use of the ability.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Parameter and execution notes:**

- The number represents ID of the catalog, not the use of the ability.

### Number string

```vb
# Number string
#
# Resolves a weapon ability name or number string in the ID client directory.
#
# Integer 1..AbilityData.Abilities.Length - known ability; 0 - unknown name, empty normalized
# string, or numeric ID out of directory.

SUB Main()
    # The string 1 goes through the resolver's numerical path.

    # The string 1 goes through the resolver's numerical path.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Parameter and execution notes:**

- The string 1 goes through the resolver's numerical path.

### Unknown name

```vb
# Unknown name
#
# Resolves a weapon ability name or number string in the ID client directory.
#
# Integer 1..AbilityData.Abilities.Length - known ability; 0 - unknown name, empty normalized
# string, or numeric ID out of directory.

SUB Main()
    # A missing name returns 0.

    # A missing name returns 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Parameter and execution notes:**

- A missing name returns 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
