# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests an emergency stop of all active Basic scripts for this client: individual procedures, regular scripts, Autoload, and built-in examples. Cancels pending procedures, including those waiting to prepare a file and restart the debugger, so that they do not run after being stopped.

## Exact syntax

```text
UO.TerminateAll() -> Unit
```

## Parameters

No parameters.

## Returns

Unit: no result. The command requests the cancellation of all current runs and returns control to the calling code if it has not been canceled itself. Worker threads are cleaned up after their cancellation checks are triggered.

## Behavior

- The exact syntax is UO.TerminateAll(), with no space inside the name and no arguments. UO.Terminate("all") is supported as a compatible alternative entry.
- Stops running procedures, manually paused and breakpointed procedures, built-in waits, and registered delayed runs. Calling back when there is no work is safe.
- Removing local sights and automatic routes takes into account their owners. The remaining route of the stopped script is canceled on the game thread; the user's new route that replaced it is saved. Already sent motion packages are not cancelled.
- If you call a command from a running SUB, this SUB also gets canceled: the lines after TerminateAll() should not be executed. The shared client and its network connection continue to work.
- The checkbox for one simultaneous launch does not block the command. To prevent the emergency key from depending on the launch of another SUB, use the macro action Basic Command with the text UO.TerminateAll().
- The command applies to the Basic scripts of this client. It does not turn off the individual AutoLoot/AutoBuy/AutoSell services in Bad Newbie and does not affect any other running client.
- Cancel does not roll back actions already sent to the server. Third-party native plugin code without cancellation support cannot be safely destroyed along with the stream. New explicit starts after command execution are allowed; when the checkbox is enabled, they wait for space to become free in the sense that the attempt is skipped rather than queued until the cleanup is completed.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TerminateAll

Requests an emergency stop of all active Basic scripts for this client: individual procedures, regular scripts, Autoload, and built-in examples. Cancels pending procedures, including those waiting to prepare a file and restart the debugger, so that they do not run after being stopped.

Registered forms:
```text
UO.TerminateAll() -> Unit
```

The exact syntax is UO.TerminateAll(), with no space inside the name and no arguments. UO.Terminate("all") is supported as a compatible alternative entry.

Tested fragment C#:
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TerminateAll`.

#### 2. Terminate

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Stops running procedures, manually paused and breakpointed procedures, built-in waits, and registered delayed runs. Calling back when there is no work is safe.

Tested fragment C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Terminate`.

Unit: no result. The command requests the cancellation of all current runs and returns control to the calling code if it has not been canceled itself. Worker threads are cleaned up after their cancellation checks are triggered.


## Examples

### Assign a general emergency key

```text
UO.TerminateAll()
```

**Parameter and execution notes:**

- There are no parameters. Paste the line into the macro with the action Basic Command, assign a convenient keyboard shortcut and save.
- Clicking it sends the cancellation to all scripts directly. No additional SUB is created, so disabling concurrent procedures does not interfere with stopping.
- The same command is available in chat: ,terminateall with the standard prefix comma.

### Stop all scripts from checking inside a working script

```vb
# Stop all scripts from checking inside a working script
#
# Requests an emergency stop of all active Basic scripts of this client: individual
# procedures, regular scripts, Autoload and built-in examples. Cancels pending launches
# routines, including those waiting to prepare the file and restart the debugger so they don't
# started after stopping.
#
# Unit: no result. The command requests the cancellation of all current runs and returns control
# to the calling code, unless it itself has been canceled. Worker threads are cleaned up after
# triggering their cancellation checks.

SUB Main()
    # TerminateAll has no parameters. Condition UO.Dead() checks the character's death before the next
    # iteration.
    # When the condition is met, both the current Main and the remaining runs of Basic are canceled. Message Print
    # located before the stop, because after it the code for this procedure stops.
    # WAIT(250) specifies the pause 250 milliseconds between checks in this example. The stop command is not
    # changes the duration of normal script pauses.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # This is where one safe iteration of your work is performed.
        WAIT(250)
    NEXT
END SUB
```

**Parameter and execution notes:**

- TerminateAll has no parameters. The UO.Dead() condition checks for the character's death before the next iteration.
- When the condition is met, both the current Main and the remaining runs of Basic are canceled. The message Print is located before the stop, since after it the code for this procedure stops.
- WAIT(250) specifies the pause 250 milliseconds between checks in this example. The stop command does not change the length of normal script pauses.

### Compatible shape with all

```vb
# Compatible shape with all
#
# Requests an emergency stop of all active Basic scripts of this client: individual
# procedures, regular scripts, Autoload and built-in examples. Cancels pending launches
# routines, including those waiting to prepare the file and restart the debugger so they don't
# started after stopping.
#
# Unit: no result. The command requests the cancellation of all current runs and returns control
# to the calling code, unless it itself has been canceled. Worker threads are cleaned up after
# triggering their cancellation checks.

# This alternative notation uses UO.Terminate with one parameter subrutineName="all".
# This is the equivalent of UO.TerminateAll().
# The string all is a special value, not the name of the procedure that needs to be declared. Canceled
# and EmergencyStop.
# For the emergency game key, use the one-line command from the first example: separate
# procedure EmergencyStop itself is subject to the prohibition of parallel runs.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**Parameter and execution notes:**

- This alternative notation uses UO.Terminate with one parameter subrutineName="all". This is the equivalent of UO.TerminateAll().
- The string all is a special value, not the name of the procedure that needs to be declared. EmergencyStop is also cancelled.
- For the emergency game key, use the one-line command from the first example: the separate procedure EmergencyStop is itself subject to the prohibition of parallel runs.

### Stop general operation if a required object becomes unavailable

```vb
# Stop general operation if a required object becomes unavailable
#
# Requests an emergency stop of all active Basic scripts of this client: individual
# procedures, regular scripts, Autoload and built-in examples. Cancels pending launches
# routines, including those waiting to prepare the file and restart the debugger so they don't
# started after stopping.
#
# Unit: no result. The command requests the cancellation of all current runs and returns control
# to the calling code, unless it itself has been canceled. Worker threads are cleaned up after
# triggering their cancellation checks.

# GetSerial saves serial of the required object, here its own backpack. Exists=0
# means that this object is currently unknown to the client.
# TerminateAll is called without arguments only when the selected condition is violated. This policy
# stops all procedures, not just work with this backpack.
# First, the reason for the stop is displayed. Once a cancellation request is made, the current procedure is also terminated;
# the next action cannot be counted on.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**Parameter and execution notes:**

- GetSerial saves serial of the required object, here its own backpack. Exists=0 means that this object is currently unknown to the client.
- TerminateAll is called without arguments only when the selected condition is violated. This policy stops all procedures, not just work on a given backpack.
- First, the reason for the stop is displayed. Once a cancellation request is made, the current procedure is also terminated; the next action cannot be counted on.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
