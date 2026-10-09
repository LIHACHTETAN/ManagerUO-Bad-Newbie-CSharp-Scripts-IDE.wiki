# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the use of a spell by name. Exactly one parameter: spellName, for example UO.Cast("Heal"). The target is selected separately: with the mouse using the appeared crosshair or through WaitTargetObject in front of Cast. Accepting a request does not confirm a successful effect.

## Exact syntax

```text
UO.Cast(spellName:String) -> Integer
```

## Parameters

- `spellName` — The required line is the English name of the spell in quotes: "Heal", "Cure", "Greater Heal". Names are not translated along with the interface. The dictionary also recognizes built-in aliases and spell words. Numeric ID including string "29", target, distance, notoriety, maxZ and wait are not parameters of Cast. [All names and schools](Spell-Catalog).

## Returns

Integer: 1/TRUE - the client accepted the request; 0/FALSE - the name is not recognized or the request was locally rejected. You can write IF UO.Cast("Heal") THEN or compare with 1/TRUE. These are not ID spells or proof of healing/damage. A missing or extra argument causes an error. The command does not expect aiming and completion of the spell.

## Behavior

- Single form: UO.Cast(spellName). There are no second or subsequent arguments. Searching for a target, preparing a response, waiting, and clearing are performed by separate commands.
- To manually select, clear your previous CancelWaitTarget queue, call Cast and click the desired object with your crosshair. Cast itself does not clear the queue: the script could have prepared it in advance.
- For an automatic target, first call WaitTargetObject(serial/alias), then Cast(name). This order allows you to respond to the server's quick aim. For spells without a scope, do not prepare an answer.
- The server determines the spell's availability, resources, valid target, range, and effect. A positive result only confirms local acceptance of the request.
- The prepared queue may remain unattended if the server fails. Remove it CancelWaitTarget after limited wait or local failure. Do not run other scripts in parallel with target.
- An accepted request updates TicksSpell. Cast does not wait for animation, healing or modification of HP. Catalog ID explains the internal protocol, but does not replace the name in the argument.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. Cast

Rejects the numeric designation instead of the name and calls CastCore.

Returns 1/0; parameters target are not registered.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Resolves name/alias across client books and built-in dictionary.

Internal ID is used when sending.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Calls bridge.Cast and updates TicksSpell on acceptance.

The target's queue does not change.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Checks ID, connection and death, transfers CastSpell to the game stream.

Accepting a request does not confirm the effect.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject below is a complete custom function. It has its own parameters, and UO.Cast gets only one name inside.


## Examples

### Cure: select target with mouse

```vb
SUB Main()
    # Cure is the only argument to Cast. After launch, select the character with the game sight. Check the server failure and the result in the game.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Parameter and execution notes:**

- Cure is the only argument to Cast. After launch, select the character with the game sight. Check the server failure and the result in the game.

### Heal: separate target for yourself

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # The target is set by another command before the cast request.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Parameter and execution notes:**

- self — argument WaitTargetObject; Heal is the only argument of Cast. 3000 - three seconds for the scope in this example, not a guarantee of completion of the treatment. Finally deletes the remaining response even if it fails.

### Full function for selected ally

```vb
SUB Main()
    # First, select the character you are going to heal.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Parameter and execution notes:**

- spellName, target, cleanupDelayMs - parameters of your function CastAtObject, not overloading UO.Cast. Internally, Cast only accepts spellName. ASC converts the string ID to a number; 4000 - queue clearing delay. TRUE means acceptance of the request, not success of the treatment.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
