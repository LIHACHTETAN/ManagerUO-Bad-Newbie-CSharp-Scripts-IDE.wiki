[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AddRecall(object? arg0);
```

## Parameters

- `bookSerial` is an identifier value that the compatible script saves as a legacy list entry. Runtime serializes the passed value into a string.

## Return value

`void`. The call does not return a result and does not confirm the presence of the book.

## Behavior

- The value is added to the list `AddRecall` of the current runtime state. In ClassicUO, this compatibility-list itself does not send game commands and does not have a documented public getter to read.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Save the value as compatibility data, do not run Recall. - direct script

**Parameters and execution flow:**

- Save the value as compatibility data, do not run Recall.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Pass the identifier via a string variable. - script function

**Parameters and execution flow:**

- Pass the identifier via a string variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Each call adds a separate entry to AddRecall of the current runtime. - script class

**Parameters and execution flow:**

- Each call adds a separate entry to AddRecall of the current runtime.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
