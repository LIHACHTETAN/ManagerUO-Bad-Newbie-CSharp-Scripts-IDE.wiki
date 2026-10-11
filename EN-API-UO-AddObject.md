[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Stores a named serial object for later use by scripts. The two-argument form specifies the object immediately; one-argument triggers the selection of an object by the cursor.

## Parameters

- `name` is a non-empty name by which the object will be available at runtime.
- `objectRawId` — serial or already saved object name. The one-argument overload does not accept this parameter, but instead requests the selection of an object.

## Return value

`void`. Check the saved binding by reading the object by name; the call does not return serial.

## Behavior

- Given two arguments, runtime resolves `objectRawId` and stores serial under `name`. With one argument, the client requests the selection of an object: the item or mobile is selected, but not the map cell. Before selecting, the previous binding with the same name is deleted; canceling/losing the cursor does not restore it.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Save the serial of a known item under a convenient name. - direct script

**Parameters and execution flow:**

- Save the serial of a known item under a convenient name.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Request the selection of an item or mobile with the cursor and name it target. - script function

**Parameters and execution flow:**

- Request the selection of an item or mobile with the cursor and name it target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Saving the name again replaces the binding with a new serial. - script class

**Parameters and execution flow:**

- Saving the name again replaces the binding with a new serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
