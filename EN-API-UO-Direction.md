[Українська](API-UO-Direction) · [Русский](RU-API-UO-Direction) · [English](EN-API-UO-Direction) · [Deutsch](DE-API-UO-Direction) · [Français](FR-API-UO-Direction) · [Italiano](IT-API-UO-Direction) · [Español](ES-API-UO-Direction) · [繁體中文](ZH-TW-API-UO-Direction) · [日本語](JA-API-UO-Direction) · [한국어](KO-API-UO-Direction)

# UO.Direction

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Direction();
```

Reads the character direction from the client model.

## Parameters

There are no parameters.

## Return value

int — mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For unknown mobile, 0 is returned, which also means north.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The character's direction is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Watch change in one second - script class

**Parameters and execution flow:**

- Both calls without an argument read their current value. UO.Wait(1000) gives a pause in milliseconds between shots.
- Change compared: character direction. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
