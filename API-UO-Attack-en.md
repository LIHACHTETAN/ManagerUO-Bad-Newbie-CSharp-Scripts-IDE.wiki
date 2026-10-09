# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.

## Exact syntax

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Parameters

- `id` — Serial mobile: Integer, a decimal/hex string, or a resolvable object name (for example, lasttarget or the name AddObject). Not graphic/type and not the class name. Required argument; 0 is not a command to stop the fight. To select a target without its ID, use search or in-game target.
- `ObjID` — Serial mobile: Integer, a decimal/hex string, or a resolvable object name (for example, lasttarget or the name AddObject). Not graphic/type and not the class name. Required argument; 0 is not a command to stop the fight. To select a target without its ID, use search or in-game target.

## Returns

Unit - no value. Write UO.Attack(enemy) on a separate line, not VAR result=UO.Attack(...). Ending a call does not confirm hit, damage, or server acceptance.

## Behavior

- The challenge itself does not knock back dead, distant, self, allies, empty serial, or items. Check the selected target; preferably filtered mobile from GetMobiles/FindMan.
- The standard GameActions.Attack is used: there may be a question about a criminal attack with EnabledCriminalActionQuery. In normal operation, LastAttack/NewTargetSystemSerial is updated and an attack request packet is sent.
- The command does not turn on WarMode separately, does not double-click the mouse, does not plot a route, or starts a cycle of repeated attacks. Handling of combat mode and further combat depends on the server.
- A resolution error may occur for a string with an unknown object name. Testing Exists proves the presence of the object, but not that it is mobile; GetMobiles produces exactly mobiles.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. Attack

The string form resolves the name to serial; numeric sends ID to the client.

There is no return value.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

Calls GameActions.Attack on the game thread.

Standard criminal confirmation and request submission apply.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

User aiming, sorting and selecting equipment are not part of this command.


## Examples

### Attack the last selected living target after checking

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # We are looking for this ID among the living visible mobiles, resolved by notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Parameter and execution notes:**

- lasttarget can be an item or a friendly character. List allowed excludes these cases; Attack is called at most once.

### First find Enemy, then attack at available height

```vb
SUB Main()
    # FindMan: status=5, radius=6, nearest=true, maxZ=4, any body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- FindMan returns serial and does not attack. The IsDead check was added separately because FindMan does not have aliveOnly.

### Closest target with separate geometry check

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # All seven arguments CheckLOS: from, to, card number.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Parameter and execution notes:**

- GetMobiles is already ordered by nearest=true. If there is a wall in front of the first target, the next one is checked; the presence of visibleOnly does not in itself replace CheckLOS. Server verification may vary.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
