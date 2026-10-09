# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stops all Basic runs in the current session, including the calling script. Use it as a session-wide automation stop.

## Exact syntax

```text
UO.StopAllScripts() -> Unit
```

## Parameters

No parameters.

## Returns

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

## Behavior

- Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.
- No arguments. Cancels running and paused workers, pending launch requests and queued restarts. The caller is cancelled too: perform required saves or reporting before this call. Other profiles and processes are unaffected.

### Internal functions: from call to result

These are real C# methods. FindNamedRun/FindFileRun are ordinary Basic helper functions whose full definitions are included in the examples.

#### 1. ExecuteClientApiCompatibility

The dispatcher converts the index to Integer and the label to String, then calls the bridge and returns Unit.

Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0 means absent, 1 running, 2 paused.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

The bridge routes the operation to this session’s execution manager.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StopAllScripts`.

#### 3. StopAll

No arguments. Cancels running and paused workers, pending launch requests and queued restarts. The caller is cancelled too: perform required saves or reporting before this call. Other profiles and processes are unaffected.

Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") cancels running and prepared launches without requesting a network Disconnect.

No arguments. Cancels running and paused workers, pending launch requests and queued restarts. The caller is cancelled too: perform required saves or reporting before this call. Other profiles and processes are unaffected.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `TerminateProcedures`.

Affects only executions in this session. An open editor tab without execution is not an active run. Stopping does not delete source files or disconnect the server.


## Examples

### Stop everything immediately

```vb
# Stop everything immediately
#
# Stops all Basic runs in the current session, including the calling script. Use it as a
# session-wide automation stop.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # The parentheses are empty. Save required data before calling. The controller itself will also
    # stop.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    UO.StopAllScripts()
END SUB
```

**Parameter and execution notes:**

- The parentheses are empty. Save required data before calling. The controller itself will also stop.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Stop on character death

```vb
# Stop on character death
#
# Stops all Basic runs in the current session, including the calling script. Use it as a
# session-wide automation stop.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # Connected checks world entry; Dead checks death. Both must hold. This example checks once
    # rather than monitoring continuously.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**Parameter and execution notes:**

- Connected checks world entry; Dead checks death. Both must hold. This example checks once rather than monitoring continuously.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

### Stop after five seconds

```vb
# Stop after five seconds
#
# Stops all Basic runs in the current session, including the calling script. Use it as a
# session-wide automation stop.
#
# Unit: no return value. Do not compare the call with TRUE/1. Read GetScriptState separately: 0
# means absent, 1 running, 2 paused.

SUB Main()
    # 5000 is the Wait duration in milliseconds, not a StopAllScripts parameter. Manual or automatic
    # controller pauses can delay execution; this is not an independent timer.
    # Indices change when another run finishes. Multiple API calls are not atomic. These examples
    # assume no concurrent changes to the run list: look up the target again before acting and never
    # retain an index across Wait.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**Parameter and execution notes:**

- 5000 is the Wait duration in milliseconds, not a StopAllScripts parameter. Manual or automatic controller pauses can delay execution; this is not an independent timer.
- Indices change when another run finishes. Multiple API calls are not atomic. These examples assume no concurrent changes to the run list: look up the target again before acting and never retain an index across Wait.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
