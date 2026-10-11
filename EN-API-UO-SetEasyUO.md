[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Writes a string value to the Windows registry EasyUO.

## Parameters

- `number` — int value number, formatted double without *-prefix.
- `value` — Text through ToString; saved as transmitted.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- On Windows, opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.string). On other OSes it displays a message and does not record it.
- This is an external permanent entry in the registry of the current user, not scoped global runtime and not game serial. Registry access errors are not hidden by this function.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Writes a string value to the Windows registry EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- On Windows, opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is an external permanent entry in the registry of the current user, not scoped global runtime and not game serial. Registry access errors are not hidden by this function.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
