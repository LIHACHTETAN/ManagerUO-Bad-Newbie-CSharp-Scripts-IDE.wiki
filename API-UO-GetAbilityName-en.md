# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the name of a weapon's ability from its ID directory.

## Exact syntax

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Parameters

- `abilityId` — Integer: ID indexing starts from 1; bridge reads AbilityData.Abilities[abilityId-1].

## Returns

String directory name. For ID less than 1 or greater than the directory length, an empty string is returned.

## Behavior

- The reading is local and does not activate the ability. ID of the catalog does not mean that the ability is present in the current weapon.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetAbilityName

Returns the name of a weapon's ability from its ID directory. At this stage `GetAbilityName` are called. The reading is local and does not activate the ability. ID of the catalog does not mean that the ability is present in the current weapon.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetAbilityName`.

#### 2. GetAbilityName

The `GetAbilityName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetAbilityName`.

Result of the external command: String directory name. For ID less than 1 or greater than the directory length, an empty string is returned.


## Examples

### First name

```vb
# First name
#
# Returns the name of a weapon's ability from its ID directory.
#
# String directory name. For ID less than 1 or greater than the directory length, an empty
# string is returned.

SUB Main()
    # ID 1 matches the first directory element.

    # ID 1 matches the first directory element.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Parameter and execution notes:**

- ID 1 matches the first directory element.

### Reverse resolution

```vb
# Reverse resolution
#
# Returns the name of a weapon's ability from its ID directory.
#
# String directory name. For ID less than 1 or greater than the directory length, an empty
# string is returned.

SUB Main()
    # The name is returned based on ID found by the resolver.

    # The name is returned based on ID found by the resolver.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Parameter and execution notes:**

- The name is returned based on ID found by the resolver.

### Invalid ID

```vb
# Invalid ID
#
# Returns the name of a weapon's ability from its ID directory.
#
# String directory name. For ID less than 1 or greater than the directory length, an empty
# string is returned.

SUB Main()
    # ID 0 returns a string of length 0.

    # ID 0 returns a string of length 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Parameter and execution notes:**

- ID 0 returns a string of length 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
