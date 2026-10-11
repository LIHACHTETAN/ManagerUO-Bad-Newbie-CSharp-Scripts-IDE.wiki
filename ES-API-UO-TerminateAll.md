[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.TerminateAll();
```

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin resultado. El comando solicita la cancelación de todas las ejecuciones actuales y devuelve el control al código de llamada si no se ha cancelado. Los hilos de trabajo se limpian después de que se activan sus comprobaciones de cancelación.

## Comportamiento

- La sintaxis exacta es UO.TerminateAll(), sin espacios dentro del nombre ni argumentos. UO.Terminate("all") se admite como notación alternativa compatible.
- Detiene la ejecución de procedimientos, procedimientos pausados ​​manualmente y con puntos de interrupción, esperas integradas y ejecuciones retrasadas registradas. Volver a llamar cuando no hay trabajo es seguro.
- Al eliminar las vistas locales y las rutas automáticas se tienen en cuenta sus propietarios. La ruta restante del script detenido se cancela en el hilo del juego; Se guarda la nueva ruta del usuario que la reemplazó. Los paquetes de mociones ya enviados no se cancelan.
- Cancelar no revierte las acciones ya enviadas al servidor. El código de complemento nativo de terceros sin soporte de cancelación no se puede destruir de forma segura junto con la transmisión. Se permiten nuevos inicios explícitos después de la ejecución del comando; cuando la casilla de verificación está habilitada, esperan a que se libere espacio en el sentido de que el intento se omite en lugar de ponerse en cola hasta que se complete la limpieza.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Evite que todos los scripts se revisen dentro de un script en funcionamiento: script directo

**Parámetros y flujo de ejecución:**

- TerminateAll no tiene parámetros. La condición UO.Dead() verifica la muerte del personaje antes de la siguiente iteración.
- Cuando se cumple la condición, se cancelan tanto la ejecución principal actual como las restantes C#. El mensaje Print se ubica antes de la parada, ya que después de ella se detiene el código de este procedimiento.
- WaitAsync(250) especifica la pausa 250 milisegundos entre comprobaciones en este ejemplo. El comando de parada no cambia la duración de las pausas normales del script.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Formulario compatible con todos - función de script

**Parámetros y flujo de ejecución:**

- Esta notación alternativa utiliza UO.Terminate con un parámetro subrutineName="todo". Este es el equivalente a UO.TerminateAll().
- La cadena all es un valor especial, no el nombre del procedimiento que debe declararse. EmergencyStop también se cancela.
- Para la clave del juego de emergencia, utilice el comando de una línea del primer ejemplo: el procedimiento separado EmergencyStop está sujeto a la prohibición de ejecuciones paralelas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3. Detener la operación general si un objeto requerido deja de estar disponible - clase de script

**Parámetros y flujo de ejecución:**

- GetSerial almacena serial el objeto requerido, aquí su propia mochila. Exists=0 significa que este objeto es actualmente desconocido para el cliente.
- TerminateAll se llama sin argumentos solo cuando se viola la condición seleccionada. Esta política detiene todos los procedimientos, no solo el trabajo en una mochila determinada.
- En primer lugar, se muestra el motivo de la parada. Una vez realizada una solicitud de cancelación, también se da por terminado el procedimiento actual; No se puede contar con la siguiente acción.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Detenga todo el trabajo después de perder la conexión: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Si no hay conexión, se detienen todos los inicios. El comando no devuelve el número de scripts cancelados y también cancela la ejecución actual.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
