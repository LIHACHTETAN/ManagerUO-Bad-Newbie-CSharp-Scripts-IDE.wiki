# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables or disables monitoring of changes in the character's state and allows you to select a one-time or repeating reaction. For example, you can cancel the remaining target once after death or receive low stamina warnings. The handler is specified separately from the condition; the main script should continue to execute UO.Wait.

## Exact syntax

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## Parameters

- `name` — A string with one of five names: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Case is not important; the prefix ev is acceptable, for example evChangeMana. Whitespace around the edges is removed. There is no numeric catalog of events; an arbitrary name does not create a new event.
- `nameValue` — Same event name as name; this is the name of the first parameter in a four-argument form, not an optional value.
- `stateValue` — True/1 turns on surveillance, False/0 unsubscribes. Pass boolean values ​​without quotes. In a numeric conversion, any non-zero integer includes an observation. Disabling does not wait or stop an already running handler.
- `repeatOrHandler` — The third argument has two purposes. A non-numeric non-empty string, such as "OnManaChanged", specifies an auto-repeat handler. Number/Boolean specifies repeat only: False/0 — one operation, True/1 — repeat; no handler is assigned in this form. The string "1" is also numeric and is not the name of the procedure. For a one-time handler, use four arguments.
- `repeatValue` — In a form with four arguments: False/0 — delete the subscription after the first detected transition, True/1 — leave it for the next changes. A one-time subscription is also canceled when the handler is not found or the manager rejects its launch; Do not confuse the detection of an event with the successful completion of a procedure.
- `subNameValue` — The string is the name of the loaded accessible procedure SUB without any required arguments, for example "OnHealthChanged". The name is passed, not the call with brackets. An empty/whitespace string with stateValue=True enables observation WITHOUT a handler. To disable, pass stateValue=False. Valid compatible prefixes "exec " and "_exec " are removed; A simple name is preferable. The procedure must be present in the loaded script, not be Private, and pass the test successfully.

## Returns

Unit - no value. Call as a separate line, without VAR result = and without comparison with True/1. Completing registration does not confirm that the handler was found, started, or that the server took an action. If the procedure name is not found on the event, the call does not occur.

## Behavior

- Two arguments: False disables the event; True enables a repeatable observation without a handler. Any procedure with a matching name is not automatically substituted. This form does not return a finding and does not replace the HP/Mana/Dead check.
- Three arguments: a non-empty string, not recognized as an integer, treated as a procedure name and including repetition; numeric value/Boolean specifies repeat without a handler. For a clear working scenario, pass the name SUB or use all four arguments.
- The four arguments explicitly specify the event name, enable, repeat, and handler. Both boolean parameters are written without quotes. FALSE/0 = one-shot: the subscription is unsubscribed after the first transition detected, not after the handler ends.
- Re-registration of one event replaces its previous settings and remembers the current state as a new reference point. Subscriptions SetEvent and SetEventProc to one normalized name within one script use one record and do not accumulate.
- ChangeHitPoints compares the current HP self with the previous snapshot; triggers both when losing and restoring health. ChangeMana and ChangeStamina react similarly in both directions. It's not just damage, mana consumption or fatigue.
- Death is triggered when transitioning alive → dead. Registering an already dead character does not immediately call the handler; dying again after resurrection can trigger it again.
- SeeNewPlayer compares the set of loaded mobiles, excluding 0 and self. The name does not mean testing the actual player: this includes NPC and creatures. One or more new serial per check causes one startup attempt. The return of the departed mobile from the loaded set can also be considered a new appearance. ID is not passed to the handler - the necessary objects must be found separately.
- UO.Wait divides the wait into intervals up to 25 ms and checks for events after each; Wait(0) also performs a check. This is polling the available state rather than intercepting every network packet: fast changes and returns between checks may be missed. In a computation cycle without UO.Wait or after completion of Main there is no constant monitoring.
- The handler is launched through the procedure manager, separately from the awaiting Main. Don't count on it completing synchronously or sharing local VAR. Re-launching an already running procedure and setting the procedure to prohibit overlapping procedures may block the launch. Keep handlers short; When the ban on parallel procedures is enabled, check the status directly in the main loop.
- A subscription refers to an instance of a running script. Shoot it in Main, who created it: the command of the same name inside a separately launched handler will change its own subscriptions. Unregistering does not stop an already running handler. Use TRY/FINALLY for normal output or handleable error; force stop also stops further polling of this script.
- An unknown non-empty event name is rejected with a system message when registering. An empty name does nothing. The presence of a handler is checked only when triggered; It is better to detect an error in its name in advance through SubExists and checking the script in IDE.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. SetEvent

Normalizes names and saves initial snapshot via CaptureLegacyEventSnapshot.

An unsupported event does not remain active; the new handler replaces the old one for this name.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

Reads HP, mana, stamina, dead and loaded mobiles, excluding self and 0.

Creates initial values to detect subsequent changes.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

Breaks the wait into intervals up to 25 ms. After each call DispatchLegacyEvents; zero wait also performs a check.

The script gives the client the ability to update the state and handle the cancellation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

Compares the new image with the previous one. For a group of new mobiles, one new serial is enough. Updates the snapshot and checks for the presence of the procedure.

When a change is detected, calls bridge.Exec(handler). Event parameters are not passed; recurring subscription remains.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

Finds the loaded procedure and passes it to the manager.

If the procedure is not found, the launch does not occur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

Checks availability, options, cancellation, and concurrent launch limits.

Launch asynchronous; Unit is not confirmation that the handler has completed.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Forms with two and three arguments are reduced to SetEvent(name, state, repeat, handler). The examples below contain all handlers and disable subscriptions on exit.


## Examples

### Cancel unfinished target once after death

```vb
SUB OnFirstDeath()
    # The handler runs separately and receives no arguments.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - enable; False - only the first change alive -> dead.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # It is also useful if there was no death: we do not leave the subscription active.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**Parameter and execution notes:**

- The observation lasts eight seconds. Death does not immediately call a handler for an already dead character. The second death event after resurrection is no longer processed in this example.
- The handler checks the target's active cursor at execution time and only then calls CancelTarget. A prepared queue without an active cursor is not canceled in this example. The script does not resurrect the character, does not stop all scripts, and does not terminate Main. Don't run the example if you want to keep the target active.

### Repeated Stamina Warning: Short Form

```vb
SUB OnFatigue()
    # Event means any change and IF selects a low value.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # The string in the third argument specifies SUB; repeat enabled.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina and ChangeStamina are one normalized name.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**Parameter and execution notes:**

- 24 × 250 ms - six seconds. 10 is our threshold in the handler, not the additional argument SetEvent. The increase in endurance is also caused by the handler, but with a value from 10 the message is not displayed.
- True, "OnFatigue" differs from True, True: the latter option specifies repetition without a procedure. The script does not increase endurance or change server speed.

### Switch mana handler without accumulating subscriptions

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # In the second phase, we warn only about a low value.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # Replace the handler; OnManaLog no longer starts.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**Parameter and execution notes:**

- For the first two seconds, each detected change triggers OnManaLog. For the next three seconds, OnLowMana is used. Registering a second handler does not itself trigger it.
- The replacement does not interrupt the old procedure that is already running. These short handlers do not use local variables Main. If the imposition of procedures is prohibited, the manager can reject the launch - for this mode, check Mana directly in Main.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
