[Українська](API-UO-ApiSignatureExists) · [Русский](RU-API-UO-ApiSignatureExists) · [English](EN-API-UO-ApiSignatureExists) · [Deutsch](DE-API-UO-ApiSignatureExists) · [Français](FR-API-UO-ApiSignatureExists) · [Italiano](IT-API-UO-ApiSignatureExists) · [Español](ES-API-UO-ApiSignatureExists) · [繁體中文](ZH-TW-API-UO-ApiSignatureExists) · [日本語](JA-API-UO-ApiSignatureExists) · [한국어](KO-API-UO-ApiSignatureExists)

# UO.ApiSignatureExists

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Tests the registration of a name with the given number of arguments.

## Parameters

- `name` — Required string: exact registered name, not a calling expression. Case and edge spaces are not important; UO. is not added automatically. An empty or unknown name gives 0. User procedures are not taken into account.
- `argumentCount` — Required int: the total number of positional arguments, including optional ones explicitly passed. A negative or unsupported quantity gives 0. The types of the arguments themselves are not checked.

## Return value

int 1 if registration exists, otherwise 0. Comparisons with true/false or 1/0 are acceptable. The result does not confirm the existence of the game object, the success of the action, or the resolution of the server.

## Behavior

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.ApiSignatureExists - 1 - direct script

**Parameters and execution flow:**

- The first example tests the game name with an explicit UO. and returns 1. The exact name being tested and the number of arguments when it is required are visible in the call.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

### 2. UO.ApiSignatureExists — 2 — script function

**Parameters and execution flow:**

- The second example tests C# or a stored argument selector. Int(value) exists, Int() does not; backpack is a selector. The script returns 1 or "1:0" according to the calls shown.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("Int", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("Int", 0));
    return null;
}
```

### 3. UO.ApiSignatureExists - 3 - scenario class

**Parameters and execution flow:**

- The third example contains a complete helper function. It compares the removed short form or unsupported arity with the available form. The parameters name, first, second and count pass names/counts unchanged. The result is 0 for call checks and 0:1 for value checks.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```
