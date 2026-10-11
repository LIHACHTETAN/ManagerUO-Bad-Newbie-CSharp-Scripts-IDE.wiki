[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Restablece un elemento previamente recogido exitosamente por Drag/DragItem en el mismo tiempo de ejecución.

## Parámetros

- `MoveIntoID`: destino de serie, backpack o nombre del conjunto AddObject. El número 0 significa tierra. Utilice backpack en lugar de self: este argumento de bajo nivel resuelve self en el serial de un personaje.
- `X` — Para un contenedor, colóquelo dentro del chicle (-1/65535 automáticamente); para la tierra - mundo X.
- `Y` — Para un contenedor, colóquelo dentro del chicle (-1/65535 automáticamente); para la tierra - mundo Y.
- `Z` — Restablecer altura; en el contenedor normalmente 0, en el suelo el punto Z real.

## Valor devuelto

int 1: se ha enviado el reinicio y el cursor está marcado como Caído; 0: no hubo DragItem exitoso, el cursor cambió/no es accesible o la asignación no es válida. ¿Metadatos object? la compatibilidad no cambia este resultado. No es una cantidad o serial.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Los cuatro argumentos son necesarios. Esta opción no retoma el artículo; Drop y MoveItem realizan un traspaso completo a serial.
- Se comprueba que es el elemento memorizado por este tiempo de ejecución el que se encuentra retenido. Un artículo tomado por otra persona o tomado con la mano no debe caer accidentalmente.
- Después del envío, la memoria de captura se borra. La configuración GrabDelay agrega una pausa al flujo del script. Es posible que el servidor falle después del regreso.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Espacio automático en la mochila - guión directo

**Parámetros y flujo de ejecución:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La captura exitosa se verifica antes del lanzamiento.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Espacio dentro del cofre - función de script

**Parámetros y flujo de ejecución:**

- El cofre se especifica mediante AddObject. X=60/Y=70 - coordenadas en su gump.
- cantidad=10 se refiere a Drag, DropItem no tiene su propia cantidad.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Colóquelo en el suelo debajo del personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- MoveIntoID=0 selecciona claramente el terreno.
- X/Y/Z es el punto mundial, no las coordenadas del contenedor.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
