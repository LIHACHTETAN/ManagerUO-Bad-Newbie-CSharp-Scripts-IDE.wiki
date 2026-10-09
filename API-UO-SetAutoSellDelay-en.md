# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets an automatic sale delay and saves the current profile.

## Exact syntax

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## Parameters

- `Value` — Required number of milliseconds. A negative value is limited to 0, a value greater than 65535 is limited to the number 65535. 0 disables the additional delay, but does not disable automatic trading itself.

## Returns

Unit - no return value. Call on a separate line, then use GetAutoSellDelay() to read the effective setting. If there is no profile, setter does not save anything; getter in this state gives standard 3 ms.

## Behavior

- The setting is general for the current profile: changes in another script or UI are visible the next time it is read. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache.
- The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself.
- This is not a delay to MassMove, Drag/Drop or manual trading. The new value is applied when scheduling the next delay; the already assigned moment is not recalculated.
- Primary directories:  and 
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sets an automatic sale delay and saves the current profile.

Registered forms:
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

The setting is general for the current profile: changes in another script or UI are visible the next time it is read. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache.

Tested fragment C#:
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself.

Tested fragment C#:
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetAutoSellDelay`.

Unit - no return value. Call on a separate line, then use GetAutoSellDelay() to read the effective setting. If there is no profile, setter does not save anything; getter in this state gives standard 3 ms.


## Examples

### Set interval 350 ms

```vb
# Set interval 350 ms
#
# Sets an automatic sale delay and saves the current profile.
#
# Unit - no return value. Call on a separate line, then use
# GetAutoSellDelay() to read the current setting. If there is no setter profile, nothing
# saves; getter in this state gives standard 3 ms.

SUB Main()
    # Value=350 - milliseconds between allowed automatic operations.
    # The setting is saved in the current profile and is visible to other scripts.

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**Parameter and execution notes:**

- Value=350 - milliseconds between allowed automatic operations.
- The setting is saved in the current profile and is visible to other scripts.

### Remove additional delay

```vb
# Remove additional delay
#
# Sets an automatic sale delay and saves the current profile.
#
# Unit - no return value. Call on a separate line, then use
# GetAutoSellDelay() to read the current setting. If there is no setter profile, nothing
# saves; getter in this state gives standard 3 ms.

SUB Main()
    # Value=0 has an independent meaning; is not replaced by the previous non-zero value.
    # Only the delay changes. Rules, lists and general automatic trading switch are set
    # separately.

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**Parameter and execution notes:**

- Value=0 has an independent meaning; is not replaced by the previous non-zero value.
- Only the delay changes. Rules, lists and a general automatic trading switch are set separately.

### Apply calculated value

```vb
# Apply calculated value
#
# Sets an automatic sale delay and saves the current profile.
#
# Unit - no return value. Call on a separate line, then use
# GetAutoSellDelay() to read the current setting. If there is no setter profile, nothing
# saves; getter in this state gives standard 3 ms.

SUB Main()
    # requested=70000 exceeds the maximum. applied reads the profile after the restrictions of setter.
    # When the profile is loaded, the result will be 65535. To revert to the standard delay, explicitly call
    # setter with 3.

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- requested=70000 exceeds the maximum. applied reads the profile after the restrictions of setter.
- When the profile is loaded, the result will be 65535. To revert to the standard delay, explicitly call setter with 3.

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
