# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the current automatic sale delay from the customer profile.

## Exact syntax

```text
UO.GetAutoSellDelay() -> Any
```

## Parameters

No parameters.

## Returns

Integer - current delay in milliseconds. The values ​​recorded by setter are limited to 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3 is returned. Reading does not return the item quantity or confirm the transaction.

## Behavior

- The setting is general for the current profile: changes in another script or UI are visible the next time it is read. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache.
- The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself.
- This is not a delay to MassMove, Drag/Drop or manual trading. The new value is applied when scheduling the next delay; the already assigned moment is not recalculated.
- Primary directories:  and 

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the current automatic sale delay from the customer profile. At this stage `GetAutoSellDelay` are called. The setting is general for the current profile: changes in another script or UI are visible the next time it is read. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache. The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself. This is not a delay to MassMove, Drag/Drop or manual trading. The new value is applied when scheduling the next delay; the already assigned moment is not recalculated. Primary directories:  and 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

The `GetAutoSellDelay` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetAutoSellDelay`.

Result of the external command: Integer - current delay in milliseconds. The values ​​recorded by setter are limited to 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3 is returned. Reading does not return the item quantity or confirm the transaction.


## Examples

### Display the current delay

```vb
# Display the current delay
#
# Reads the current automatic sale delay from the customer profile.
#
# Integer - current delay in milliseconds. The values ​​recorded by setter are limited to
# 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3
# is returned. Reading does not return the item quantity or confirm the transaction.

SUB Main()
    # There are no arguments. delay — time in milliseconds.
    # The value reflects the profile at the time of the call. The saved VAR will not be updated
    # later.

    # There are no arguments. delay — time in milliseconds.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**Parameter and execution notes:**

- There are no arguments. delay — time in milliseconds.
- The value reflects the profile at the time of the call. The saved VAR will not be updated later.

### Change setting and read limited value

```vb
# Change setting and read limited value
#
# Reads the current automatic sale delay from the customer profile.
#
# Integer - current delay in milliseconds. The values ​​recorded by setter are limited to
# 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3
# is returned. Reading does not return the item quantity or confirm the transaction.

SUB Main()
    # setter receives 70000 ms; the permissible maximum is 65535. The example changes the profile
    # setting.
    # actual must contain 65535 when the profile is loaded. Getter returns the actual constrained
    # value rather than the original argument 70000.

    # setter receives 70000 ms; the permissible maximum is 65535. The example changes the profile setting.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**Parameter and execution notes:**

- setter receives 70000 ms; the permissible maximum is 65535. The example changes the profile setting.
- actual must contain 65535 when the profile is loaded. Getter returns the actual constrained value rather than the original argument 70000.

### Distinguish between zero and non-zero latency

```vb
# Distinguish between zero and non-zero latency
#
# Reads the current automatic sale delay from the customer profile.
#
# Integer - current delay in milliseconds. The values ​​recorded by setter are limited to
# 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3
# is returned. Reading does not return the item quantity or confirm the transaction.

SUB Main()
    # Zero is checked explicitly. This example does not change the profile.
    # Zero latency does not mean the operation was completed. For the result of the transaction,
    # check the game objects.

    # Zero is checked explicitly. This example does not change the profile.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**Parameter and execution notes:**

- Zero is checked explicitly. This example does not change the profile.
- Zero latency does not mean the operation was completed. For the result of the transaction, check the game objects.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
