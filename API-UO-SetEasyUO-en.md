# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Writes a string value to Windows registry EasyUO.

## Exact syntax

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Parameters

- `number` — Integer value number, formatted decimal without *-prefix.
- `value` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- On Windows opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.
- This is an external permanent entry to the current user's registry, not scoped global runtime and not game serial. Access errors to registry are not hidden by this function.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetEasyUO

Writes a string value to Windows registry EasyUO.

On Windows opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetEasyUO`.

#### 2. SetEasyUO

On Windows opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetEasyUO`.

This is an external permanent entry to the current user's registry, not scoped global runtime and not game serial. Access errors to registry are not hidden by this function.


## Examples

### Direct call

```vb
# Direct call
#
# Writes a string value to Windows registry EasyUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Writes a string value to Windows registry EasyUO.

    # Writes a string value to Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Parameter and execution notes:**

- Writes a string value to Windows registry EasyUO.

### Explicit option

```vb
# Explicit option
#
# Writes a string value to Windows registry EasyUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # On Windows opens/creates HKCU\Software\EasyUO with write permission,
    # SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not
    # writes down.

    # On Windows opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.
    UO.SetEasyUO(9001, "")
End Sub
```

**Parameter and execution notes:**

- On Windows opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.

### Complete helper function

```vb
# Complete helper function
#
# Writes a string value to Windows registry EasyUO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is an external permanent entry in registry of the current user, not scoped global runtime and not
    # gaming serial. Access errors to registry are not hidden by this function.

    # This is an external permanent entry to the current user's registry, not scoped global runtime and not game serial. Access errors to registry are not hidden by this function.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Parameter and execution notes:**

- This is an external permanent entry to the current user's registry, not scoped global runtime and not game serial. Access errors to registry are not hidden by this function.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
