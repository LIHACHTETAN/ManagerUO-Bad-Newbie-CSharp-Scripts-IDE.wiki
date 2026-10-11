[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Parses a numeric mask of tile flags into an array of enumeration names TileFlag.

## Parameters

- `Group` - int: only 1 or 2 enable conversion; any other value results in an empty array.
- `Value` — A mask that Arg converts to a signed 32-bit int, then bridge leads to ulong. For high 64-bit flags, this form does not preserve the full mask.

## Return value

Array of strings named non-zero TileFlag whose bits are fully present in the mask. The mask 0 produces an empty array.

## Behavior

- Group 1 and 2 use the same Enum.GetValues<TileFlag> rather than different directories. This is a local mask transformation; tiledata is not requested.
- API-registration uses object?, but Arg(1) dispatcher passes int. Negative int sign-extends when casting to ulong. GetTileFlags also returns only the low 32 bits as a signed int: this compatible pair does not provide the full 64-bit tiledata contract.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Null mask - direct script

**Parameters and execution flow:**

- No non-zero flag is present in the mask 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Low Bit Mask - Script Function

**Parameters and execution flow:**

- The array contains the real names TileFlag of the selected mask.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Invalid Group - Script Class

**Parameters and execution flow:**

- Group 0 is not accepted by this command and returns an empty array.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
