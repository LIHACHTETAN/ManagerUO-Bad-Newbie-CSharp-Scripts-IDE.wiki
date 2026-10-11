[Українська](API-UO-GetGumpSerial) · [Русский](RU-API-UO-GetGumpSerial) · [English](EN-API-UO-GetGumpSerial) · [Deutsch](DE-API-UO-GetGumpSerial) · [Français](FR-API-UO-GetGumpSerial) · [Italiano](IT-API-UO-GetGumpSerial) · [Español](ES-API-UO-GetGumpSerial) · [繁體中文](ZH-TW-API-UO-GetGumpSerial) · [日本語](JA-API-UO-GetGumpSerial) · [한국어](KO-API-UO-GetGumpSerial)

# UO.GetGumpSerial

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetGumpSerial(object? arg0);
```

Reads the serial of the window instance/owner by the server gump index.

## Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

## Return value

int — 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, int is negative: use Hex(value) to display. This is not an item type or an index.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- For a matched serial/GumpID pair, use a single GetGumpInfo: the info[0] and info[1] fields.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Show ID in hex - direct script

**Parameters and execution flow:**

- 0 is the first index of the server list. Hex stores the bit representation of a negative int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Check List Boundary - Script Function

**Parameters and execution flow:**

- With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Show owners of all loaded server windows - script class

**Parameters and execution flow:**

- Serial is owned by the server window or its owner under the command contract. It cannot be used instead of the gump index.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```
