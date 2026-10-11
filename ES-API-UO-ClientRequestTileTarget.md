[Українська](API-UO-ClientRequestTileTarget) · [Русский](RU-API-UO-ClientRequestTileTarget) · [English](EN-API-UO-ClientRequestTileTarget) · [Deutsch](DE-API-UO-ClientRequestTileTarget) · [Français](FR-API-UO-ClientRequestTileTarget) · [Italiano](IT-API-UO-ClientRequestTileTarget) · [Español](ES-API-UO-ClientRequestTileTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestTileTarget) · [日本語](JA-API-UO-ClientRequestTileTarget) · [한국어](KO-API-UO-ClientRequestTileTarget)

# UO.ClientRequestTileTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClientRequestTileTarget();
```

Abre una mira local para seleccionar manualmente un punto/mosaico u objeto.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

## Comportamiento

- Se restablece el resultado anterior de este tiempo de ejecución. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer las coordenadas del mosaico seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Guarde las coordenadas de la celda seleccionada - función de script

**Parámetros y flujo de ejecución:**

- Para la celda, X/Y/Z están en los campos 2/3/4. Cadenas de tiendas globales; graphic y serial no reemplazan las coordenadas aquí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

### 3. Abortar la selección de celda local - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget anula el cursor local. La presencia de una devolución de llamada después de la cancelación no significa la presencia de una selección exitosa.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```
