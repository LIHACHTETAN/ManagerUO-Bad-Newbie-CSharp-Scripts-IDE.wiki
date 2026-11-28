[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.Connected();
```

Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.

## Parámetros

No hay parámetros.

## Valor devuelto

int. 1 - hay un jugador, una carta cargada y un zócalo de juego activo al mismo tiempo; en caso contrario 0. Una ventana de cliente abierta, una lista de caracteres o una conexión TCP en la etapa de inicio de sesión no significa 1. Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- No hay parámetros: serial, type, el nombre del personaje y IP no se pueden transferir. UO.Online(), UO.Connected() y UO.IsOnline() comprueban lo mismo. Este es el estado del propietario de la sesión determinada, no de otro perfil de administrador.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.
- UO.Wait tarda milisegundos. La pausa automática cuando se pierde la conexión y la pausa manual retrasan la ejecución de los ejemplos: la verificación del tiempo de espera continuará solo después de que se elimine la pausa. Estos comandos no se reanudan y no habilitan la reconexión automática.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. No realices la habilidad del juego sin conexión: guión directo

**Parámetros y flujo de ejecución:**

- false es equivalente a 0. el retorno termina Principal en UseSkill. Ocultar es el único parámetro de UseSkill, el nombre de la habilidad. Con 1 el script sólo pide usar la habilidad; el resultado depende del estado del personaje y del servidor.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Solicitar conexión cuando no hay conexión: función de script

**Parámetros y flujo de ejecución:**

- La comparación con 0 verifica la conexión actual, no la configuración de reconexión automática. Connect sin argumentos utiliza la configuración guardada y no espera a que se complete el inicio de sesión. Repetir un comando durante un inicio de sesión que ya comenzó no debería crear una segunda sesión.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Espere a que el mundo esté listo con límite de tiempo - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitForWorld(timeoutMs) es una función definida por el usuario que se muestra completamente, no un comando integrado. 5000 — presupuesto en ms, UO.Wait(50) — intervalo de verificación. Un valor negativo da false; 0 solo permite un mundo ya hecho. Timer mide segundos, por lo que la diferencia se multiplica por 1000. La pausa automática debe desactivarse con antelación; de lo contrario, se cerrará la salida principal. La función no llama a Connect y no cancela la entrada iniciada cuando expira el tiempo.
- El comando solo lee el estado local. No envía ping, no se conecta, no pausa y no verifica la disponibilidad de Internet. Después de leer, la conexión puede cambiar; 1 no garantiza el éxito de la siguiente acción.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.Connected()` — `UO.Connected()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
