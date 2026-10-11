[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## Parameters

- `container` — Serial of the container, its saved name, "backpack" or "my". 0 unassigns. Without arguments, lastobject is used - the last applied object, not reset. If the name does not resolve to a positive serial, the assignment is removed. The installation itself does not check the server availability and suitability of the object for migration.

## Return value

void: No return value. You cannot use var result = UO.SetCatchBag(...), if UO.SetCatchBag(...), or expect the number 1 as confirmation. The actual movement is performed by a separate command, for example Grab.

## Behavior

- UO.SetCatchBag() and UO.SetReceivingContainer() have different form values ​​without arguments: the first takes lastobject, the second resets the container.
- Explicit reset: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() or UO.SetCatchBag(0). After the reset, Grab uses its backpack without a separate assignment.
- Having serial installed does not mean that the server will allow the item to be placed there. Distance, existence and availability are checked during the actual transfer.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Explicitly assign your backpack - direct script

**Parameters and execution flow:**

- The single container parameter receives the string "backpack". Runtime allows it in serial of your backpack.
- The call is written on a separate line without var result because it returns Unit. The Print message describes the setting and does not confirm the transfer of the item.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. Select last used container - script function

**Parameters and execution flow:**

- This overload has no parameters: internally the name lastobject is used.
- Empty parentheses do not mean reset. Pre-select the appropriate container by simply double-clicking. Bag availability for actual carry depends on the current state of the game.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. Set a specific serial and then return the default destination - the script class

**Parameters and execution flow:**

- In the first call, container=bag contains the hex string serial. 0x40001234 is an example, you need to replace it with your own value.
- In the second call, container=0 unassigns it. The following Grab without an explicit container use a backpack.
- The reset is located after the intended carry block. Set and reset do not return a result and do not move items on their own.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
