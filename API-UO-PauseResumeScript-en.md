# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Toggles the manual pause of one active run. Temporarily suspend mining or another procedure while retaining its execution state.

## Exact syntax

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## Parameters

- `ScriptIndex` — Required ScriptIndex is the current run index: 0 is first, then 1, 2… Obtain it from GetScriptsList. It is not a serial, file name or StartScript return value. Negative or absent indices change nothing.

## Returns

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

## Behavior

- Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.
- This toggles a flag; it does not mean “always resume”. Manual and disconnect pauses are independent. Toggling manual pause cannot release disconnect pause, and state 2 does not identify the cause. A script that pauses itself cannot reach its own resume call; use the IDE, manager or another script.

### Internal functions: from call to result

These are real C# methods. FindNamedRun/FindFileRun are ordinary Basic helper functions whose full definitions are included in the examples.

#### 1. ExecuteClientApiCompatibility

The dispatcher converts the index to Integer and the label to String, then calls the bridge and returns Unit.

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

The bridge routes the operation to this session’s execution manager.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PauseResumeScript`.

#### 3. PauseResumeScript

This toggles a flag; it does not mean “always resume”. Manual and disconnect pauses are independent. Toggling manual pause cannot release disconnect pause, and state 2 does not identify the cause. A script that pauses itself cannot reach its own resume call; use the IDE, manager or another script.

Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause changes ManualPaused under a lock; UpdateGate releases execution only when neither manual nor disconnect pause is active.

This toggles a flag; it does not mean “always resume”. Manual and disconnect pauses are independent. Toggling manual pause cannot release disconnect pause, and state 2 does not identify the cause. A script that pauses itself cannot reach its own resume call; use the IDE, manager or another script.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `ToggleManualPause`.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.


## Examples

### Toggle by name

```vb
# Toggle by name
#
# Toggles the manual pause of one active run. Temporarily suspend mining or another procedure
# while retaining its execution state.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # MineOre is an example display name of an active procedure. FindNamedRun returns the first
    # matching index or -1. Run this from another controller; a second call toggles the manual pause
    # back.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre is an example display name of an active procedure. FindNamedRun returns the first matching index or -1. Run this from another controller; a second call toggles the manual pause back.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Pause only a running worker

```vb
# Pause only a running worker
#
# Toggles the manual pause of one active run. Temporarily suspend mining or another procedure
# while retaining its execution state.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # The = 1 check restricts the operation to a running worker. State 2 is not treated as “resume
    # manual pause”, because it can mean a lost connection.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- The = 1 check restricts the operation to a running worker. State 2 is not treated as “resume manual pause”, because it can mean a lost connection.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Choose by source file

```vb
# Choose by source file
#
# Toggles the manual pause of one active run. Temporarily suspend mining or another procedure
# while retaining its execution state.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # Replace the absolute path with yours. FindFileRun compares case-insensitively and selects the
    # first run of that file; multiple procedures may run from one file.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- Replace the absolute path with yours. FindFileRun compares case-insensitively and selects the first run of that file; multiple procedures may run from one file.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
