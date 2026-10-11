[Українська](API-UO-Picking) · [Русский](RU-API-UO-Picking) · [English](EN-API-UO-Picking) · [Deutsch](DE-API-UO-Picking) · [Français](FR-API-UO-Picking) · [Italiano](IT-API-UO-Picking) · [Español](ES-API-UO-Picking) · [繁體中文](ZH-TW-API-UO-Picking) · [日本語](JA-API-UO-Picking) · [한국어](KO-API-UO-Picking)

# UO.Picking

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Picking();
```

Comprueba si el cursor del cliente está ocupado por un elemento recogido.

## Parámetros

No hay parámetros.

## Valor devuelto

int 1 - ItemHold.Conjunto habilitado; 0 - no instalado. Este es un estado del cliente, no ID o confirmación de entrega del servidor. Se tiene en cuenta un objeto recogido por un ratón u otro script.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- La lectura no recoge ni deja caer un objeto.
- Para su propia transferencia, verifique también el resultado Drag/DragItem; El cursor ocupado de otra persona no significa que el elemento deseado se haya tomado con éxito.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Se muestra 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

### 2. Comprobar las manos ocupadas antes del agarre: función de script

**Parámetros y flujo de ejecución:**

- Un argumento Drag significa toda la pila y el tiempo de espera =0.
- Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes al mismo tiempo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Espere a que el cursor esté libre con límite - clase de script

**Parámetros y flujo de ejecución:**

- La comprobación se repite hasta veinte veces con pausas de 50 ms.
- El comando no suelta el cursor ni cancela el movimiento de otra persona.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
