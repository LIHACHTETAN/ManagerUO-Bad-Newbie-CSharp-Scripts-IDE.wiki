# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads a line from user Windows registry EasyUO.

## Exact syntax

```text
UO.GetEasyUO(number:Any) -> String
```

## Parameters

- `number` — Integer/value converted by NumberConversions.ToInt. Forms the decimal name registry value.

## Returns

String - value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is checked. If there is no key/value or outside of Windows, an empty string is returned.

## Behavior

- Reading does not create a key or access the game world. The legacy registry interface is different from GetGlobal. System access error registry may spread; There is no separate catch in bridge.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetEasyUO

Reads a line from user Windows registry EasyUO. At this stage `GetEasyUO` are called. Reading does not create a key or access the game world. The legacy registry interface is different from the GetGlobal. System access error registry may spread; There is no separate catch in bridge.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetEasyUO`.

#### 2. GetEasyUO

The `GetEasyUO` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetEasyUO`.

Result of the external command: String - value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is checked. If there is no key/value or outside of Windows, an empty string is returned.


## Examples

### Read entry 1

```vb
# Read entry 1
#
# Reads a line from user Windows registry EasyUO.
#
# String - value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is
# checked. If there is no key/value or outside of Windows, an empty string is returned.

SUB Main()
    # The name 1 is read first, then *1.

    # The name 1 is read first, then *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Parameter and execution notes:**

- The name 1 is read first, then *1.

### Check empty result

```vb
# Check empty result
#
# Reads a line from user Windows registry EasyUO.
#
# String - value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is
# checked. If there is no key/value or outside of Windows, an empty string is returned.

SUB Main()
    # An empty string can be no value or stored empty text.

    # An empty string can be no value or stored empty text.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Parameter and execution notes:**

- An empty string can be no value or stored empty text.

### Saved number

```vb
# Saved number
#
# Reads a line from user Windows registry EasyUO.
#
# String - value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is
# checked. If there is no key/value or outside of Windows, an empty string is returned.

SUB Main()
    # The number identifies registry value, not serial of the object.

    # The number identifies registry value, not serial of the object.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Parameter and execution notes:**

- The number identifies registry value, not serial of the object.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
