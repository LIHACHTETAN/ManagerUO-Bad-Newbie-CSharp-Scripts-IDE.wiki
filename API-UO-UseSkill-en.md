# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Asks the server to use the skill by name. Exactly one parameter: skillName. UO.UseSkill("Hiding") is trying to hide his own character. If the skill needs a target, select it with the game sight or in advance with a separate command WaitTargetObject.

## Exact syntax

```text
UO.UseSkill(skillName:String) -> Integer
```

## Parameters

- `skillName` — The required line is the exact English name of the skill, such as "Hiding", "Anatomy", or "Meditation". Case is not important; spaces and underscores are not automatically corrected. Skill number, serial, self, distance, notoriety, maxZ and wait are not transferred here. [All names](Skill-Catalog).

## Returns

Integer: 1/TRUE - the client accepted the request; 0/FALSE - unknown name or local failure. This is not a skill success, skill growth, or a sign of stealth. For stealth read Hidden(). You can write IF UO.UseSkill("Hiding") THEN or compare with 1/TRUE. A missing or extra argument is a call error.

## Behavior

- Single form: UO.UseSkill(skillName). There are no second or subsequent parameters. Search, target and wait are performed by other commands.
- Hiding and Meditation do not require another object to be selected. Don't prepare WaitTargetObject for them: the remaining burst may respond to the next outsider's sight.
- Anatomy uses a scope. Call UseSkill("Anatomy") and select the character with the mouse. For an automatic response, first execute WaitTargetObject, then UseSkill: this way you won't miss the server's quick response.
- UseSkill does not create or clear the target queue. If you prepared a response, clear it CancelWaitTarget on failure/timeout. Do not run other sighting scenarios at the same time.
- Poisoning, Provocation and other multi-step skills require separate processing of additional targets/tools. One pre-selected object does not complete any skill.
- The name in the dictionary does not guarantee use without a tool. Mining requires a tool; spells are cast by Cast. The rules and success are determined by the server.
- An accepted request updates TicksSkill. The team does not expect stealth, effect, skill increase or queue consumption.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ConvertSkillName

Looks up a case-insensitive name in the built-in dictionary.

Does not convert number to title.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Resolves the name, calls bridge and updates TicksSkill on acceptance.

Does not search for a character and does not change target.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Checks the connection and passes the request GameActions.UseSkill to the game stream.

Acceptance does not prove success on the server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

Below are stand-alone scenarios. UseSkill always receives only the name.


## Examples

### Hide via Hiding

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # An example pause, not a skill parameter.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Parameter and execution notes:**

- Hiding is the only argument. WAIT(1000) gives time for an answer; Hidden reads the received flag. Returning 1 from UseSkill does not mean that you have escaped.

### Anatomy with a separately prepared target

```vb
SUB Main()
    # First, select the desired character using the game sight.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Parameter and execution notes:**

- Anatomy is the only parameter UseSkill; mobile refers to WaitTargetObject. ASC converts the hex string GetSerial into a number for range checking. 1500 - milliseconds to wait in the example. Finally clears the remaining queue; see the result Anatomy in the game.

### Meditation and monitoring mana

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # Do not interfere with meditation with movement or other activities.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Parameter and execution notes:**

- Meditation is called without a target. before stores the same mana, 2000 stores the observation period. Mana growth may have other reasons; This is not proof of meditation or a promise of a fixed rate of recovery.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
