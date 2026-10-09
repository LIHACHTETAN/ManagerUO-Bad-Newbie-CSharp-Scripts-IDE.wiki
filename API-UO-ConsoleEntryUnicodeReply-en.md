# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.

## Exact syntax

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## Parameters

- `Text` — The value to be converted to a string. An empty string is sent as an empty response.

## Returns

Unit - There is no return value.

## Behavior

- Both teams are sent to ReplyServerPrompt. The package type ASCII/Unicode is selected based on the saved state server prompt; The command name does not force a separate encoding. If there is no active prompt, the manager does not send a response.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse. At this stage `ReplyServerPrompt` are called. Both teams head to ReplyServerPrompt. The package type ASCII/Unicode is selected based on the saved state server prompt; The command name does not force a separate encoding. If there is no active prompt, the manager does not send a response.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

The `ReplyServerPrompt` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

The `SendServerPromptResponse` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; function `SendServerPromptResponse`.

Result of the external command: Unit - no return value.


## Examples

### Reply to prompt

```vb
# Reply to prompt
#
# Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
#
# Unit - There is no return value.

SUB Main()
    # Sending refers to the current server input request.

    # Sending refers to the current server input request.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**Parameter and execution notes:**

- Sending refers to the current server input request.

### Empty answer

```vb
# Empty answer
#
# Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
#
# Unit - There is no return value.

SUB Main()
    # Empty text is sent to the manager as an empty response.

    # Empty text is sent to the manager as an empty response.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**Parameter and execution notes:**

- Empty text is sent to the manager as an empty response.

### Response from variable

```vb
# Response from variable
#
# Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
#
# Unit - There is no return value.

SUB Main()
    # The variable name does not affect the selected format server prompt.

    # The variable name does not affect the selected format server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**Parameter and execution notes:**

- The variable name does not affect the selected format server prompt.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
