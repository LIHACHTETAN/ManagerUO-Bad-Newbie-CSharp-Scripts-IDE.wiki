# UO.UseProxy

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether this session is configured to connect through a proxy.

## Exact syntax

```text
UO.UseProxy() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

## Behavior

- No arguments. Reads the configuration owned by this session, including while offline. It does not enable, disable or contact a proxy, reconnect, or reveal credentials. Standalone Full without a managed proxy returns the direct-connection values. Edit the profile and restart its session to apply connection changes; both the login and game transport use that profile configuration.

### Internal functions: from call to result

No arguments. Reads the configuration owned by this session, including while offline. It does not enable, disable or contact a proxy, reconnect, or reveal credentials. Standalone Full without a managed proxy returns the direct-connection values. Edit the profile and restart its session to apply connection changes; both the login and game transport use that profile configuration.

#### 1. ExecuteLegacyManualAlias

Checks whether this session is configured to connect through a proxy.

Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. UsesProxy

No arguments. Reads the configuration owned by this session, including while offline. It does not enable, disable or contact a proxy, reconnect, or reveal credentials. Standalone Full without a managed proxy returns the direct-connection values. Edit the profile and restart its session to apply connection changes; both the login and game transport use that profile configuration.

Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UsesProxy`.




## Examples

### UO.UseProxy — 1

```vb
# UO.UseProxy — 1
#
# Checks whether this session is configured to connect through a proxy.
#
# Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and
# result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

SUB Main()
    # Main returns the current setting. With proxy.example.invalid:1080 configured the address is
    # "proxy.example.invalid", the port is 1080 and UseProxy is 1. Direct connection gives "", 0 and
    # 0 respectively. The sample domain is a placeholder, not a working proxy.

    RETURN UO.UseProxy()
END SUB
```

**Parameter and execution notes:**

- Main returns the current setting. With proxy.example.invalid:1080 configured the address is "proxy.example.invalid", the port is 1080 and UseProxy is 1. Direct connection gives "", 0 and 0 respectively. The sample domain is a placeholder, not a working proxy.

### UO.UseProxy — 2

```vb
# UO.UseProxy — 2
#
# Checks whether this session is configured to connect through a proxy.
#
# Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and
# result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

SUB Main()
    # RouteLabel creates a readable label from the same session: host:port for a proxy or "direct"
    # for a direct connection. It does not reveal an account or password.

    RETURN RouteLabel()
END SUB

SUB RouteLabel()
    IF UO.UseProxy() THEN
        RETURN UO.ProxyIP() + ":" + CStr(UO.ProxyPort())
    END IF
    RETURN "direct"
END SUB
```

**Parameter and execution notes:**

- RouteLabel creates a readable label from the same session: host:port for a proxy or "direct" for a direct connection. It does not reveal an account or password.

### UO.UseProxy — 3

```vb
# UO.UseProxy — 3
#
# Checks whether this session is configured to connect through a proxy.
#
# Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and
# result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

SUB Main()
    # RequireRoute receives address="proxy.example.invalid", port=1080. It checks all three settings
    # before UO.Connect. A mismatch returns 0 without connecting. A match requests connection and
    # returns 1; that is a request, not proof of a successful login. Replace both placeholders and
    # check UO.Connected separately.

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**Parameter and execution notes:**

- RequireRoute receives address="proxy.example.invalid", port=1080. It checks all three settings before UO.Connect. A mismatch returns 0 without connecting. A match requests connection and returns 1; that is a request, not proof of a successful login. Replace both placeholders and check UO.Connected separately.

[Русский](API-UO-UseProxy) · [English](API-UO-UseProxy-en) · [Українська](API-UO-UseProxy-uk) · [Français](API-UO-UseProxy-fr) · [Deutsch](API-UO-UseProxy-de) · [Italiano](API-UO-UseProxy-it) · [Español](API-UO-UseProxy-es) · [繁體中文](API-UO-UseProxy-zh-tw) · [日本語](API-UO-UseProxy-ja) · [한국어](API-UO-UseProxy-ko)
