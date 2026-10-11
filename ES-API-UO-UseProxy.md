[Українська](API-UO-UseProxy) · [Русский](RU-API-UO-UseProxy) · [English](EN-API-UO-UseProxy) · [Deutsch](DE-API-UO-UseProxy) · [Français](FR-API-UO-UseProxy) · [Italiano](IT-API-UO-UseProxy) · [Español](ES-API-UO-UseProxy) · [繁體中文](ZH-TW-API-UO-UseProxy) · [日本語](JA-API-UO-UseProxy) · [한국어](KO-API-UO-UseProxy)

# UO.UseProxy

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.UseProxy();
```

Comprueba si esta sesión está configurada para conectarse a través de un proxy.

## Parámetros

No hay parámetros.

## Valor devuelto

int 1 (true) si el proxy está configurado, en caso contrario 0 (false). En C# verifica si (resultado!= 0) o si (resultado == 1); El resultado es de tipo int, por lo que si (resultado) y la comparación con true no están permitidos. La unidad no confirma la disponibilidad del proxy ni la autorización exitosa.

## Comportamiento

- No hay parámetros. Lee la configuración del propietario de esta sesión, incluso sin conexión. No habilita ni deshabilita el proxy, no accede a él, no se vuelve a conectar ni revela la contraseña. Un Full normal sin un proxy administrado devuelve valores de conexión directa. Para aplicar cambios de conexión, cambie el perfil y reinicie su sesión. El perfil se utiliza tanto para iniciar sesión como para conectarse a juegos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.UseProxy - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Main devuelve la configuración actual. Para proxy.example.invalid:1080 la dirección es "proxy.example.invalid", puerto 1080, UseProxy == 1. Para conexión directa, respectivamente "", 0, 0. El dominio de ejemplo es un código auxiliar, no un proxy que funcione.

```csharp
return UO.UseProxy();
```

### 2. UO.UseProxy — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- RouteLabel construye la firma de la ruta configurada: dirección:puerto o “directa” para una conexión directa. El inicio de sesión y la contraseña no son legibles.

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

### 3. UO.UseProxy - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- RequireRoute recibe dirección="proxy.example.invalid", puerto=1080. Comprueba las tres configuraciones hasta UO.Connect. Una falta de coincidencia da 0 sin conexión. El partido pide conectarse y da 1; Esta es una solicitud, no una confirmación de entrada al juego. Reemplace ambos enchufes; UO.Connected comprobar por separado.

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
