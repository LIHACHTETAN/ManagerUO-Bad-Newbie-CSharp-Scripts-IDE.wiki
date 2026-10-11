[Українська](API-UO-IsWaitTargetActive) · [Русский](RU-API-UO-IsWaitTargetActive) · [English](EN-API-UO-IsWaitTargetActive) · [Deutsch](DE-API-UO-IsWaitTargetActive) · [Français](FR-API-UO-IsWaitTargetActive) · [Italiano](IT-API-UO-IsWaitTargetActive) · [Español](ES-API-UO-IsWaitTargetActive) · [繁體中文](ZH-TW-API-UO-IsWaitTargetActive) · [日本語](JA-API-UO-IsWaitTargetActive) · [한국어](KO-API-UO-IsWaitTargetActive)

# UO.IsWaitTargetActive

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.IsWaitTargetActive();
```

Checks whether prepared responses remain in the target queue.

## Parameters

There are no parameters.

## Return value

int 1 - there is an uncanceled deferred target of an object, tile or cancellation of the next sight; 0 - queue is empty. It's not having an open cursor; for the cursor use TargetPresent/Targeting.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The entire client's queue is read. If several procedures are running simultaneously, the responses of each of them are taken into account.
- Zero only means there is no response pending. It does not confirm the successful use of a skill or spell on the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check preparation - direct script

**Parameters and execution flow:**

- After WaitTargetSelf and before the server target 1 is expected.
- CancelWaitTarget clears the queue; the next test gives 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

### 2. Boundedly wait for response to be spent - script function

**Parameters and execution flow:**

- The check has no parameters. UO.Wait=50 ms, maximum 20 expectations.
- If the answer remains, it is cancelled. Add a check for the result of the server action separately.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Show difference between queue and sight - script class

**Parameters and execution flow:**

- The first line shows the deferred responses, the second - the state of the sight.
- A queue without a cursor and a cursor without a queue are possible; these values ​​are not interchangeable.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```
