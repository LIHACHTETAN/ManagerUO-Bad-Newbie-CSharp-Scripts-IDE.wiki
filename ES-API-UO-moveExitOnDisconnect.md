[Українська](API-UO-moveExitOnDisconnect) · [Русский](RU-API-UO-moveExitOnDisconnect) · [English](EN-API-UO-moveExitOnDisconnect) · [Deutsch](DE-API-UO-moveExitOnDisconnect) · [Français](FR-API-UO-moveExitOnDisconnect) · [Italiano](IT-API-UO-moveExitOnDisconnect) · [Español](ES-API-UO-moveExitOnDisconnect) · [繁體中文](ZH-TW-API-UO-moveExitOnDisconnect) · [日本語](JA-API-UO-moveExitOnDisconnect) · [한국어](KO-API-UO-moveExitOnDisconnect)

# UO.moveExitOnDisconnect

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? arg0);
```

Detener/rechazar el movimiento cuando se desconecta la conexión.

## Parámetros

- `value` — Nuevo valor opcional. 0 se apaga, un valor distinto de cero se convierte en 1. Deshabilitar la verificación le impide moverse en el servidor sin una conexión.

## Valor devuelto

int es el valor almacenado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado de ejecución y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Configuración de lectura: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

### 2. Establecer valor explícito: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- valor=1. 0 se apaga, un valor distinto de cero se convierte en 1. Deshabilitar la verificación le impide moverse en el servidor sin una conexión.
- aplicado muestra el valor guardado, no el logro exitoso del objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Aplicar a una sección del script: clase de script

**Parámetros y flujo de ejecución:**

- anterior almacena la configuración inicial; NewMoveXY está limitado a 3000 ms.
- El último comando restaura la configuración después del regreso del movimiento normal.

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
