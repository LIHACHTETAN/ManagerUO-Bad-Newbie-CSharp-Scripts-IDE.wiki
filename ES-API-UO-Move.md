[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Move();
```

Lee si hay una ruta automática o pasos de personajes que aún no se han completado.

## Parámetros

No hay parámetros.

## Valor devuelto

int 1: Pathfinder está activo o los pasos permanecen en la cola de animación del personaje; 0: faltan ambos o el personaje no está cargado. Este no es el número de pasos, el resultado de alcanzar un objetivo anterior o una señal de mantener presionado el mouse.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- El comando solo lee el estado. Si el resultado es distinto de cero, se actualiza el temporizador compatible TicksAnim. Los pasos solicitados por el mouse/teclas también se cuentan mientras permanecen en la cola.
- Para detener la ruta automática, utilice MoverStop. MoveOff controla otros pasos del teclado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- 0 no prueba que se haya logrado el objetivo: la ruta podría haberse cancelado.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2. Esperar limitadamente hasta que se detenga: función de script

**Parámetros y flujo de ejecución:**

- 100 espera más de 50 ms y establece el límite aproximado de 5 segundos.
- La realización de esta verificación no inicia ni detiene el movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Detener ruta activa - Clase de script

**Parámetros y flujo de ejecución:**

- Move() comprueba la actividad, MoverStop() elimina la ruta.
- El servidor aún puede confirmar los paquetes ya enviados.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
