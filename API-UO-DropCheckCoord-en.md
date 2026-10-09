# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or changes the coordinate range check when dropping items on the ground.

## Exact syntax

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## Parameters

- `value` — Optional value: 0 disables, non-zero Integer enables. Without an argument, the state is only read.

## Returns

Integer 0/1 - current state after possible recording; both forms return a number.

## Behavior

- MoveItemChecked, when assigned to a ground and the flag is turned on, rejects the Chebyshev-distance X/Y more than 2 cells from the character. The check does not change the coordinates and does not check the server permission to transfer. Container assignments are not limited to this flag.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads or changes the coordinate range check when dropping items on the ground. The status of `DropCheckCoord` is read or changed. MoveItemChecked, when assigned to a ground and the flag is turned on, rejects the Chebyshev-distance X/Y more than 2 cells from the character. The check does not change the coordinates and does not check the server permission to transfer. Container assignments are not limited to this flag.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: Integer 0/1 - current state after possible recording; both forms return a number.


## Examples

### Read flag

```vb
# Read flag
#
# Reads or changes the coordinate range check when dropping items on the ground.
#
# Integer 0/1 - current state after possible recording; both forms return a number.

SUB Main()
    # Read returns the current normalized setting.

    # Read returns the current normalized setting.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**Parameter and execution notes:**

- Read returns the current normalized setting.

### Enable range protection

```vb
# Enable range protection
#
# Reads or changes the coordinate range check when dropping items on the ground.
#
# Integer 0/1 - current state after possible recording; both forms return a number.

SUB Main()
    # Ground transfers through MoveItemChecked are now limited to two squares.

    # Ground transfers through MoveItemChecked are now limited to two squares.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**Parameter and execution notes:**

- Ground transfers through MoveItemChecked are now limited to two squares.

### Restore setting

```vb
# Restore setting
#
# Reads or changes the coordinate range check when dropping items on the ground.
#
# Integer 0/1 - current state after possible recording; both forms return a number.

SUB Main()
    # The original value is saved and restored explicitly.

    # The original value is saved and restored explicitly.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**Parameter and execution notes:**

- The original value is saved and restored explicitly.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
