[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Counts immediate array cells for limited iteration and safe index reading.

## Parameters

## Return value

int >= 0. An empty Array and a value of another kind give 0: the result alone cannot check the type. This is a quantity, not a bool and not the last index.

## Behavior

- Local check: does not send a request to the server, does not move items or modify the array. The examples contain training data, not live inventory.
- Checks the type of value and reads Array.Length without traversing or summing. declaring the variable values(2) creates three cells, indexes 0..2, including empty ones.
- Nested elements are not counted recursively. For a string there is Len, for List/Dictionary there is their Count. UO.GetArrayLength is a compatible name for the same local check.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Add quantities from a limited list - direct script

**Parameters and execution flow:**

- declaring the variable amounts(2) creates three entries. The loop iterates over the indices 0..2 and returns 150. The quantities are added by the cycle, not by ArrayLength.
- Local check: does not send a request to the server, does not move items or modify the array. The examples contain training data, not live inventory.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Separately count points and coordinate fields - script function

**Parameters and execution flow:**

- There are two Array points in route, each with three coordinate cells. The result is 2|3, not six. The character does not move.
- Local check: does not send a request to the server, does not move items or modify the array. The examples contain training data, not live inventory.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Check First Index - Script Class

**Parameters and execution flow:**

- The line gives 0; Main returns no route before accessing the index. The check is also suitable for an empty Array, but does not distinguish between these cases.
- Local check: does not send a request to the server, does not move items or modify the array. The examples contain training data, not live inventory.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
