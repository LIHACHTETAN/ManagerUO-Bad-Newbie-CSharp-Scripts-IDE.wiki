[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# Proxy

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Compatible names API for proxies. The mere presence of a name in the registry does not prove support for the transport: the actual restrictions are indicated in each card.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| UseProxy | [UO.UseProxy](EN-UO-Topic-proxy#uouseproxy) |
| ProxyIP | [UO.ProxyIP](EN-UO-Topic-proxy#uoproxyip-1) |
| ProxyPort | [UO.ProxyPort](EN-UO-Topic-proxy#uoproxyport-1) |
| Authentication | [UO.UseProxy](EN-UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## All theme commands

### Proxy Configuration

[UO.UseProxy](EN-UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](EN-UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](EN-UO-Topic-proxy#uoproxyport-1)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.ProxyIP

[Parameters, result and all scenarios](EN-UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[Parameters, result and all scenarios](EN-UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## Complete command reference

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ProxyIP();
```

Reads the current profile's proxy address to verify the selected route before connecting.

<a name="uo-proxyip-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-proxyip-return-value"></a>
### Return value

string: The specified IP or DNS is the proxy name. An empty string for a direct join. DNS-name is not converted to IP here; This is not the game server address.

<a name="uo-proxyip-behavior"></a>
### Behavior

- There are no parameters. Reads the settings of the owner of this session, including without a connection. Does not enable or disable the proxy, does not access it, does not reconnect or reveal the password. A regular Full without a managed proxy returns direct connection values. To apply connection changes, change the profile and restart its session. The profile is used for both login and gaming connection.

<a name="uo-proxyip-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-proxyip-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip---1---direct-script"></a>
#### 1. UO.ProxyIP - 1 - direct script

**Parameters and execution flow:**

- Main returns the current setting. For proxy.example.invalid:1080 the address is "proxy.example.invalid", port 1080, UseProxy == 1. For direct connection, respectively, "", 0, 0. The example domain is a stub, not a working proxy.

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--script-function"></a>
#### 2. UO.ProxyIP — 2 — script function

**Parameters and execution flow:**

- The array contains two resolved addresses with an exact match. The loop compares the configured name only if UseProxy == 1 and returns 1 if there is a match, otherwise 0. Replace the names with your own. This is a configuration check, not the authenticity of the remote proxy.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyip-3-uoproxyip---3---scenario-class"></a>
#### 3. UO.ProxyIP - 3 - scenario class

**Parameters and execution flow:**

- RequireRoute receives address="proxy.example.invalid", port=1080. Checks all three settings up to UO.Connect. A mismatch gives 0 without connection. The match asks to connect and gives 1; This is a request, not a confirmation of entry into the game. Replace both plugs; UO.Connected check separately.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyip-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-553e956dc1c03feb).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ProxyPort();
```

Reads the proxy port of the current profile to check the address/port pair.

<a name="uo-proxyport-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-proxyport-return-value"></a>
### Return value

int: configured proxy port in 1..65535; 0 for direct connection. This is not a game server port.

<a name="uo-proxyport-behavior"></a>
### Behavior

- There are no parameters. Reads the settings of the owner of this session, including without a connection. Does not enable or disable the proxy, does not access it, does not reconnect or reveal the password. A regular Full without a managed proxy returns direct connection values. To apply connection changes, change the profile and restart its session. The profile is used for both login and gaming connection.

<a name="uo-proxyport-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-proxyport-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport---1---direct-script"></a>
#### 1. UO.ProxyPort - 1 - direct script

**Parameters and execution flow:**

- Main returns the current setting. For proxy.example.invalid:1080 the address is "proxy.example.invalid", port 1080, UseProxy == 1. For direct connection, respectively, "", 0, 0. The example domain is a stub, not a working proxy.

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--script-function"></a>
#### 2. UO.ProxyPort — 2 — script function

**Parameters and execution flow:**

- RouteLabel builds the signature of the configured route: address:port or “direct” for a direct connection. Login and password are not readable.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-proxyport-3-uoproxyport---3---scenario-class"></a>
#### 3. UO.ProxyPort - 3 - scenario class

**Parameters and execution flow:**

- RequireRoute receives address="proxy.example.invalid", port=1080. Checks all three settings up to UO.Connect. A mismatch gives 0 without connection. The match asks to connect and gives 1; This is a request, not a confirmation of entry into the game. Replace both plugs; UO.Connected check separately.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyport-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UseProxy();
```

Checks whether this session is configured to connect through a proxy.

<a name="uo-useproxy-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-useproxy-return-value"></a>
### Return value

int 1 (true) if proxy is configured, otherwise 0 (false). In C# check if (result != 0) or if (result == 1); result is of type int, so if (result) and comparison with true are not allowed. The unit does not confirm proxy availability or successful authorization.

<a name="uo-useproxy-behavior"></a>
### Behavior

- There are no parameters. Reads the settings of the owner of this session, including without a connection. Does not enable or disable the proxy, does not access it, does not reconnect or reveal the password. A regular Full without a managed proxy returns direct connection values. To apply connection changes, change the profile and restart its session. The profile is used for both login and gaming connection.

<a name="uo-useproxy-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useproxy-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy---1---direct-script"></a>
#### 1. UO.UseProxy - 1 - direct script

**Parameters and execution flow:**

- Main returns the current setting. For proxy.example.invalid:1080 the address is "proxy.example.invalid", port 1080, UseProxy == 1. For direct connection, respectively, "", 0, 0. The example domain is a stub, not a working proxy.

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--script-function"></a>
#### 2. UO.UseProxy — 2 — script function

**Parameters and execution flow:**

- RouteLabel builds the signature of the configured route: address:port or “direct” for a direct connection. Login and password are not readable.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-useproxy-3-uouseproxy---3---scenario-class"></a>
#### 3. UO.UseProxy - 3 - scenario class

**Parameters and execution flow:**

- RequireRoute receives address="proxy.example.invalid", port=1080. Checks all three settings up to UO.Connect. A mismatch gives 0 without connection. The match asks to connect and gives 1; This is a request, not a confirmation of entry into the game. Replace both plugs; UO.Connected check separately.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useproxy-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-d6e629239f63f115).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
