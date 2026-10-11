[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Specifies a server from the list of shards and a character for subsequent login. Useful when the script needs to be reconnected by a certain character of the same account.

## Parameters

- `ShardName` — Optional display name of the server from the login list, not IP or port. An empty or missing value is taken by the current ShardName. Whitespace around the edges is removed.
- `CharName` - Optional name of an existing account character. An empty or missing value takes the name self if known. This is a name, not a slot number and not serial; a non-empty name takes precedence over a profile slot.
- `UseAtEveryConnect` - Optional flag: false/0 by default - one-time selection; true/1 or other non-zero integer—save the selection for future logins in this session.

## Return value

void - no value. This is setting up the next input, not confirming the character's connection or existence.

## Behavior

- In the manager, nonces are saved across failed network attempts and are only consumed after entering the world. The next connection returns to the profile settings. A persistent choice lasts until a new setting or the session owner ends; The manager profile file is not overwritten. The new setting during login applies to the next login and is not lost when the current one is completed.
- In a separate graphical client, the server is saved as LastServerName, the character is saved as LastCharacterManager. After a successful login, the character also becomes the last used one: disposability does not mean an automatic return to the previous character. Permanent override lives in the current process.
- The command itself does not enable auto-reconnect and does not break the connection. To do this, SetARStatus, Connect and Disconnect are used separately. Names must be present in the server lists; the comparison is not case sensitive. If automatic character entry is disabled in the manager, manual selection remains. The name self may not be known offline: specify names explicitly. The command does not change the account, password, IP, port and Encryption; empty values ​​with no current name available do not clear the previously set selection.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. SetARExtParams - 1 - direct script

**Parameters and execution flow:**

- The first example only works online. The two empty lines take the current names; true saves them for repeated logins, SetARStatus(true) enables the auto-reconnection policy. There is no immediate reconnection.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — script function

**Parameters and execution flow:**

- The second example selects Example Character only if this name is in the real GetCharsListForShard. The array is indexed with 0; ToLowerInvariant compares names in a case-insensitive manner. false means one successful input, after configuration, auto-reconnect is enabled and Disconnect is called. Replace the name with yours. If there is no name, the connection is preserved. Autopause may delay return until connection is restored.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - scenario class

**Parameters and execution flow:**

- The third example is launched from a running offline script. Example Shard and Example Character are explicitly specified; replace them with real names. true preserves the selection, false in SetARStatus disables automatic retries, Connect requests one input. You need your saved account details. Connect doesn't wait for the world to be ready; An automatically paused script will not reach these lines without resuming.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
