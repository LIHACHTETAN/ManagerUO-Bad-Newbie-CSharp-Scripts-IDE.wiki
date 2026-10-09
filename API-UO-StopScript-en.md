# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests cancellation of one active run, including a paused run. Use it to finish that execution rather than resume it later.

## Exact syntax

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## Parameters

- `ScriptIndex` — Required ScriptIndex is the current run index: 0 is first, then 1, 2… Obtain it from GetScriptsList. It is not a serial, file name or StartScript return value. Negative or absent indices change nothing.

## Returns

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

## Behavior

- Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.
- Cancellation is cooperative: it wakes paused execution and is checked by the engine. Already sent server actions are not undone. A cancelled run leaves the active list immediately, although cleanup may still be in progress. Do not verify completion using its old index, which may now identify a different run.

### Internal functions: from call to result

These are real C# methods. FindNamedRun/FindFileRun are ordinary Basic helper functions whose full definitions are included in the examples.

#### 1. ExecuteClientApiCompatibility

The dispatcher converts the index to Integer and the label to String, then calls the bridge and returns Unit.

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StopScript

The bridge routes the operation to this session’s execution manager.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StopScript`.

#### 3. StopScript

Cancellation is cooperative: it wakes paused execution and is checked by the engine. Already sent server actions are not undone. A cancelled run leaves the active list immediately, although cleanup may still be in progress. Do not verify completion using its old index, which may now identify a different run.

Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `StopScript`.

#### 4. TryStop

TryStop requests cancellation and opens PauseGate so a paused worker can exit.

Cancellation is cooperative: it wakes paused execution and is checked by the engine. Already sent server actions are not undone. A cancelled run leaves the active list immediately, although cleanup may still be in progress. Do not verify completion using its old index, which may now identify a different run.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `TryStop`.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.


## Examples

### Stop one procedure

```vb
# Stop one procedure
#
# Requests cancellation of one active run, including a paused run. Use it to finish that
# execution rather than resume it later.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # MineOre is a run name. The code never passes -1 to StopScript and does not reuse the saved
    # index after stopping.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Parameter and execution notes:**

- MineOre is a run name. The code never passes -1 to StopScript and does not reuse the saved index after stopping.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Cancel a paused worker

```vb
# Cancel a paused worker
#
# Requests cancellation of one active run, including a paused run. Use it to finish that
# execution rather than resume it later.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # State 2 selects a paused run. StopScript cancels it rather than resuming it; other tasks
    # remain active.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Parameter and execution notes:**

- State 2 selects a paused run. StopScript cancels it rather than resuming it; other tasks remain active.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Stop a run from a chosen file

```vb
# Stop a run from a chosen file
#
# Requests cancellation of one active run, including a paused run. Use it to finish that
# execution rather than resume it later.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # The absolute path selects the first active run of that file. This neither deletes the file nor
    # stops every procedure defined in it.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Parameter and execution notes:**

- The absolute path selects the first active run of that file. This neither deletes the file nor stops every procedure defined in it.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
