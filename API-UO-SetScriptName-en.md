# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the display name of one active run so tasks can be distinguished in the execution list and through GetScriptName.

## Exact syntax

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## Parameters

- `ScriptIndex` — Required ScriptIndex is the current run index: 0 is first, then 1, 2… Obtain it from GetScriptsList. It is not a serial, file name or StartScript return value. Negative or absent indices change nothing.
- `Value` — Required Value is converted to a string. Spaces and an empty string are accepted. It labels this run; it does not rename a file or a source procedure.

## Returns

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

## Behavior

- Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.
- Only the current run is renamed. A new run gets the procedure name again. File, Sub source, path and procedure key remain unchanged. Empty and duplicate labels are accepted; use the path to disambiguate. A label containing paused does not pause anything.

### Internal functions: from call to result

These are real C# methods. FindNamedRun/FindFileRun are ordinary Basic helper functions whose full definitions are included in the examples.

#### 1. ExecuteClientApiCompatibility

The dispatcher converts the index to Integer and the label to String, then calls the bridge and returns Unit.

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

The bridge routes the operation to this session’s execution manager.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetScriptName`.

#### 3. SetScriptName

Only the current run is renamed. A new run gets the procedure name again. File, Sub source, path and procedure key remain unchanged. Empty and duplicate labels are accepted; use the path to disambiguate. A label containing paused does not pause anything.

Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged advances the observable revision after a rename, allowing the UI to refresh the label.

Only the current run is renamed. A new run gets the procedure name again. File, Sub source, path and procedure key remain unchanged. Empty and duplicate labels are accepted; use the path to disambiguate. A label containing paused does not pause anything.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `MarkRuntimeStateChanged`.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.


## Examples

### Label a task

```vb
# Label a task
#
# Changes the display name of one active run so tasks can be distinguished in the execution list
# and through GetScriptName.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # MineOre is found among active runs; Mining is the new label. Quoted names are user-defined
    # examples and can be replaced.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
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

- MineOre is found among active runs; Mining is the new label. Quoted names are user-defined examples and can be replaced.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Distinguish tasks by file

```vb
# Distinguish tasks by file
#
# Changes the display name of one active run so tasks can be distinguished in the execution list
# and through GetScriptName.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # Replace wantedPath with your absolute path. Only the first active run of that file is
    # relabelled; the disk file stays in place.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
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

- Replace wantedPath with your absolute path. Only the first active run of that file is relabelled; the disk file stays in place.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Put a state into the label

```vb
# Put a state into the label
#
# Changes the display name of one active run so tasks can be distinguished in the execution list
# and through GetScriptName.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # GetScriptState = 2 adds paused to the label. This one-time label does not update on resume or
    # control the actual pause.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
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

- GetScriptState = 2 adds paused to the label. This one-time label does not update on resume or control the actual pause.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
