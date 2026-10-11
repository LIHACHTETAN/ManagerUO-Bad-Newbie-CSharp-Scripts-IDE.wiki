[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Creates or modifies only a local client item.

## Parameters

- `type` — Mandatory graphic 1..65535; not a named type resolved through ResolveType: this legacy branch uses Arg/int.
- `serial` — Optional item serial. 0 (default) allocates a free ID from the local range around 0x7FFEFFFF; an explicit item serial can match an already loaded item and change its local model.
- `count` - Optional quantity, default 1. The non-positive becomes 1; maximum 65535.
- `color` — Optional hue, default 0; limited to 0..65535.
- `x` - Optional world coordinates, defaults to self; negative ones use self, then limit themselves to 0..65535. Z is always the current Player.Z.
- `y` - Optional world coordinates, defaults to self; negative ones use self, then limit themselves to 0..65535. Z is always the current Player.Z.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- CreateFakeItem requires Player and a valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.
- The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Creates or modifies only a local client item.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- CreateFakeItem requires Player and a valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
