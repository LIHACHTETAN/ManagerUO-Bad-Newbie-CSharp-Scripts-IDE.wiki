[Українська](API-UO-LastStatusY) · [Русский](RU-API-UO-LastStatusY) · [English](EN-API-UO-LastStatusY) · [Deutsch](DE-API-UO-LastStatusY) · [Français](FR-API-UO-LastStatusY) · [Italiano](IT-API-UO-LastStatusY) · [Español](ES-API-UO-LastStatusY) · [繁體中文](ZH-TW-API-UO-LastStatusY) · [日本語](JA-API-UO-LastStatusY) · [한국어](KO-API-UO-LastStatusY)

# UO.LastStatusY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.LastStatusY();
```

Devuelve la coordenada Y almacenada del último objeto de estado aceptado.

## Parámetros

No hay parámetros.

## Valor devuelto

int es la coordenada Y guardada, no un píxel de la ventana de estado ni un bool. Antes del primer estado o después de limpiar el mundo - 0; también es admisible la propia coordenada 0. Marque UO.LastStatus() para distinguir entre las entradas que faltan.

## Comportamiento

- Sin parámetros. La lectura no envía paquetes, no abre una ventana ni espera una respuesta. UO.GetStatus(id), RequestStats y UpdateObject solo solicitan datos: el envío no cambia LastStatus.
- El paquete aceptado 0x11 almacena X/Y serial y conocido por el cliente juntos en World para todos los scripts. Un objeto desconocido/destruido y un paquete base incompleto no reemplazan la entrada. Paquetes posteriores de otros objetos pueden reemplazarlo.
- X/Y es una instantánea de la Entidad en el momento de la recepción, no de la posición actual. Para mobile estas son células mundiales; para un artículo dentro de un contenedor, estas podrían ser las coordenadas del contenido. El paquete de estado en sí no transmite X/Y. Mover/quitar un objeto después de la recepción no cambia la imagen; World.Clear lo restablece. Para las coordenadas actuales de una característica existente, use GetX/GetY.
- Las llamadas individuales no forman una instantánea atómica; el servidor puede actualizar el registro entre ellos. La igualdad serial no prueba una nueva respuesta específicamente a su consulta. laststatus sin paréntesis es un valor incorporado activo si el script no lo ha anulado con una variable; UO.LastStatus() es una función registrada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer el último valor - guión directo

**Parámetros y flujo de ejecución:**

- El valor se lee una vez. Para serial, HEX conserva la notación hexadecimal conveniente; para la coordenada Convertir.ToString imprime el número. La llamada no selecciona un objeto.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Consultar estado y leer datos conocidos: función de script

**Parámetros y flujo de ejecución:**

- asunto — serial self. 500 es una pausa en milisegundos, elegida solo a modo de ejemplo. No garantiza respuesta: se muestra el registro actual, que podría quedar antiguo o pertenecer a otro objeto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ayudante completo ReadSavedStatus - Clase de script

**Parámetros y flujo de ejecución:**

- expectedId - serial, saved in Main. The helper is fully defined below; -1 significa que la entrada seleccionada ya no existe y no es el resultado del comando en sí. La verificación antes/después reduce el riesgo de mezclar objetos, pero no garantiza la atomicidad al actualizar el mismo serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
