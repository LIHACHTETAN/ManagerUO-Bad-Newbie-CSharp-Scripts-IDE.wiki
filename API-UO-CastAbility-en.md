# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Switches the selected ability of the current weapon via UseAbility: calling an already selected ability again removes the selection.

## Exact syntax

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Parameters

- `abilityName` — Ability name or number string resolved by ResolveClassicUOAbilityId; the unknown value gives 0.
- `abilityId` — Integer from 1 to catalog length AbilityData.Abilities; the ability must match the current character's primary or secondary.

## Returns

Integer 1 - the client called the current primary/secondary ability; 0 - no character, unknown ID or the ability does not match the current weapon.

## Behavior

- 1 describes the acceptance of a client request, rather than a successful hit or resource drain by the server. ID, which is not the current primary/secondary ability, returns 0 even if it is in the catalog.
- GameActions.UsePrimaryAbility/UseSecondaryAbility checks the 0x80 bit. When the bit is off, deselect the other option and send the selected ability; when already turned on, send ID 0 to turn it off. Then the bit is switched. Returning 1 confirms the call to this client branch, including the shutdown.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. UseAbility

Activates the selected ability of the current weapon; both forms use the same UseAbility as UO.UseAbility. At this stage, `ResolveAbility`, `UseAbility` are called. 1 describes the acceptance of a client request, rather than a successful hit or resource drain by the server. ID, which is not the current primary/secondary ability, returns 0 even if it is in the catalog.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseAbility`.

#### 2. UseAbility

The `UseAbility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `UseAbility` are called.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseAbility`.

#### 3. ResolveAbility

The `ResolveAbility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResolveAbility`.

#### 4. UseAbility

The `UseAbility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseAbility`.

#### 5. ResolveClassicUOAbilityId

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

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility checks the 0x80 bit. When the bit is off, deselect the other option and send the selected ability; when already turned on, send ID 0 to turn it off. Then the bit is switched. Returning 1 confirms the call to this client branch, including the shutdown.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility checks the 0x80 bit. When the bit is off, deselect the other option and send the selected ability; when already turned on, send ID 0 to turn it off. Then the bit is switched. Returning 1 confirms the call to this client branch, including the shutdown.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UseSecondaryAbility`.

Result of the external command: Integer 1 - the client called the current primary/secondary ability; 0 - no character, unknown ID or the ability does not match the current weapon.


## Examples

### Resolve ability name

```vb
# Resolve ability name
#
# Switches the selected ability of the current weapon via UseAbility: calling an already
# selected ability again removes the selection.
#
# Integer 1 - the client called the current primary/secondary ability; 0 - no character, unknown
# ID or the ability does not match the current weapon.

SUB Main()
    # Availability in the catalog is separate from weapon matching.

    # Availability in the catalog is separate from weapon matching.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Parameter and execution notes:**

- Availability in the catalog is separate from weapon matching.

### Call by name

```vb
# Call by name
#
# Switches the selected ability of the current weapon via UseAbility: calling an already
# selected ability again removes the selection.
#
# Integer 1 - the client called the current primary/secondary ability; 0 - no character, unknown
# ID or the ability does not match the current weapon.

SUB Main()
    # The name resolves to ID and is checked against the current weapon.

    # The name resolves to ID and is checked against the current weapon.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Parameter and execution notes:**

- The name resolves to ID and is checked against the current weapon.

### Invalid ID

```vb
# Invalid ID
#
# Switches the selected ability of the current weapon via UseAbility: calling an already
# selected ability again removes the selection.
#
# Integer 1 - the client called the current primary/secondary ability; 0 - no character, unknown
# ID or the ability does not match the current weapon.

SUB Main()
    # Zero is outside the directory and returns 0 without activation.

    # Zero is outside the directory and returns 0 without activation.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Parameter and execution notes:**

- Zero is outside the directory and returns 0 without activation.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
