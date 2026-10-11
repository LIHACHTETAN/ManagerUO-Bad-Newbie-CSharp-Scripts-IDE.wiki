[Українська](API-UO-LastTargetY) · [Русский](RU-API-UO-LastTargetY) · [English](EN-API-UO-LastTargetY) · [Deutsch](DE-API-UO-LastTargetY) · [Français](FR-API-UO-LastTargetY) · [Italiano](IT-API-UO-LastTargetY) · [Español](ES-API-UO-LastTargetY) · [繁體中文](ZH-TW-API-UO-LastTargetY) · [日本語](JA-API-UO-LastTargetY) · [한국어](KO-API-UO-LastTargetY)

# UO.LastTargetY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.LastTargetY();
```

Lee la coordenada Y guardada cuando se seleccionó el último objetivo.

## Parámetros

No hay parámetros.

## Valor devuelto

int es la coordenada guardada de Y, no un píxel de la pantalla. Antes/después de Borrar o para un objeto desconocido - 0; la coordenada real 0 también es aceptable. No es bool. Para tierra/estático también funciona con LastTarget()=0.

## Comportamiento

- Sin parámetros. No enciende la mira, no selecciona un nuevo objetivo, no ataca ni envía paquetes. LastTarget es diferente de LastAttack y LastStatus. La elección normal self no reemplaza el último objetivo; un ClientMarkChar explícito puede cambiarlo.
- En SetEntity se conserva la Entidad.X/Y conocida; para un artículo en un contenedor, estas podrían ser las coordenadas del contenido. SetLand/SetStatic guarda el mundo X/Y del punto seleccionado. El movimiento/eliminación posterior del objeto no cambia las coordenadas guardadas. Para la posición actual utilice GetX/GetY(serial).
- Clear y World.Clear grabación clara, incluso cuando se guardan los guiones. La incógnita serial en un escenario explícito no hereda las anteriores X/Y: se convierten en 0. Esto no garantiza que el destino exista en el servidor.
- Leer serial y X/Y mediante comandos separados no es atómico. Para el objeto de destino, LastTile almacena la red X/Y=65535; esta no es una posición de objeto guardada. Para tierra/estática LastTile(1)/(2) lea seleccionado X/Y. lasttarget sin paréntesis es un valor activo incorporado a menos que lo anule una variable.
- Llamadas World.Clear ClearWorldState: restablece la devolución de llamada activa, el objetivo guardado y el paquete de reproducción. Un reinicio normal guarda el historial. El TargetLast interno envía el paquete almacenado solo al destino del servidor activo; sin historial o para una devolución de llamada local, no envía nada y guarda el objetivo. Una devolución de llamada de un cliente activo recibe null una vez como cancelación: ClientTargetResponsePresent se convierte en 1 si la respuesta está vacía. Una selección completa no se notifica nuevamente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer valor almacenado - script directo

**Parámetros y flujo de ejecución:**

- el valor es el único resultado del comando; HEX muestra ID, Convertir.ToString es la coordenada. La llamada no selecciona nada.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Comparar la posición guardada y la actual: función de script

**Parámetros y flujo de ejecución:**

- id - guardado serial. Exists comprueba la presencia de un objeto antes de GetX/GetY. Las coordenadas guardadas y las actuales pueden diferir. Con serial=0 el ejemplo imprime el punto seleccionado, pero 0 en sí no prueba que el punto fue seleccionado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ayudante completo ReadTargetValue - Clase de script

**Parámetros y flujo de ejecución:**

- mínimo/máximo especifica el rango aceptable del resultado del asistente, no los parámetros API. El asistente está completamente definido; -1 es su propia señal de estar fuera de rango. Para ID, el cheque almacena cualquier serial distinto de cero, incluido el bit más significativo, en lugar del rango.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
