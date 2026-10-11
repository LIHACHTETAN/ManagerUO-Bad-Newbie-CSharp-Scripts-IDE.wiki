[Українська](API-UO-UseProxy) · [Русский](RU-API-UO-UseProxy) · [English](EN-API-UO-UseProxy) · [Deutsch](DE-API-UO-UseProxy) · [Français](FR-API-UO-UseProxy) · [Italiano](IT-API-UO-UseProxy) · [Español](ES-API-UO-UseProxy) · [繁體中文](ZH-TW-API-UO-UseProxy) · [日本語](JA-API-UO-UseProxy) · [한국어](KO-API-UO-UseProxy)

# UO.UseProxy

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.UseProxy();
```

Checks whether this session is configured to connect through a proxy.

## Parameters

There are no parameters.

## Return value

int 1 (true) if proxy is configured, otherwise 0 (false). In C# check if (result != 0) or if (result == 1); result is of type int, so if (result) and comparison with true are not allowed. The unit does not confirm proxy availability or successful authorization.

## Behavior

- There are no parameters. Reads the settings of the owner of this session, including without a connection. Does not enable or disable the proxy, does not access it, does not reconnect or reveal the password. A regular Full without a managed proxy returns direct connection values. To apply connection changes, change the profile and restart its session. The profile is used for both login and gaming connection.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.UseProxy - 1 - direct script

**Parameters and execution flow:**

- Main returns the current setting. For proxy.example.invalid:1080 the address is "proxy.example.invalid", port 1080, UseProxy == 1. For direct connection, respectively, "", 0, 0. The example domain is a stub, not a working proxy.

```csharp
return UO.UseProxy();
```

### 2. UO.UseProxy — 2 — script function

**Parameters and execution flow:**

- RouteLabel builds the signature of the configured route: address:port or “direct” for a direct connection. Login and password are not readable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.UseProxy - 3 - scenario class

**Parameters and execution flow:**

- RequireRoute receives address="proxy.example.invalid", port=1080. Checks all three settings up to UO.Connect. A mismatch gives 0 without connection. The match asks to connect and gives 1; This is a request, not a confirmation of entry into the game. Replace both plugs; UO.Connected check separately.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
