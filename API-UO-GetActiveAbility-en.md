# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the name of your character's activated combat ability.

## Exact syntax

```text
UO.GetActiveAbility() -> Any
```

## Parameters

No parameters.

## Returns

String is the English name of the activated ability, for example Armor Ignore. String "0" if no ability is activated or character is missing. This is not Integer 0, nor ID abilities, nor is it confirmation of a successful hit.

## Behavior

- The PrimaryAbility/SecondaryAbility flags of the current character are read. If both are active, the primary ability is chosen. The activity flag is removed from the number before the name is searched.
- Data is read locally; getter itself does not activate the ability and does not consume mana. After the attack, the server can remove the activation.
- Primary directory: 

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the name of your character's activated combat ability. At this stage `GetActiveAbility` are called. The PrimaryAbility/SecondaryAbility flags of the current character are read. If both are active, the primary ability is chosen. The activity flag is removed from the number before the name is searched. Data is read locally; getter itself does not activate the ability and does not consume mana. After the attack, the server can remove the activation. Primary directory: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

The `GetActiveAbility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetActiveAbility`.

External command summary: String is the English name of the activated ability, for example Armor Ignore. String "0" if no ability is activated or character is missing. This is not Integer 0, nor ID abilities, nor is it confirmation of a successful hit.


## Examples

### Show active ability

```vb
# Show active ability
#
# Reads the name of your character's activated combat ability.
#
# String is the English name of the activated ability, for example Armor Ignore. String "0" if
# no ability is activated or character is missing. This is not Integer 0, nor ID abilities, nor
# is it confirmation of a successful hit.

SUB Main()
    # There are no arguments; the character of the current client is read.
    # If there is no activation, the string 0 is printed.

    # There are no arguments; the character of the current client is read.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Parameter and execution notes:**

- There are no arguments; the character of the current client is read.
- If there is no activation, the string 0 is printed.

### Activate a primary ability only when there is no active one

```vb
# Activate a primary ability only when there is no active one
#
# Reads the name of your character's activated combat ability.
#
# String is the English name of the activated ability, for example Armor Ignore. String "0" if
# no ability is activated or character is missing. This is not Integer 0, nor ID abilities, nor
# is it confirmation of a successful hit.

SUB Main()
    # The comparison is made with the string 0. UsePrimaryAbility is called separately.
    # This is an activation request, not proof of a successful strike. Availability depends on
    # weapons and server rules.

    # The comparison is made with the string 0. UsePrimaryAbility is called separately.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Parameter and execution notes:**

- The comparison is made with the string 0. UsePrimaryAbility is called separately.
- This is an activation request, not proof of a successful strike. Availability depends on weapons and server rules.

### Convert name to ID ability

```vb
# Convert name to ID ability
#
# Reads the name of your character's activated combat ability.
#
# String is the English name of the activated ability, for example Armor Ignore. String "0" if
# no ability is activated or character is missing. This is not Integer 0, nor ID abilities, nor
# is it confirmation of a successful hit.

SUB Main()
    # GetAbilityID receives the name returned by getter.
    # ID ability is not serial weapon or character. First, the absence of an active ability is ruled
    # out.

    # GetAbilityID receives the name returned by getter.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Parameter and execution notes:**

- GetAbilityID receives the name returned by getter.
- ID ability is not serial weapon or character. First, the absence of an active ability is ruled out.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
