[Українська](API-UO-ProxyIP) · [Русский](RU-API-UO-ProxyIP) · [English](EN-API-UO-ProxyIP) · [Deutsch](DE-API-UO-ProxyIP) · [Français](FR-API-UO-ProxyIP) · [Italiano](IT-API-UO-ProxyIP) · [Español](ES-API-UO-ProxyIP) · [繁體中文](ZH-TW-API-UO-ProxyIP) · [日本語](JA-API-UO-ProxyIP) · [한국어](KO-API-UO-ProxyIP)

# UO.ProxyIP

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ProxyIP();
```

Lee la dirección proxy del perfil actual para verificar la ruta seleccionada antes de conectarse.

## Parámetros

No hay parámetros.

## Valor devuelto

string: El IP o DNS especificado es el nombre del proxy. Una cadena vacía para una unión directa. DNS-nombre no se convierte a IP aquí; Esta no es la dirección del servidor del juego.

## Comportamiento

- No hay parámetros. Lee la configuración del propietario de esta sesión, incluso sin conexión. No habilita ni deshabilita el proxy, no accede a él, no se vuelve a conectar ni revela la contraseña. Un Full normal sin un proxy administrado devuelve valores de conexión directa. Para aplicar cambios de conexión, cambie el perfil y reinicie su sesión. El perfil se utiliza tanto para iniciar sesión como para conectarse a juegos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.ProxyIP - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Main devuelve la configuración actual. Para proxy.example.invalid:1080 la dirección es "proxy.example.invalid", puerto 1080, UseProxy == 1. Para conexión directa, respectivamente "", 0, 0. El dominio de ejemplo es un código auxiliar, no un proxy que funcione.

```csharp
return UO.ProxyIP();
```

### 2. UO.ProxyIP — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz contiene dos direcciones resueltas con una coincidencia exacta. El bucle compara el nombre configurado solo si UseProxy == 1 y devuelve 1 si hay una coincidencia; en caso contrario, 0. Reemplace los nombres con los suyos. Esta es una verificación de configuración, no la autenticidad del proxy remoto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. UO.ProxyIP - 3 - clase de escenario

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
