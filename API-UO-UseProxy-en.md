# UO.UseProxy

ClassicUO • Runtime API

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

#### 2. Invoke

UsesProxy → Invoke. No arguments. Reads the configuration owned by this session, including while offline. It does not enable, disable or contact a proxy, reconnect, or reveal credentials. Standalone Full without a managed proxy returns the direct-connection values. Edit the profile and restart its session to apply connection changes; both the login and game transport use that profile configuration.

Integer 1 (True) for a configured proxy, otherwise 0 (False). IF result, result = True and result = 1 work. A true result does not prove that the proxy is reachable or authenticated.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Invoke`.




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

---

[ru](API-UO-UseProxy) · [en](API-UO-UseProxy-en) · [uk](API-UO-UseProxy-uk) · [de](API-UO-UseProxy-de) · [fr](API-UO-UseProxy-fr) · [it](API-UO-UseProxy-it) · [es](API-UO-UseProxy-es) · [zh-tw](API-UO-UseProxy-zh-tw) · [ja](API-UO-UseProxy-ja) · [ko](API-UO-UseProxy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
