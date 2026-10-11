[Українська](API-UO-ClientRequestObjectTarget) · [Русский](RU-API-UO-ClientRequestObjectTarget) · [English](EN-API-UO-ClientRequestObjectTarget) · [Deutsch](DE-API-UO-ClientRequestObjectTarget) · [Français](FR-API-UO-ClientRequestObjectTarget) · [Italiano](IT-API-UO-ClientRequestObjectTarget) · [Español](ES-API-UO-ClientRequestObjectTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestObjectTarget) · [日本語](JA-API-UO-ClientRequestObjectTarget) · [한국어](KO-API-UO-ClientRequestObjectTarget)

# UO.ClientRequestObjectTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClientRequestObjectTarget();
```

Abre una mira local para seleccionar manualmente un elemento o personaje.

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

### 1. Selecciona un elemento o personaje - guión directo

**Parámetros y flujo de ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. el resultado[0] es serial, no type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cancelar es una respuesta, pero no un objeto: función de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Seleccione el objeto y guarde la referencia con nombre: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La respuesta contiene cinco campos; serial está en el resultado[0]. El tiempo de espera y la cancelación no producen un serial utilizable.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```
