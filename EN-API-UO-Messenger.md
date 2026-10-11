[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.Messenger(object? arg0);
```

Creates an object for text notifications and receiving Telegram, Discord or Viber messages. For example, the script could signal the end of resource collection or check for a stop request from a pre-specified user. Creating an object does not yet connect the bot and does not send anything.

## Parameters

- `provider` — string: "telegram", "discord" or "viber"; case is not important. Other values ​​cause an error.

## Return value

Object Messenger. This is not bool and not ID. ID messages, senders and chats in this object are always string: compare them to strings, do not convert via Convert.ToInt32/Convert.ToDouble.

## Behavior

- `Provider() → string`; `Connected() → 1/0` (true/false): provider and result of last authorization check. Connected does not guarantee Internet availability at this second.
- `Connect(token) → null`: checks the bot token; `ConnectFromFile(path) → null`: Reads UTF-8 token from file up to 1024 bytes. The relative path is calculated from the current script folder. Reconnection requires Disconnect. Errors can be caught by Try/Catch.
- `Disconnect() → null`: stops local reception, clears token and cursors; the object can be connected again. `Dispose() → null`: closes the object completely.
- `SendMessage(text, recipient) → string`: ID received message. Parameters - text and string chat ID Telegram, channel ID Discord or ID Viber subscriber. Length limits: 4096/2000/7000 respectively; also Viber JSON ≤30000 bytes. Blank text is prohibited. Discord does not create mentions of everyone/roles.
- `WatchChannel(channelId) → null`: Discord, remembers the current last message and reads only subsequent ones. `WatchChannel(channelId, afterMessageId) → null`: starts after the given string ID; "0" includes history. Up to 32 channels per object.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 timeout. Range 0..20 seconds; an empty array means there are no text messages available. Telegram uses long polling, Discord polls selected channels, Viber reads the webhook queue. The network request may take up to 30 seconds.
- Each MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. A Telegram post from a channel may not have SenderId. Attachments, non-text events, and Discord messages from bots will not be returned.
- `RetryAfter() → int`: how many seconds to wait after limiting the service. Before this period expires, new HTTP-requests are not executed. Sending after a failure is not repeated automatically: the server may have already received the message.
- `StartReceiver(localPort, publicHttpsUrl) → int`: Viber only; port 1..65535, returns the busy local port. The public HTTPS-address must end with /viber/ and forward POST to 127.0.0.1:port/viber/ with the original body and signature header in advance. The method registers a webhook with Viber.
- You need a bot token, not a personal account password. Telegram with an existing webhook is rejected without removing it. Discord requires channel read/send permissions and MESSAGE_CONTENT for accessible text; Viber sends to subscribed users.
- Receive saves the cursor only after parsing the entire stack. Telegram/Discord returns up to 100 entries per request; call Receive again for subsequent packets. Discord without the second argument WatchChannel skips the old story.
- Viber checks the HMAC-SHA256 of the source body. Queue - 100 messages, repeated ID are stored for the last 2048 deliveries; overflow gives HTTP 503 for retry by service. You need a HTTPS proxy with Content-Length; chunked requests on local input are rejected.
- The token is not recorded in the Connect profile, error text, or argument history. Use ConnectFromFile to avoid storing it in script variables visible to the debugger. Do not publish token files.
- Create an object inside a procedure. No more than 32 at the same time; Using/Dispose frees it earlier. When a script completes, fails, or stops, all its messenger objects are closed. Closing the Viber receiver does not delete the webhook from the service.
- This is a text interface: it does not execute the received text as code and does not connect game accounts. The conditions for trusting the sender are set by the script itself.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Telegram: notification after completion of work - direct script

**Parameters and execution flow:**

- Place telegram-token.txt next to the script, replace 12345678 with your chat ID. The example sends one notification and returns the string ID; receiving a server response does not confirm human reading.
- You need your own bot settings. Examples are tested with local test answers; they were not sent to real users.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord: Stop Request from Selected User - Script Function

**Parameters and execution flow:**

- Enter your channel and ID allowed sender. true means that this check received the text stop from him; the example itself does not stop the movement. This result can be used in your own duty cycle condition.
- You need your own bot settings. Examples are tested with local test answers; they were not sent to real users.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3. Load receiver settings from JSON file - script class

**Parameters and execution flow:**

- System.Text.Json reads local port/publicUrl. The token is stored in a separate local file; actual dispatches are not performed by this example. Trusted SenderId is checked, not arbitrary incoming text.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
