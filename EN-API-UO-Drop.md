[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Performs a complete transfer of the specified item, by default to the ground under the character.

## Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `ObjID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `count` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. In short form without count is 0.
- `Count` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. In short form without count is 0.
- `destination` - Only in the form with three arguments: Serial of the container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without it a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 explicitly selects land; -1—the same backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `X` - Only in five-argument form: world X destination on earth.
- `Y` — World Y for five-argument form.
- `Z` — World height for five-argument form.

## Return value

int 1 — the full transfer request was accepted by the client; 0 - failed. The five-argument compatible form has a metadata object?, but actually also returns an int 1/0. This is not a reset of the previously taken DragItem: use DropItem for it.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Forms with 1, 2, 3 and 5 arguments are registered. There is no form with four arguments.
- Drop(item) transfers the entire stack to the ground below it; Drop(item,count) specifies units; Drop(item,count,destination) allows the container.
- Drop(item,count,X,Y,Z) always means land. For a container with gump coordinates, use MoveItem.
- Lifting, DropCheckCoord and server check restrictions apply. The team does not wait for separate confirmation of delivery.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. The whole stack is under your feet - a direct script

**Parameters and execution flow:**

- object=loot via AddObject, count=0 by default.
- Destination - the character's current point on the ground.

```csharp
var ok = UO.Drop("loot");
```

### 2. Five units in a backpack - script function

**Parameters and execution flow:**

- count=5 units of one stack; destination=backpack.
- The third argument here is a container, not X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Explicit point on the ground - scenario class

**Parameters and execution flow:**

- Replace ObjID with your serial; Count=0 entire stack; X/Y/Z=1445/1690/0.
- For this shape, the third value is X. No pre-Drag is needed.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
