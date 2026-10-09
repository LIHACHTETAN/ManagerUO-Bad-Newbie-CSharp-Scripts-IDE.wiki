# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables or disables the client speech filter.

## Exact syntax

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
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

Enables or disables the client speech filter. At this stage `SetSpeechFilter` are called. The status of `SpeechFilter` is read or changed. Writes the normalized flag to runtime state and passes it to the manager. The filter affects the client's processing; server events and other log settings remain separate.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

The `SetSpeechFilter` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `SetSpeechFilter` are called.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetSpeechFilter`.

Result of the external command: Unit - no return value.


## Examples

### Enable without argument

```vb
# Enable without argument
#
# Enables or disables the client speech filter.
#
# Unit - There is no return value.

SUB Main()
    # A zero number of arguments means include, not read.

    # A zero number of arguments means include, not read.
    UO.FilterSpeech()
END SUB
```

**Parameter and execution notes:**

- A zero number of arguments means include, not read.

### Turn off

```vb
# Turn off
#
# Enables or disables the client speech filter.
#
# Unit - There is no return value.

SUB Main()
    # Explicit 0 turns off the client filter.

    # Explicit 0 turns off the client filter.
    UO.FilterSpeech(0)
END SUB
```

**Parameter and execution notes:**

- Explicit 0 turns off the client filter.

### Turn on and then turn off

```vb
# Turn on and then turn off
#
# Enables or disables the client speech filter.
#
# Unit - There is no return value.

SUB Main()
    # The filter turns on and clearly returns to the off state.

    # The filter turns on and clearly returns to the off state.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Parameter and execution notes:**

- The filter turns on and clearly returns to the off state.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
