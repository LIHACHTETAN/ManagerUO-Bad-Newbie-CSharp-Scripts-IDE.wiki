[Українська](API-UO-Backpack) · [Русский](RU-API-UO-Backpack) · [English](EN-API-UO-Backpack) · [Deutsch](DE-API-UO-Backpack) · [Français](FR-API-UO-Backpack) · [Italiano](IT-API-UO-Backpack) · [Español](ES-API-UO-Backpack) · [繁體中文](ZH-TW-API-UO-Backpack) · [日本語](JA-API-UO-Backpack) · [한국어](KO-API-UO-Backpack)

# UO.Backpack

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Backpack();
```

Returns the ID of the current character's equipped backpack.

## Parameters

There are no parameters.

## Return value

int - serial/ID, not graphic/type, layer, number of items or bool. 0—there is no current object. All 32 bits serial are saved; check != 0, not == true or > 0. The saved result is not updated itself. Searches for an undeleted item on layer Backpack of the current Player. No/destroyed Player, no backpack or bag removed - 0. Returns the container, not the contents; does not create a new bag.

## Behavior

- There are no parameters. Reads local data via Invoke on the game stream; canceling the script interrupts the wait for that thread. Does not send the package, does not open the container/target, and does not transfer the item.
- The built-in self/backpack without parentheses is read again unless overridden by a script variable. String names are processed by the receiving command. In the carry destination, "self" means the backpack, and UO.Self() returns the character's serial. For the ID container, use UO.Backpack() explicitly.
- World.Clear removes Player; subsequent readings yield 0. Entering the world or changing the equipped bag can change ID. Individual reads are not atomic. A nonzero ID does not prove connection, server resolution, or content loading.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read and output ID - direct script

**Parameters and execution flow:**

- id stores the result of one call; HEX formats serial for log. The example doesn't select or use anything.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Detect Change ID - Script Function

**Parameters and execution flow:**

- before/after are read at intervals of 250 ms. UO.Wait added for example only. Equality means identical final ID; intermediate changes may be missed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full function IsOwnSerial - script class

**Parameters and execution flow:**

- candidate - saved ID LastTarget. IsOwnSerial(candidate) takes one serial and returns bool: true for the current non-zero own ID, otherwise false. The function definition is given in full; target does not change.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
