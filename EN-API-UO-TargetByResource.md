[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Searches for an item by graphic, prepares a given target and uses the found item.

## Parameters

- `ObjID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `Resource` — Graphic/type of item to search, ResolveType allowed; this is not the resource field number from Pascal API.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).
- Nothing was found - nothing is installed or used. The command does not send a separate resource-target-packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is passed to bridge, but this scope0 branch itself uses RootContainer.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Searches for an item by graphic, prepares a given target and uses the found item.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Nothing was found - nothing is installed or used. The command does not send a separate resource-target-packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is passed to bridge, but this scope0 branch itself uses RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
