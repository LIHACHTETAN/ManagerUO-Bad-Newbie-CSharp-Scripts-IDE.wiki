# UO.GetFollowersMax

**ClassicUO / Basic IDE**

[Home](Home) · [Все команды](Runtime-API-Alphabetical-Index) · [Каталоги](Reference-Catalogs)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Use these counters to decide whether your character has capacity for another tamed or summoned creature. Followers is occupied control slots; FollowersMax is the total limit. Neither is a count of nearby animals or the movement command Follow.

Reads the current player’s status counter: maximum follower control slots.

## Exact syntax

```text
UO.GetFollowersMax() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — maximum follower control slots, 0..255 in the client model. 0 can be a real value, unavailable data or a missing/destroyed Player. This is a quantity, not Boolean, ID or type: 1 means one unit, not success. It does not enumerate objects or return an array.

## Behavior

- With 3 of 5 slots occupied, 2 are free. A value of 4 may represent four one-slot creatures, one four-slot creature, or another combination. A two-slot creature needs maximum - current >= 2; current < maximum is insufficient. Creature cost and capacity are server rules: read FollowersMax instead of assuming 5.
- Zero does not prove that a pet was lost, killed or released: status may be empty or stale. An increase is only additional evidence of changed control, not proof of which animal was tamed. Check the creature and server messages. Control slots are distinct from stable capacity.
- This command takes no arguments. Use the exact signatures shown above.
- The game-thread read takes Player.FollowersMax if the current Player exists and is not destroyed; otherwise 0. It does not search equipment, recompute bonuses, request status or wait for an update. A present ghost is not the same as a destroyed Player.
- PetsMax/FollowersMax reports the server’s total allowed control slots from own status type >= 3, not the free slots. Current usage can exceed this limit. To display free capacity, compute maximum - current and clamp negative results to 0. This query does not release, tame or summon anything.
- CharacterStatus validates its fixed body before updates. Weight is present in own extended status, follower slots from type 3, Luck from type 4, and server WeightMax from type 5. Compact/older packets without an optional counter preserve its previous cache. A new Player starts with zero counters; the command does not prove that a fresh status has arrived.
- RegisterCharacterGetterAliases adds missing zero-argument functions and intrinsic names for this field. Existing compatibility branches read the same bridge field. Names ignore letter case; an intrinsic without parentheses is reread unless a script variable shadows it.
- Each call is a new local read. Stored variables are snapshots; separate reads can see different server updates. A nonzero result is not a connectivity check. A zero can be a real value or unavailable data.

### Internal functions: from call to result

Native stages of reading a cached status counter. The complete CanCarry, LuckAtLeast or CanAddFollower helper in the example is user-defined BASIC, not a hidden native action. It does not change inventory or followers.

#### 1. RegisterCharacterGetterAliases

RegisterCharacterGetterAliases adds missing zero-argument functions and intrinsic names for this field. Existing compatibility branches read the same bridge field. Names ignore letter case; an intrinsic without parentheses is reread unless a script variable shadows it.

`PetsMax FollowersMax GetPetsMax GetFollowersMax`.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. Invoke

The game-thread read takes Player.FollowersMax if the current Player exists and is not destroyed; otherwise 0. It does not search equipment, recompute bonuses, request status or wait for an update. A present ghost is not the same as a destroyed Player.

Invoke reads on the game thread and honours script cancellation while waiting. No status request, target, network packet, attribute change or built-in delay is issued.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Invoke`.

#### 3. CharacterStatus

CharacterStatus validates its fixed body before updates. Weight is present in own extended status, follower slots from type 3, Luck from type 4, and server WeightMax from type 5. Compact/older packets without an optional counter preserve its previous cache. A new Player starts with zero counters; the command does not prove that a fresh status has arrived.

PetsMax/FollowersMax reports the server’s total allowed control slots from own status type >= 3, not the free slots. Current usage can exceed this limit. To display free capacity, compute maximum - current and clamp negative results to 0. This query does not release, tame or summon anything.

Project source: `src/ClassicUO.Client/Network/PacketHandlers.cs`; function `CharacterStatus`.

#### 4. Clear

World.Clear removes Player. Later reads return 0 until a current player and its status are available; never keep a saved stat as proof that a reconnected character meets a requirement.

Integer — maximum follower control slots, 0..255 in the client model. 0 can be a real value, unavailable data or a missing/destroyed Player. This is a quantity, not Boolean, ID or type: 1 means one unit, not success. It does not enumerate objects or return an array.

Project source: `src/ClassicUO.Client/Game/World.cs`; function `Clear`.

Each call is a new local read. Stored variables are snapshots; separate reads can see different server updates. A nonzero result is not a connectivity check. A zero can be a real value or unavailable data.


## Examples

### Calculate capacity before leaving

```vb
# Calculate capacity before leaving
#
# Use these counters to decide whether your character has capacity for another tamed or summoned
# creature. Followers is occupied control slots; FollowersMax is the total limit. Neither is a
# count of nearby animals or the movement command Follow.
#
# Reads the current player’s status counter: maximum follower control slots.
#
# Integer — maximum follower control slots, 0..255 in the client model. 0 can be a real value,
# unavailable data or a missing/destroyed Player. This is a quantity, not Boolean, ID or type: 1
# means one unit, not success. It does not enumerate objects or return an array.

SUB Main()
    # current is occupied, maximum is the limit, and freeSlots is their difference. Missing/zero
    # capacity or inconsistent counters stop the example. These calls read cached status; they do
    # not request an update.

    VAR current = UO.Followers()
    VAR maximum = UO.GetFollowersMax()
    IF UO.Self() = 0 OR maximum <= 0 OR current > maximum THEN
        UO.Print("Follower status is unavailable or inconsistent")
        RETURN
    END IF
    VAR freeSlots = maximum - current
    UO.Print("Control slots: " + CStr(current) + "/" + CStr(maximum))
    UO.Print("Free slots: " + CStr(freeSlots))
END SUB
```

**Parameter and execution notes:**

- current is occupied, maximum is the limit, and freeSlots is their difference. Missing/zero capacity or inconsistent counters stop the example. These calls read cached status; they do not request an update.

### Check capacity before Animal Taming

```vb
# Check capacity before Animal Taming
#
# Use these counters to decide whether your character has capacity for another tamed or summoned
# creature. Followers is occupied control slots; FollowersMax is the total limit. Neither is a
# count of nearby animals or the movement command Follow.
#
# Reads the current player’s status counter: maximum follower control slots.
#
# Integer — maximum follower control slots, 0..255 in the client model. 0 can be a real value,
# unavailable data or a missing/destroyed Player. This is a quantity, not Boolean, ID or type: 1
# means one unit, not success. It does not enumerate objects or return an array.

SUB Main()
    # Select the animal first so lasttarget contains its ID. requiredSlots=2 is an example setting:
    # replace it with the actual server cost. Insufficient capacity queues no target and starts no
    # skill. Otherwise the target is queued BEFORE UseSkill("Animal Taming"), which takes one
    # argument. Starting an attempt does not prove success; skill, range, tameability and the server
    # reply still matter.

    VAR requiredSlots = 2
    VAR current = UO.Followers()
    VAR maximum = UO.GetFollowersMax()
    IF UO.Self() = 0 OR maximum <= 0 OR maximum - current < requiredSlots THEN
        UO.Print("Not enough known control slots")
        RETURN
    END IF
    VAR animal = UO.LastTarget()
    IF animal = 0 THEN
        UO.Print("Select the animal first")
        RETURN
    END IF
    UO.WaitTargetObject(animal)
    UO.UseSkill("Animal Taming")
END SUB
```

**Parameter and execution notes:**

- Select the animal first so lasttarget contains its ID. requiredSlots=2 is an example setting: replace it with the actual server cost. Insufficient capacity queues no target and starts no skill. Otherwise the target is queued BEFORE UseSkill("Animal Taming"), which takes one argument. Starting an attempt does not prove success; skill, range, tameability and the server reply still matter.

### Reuse the check for different creature costs

```vb
# Reuse the check for different creature costs
#
# Use these counters to decide whether your character has capacity for another tamed or summoned
# creature. Followers is occupied control slots; FollowersMax is the total limit. Neither is a
# count of nearby animals or the movement command Follow.
#
# Reads the current player’s status counter: maximum follower control slots.
#
# Integer — maximum follower control slots, 0..255 in the client model. 0 can be a real value,
# unavailable data or a missing/destroyed Player. This is a quantity, not Boolean, ID or type: 1
# means one unit, not success. It does not enumerate objects or return an array.

SUB Main()
    # CanAddFollower is the fully defined user helper, not a new UO command. It returns 1/True if
    # cached capacity is sufficient, otherwise 0/False. extraSlots is the additional creature cost,
    # not type/ID. The example 2 is configurable; the helper neither tames nor summons. Recheck
    # immediately before the action.

    IF CanAddFollower(2) THEN
        UO.Print("Capacity check passed; verify the creature cost before acting")
    ELSE
        UO.Print("Insufficient capacity or unavailable status")
    END IF
END SUB

SUB CanAddFollower(extraSlots)
    IF extraSlots < 0 OR UO.Self() = 0 THEN
        RETURN FALSE
    END IF
    VAR current = UO.PetsCurrent()
    VAR maximum = UO.GetFollowersMax()
    IF maximum <= 0 THEN
        RETURN FALSE
    END IF
    RETURN extraSlots <= maximum - current
END SUB
```

**Parameter and execution notes:**

- CanAddFollower is the fully defined user helper, not a new UO command. It returns 1/True if cached capacity is sufficient, otherwise 0/False. extraSlots is the additional creature cost, not type/ID. The example 2 is configurable; the helper neither tames nor summons. Recheck immediately before the action.

[Русский](API-UO-GetFollowersMax) · [English](API-UO-GetFollowersMax-en) · [Українська](API-UO-GetFollowersMax-uk) · [Deutsch](API-UO-GetFollowersMax-de) · [Français](API-UO-GetFollowersMax-fr) · [Italiano](API-UO-GetFollowersMax-it) · [Español](API-UO-GetFollowersMax-es) · [繁體中文](API-UO-GetFollowersMax-zh-tw) · [日本語](API-UO-GetFollowersMax-ja) · [한국어](API-UO-GetFollowersMax-ko)
