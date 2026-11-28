[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Disconnect();
```

Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Si la reconexión automática está desactivada, BeginScriptControlledDisconnect guarda al trabajador que realiza la llamada para más tarde UO.Connect. La sesión del administrador recibe RequestDisconnect.
- El cliente independiente llama a Socket.Disconnect y PrepareForReconnect. Cuando la reconexión global está habilitada, programa explícitamente la transición de la escena guardada. En LoginScene borra la ventana emergente y regresa Principal.
- Devolver void no informa el resultado de la reconexión. El estado de la conexión se lee por separado; La configuración de reconexión automática puede iniciar un nuevo inicio de sesión.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

### 1. Desconectar sesión - script directo

**Parámetros y flujo de ejecución:**

- El comando cancela tanto el transporte activo como el instalado.

```csharp
UO.Disconnect();
```

### 2. Reconexión explícita: función de script

**Parámetros y flujo de ejecución:**

- Con AR desactivado, el trabajador que llama puede comunicarse con Connect él mismo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Deshabilitar solo la sesión conectada - clase de script

**Parámetros y flujo de ejecución:**

- La condición utiliza una bandera local para la sesión actual.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.Disconnect()` — `UO.Disconnect()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](ES-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
