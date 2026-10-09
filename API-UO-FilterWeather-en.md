# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables or disables the client weather filter.

## Exact syntax

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```

## Parameters

- `enabled` — Optional value: without an argument, the filter is enabled; 0 turns off, non-zero Integer turns on.

## Returns

Unit - There is no return value.

## Behavior

- Writes the normalized flag to runtime state and passes it to the manager. The filter affects the client's processing; server events and other log settings remain separate.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Enables or disables the client weather filter. At this stage `SetWeatherFilter` are called. The status of `WeatherFilter` is read or changed. Writes the normalized flag to runtime state and passes it to the manager. The filter affects the client's processing; server events and other log settings remain separate.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

The `SetWeatherFilter` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `SetWeatherFilter` are called.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetWeatherFilter`.

Result of the external command: Unit - no return value.


## Examples

### Enable without argument

```vb
# Enable without argument
#
# Enables or disables the client weather filter.
#
# Unit - There is no return value.

SUB Main()
    # A zero number of arguments means include, not read.

    # A zero number of arguments means include, not read.
    UO.FilterWeather()
END SUB
```

**Parameter and execution notes:**

- A zero number of arguments means include, not read.

### Turn off

```vb
# Turn off
#
# Enables or disables the client weather filter.
#
# Unit - There is no return value.

SUB Main()
    # Explicit 0 turns off the client filter.

    # Explicit 0 turns off the client filter.
    UO.FilterWeather(0)
END SUB
```

**Parameter and execution notes:**

- Explicit 0 turns off the client filter.

### Turn on and then turn off

```vb
# Turn on and then turn off
#
# Enables or disables the client weather filter.
#
# Unit - There is no return value.

SUB Main()
    # The filter turns on and clearly returns to the off state.

    # The filter turns on and clearly returns to the off state.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Parameter and execution notes:**

- The filter turns on and clearly returns to the off state.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
