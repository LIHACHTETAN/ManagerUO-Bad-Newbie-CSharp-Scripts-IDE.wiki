# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests an emergency stop for procedure Basic. Without arguments, selects the last running procedure that has not yet stopped. With name stops all runs with this name; an exact key of the form harvest.sc::Main selects a specific procedure from a file. To stop all scripts in general, a separate UO.TerminateAll() is provided.

## Exact syntax

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## Parameters

- `subrutineName` — Optional string: name of the running procedure, for example Harvest; or the exact key from the directory, for example harvest.sc::Main. Case is not important. "all" means stop everyone and is equivalent to UO.TerminateAll(). An empty string, like no argument, selects the last running procedure. An unknown non-empty name doesn't stop anything.

## Returns

Unit: The command does not return a number and does not wait for the worker thread to complete. She immediately requests a cancellation. Execution stops at the next cancellation check; pauses, breakpoints, and built-in waits are interrupted. Server actions already dispatched before cancellation are not rolled back.

## Behavior

- UO.Terminate() selects a procedure by run order, not by name, editor line, last action time, or display order. A paused procedure is also considered running.
- Individual runs are selected. Normal calls to nested SUB/FUNCTION work in the same run; When stopped, its entire chain of calls is terminated. The command does not terminate the Windows client or processes.
- The local target belonging to this run is cleared and the remaining automatic route is canceled. Motion cancellation is performed on the game thread; if the route has already been replaced by another run or user, the previous owner does not stop it. Steps sent to the server are not recalled.
- If you create a new SUB StopLast() and call UO.Terminate() from it, StopLast itself may be the last run. For a gaming hotkey, use the macro action "Basic Command" with the text UO.Terminate(): such a call is processed directly, without running an additional procedure.
- To bind, open settings → macros, create a macro, select the action Basic Command, enter the command, assign a keyboard shortcut and save. For a specific procedure, enter UO.Terminate("Harvest").
- The command remains available when the setting for one simultaneous launch is enabled. A canceled procedure frees up space only after its worker thread has been cleared; Before this, the new launch is skipped.
- Stopping by name also cancels the corresponding pending starts. Completed procedures are not changed. The client reports the absence of a suitable launch in the status. A stuck call to a third-party native plugin that does not support cancellation cannot be safely interrupted by forcefully killing the thread.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Terminate

Requests an emergency stop for procedure Basic. Without arguments, selects the last running procedure that has not yet stopped. With name stops all runs with this name; an exact key of the form harvest.sc::Main selects a specific procedure from a file. To stop all scripts in general, a separate UO.TerminateAll() is provided.

Registered forms:
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() selects a procedure by run order, not by name, editor line, last action time, or display order. A paused procedure is also considered running.

Tested fragment C#:
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Terminate`.

#### 2. Terminate

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Individual runs are selected. Normal calls to nested SUB/FUNCTION work in the same run; When stopped, its entire chain of calls is terminated. The command does not terminate the Windows client or processes.

Tested fragment C#:
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Terminate`.

#### 3. Terminate

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The local target belonging to this run is cleared and the remaining automatic route is canceled. Motion cancellation is performed on the game thread; if the route has already been replaced by another run or user, the previous owner does not stop it. Steps sent to the server are not recalled.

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

Unit: The command does not return a number and does not wait for the worker thread to complete. She immediately requests a cancellation. Execution stops at the next cancellation check; pauses, breakpoints, and built-in waits are interrupted. Server actions already dispatched before cancellation are not rolled back.


## Examples

### Hotkey for last running procedure

```text
UO.Terminate()
```

**Parameter and execution notes:**

- There are no arguments: empty parentheses are used. Paste this line into the macro action Basic Command, then assign a key.
- If Harvest is launched first and then Heal, the first press will cancel Heal. The next press can cancel Harvest. Pressing again does not resume a stopped run.
- This example is the command text for a macro. Do not wrap it in a separate SUB StopLast() if you need to stop a previously running script.

### Stop harvest by name, leaving other procedures

```vb
# Stop harvest by name, leaving other procedures
#
# Requests an emergency stop for procedure Basic. Without arguments, selects the last one running
# a procedure that has not yet stopped. With name stops all runs with this name;
# an exact key of the form harvest.sc::Main selects a specific procedure from a file. To stop altogether
# All scripts have a separate UO.TerminateAll().
#
# Unit: The command does not return a number and does not wait for the worker thread to complete. She immediately
# requests cancellation. Execution stops at the next cancellation check; pauses, dots
# stops and built-in waits are interrupted. Server actions already submitted before cancellation are not
# roll back.

# The only parameter subrutineName receives the value procedureName, that is, the string Harvest.
# All simultaneously running procedures with the name Harvest receive cancellation, including from different
# files. A procedure with a different name, such as Heal, continues to run.
# Print indicates that a cancellation request has been sent, rather than confirming that all threads have completed. This one
# the service SUB must be able to start; when parallel ban is enabled
# procedures, use the same UO.Terminate("Harvest") directly in the command macro.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**Parameter and execution notes:**

- The only parameter subrutineName receives the value procedureName, that is, the string Harvest.
- All simultaneously running procedures with the name Harvest receive cancellation, including from different files. A procedure with a different name, such as Heal, continues to run.
- Print indicates that a cancellation request has been sent, rather than confirming that all threads have completed. This utility SUB must be able to start; when the prohibition of parallel procedures is enabled, use the same UO.Terminate("Harvest") directly in the command macro.

### Select Main only from a specific file

```vb
# Select Main only from a specific file
#
# Requests an emergency stop for procedure Basic. Without arguments, selects the last one running
# a procedure that has not yet stopped. With name stops all runs with this name;
# an exact key of the form harvest.sc::Main selects a specific procedure from a file. To stop altogether
# All scripts have a separate UO.TerminateAll().
#
# Unit: The command does not return a number and does not wait for the worker thread to complete. She immediately
# requests cancellation. Execution stops at the next cancellation check; pauses, dots
# stops and built-in waits are interrupted. Server actions already submitted before cancellation are not
# roll back.

# The parameter subrutineName gets the full key harvest.sc::Main: file name relative to Autoload,
# two colons and the name of the procedure.
# Replace the example key with the exact key of your procedure. For the second ad of the same name
# the directory may contain the suffix #2.
# This key does not match heal.sc::Main: the other file remains running. If the key is not found,
# no random procedure is selected.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**Parameter and execution notes:**

- The subrutineName parameter receives the full key harvest.sc::Main: the file name relative to Autoload, two colons and the procedure name.
- Replace the example key with the exact key of your procedure. For the second advertisement of the same name, the directory may contain the suffix #2.
- This key does not match heal.sc::Main: the other file remains running. If the key is not found, no random procedure is selected.

### Compatible console form via Exec

```vb
# Compatible console form via Exec
#
# Requests an emergency stop for procedure Basic. Without arguments, selects the last one running
# a procedure that has not yet stopped. With name stops all runs with this name;
# an exact key of the form harvest.sc::Main selects a specific procedure from a file. To stop altogether
# All scripts have a separate UO.TerminateAll().
#
# Unit: The command does not return a number and does not wait for the worker thread to complete. She immediately
# requests cancellation. Execution stops at the next cancellation check; pauses, dots
# stops and built-in waits are interrupted. Server actions already submitted before cancellation are not
# roll back.

# UO.Exec receives one string parameter command. Inside the line terminate is a command, and Harvest
# — its only argument with the name of the procedure.
# This is the same stop request as UO.Terminate("Harvest"). In game chat with standard
# the prefix is ,terminate Harvest.
# Do not add the file name instead of the procedure name without the ::; separator. for precise selection
# use the form of the previous example.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**Parameter and execution notes:**

- UO.Exec receives one string parameter command. Inside the line terminate is a command, and Harvest is its only argument with the name of the procedure.
- This is the same stop request as UO.Terminate("Harvest"). In game chat, the standard prefix is ​​,terminate Harvest.
- Do not add the file name instead of the procedure name without the ::; separator. For precise selection, use the form of the previous example.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
