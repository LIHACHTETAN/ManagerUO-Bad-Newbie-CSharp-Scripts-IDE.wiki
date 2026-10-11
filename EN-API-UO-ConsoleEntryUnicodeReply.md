[Українська](API-UO-ConsoleEntryUnicodeReply) · [Русский](RU-API-UO-ConsoleEntryUnicodeReply) · [English](EN-API-UO-ConsoleEntryUnicodeReply) · [Deutsch](DE-API-UO-ConsoleEntryUnicodeReply) · [Français](FR-API-UO-ConsoleEntryUnicodeReply) · [Italiano](IT-API-UO-ConsoleEntryUnicodeReply) · [Español](ES-API-UO-ConsoleEntryUnicodeReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryUnicodeReply) · [日本語](JA-API-UO-ConsoleEntryUnicodeReply) · [한국어](KO-API-UO-ConsoleEntryUnicodeReply)

# UO.ConsoleEntryUnicodeReply

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.

## Parameters

- `Text` — The value to be converted to a string. An empty string is sent as an empty response.

## Return value

void - no return value.

## Behavior

- Both teams head to ReplyServerPrompt. The package type ASCII/Unicode is selected based on the saved server prompt state; The command name does not force a separate encoding. If there is no active prompt, the manager does not send a response.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Answer to prompt - direct script

**Parameters and execution flow:**

- Sending refers to the current server input request.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

### 2. Empty response - script function

**Parameters and execution flow:**

- Empty text is sent to the manager as an empty response.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

### 3. Response from variable - script class

**Parameters and execution flow:**

- The variable name does not affect the selected server prompt format.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```
