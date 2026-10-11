[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.

## Parameters

- `Color` is UO hue, not RGB. Number or hex string; the bridge uses the low 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue. For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an obvious color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.

## Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

## Behavior

- For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an explicit color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.
- [UO.Print](EN-API-UO-Print) · [UO.CharPrint](EN-API-UO-CharPrint) · [UO.Say](EN-API-UO-Say) · [UO.ConColor](EN-API-UO-ConColor)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Contact a banker - direct script

**Parameters and execution flow:**

- Connected is checked before sending. bank is one line of speech, not the name API. To open a bank you usually need a suitable NPC nearby; if the server uses a different phrase, replace it.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Command to a pet selected by name - script function

**Parameters and execution flow:**

- petName is the name of your pet, here Shadow. It makes up one line Shadow follow me. This is an order for your pet to follow you, rather than UO.Follow, which moves your character.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ask bank only when overloaded - script class

**Parameters and execution flow:**

- RequestBankIfHeavy checks connection and reliable positive maximum weight. Only when overloaded, it sends bank and returns 1 as a sign of a sent request. 0—request not sent. This result belongs to the assistant, not the speech command.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
