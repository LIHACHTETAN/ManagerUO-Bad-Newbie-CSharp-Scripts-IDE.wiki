# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Always rejects an attempt to shutdown Windows from the script.

## Exact syntax

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Parameters

- `state` — The Legacy argument is stored in the signature, but is not used: any call is blocked.

## Returns

No normal result: NativeSubrutineException with message "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Behavior

- ExecuteLegacyManualAlias immediately throws an exception. No shutdown, reboot, or launch of an external process is performed.
- All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Always rejects an attempt to shutdown Windows from the script.

No normal result: NativeSubrutineException with message "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.


## Examples

### Direct call

```vb
# Direct call
#
# Always rejects an attempt to shutdown Windows from the script.
#
# There is no normal result: NativeSubrutineException with the message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Always rejects an attempt to shutdown Windows from the script.

    # Always rejects an attempt to shutdown Windows from the script.
    UO.ShutdownWindows(0)
End Sub
```

**Parameter and execution notes:**

- Always rejects an attempt to shutdown Windows from the script.

### Explicit option

```vb
# Explicit option
#
# Always rejects an attempt to shutdown Windows from the script.
#
# There is no normal result: NativeSubrutineException with the message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias immediately throws an exception. No shutdown, no reboot, no startup
    # no external process is running.

    # ExecuteLegacyManualAlias immediately throws an exception. No shutdown, reboot, or launch of an external process is performed.
    UO.ShutdownWindows(1)
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias immediately throws an exception. No shutdown, reboot, or launch of an external process is performed.

### Complete helper function

```vb
# Complete helper function
#
# Always rejects an attempt to shutdown Windows from the script.
#
# There is no normal result: NativeSubrutineException with the message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # All three examples deliberately show forbidden calls and fail when run. Their
    # cannot be used as a condition for successful shutdown.

    # All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Parameter and execution notes:**

- All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
