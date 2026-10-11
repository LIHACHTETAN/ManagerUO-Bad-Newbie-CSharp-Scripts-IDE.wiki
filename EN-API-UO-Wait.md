[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Wait(object? arg0);
```

Pauses the current script for the specified number of milliseconds. Useful between repeated status checks to prevent the script from running in a continuous loop.

## Parameters

- `WaitTimeMS` — Integer time in milliseconds: 1000 = one second. Use 0..2147483647. This is not the number of steps, not the seconds, and not the server confirmation timeout.

## Return value

void - no result. Call on a separate line. The end of the delay does not mean that the object has moved, the spell has completed, or the connection has been established: check the desired state separately.

## Behavior

- Zero creates no real delay and is not suitable as a pause in a fast loop. Negative time does not mean infinity: UO.Wait reduces it to 0; UO.Wait/sleep can reject it with active callbacks, and in the client bridge without them it will not wait. For a portable script, use only non-negative times.

## Example .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.Wait - 1 - direct script

**Parameters and execution flow:**

- 250 - quarter of a second. The next line is executed after waiting; The Delay complete message is the text of the example, not the returned result.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — script function

**Parameters and execution flow:**

- WaitForOnline is fully declared in this script. The argument 20 means a maximum of twenty pauses of 250 ms. The connection is checked before pauses and again after the last one. The helper returns the state Connected (1/0); The wait command itself does not return anything and does not connect to the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - scenario class

**Parameters and execution flow:**

- The loop makes exactly three weight readings. Between readings there are two pauses of 500 ms, after the last there is no pause. A message is printed the first time it is read and when the weight changes. The previous variable stores the value to compare, rather than adjusting the game weight.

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
