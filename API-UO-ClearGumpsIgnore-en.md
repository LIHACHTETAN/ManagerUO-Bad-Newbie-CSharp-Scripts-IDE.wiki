# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears both sets of ignored gump ID and gump serial runtime.

## Exact syntax

```text
UO.ClearGumpsIgnore() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Doesn't close the windows. After clearing, GetGumpInfo can again return a snapshot of the previously ignored gump.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Clears both sets of ignored gump ID and gump serial runtime. The status of `IgnoredGumpIds`, `IgnoredGumpSerials` is read or changed. Doesn't close the windows. After clearing, GetGumpInfo can again return a snapshot of the previously ignored gump.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Clears both sets of ignored gump ID and gump serial runtime.
#
# Unit - There is no return value.

SUB Main()
    # Clears both sets of ignored gump ID and gump serial runtime.

    # Clears both sets of ignored gump ID and gump serial runtime.
    UO.ClearGumpsIgnore()
END SUB
```

**Parameter and execution notes:**

- Clears both sets of ignored gump ID and gump serial runtime.

### Clear after setup

```vb
# Clear after setup
#
# Clears both sets of ignored gump ID and gump serial runtime.
#
# Unit - There is no return value.

SUB Main()
    # Remove the added ignore rule.

    # Remove the added ignore rule.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Parameter and execution notes:**

- Remove the added ignore rule.

### Re-cleaning

```vb
# Re-cleaning
#
# Clears both sets of ignored gump ID and gump serial runtime.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
