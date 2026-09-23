# UO.ProxyIP

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el host proxy del perfil actual para comprobar la ruta antes de conectar.

## Sintaxis exacta

```text
UO.ProxyIP() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no es la dirección del servidor del juego.

## Comportamiento

- Sin argumentos. Lee la configuración de esta sesión incluso sin conexión. No activa, desactiva ni contacta el proxy, no reconecta ni revela credenciales. Full independiente sin proxy gestionado devuelve valores directos. Cambie el perfil y reinicie su sesión para aplicar cambios; inicio de sesión y conexión del juego usan el mismo perfil.

### Funciones internas: de la llamada al resultado

Sin argumentos. Lee la configuración de esta sesión incluso sin conexión. No activa, desactiva ni contacta el proxy, no reconecta ni revela credenciales. Full independiente sin proxy gestionado devuelve valores directos. Cambie el perfil y reinicie su sesión para aplicar cambios; inicio de sesión y conexión del juego usan el mismo perfil.

#### 1. ExecuteLegacyManualAlias

Lee el host proxy del perfil actual para comprobar la ruta antes de conectar.

String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no es la dirección del servidor del juego.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. ProxyAddress

Sin argumentos. Lee la configuración de esta sesión incluso sin conexión. No activa, desactiva ni contacta el proxy, no reconecta ni revela credenciales. Full independiente sin proxy gestionado devuelve valores directos. Cambie el perfil y reinicie su sesión para aplicar cambios; inicio de sesión y conexión del juego usan el mismo perfil.

String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no es la dirección del servidor del juego.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ProxyAddress`.




## Ejemplos

### UO.ProxyIP — 1

```vb
# UO.ProxyIP — 1
#
# Lee el host proxy del perfil actual para comprobar la ruta antes de conectar.
#
# String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no
# es la dirección del servidor del juego.

SUB Main()
    # Main devuelve el ajuste actual. Para proxy.example.invalid:1080: "proxy.example.invalid",
    # 1080, UseProxy = 1. En directo: "", 0, 0. El dominio es un marcador, no un proxy disponible.

    RETURN UO.ProxyIP()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Main devuelve el ajuste actual. Para proxy.example.invalid:1080: "proxy.example.invalid", 1080, UseProxy = 1. En directo: "", 0, 0. El dominio es un marcador, no un proxy disponible.

### UO.ProxyIP — 2

```vb
# UO.ProxyIP — 2
#
# Lee el host proxy del perfil actual para comprobar la ruta antes de conectar.
#
# String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no
# es la dirección del servidor del juego.

SUB Main()
    # La lista contiene dos nombres exactos permitidos. Solo si UseProxy es verdadero, el bucle
    # comprueba el nombre y devuelve 1 si coincide, o 0. Sustituya los nombres; no valida la
    # identidad del proxy remoto.

    DIM allowed[1]
    allowed[0] = "proxy.example.invalid"
    allowed[1] = "127.0.0.1"
    IF UO.UseProxy() THEN
        VAR index = 0
        WHILE index < GetArrayLength(allowed)
            IF UO.ProxyIP() = allowed[index] THEN
                RETURN 1
            END IF
            index = index + 1
        WEND
    END IF
    RETURN 0
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La lista contiene dos nombres exactos permitidos. Solo si UseProxy es verdadero, el bucle comprueba el nombre y devuelve 1 si coincide, o 0. Sustituya los nombres; no valida la identidad del proxy remoto.

### UO.ProxyIP — 3

```vb
# UO.ProxyIP — 3
#
# Lee el host proxy del perfil actual para comprobar la ruta antes de conectar.
#
# String: IP o nombre DNS configurado del proxy; vacío en conexión directa. No resuelve DNS y no
# es la dirección del servidor del juego.

SUB Main()
    # RequireRoute recibe address="proxy.example.invalid", port=1080 y comprueba los tres ajustes
    # antes de UO.Connect. Una diferencia devuelve 0 sin conectar. Una coincidencia solicita
    # conexión y devuelve 1, sin garantizar el acceso. Sustituya los marcadores y compruebe
    # UO.Connected por separado.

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

**Explicación de los parámetros y la ejecución:**

- RequireRoute recibe address="proxy.example.invalid", port=1080 y comprueba los tres ajustes antes de UO.Connect. Una diferencia devuelve 0 sin conectar. Una coincidencia solicita conexión y devuelve 1, sin garantizar el acceso. Sustituya los marcadores y compruebe UO.Connected por separado.

[Русский](API-UO-ProxyIP) · [English](API-UO-ProxyIP-en) · [Українська](API-UO-ProxyIP-uk) · [Français](API-UO-ProxyIP-fr) · [Deutsch](API-UO-ProxyIP-de) · [Italiano](API-UO-ProxyIP-it) · [Español](API-UO-ProxyIP-es) · [繁體中文](API-UO-ProxyIP-zh-tw) · [日本語](API-UO-ProxyIP-ja) · [한국어](API-UO-ProxyIP-ko)
