[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# Proxy

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Nombres compatibles API para proxies. La mera presencia de un nombre en el registro no justifica el apoyo al transporte: las restricciones reales están indicadas en cada tarjeta.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| UseProxy | [UO.UseProxy](ES-UO-Topic-proxy#uouseproxy) |
| ProxyIP | [UO.ProxyIP](ES-UO-Topic-proxy#uoproxyip-1) |
| ProxyPort | [UO.ProxyPort](ES-UO-Topic-proxy#uoproxyport-1) |
| Authentication | [UO.UseProxy](ES-UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Configuración de proxy

[UO.UseProxy](ES-UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](ES-UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](ES-UO-Topic-proxy#uoproxyport-1)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.ProxyIP

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## Referencia completa de comandos

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ProxyIP();
```

Lee la dirección proxy del perfil actual para verificar la ruta seleccionada antes de conectarse.

<a name="uo-proxyip-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-proxyip-valor-devuelto"></a>
### Valor devuelto

string: El IP o DNS especificado es el nombre del proxy. Una cadena vacía para una unión directa. DNS-nombre no se convierte a IP aquí; Esta no es la dirección del servidor del juego.

<a name="uo-proxyip-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee la configuración del propietario de esta sesión, incluso sin conexión. No habilita ni deshabilita el proxy, no accede a él, no se vuelve a conectar ni revela la contraseña. Un Full normal sin un proxy administrado devuelve valores de conexión directa. Para aplicar cambios de conexión, cambie el perfil y reinicie su sesión. El perfil se utiliza tanto para iniciar sesión como para conectarse a juegos.

<a name="uo-proxyip-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-proxyip-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip---1---guión-directo"></a>
#### 1. UO.ProxyIP - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Main devuelve la configuración actual. Para proxy.example.invalid:1080 la dirección es "proxy.example.invalid", puerto 1080, UseProxy == 1. Para conexión directa, respectivamente "", 0, 0. El dominio de ejemplo es un código auxiliar, no un proxy que funcione.

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ProxyIP — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz contiene dos direcciones resueltas con una coincidencia exacta. El bucle compara el nombre configurado solo si UseProxy == 1 y devuelve 1 si hay una coincidencia; en caso contrario, 0. Reemplace los nombres con los suyos. Esta es una verificación de configuración, no la autenticidad del proxy remoto.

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

<a name="uo-proxyip-3-uoproxyip---3---clase-de-escenario"></a>
#### 3. UO.ProxyIP - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- RequireRoute recibe dirección="proxy.example.invalid", puerto=1080. Comprueba las tres configuraciones hasta UO.Connect. Una falta de coincidencia da 0 sin conexión. El partido pide conectarse y da 1; Esta es una solicitud, no una confirmación de entrada al juego. Reemplace ambos enchufes; UO.Connected comprobar por separado.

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
<a name="uo-proxyip-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-553e956dc1c03feb).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ProxyPort();
```

Lee el puerto proxy del perfil actual para comprobar el par dirección/puerto.

<a name="uo-proxyport-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-proxyport-valor-devuelto"></a>
### Valor devuelto

int: puerto proxy configurado en 1..65535; 0 para conexión directa. Este no es un puerto de servidor de juegos.

<a name="uo-proxyport-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee la configuración del propietario de esta sesión, incluso sin conexión. No habilita ni deshabilita el proxy, no accede a él, no se vuelve a conectar ni revela la contraseña. Un Full normal sin un proxy administrado devuelve valores de conexión directa. Para aplicar cambios de conexión, cambie el perfil y reinicie su sesión. El perfil se utiliza tanto para iniciar sesión como para conectarse a juegos.

<a name="uo-proxyport-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-proxyport-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport---1---guión-directo"></a>
#### 1. UO.ProxyPort - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Main devuelve la configuración actual. Para proxy.example.invalid:1080 la dirección es "proxy.example.invalid", puerto 1080, UseProxy == 1. Para conexión directa, respectivamente "", 0, 0. El dominio de ejemplo es un código auxiliar, no un proxy que funcione.

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.ProxyPort — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- RouteLabel construye la firma de la ruta configurada: dirección:puerto o “directa” para una conexión directa. El inicio de sesión y la contraseña no son legibles.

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

<a name="uo-proxyport-3-uoproxyport---3---clase-de-escenario"></a>
#### 3. UO.ProxyPort - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- RequireRoute recibe dirección="proxy.example.invalid", puerto=1080. Comprueba las tres configuraciones hasta UO.Connect. Una falta de coincidencia da 0 sin conexión. El partido pide conectarse y da 1; Esta es una solicitud, no una confirmación de entrada al juego. Reemplace ambos enchufes; UO.Connected comprobar por separado.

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
<a name="uo-proxyport-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.UseProxy();
```

Comprueba si esta sesión está configurada para conectarse a través de un proxy.

<a name="uo-useproxy-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-useproxy-valor-devuelto"></a>
### Valor devuelto

int 1 (true) si el proxy está configurado, en caso contrario 0 (false). En C# verifica si (resultado!= 0) o si (resultado == 1); El resultado es de tipo int, por lo que si (resultado) y la comparación con true no están permitidos. La unidad no confirma la disponibilidad del proxy ni la autorización exitosa.

<a name="uo-useproxy-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee la configuración del propietario de esta sesión, incluso sin conexión. No habilita ni deshabilita el proxy, no accede a él, no se vuelve a conectar ni revela la contraseña. Un Full normal sin un proxy administrado devuelve valores de conexión directa. Para aplicar cambios de conexión, cambie el perfil y reinicie su sesión. El perfil se utiliza tanto para iniciar sesión como para conectarse a juegos.

<a name="uo-useproxy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-useproxy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy---1---guión-directo"></a>
#### 1. UO.UseProxy - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Main devuelve la configuración actual. Para proxy.example.invalid:1080 la dirección es "proxy.example.invalid", puerto 1080, UseProxy == 1. Para conexión directa, respectivamente "", 0, 0. El dominio de ejemplo es un código auxiliar, no un proxy que funcione.

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.UseProxy — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- RouteLabel construye la firma de la ruta configurada: dirección:puerto o “directa” para una conexión directa. El inicio de sesión y la contraseña no son legibles.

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

<a name="uo-useproxy-3-uouseproxy---3---clase-de-escenario"></a>
#### 3. UO.UseProxy - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- RequireRoute recibe dirección="proxy.example.invalid", puerto=1080. Comprueba las tres configuraciones hasta UO.Connect. Una falta de coincidencia da 0 sin conexión. El partido pide conectarse y da 1; Esta es una solicitud, no una confirmación de entrada al juego. Reemplace ambos enchufes; UO.Connected comprobar por separado.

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
<a name="uo-useproxy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d6e629239f63f115).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
