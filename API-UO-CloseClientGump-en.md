# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes local server gump whose ServerSerial matches the passed ID.

## Exact syntax

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Parameters

- `ID` — Integer/numeric ID gump compared to ServerSerial. This is not a list index, nor is it local serial.

## Returns

Unit - There is no return value.

## Behavior

- Iterates through ServerGumpsUnsafe, takes a snapshot of all matches, and calls Dispose. Does not send the 0 button or form result to the server. If there are no matches, nothing changes.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes local server gump whose ServerSerial matches the passed ID. At this stage `CloseClientGump` are called. Iterates through ServerGumpsUnsafe, takes a snapshot of all matches, and calls Dispose. Does not send the 0 button or form result to the server. If there are no matches, nothing changes.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

The `CloseClientGump` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseClientGump`.

Result of the external command: Unit - no return value.


## Examples

### Close the first gump by ID

```vb
# Close the first gump by ID
#
# Removes local server gump whose ServerSerial matches the passed ID.
#
# Unit - There is no return value.

SUB Main()
    # GetGumpID provides server ID; CloseClientGump deletes matching local windows.

    # GetGumpID provides server ID; CloseClientGump deletes matching local windows.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Parameter and execution notes:**

- GetGumpID provides server ID; CloseClientGump deletes matching local windows.

### ID from variable

```vb
# ID from variable
#
# Removes local server gump whose ServerSerial matches the passed ID.
#
# Unit - There is no return value.

SUB Main()
    # Specify ID of the desired server gump; no matches are acceptable.

    # Specify ID of the desired server gump; no matches are acceptable.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Parameter and execution notes:**

- Specify ID of the desired server gump; no matches are acceptable.

### Re-closing

```vb
# Re-closing
#
# Removes local server gump whose ServerSerial matches the passed ID.
#
# Unit - There is no return value.

SUB Main()
    # After the first Dispose, the second closing usually no longer finds the window.

    # After the first Dispose, the second closing usually no longer finds the window.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Parameter and execution notes:**

- After the first Dispose, the second closing usually no longer finds the window.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
