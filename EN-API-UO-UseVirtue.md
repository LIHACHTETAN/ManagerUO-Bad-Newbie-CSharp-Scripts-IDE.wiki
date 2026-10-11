[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Requests the application of virtue.

## Parameters

- `VirtueName` — The name honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality is case insensitive, with outer spaces removed, or double text ID 1..8.

## Return value

Numeric flag int: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 - unknown name/invalid ID. This is not confirmation of the server effect.

## Behavior

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.
- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the application of virtue.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
