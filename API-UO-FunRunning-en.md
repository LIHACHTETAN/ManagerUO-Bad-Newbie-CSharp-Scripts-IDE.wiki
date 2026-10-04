# UO.FunRunning

[Русский](API-UO-FunRunning) · [English](API-UO-FunRunning-en) · [Українська](API-UO-FunRunning-uk) · [Deutsch](API-UO-FunRunning-de) · [Français](API-UO-FunRunning-fr) · [Italiano](API-UO-FunRunning-it) · [Español](API-UO-FunRunning-es) · [繁體中文](API-UO-FunRunning-zh-tw) · [日本語](API-UO-FunRunning-ja) · [한국어](API-UO-FunRunning-ko)

[UO.CallSub](API-UO-CallSub) · [UO.FunRunning](API-UO-FunRunning) · [UO.SubExists](API-UO-SubExists)

ClassicUO • Runtime API

<!-- yoko-locale: en -->

Checks whether the selected procedure has an active execution, including a paused one. Use it to avoid restarting an existing monitor.

## Exact syntax

```text
UO.FunRunning(subrutineName:String) -> Integer
```

## Parameters

- `subrutineName` — Required String subrutineName is the catalogue's Sub/Function name, such as WeightWatch. Not a path, file name, run index, source text or label changed with SetScriptName. Matching ignores case but does not trim spaces. This call cannot pass procedure arguments.

## Returns

Integer: 1 (True) if the selected run exists and is not cancelled, including manual or connection-loss pause; 0 (False) if unknown, not started, finished or cancelling. If UO.FunRunning(name), = 1 and = True are valid. GetScriptState distinguishes running (1) from paused (2).

## Behavior

- The selected Autoload takes priority for duplicate names. Multiple definitions in that file are ambiguous; an independently loaded helper must have a unique name. Backups are not selected by file order. SubExists and FunRunning use this session’s declaration catalogue, including the fresh snapshot after Load/Reload; they do not reread disk on every call. A declaration does not prove that its file still exists or that a new launch will succeed after deletion. FunRunning additionally checks the active run of the resolved procedure.
- CallSub supplies zero arguments. Private access, syntax errors, required parameters, disabled Basic or the single-procedure rule can reject the launch; inspect IDE status/errors. Calling an active procedure again neither duplicates nor resumes it. A start after cancellation may wait for prior cleanup. The controller's next statement does not wait for completion.
- FunRunning resolves the source procedure name/key, not a renamed display label. Pausing retains the run and returns 1. Cancellation returns 0 even while cleanup continues. A check and a subsequent call are not atomic: the task can finish between them.
- SubExists can return 1 for a Private or invalid definition: existence is not launch permission. Stopping a run or closing its editor tab does not necessarily remove its catalogue entry. Reloading a changed file removes obsolete definitions. A function loaded only into a separate runtime need not be registered with the manager.

### Internal functions: from call to result

These are real implementation stages; their C# names are not additional UO commands. All executable Basic helpers are fully defined in the examples.

#### 1. FunRunning

Required String subrutineName is the catalogue's Sub/Function name, such as WeightWatch. Not a path, file name, run index, source text or label changed with SetScriptName. Matching ignores case but does not trim spaces. This call cannot pass procedure arguments.

Integer: 1 (True) if the selected run exists and is not cancelled, including manual or connection-loss pause; 0 (False) if unknown, not started, finished or cancelling. If UO.FunRunning(name), = 1 and = True are valid. GetScriptState distinguishes running (1) from paused (2).

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FunRunning`.

#### 2. FindProcedureByName

The selected Autoload takes priority for duplicate names. Multiple definitions in that file are ambiguous; an independently loaded helper must have a unique name. Backups are not selected by file order. SubExists and FunRunning use this session’s declaration catalogue, including the fresh snapshot after Load/Reload; they do not reread disk on every call. A declaration does not prove that its file still exists or that a new launch will succeed after deletion. FunRunning additionally checks the active run of the resolved procedure.

SubExists can return 1 for a Private or invalid definition: existence is not launch permission. Stopping a run or closing its editor tab does not necessarily remove its catalogue entry. Reloading a changed file removes obsolete definitions. A function loaded only into a separate runtime need not be registered with the manager.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `FindProcedureByName`.

#### 3. FunRunning

Checks whether the selected procedure has an active execution, including a paused one. Use it to avoid restarting an existing monitor.

FunRunning resolves the source procedure name/key, not a renamed display label. Pausing retains the run and returns 1. Cancellation returns 0 even while cleanup continues. A check and a subsequent call are not atomic: the task can finish between them.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FunRunning`.

These are real implementation stages; their C# names are not additional UO commands. All executable Basic helpers are fully defined in the examples.


## Examples

### Start only when no execution is active

```vb
# Start only when no execution is active
#
# Checks whether the selected procedure has an active execution, including a paused one. Use it
# to avoid restarting an existing monitor.
#
# Integer: 1 (True) if the selected run exists and is not cancelled, including manual or
# connection-loss pause; 0 (False) if unknown, not started, finished or cancelling. If
# UO.FunRunning(name), = 1 and = True are valid. GetScriptState distinguishes running (1) from
# paused (2).

SUB Main()
    # FunRunning = 0 permits a start request. A paused monitor returns 1, so this example does not
    # resume it.
    # Save each example as a separate file, load it in the IDE/manager and start Main so the other
    # procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three
    # weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are
    # finite monitors; pauses can extend elapsed time. The two-task example requires concurrent
    # procedures to be enabled.

    If Not UO.FunRunning("WeightWatch") Then
        UO.CallSub("WeightWatch")
    End If
END SUB

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Parameter and execution notes:**

- FunRunning = 0 permits a start request. A paused monitor returns 1, so this example does not resume it.
- Save each example as a separate file, load it in the IDE/manager and start Main so the other procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are finite monitors; pauses can extend elapsed time. The two-task example requires concurrent procedures to be enabled.

### Distinguish running and paused

```vb
# Distinguish running and paused
#
# Checks whether the selected procedure has an active execution, including a paused one. Use it
# to avoid restarting an existing monitor.
#
# Integer: 1 (True) if the selected run exists and is not cancelled, including manual or
# connection-loss pause; 0 (False) if unknown, not started, finished or cancelling. If
# UO.FunRunning(name), = 1 and = True are valid. GetScriptState distinguishes running (1) from
# paused (2).

SUB Main()
    # NamedRunState finds the WeightWatch display label and returns GetScriptState: 1, 2 or 0. It
    # assumes a unique unchanged label and no concurrent list mutation. After SetScriptName, search
    # the new label or refine by path; FunRunning still uses the source name.
    # Save each example as a separate file, load it in the IDE/manager and start Main so the other
    # procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three
    # weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are
    # finite monitors; pauses can extend elapsed time. The two-task example requires concurrent
    # procedures to be enabled.

    If UO.FunRunning("WeightWatch") Then
        Return NamedRunState("WeightWatch")
    End If
    Return 0
END SUB

Function NamedRunState(name) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = name Then
            Return UO.GetScriptState(index)
        End If
    Next
    Return 0
End Function

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Parameter and execution notes:**

- NamedRunState finds the WeightWatch display label and returns GetScriptState: 1, 2 or 0. It assumes a unique unchanged label and no concurrent list mutation. After SetScriptName, search the new label or refine by path; FunRunning still uses the source name.
- Save each example as a separate file, load it in the IDE/manager and start Main so the other procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are finite monitors; pauses can extend elapsed time. The two-task example requires concurrent procedures to be enabled.

### Stop one monitor only

```vb
# Stop one monitor only
#
# Checks whether the selected procedure has an active execution, including a paused one. Use it
# to avoid restarting an existing monitor.
#
# Integer: 1 (True) if the selected run exists and is not cancelled, including manual or
# connection-loss pause; 0 (False) if unknown, not started, finished or cancelling. If
# UO.FunRunning(name), = 1 and = True are valid. GetScriptState distinguishes running (1) from
# paused (2).

SUB Main()
    # Terminate receives the original WeightWatch name and cancels that task, including a paused
    # one. Other tasks continue. Run Main as a separate controller.
    # Save each example as a separate file, load it in the IDE/manager and start Main so the other
    # procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three
    # weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are
    # finite monitors; pauses can extend elapsed time. The two-task example requires concurrent
    # procedures to be enabled.

    If UO.FunRunning("WeightWatch") Then
        UO.Terminate("WeightWatch")
    End If
END SUB

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Parameter and execution notes:**

- Terminate receives the original WeightWatch name and cancels that task, including a paused one. Other tasks continue. Run Main as a separate controller.
- Save each example as a separate file, load it in the IDE/manager and start Main so the other procedures are registered. WeightWatch/ManaWatch are fully defined teaching helpers: three weight/mana samples, Wait(1000) meaning 1000 ms, output only while in the world. They are finite monitors; pauses can extend elapsed time. The two-task example requires concurrent procedures to be enabled.
