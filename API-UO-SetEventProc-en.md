# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Assigns a procedure that the client will run when an observed state changes: for example, when health is lost, mana changes, or a new mobile appears. Allows you to separate the reaction from the main cycle. Registration itself does not trigger anything: the main script must continue to execute UO.Wait for the engine to compare states.

## Exact syntax

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## Parameters

- `Eventname` — A string with one of five names: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Case is not important; the prefix ev is acceptable, for example evChangeMana. Whitespace around the edges is removed. There is no numeric catalog of events; an arbitrary name does not create a new event.
- `Procname` — The string is the name of the loaded accessible procedure SUB without any required arguments, for example "OnHealthChanged". The name is passed, not the call with brackets. An empty/whitespace line unsubscribes this subscription. Valid compatible prefixes "exec " and "_exec " are removed; A simple name is preferable. The procedure must be present in the loaded script, not be Private, and pass the test successfully.

## Returns

Unit - no value. Call as a separate line, without VAR result = and without comparison with True/1. Completing registration does not confirm that the handler was found, started, or that the server took an action. If the procedure name is not found on the event, the call does not occur.

## Behavior

- Both arguments are required. Subscription is recurring: new detected changes cause new launch attempts. In one running script, one handler is assigned to one normalized event name; re-registration replaces it and updates the initial snapshot. SetEventProc(event, "") unsubscribes in the same script. For a one-time reaction, use SetEvent(event, True, False, "Handler").
- ChangeHitPoints compares the current HP self with the previous snapshot; triggers both when losing and restoring health. ChangeMana and ChangeStamina react similarly in both directions. It's not just damage, mana consumption or fatigue.
- Death is triggered when transitioning alive → dead. Registering an already dead character does not immediately call the handler; dying again after resurrection can trigger it again.
- SeeNewPlayer compares the set of loaded mobiles, excluding 0 and self. The name does not mean testing the actual player: this includes NPC and creatures. One or more new serial per check causes one startup attempt. The return of the departed mobile from the loaded set can also be considered a new appearance. ID is not passed to the handler - the necessary objects must be found separately.
- UO.Wait divides the wait into intervals up to 25 ms and checks for events after each; Wait(0) also performs a check. This is polling the available state rather than intercepting every network packet: fast changes and returns between checks may be missed. In a computation cycle without UO.Wait or after completion of Main there is no constant monitoring.
- The handler is launched through the procedure manager, separately from the awaiting Main. Don't count on it completing synchronously or sharing local VAR. Re-launching an already running procedure and setting the procedure to prohibit overlapping procedures may block the launch. Keep handlers short; When the ban on parallel procedures is enabled, check the status directly in the main loop.
- A subscription refers to an instance of a running script. Shoot it in Main, who created it: the command of the same name inside a separately launched handler will change its own subscriptions. Unregistering does not stop an already running handler. Use TRY/FINALLY for normal output or handleable error; force stop also stops further polling of this script.
- An unknown non-empty event name is rejected with a system message when registering. An empty name does nothing. The presence of a handler is checked only when triggered; It is better to detect an error in its name in advance through SubExists and checking the script in IDE.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

An empty Procname causes a trip via SetEvent. Non-empty enables a recurring subscription.

Returns Unit and does not call the handler during registration.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

Normalizes names and saves initial snapshot via CaptureLegacyEventSnapshot.

An unsupported event does not remain active; the new handler replaces the old one for this name.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

Reads HP, mana, stamina, dead and loaded mobiles, excluding self and 0.

Creates initial values to detect subsequent changes.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

Breaks the wait into intervals up to 25 ms. After each call DispatchLegacyEvents; zero wait also performs a check.

The script gives the client the ability to update the state and handle the cancellation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

Compares the new image with the previous one. For a group of new mobiles, one new serial is enough. Updates the snapshot and checks for the presence of the procedure.

When a change is detected, calls bridge.Exec(handler). Event parameters are not passed; recurring subscription remains.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

Finds the loaded procedure and passes it to the manager.

If the procedure is not found, the launch does not occur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

Checks availability, options, cancellation, and concurrent launch limits.

Launch asynchronous; Unit is not confirmation that the handler has completed.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Below are stand-alone scripts with the full body of the handlers, observation time and cleanup. Upload one entire example; handlers must be visible in the procedure list IDE.


## Examples

### Monitor health changes for 10 seconds

```vb
SUB OnHealthChanged()
    # Performed separately. We read HP again, no arguments are received.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 40 in the handler is the threshold we selected, not an event parameter.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 observation seconds.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**Parameter and execution notes:**

- ChangeHitPoints watches HP of his character. OnHealthChanged - name SUB below/above Main in the same uploaded file. UO.Wait serves events; an empty second argument disables repetition.
- The handler only warns and does not automatically select treatment. When changing HP 60 → 50 → 70 two reactions are performed; This is not a hit counter.

### Monitor your mana and stamina during preparation

```vb
SUB OnManaChanged()
    # The script's own threshold does not guarantee the possibility of any cast.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # We remove both subscriptions from the same Main.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**Parameter and execution notes:**

- evChangeMana and ChangeMana are one event. There are two independent subscriptions and two different handlers, not two handlers under the same name. Thresholds 20 and 10 can be changed.
- The wait lasts 5 seconds. Resource recovery is also detected, but IF does not issue a warning when the value is already above the threshold.

### Notice new mobiles, then turn off monitoring

```vb
SUB OnMobileAppeared()
    # This is not necessarily a player and not necessarily an opponent.
    # We get the current list; it is not a list of only new ones.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # We wait another second: this subscription no longer runs the handler.
    UO.Wait(1000)
END SUB
```

**Parameter and execution notes:**

- SeeNewPlayer detects the occurrence of serial in the loaded set mobiles, including NPC. Loading five creatures at once does not guarantee five summons.
- GetMobiles() - separate reading of the current set, not ID from the event. To select an enemy, explicit conditions are needed; the example does not intentionally attack anyone.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
