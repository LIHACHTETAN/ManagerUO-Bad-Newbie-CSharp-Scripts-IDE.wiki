# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or changes the constant run setting of the current profile ClassicUO.

## Exact syntax

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## Parameters

- `enabled` — `0` disables constant running; any non-zero value turns it on.

## Returns

The form with no arguments returns `1` if the setting is enabled, otherwise `0`. The form with an argument returns `Unit`.

## Behavior

- The value is read from the current profile. The installation changes `AlwaysRun` and saves the current profile. Without an active profile, getter returns `0`, and setter reports an error to the client log and does not change the setting.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. AlwaysRun

Reads or changes the constant run setting of the current ClassicUO profile. At this stage `AlwaysRun` are called. The value is read from the current profile. The installation changes `AlwaysRun` and saves the current profile. Without an active profile, getter returns `0`, and setter reports an error to the client log and does not change the setting.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AlwaysRun`.

#### 2. AlwaysRun

The `AlwaysRun` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `AlwaysRun` are called.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AlwaysRun`.

#### 3. AlwaysRun

The `AlwaysRun` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AlwaysRun`.

#### 4. AlwaysRun

The `AlwaysRun` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AlwaysRun`.

External command summary: The form without arguments returns `1` if the setting is enabled, otherwise `0`. The form with an argument returns `Unit`.


## Examples

### Read the setting; 1 means that constant running is enabled.

```vb
# Read the setting; 1 means that constant running is enabled.
#
# Reads or changes the constant run setting of the current profile ClassicUO.
#
# The form with no arguments returns `1` if the setting is enabled, otherwise `0`. The form with
# an argument returns `Unit`.

SUB Main()
    # Read the setting; 1 means that constant running is enabled.

    # Read the setting; 1 means that constant running is enabled.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**Parameter and execution notes:**

- Read the setting; 1 means that constant running is enabled.

### Enable constant running and save the current profile settings.

```vb
# Enable constant running and save the current profile settings.
#
# Reads or changes the constant run setting of the current profile ClassicUO.
#
# The form with no arguments returns `1` if the setting is enabled, otherwise `0`. The form with
# an argument returns `Unit`.

SUB Main()
    # Enable constant running and save the current profile settings.

    # Enable constant running and save the current profile settings.
    UO.AlwaysRun(1)
END SUB
```

**Parameter and execution notes:**

- Enable constant running and save the current profile settings.

### Disable constant running only if it is currently enabled.

```vb
# Disable constant running only if it is currently enabled.
#
# Reads or changes the constant run setting of the current profile ClassicUO.
#
# The form with no arguments returns `1` if the setting is enabled, otherwise `0`. The form with
# an argument returns `Unit`.

SUB Main()
    # Disable constant running only if it is currently enabled.

    # Disable constant running only if it is currently enabled.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**Parameter and execution notes:**

- Disable constant running only if it is currently enabled.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
