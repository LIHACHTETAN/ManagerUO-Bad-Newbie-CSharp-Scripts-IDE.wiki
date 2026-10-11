[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ConColor(object? arg0);
```

Sets UO hue for subsequent system messages of this script runtime.

## Parameters

- `color` is UO hue, not RGB. Number or hex string; the bridge uses the low 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue.

## Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

## Behavior

- Affects subsequent UO.ClientPrint, UO.AddToJournal and UO.AddToSystemJournal. Does not recolor previous lines, does not change the SpeechHue profile, and does not change the color of UO.Print without a color argument. The old color getter is not here: store the selected normal hue in its own variable.
- [UO.Print](EN-API-UO-Print) · [UO.CharPrint](EN-API-UO-CharPrint) · [UO.Say](EN-API-UO-Say) · [UO.ConColor](EN-API-UO-ConColor)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.ConColor - 1 - direct script

**Parameters and execution flow:**

- 0x0044 becomes the color of the next system line. ConColor itself does not print anything.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — script function

**Parameters and execution flow:**

- Normal Print retains its color 0x03B2, and AddToJournal uses the specified 0x0044. Both messages are local.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor - 3 - scenario class

**Parameters and execution flow:**

- usualHue=0x0440 is clearly the selected normal color, not the old value read. The try uses the temporary 0x0035; `finally` returns usualHue, then the next line is printed in normal color again.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
