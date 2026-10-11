[Українська](API-UO-MoveOff) · [Русский](RU-API-UO-MoveOff) · [English](EN-API-UO-MoveOff) · [Deutsch](DE-API-UO-MoveOff) · [Français](FR-API-UO-MoveOff) · [Italiano](IT-API-UO-MoveOff) · [Español](ES-API-UO-MoveOff) · [繁體中文](ZH-TW-API-UO-MoveOff) · [日本語](JA-API-UO-MoveOff) · [한국어](KO-API-UO-MoveOff)

# UO.MoveOff

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MoveOff();
```

Desactiva los pasos clave compatibles con PMove.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

## Comportamiento

- Cambia el indicador MoveEnabled en el estado de tiempo de ejecución. Este no es un bloqueo de caracteres universal: NewMoveXY, MoveXYZ, Step y el mouse no están controlados por esta bandera.
- MoveOff no detiene un Pathfinder que ya se está ejecutando; requiere MoverStop.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Cambiar resolución de paso clave: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- La bandera PMove se cambia, sin valor de retorno.

```csharp
UO.MoveOff();
```

### 2. Permitir explícitamente el siguiente PMove - función de script

**Parámetros y flujo de ejecución:**

- MoveOn habilita pasos clave antes de PMove; MoveOff se apaga después de su finalización normal.
- Estos son comandos secuenciales; una bandera desactivada no significa una parada de emergencia para todos los procedimientos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3. Desactive los pasos y elimine la ruta automática por separado: clase de script

**Parámetros y flujo de ejecución:**

- Los dos equipos controlan diferentes mecanismos de movimiento.
- Move() lee la ruta automática; no lo considere una prueba de MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```
