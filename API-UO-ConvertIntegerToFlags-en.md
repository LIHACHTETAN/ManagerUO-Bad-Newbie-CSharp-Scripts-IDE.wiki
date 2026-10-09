# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Parses the numeric mask tile flags into an array of enumeration names TileFlag.

## Exact syntax

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Parameters

- `Group` — Integer: Only 1 or 2 enable conversion; any other value results in an empty array.
- `Value` — A mask that Arg converts to signed 32-bit Integer, then bridge leads to ulong. For high 64-bit flags, this form does not preserve the full mask.

## Returns

Array of names of nonzero TileFlag values whose bits are fully present in the mask. Mask 0 gives an empty array.

## Behavior

- Group 1 and 2 use the same Enum.GetValues<TileFlag>, not different directories. This is a local mask transformation; tiledata data is not requested.
- The registration says Any, but Arg(1) passes a signed 32-bit int. A negative int is sign-extended when converted to ulong. GetTileFlags also exposes only the low 32 bits as a signed Integer; this legacy API pair does not expose the full 64-bit tiledata mask.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Parses the numeric mask tile flags into an array of enumeration names TileFlag. Group 1 and 2 use the same Enum.GetValues<TileFlag>, not different directories. This is a local mask transformation; tiledata data is not requested. The registration says Any, but Arg(1) passes a signed 32-bit int. A negative int is sign-extended when converted to ulong. GetTileFlags also exposes only the low 32 bits as a signed Integer; this legacy API pair does not expose the full 64-bit tiledata mask.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

The `ConvertTileFlags` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ConvertTileFlags`.

Result of the external command: Array lines with names of non-zero TileFlag, whose bits are fully present in the mask. The mask 0 gives an empty array.


## Examples

### Null mask

```vb
# Null mask
#
# Parses the numeric mask tile flags into an array of enumeration names TileFlag.
#
# Array of names of nonzero TileFlag values whose bits are fully present in the mask. Mask 0
# gives an empty array.

SUB Main()
    # No non-zero flag is present in the mask 0.

    # No non-zero flag is present in the mask 0.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Parameter and execution notes:**

- No non-zero flag is present in the mask 0.

### Low bit mask

```vb
# Low bit mask
#
# Parses the numeric mask tile flags into an array of enumeration names TileFlag.
#
# Array of names of nonzero TileFlag values whose bits are fully present in the mask. Mask 0
# gives an empty array.

SUB Main()
    # The array contains the real names TileFlag of the selected mask.

    # The array contains the real names TileFlag of the selected mask.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Parameter and execution notes:**

- The array contains the real names TileFlag of the selected mask.

### Wrong group

```vb
# Wrong group
#
# Parses the numeric mask tile flags into an array of enumeration names TileFlag.
#
# Array of names of nonzero TileFlag values whose bits are fully present in the mask. Mask 0
# gives an empty array.

SUB Main()
    # The group 0 is not accepted by this command and returns an empty array.

    # The group 0 is not accepted by this command and returns an empty array.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Parameter and execution notes:**

- The group 0 is not accepted by this command and returns an empty array.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
