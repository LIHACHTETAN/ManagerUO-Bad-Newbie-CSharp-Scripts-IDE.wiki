[Українська](API-UO-GlobalChatLeaveChannel) · [Русский](RU-API-UO-GlobalChatLeaveChannel) · [English](EN-API-UO-GlobalChatLeaveChannel) · [Deutsch](DE-API-UO-GlobalChatLeaveChannel) · [Français](FR-API-UO-GlobalChatLeaveChannel) · [Italiano](IT-API-UO-GlobalChatLeaveChannel) · [Español](ES-API-UO-GlobalChatLeaveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatLeaveChannel) · [日本語](JA-API-UO-GlobalChatLeaveChannel) · [한국어](KO-API-UO-GlobalChatLeaveChannel)

# UO.GlobalChatLeaveChannel

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.GlobalChatLeaveChannel();
```

Requests to leave the global chat channel.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests to leave the global chat channel.

```csharp
UO.GlobalChatLeaveChannel();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```
