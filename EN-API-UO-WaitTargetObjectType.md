[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

Prepares two sequential targets: a given object and a found object on the ground.

## Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `type` — Graphic/type of the second item, int/hex/named type.
- `color` - Optional hue of the second item; -1 by default any.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Allows first serial via GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.
- If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Prepares two sequential targets: a given object and a found object on the ground.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Allows first serial via GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
