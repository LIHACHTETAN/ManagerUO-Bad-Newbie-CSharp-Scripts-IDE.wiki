# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or changes the active profile's transparency circle setting.

## Exact syntax

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Parameters

- `enabled` — Integer: 0 disables, any non-zero value enables. Without an argument, the setting is read only.

## Returns

Without argument Integer 1/0; the form with an argument returns Unit.

## Behavior

- Reading in the absence of a profile gives 0. An entry with no profile prints an error; if there is a profile, changes UseCircleOfTransparency and saves the profile. This is a visual customization of the client.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. CircleTrans

Reads or changes the active profile's transparency circle setting. At this stage `CircleTrans` are called. Reading in the absence of a profile gives 0. An entry with no profile prints an error; if there is a profile, changes UseCircleOfTransparency and saves the profile. This is a visual customization of the client.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CircleTrans`.

#### 2. CircleTrans

The `CircleTrans` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `CircleTrans` are called.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CircleTrans`.

#### 3. CircleTrans

The `CircleTrans` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CircleTrans`.

#### 4. CircleTrans

The `CircleTrans` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CircleTrans`.

Result of the external command: Without argument Integer 1/0; the form with an argument returns Unit.


## Examples

### Read setting

```vb
# Read setting
#
# Reads or changes the active profile's transparency circle setting.
#
# Without argument Integer 1/0; the form with an argument returns Unit.

SUB Main()
    # Reading does not change the profile.

    # Reading does not change the profile.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Parameter and execution notes:**

- Reading does not change the profile.

### Enable transparency

```vb
# Enable transparency
#
# Reads or changes the active profile's transparency circle setting.
#
# Without argument Integer 1/0; the form with an argument returns Unit.

SUB Main()
    # The recording keeps the transparency circle turned on.

    # The recording keeps the transparency circle turned on.
    UO.CircleTrans(1)
END SUB
```

**Parameter and execution notes:**

- The recording keeps the transparency circle turned on.

### Restore previous value

```vb
# Restore previous value
#
# Reads or changes the active profile's transparency circle setting.
#
# Without argument Integer 1/0; the form with an argument returns Unit.

SUB Main()
    # The saved flag is restored after a temporary change of setting.

    # The saved flag is restored after a temporary change of setting.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Parameter and execution notes:**

- The saved flag is restored after a temporary change of setting.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
