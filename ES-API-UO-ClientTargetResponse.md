[Українська](API-UO-ClientTargetResponse) · [Русский](RU-API-UO-ClientTargetResponse) · [English](EN-API-UO-ClientTargetResponse) · [Deutsch](DE-API-UO-ClientTargetResponse) · [Français](FR-API-UO-ClientTargetResponse) · [Italiano](IT-API-UO-ClientTargetResponse) · [Español](ES-API-UO-ClientTargetResponse) · [繁體中文](ZH-TW-API-UO-ClientTargetResponse) · [日本語](JA-API-UO-ClientTargetResponse) · [한국어](KO-API-UO-ClientTargetResponse)

# UO.ClientTargetResponse

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ClientTargetResponse();
```

Copia el resultado del último ClientRequest* local a una matriz.

## Parámetros

No hay parámetros.

## Valor devuelto

Conjunto de cinco int: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada. Falta hue, mapa, índice de capa estática y atributo terrestre/estático. Este no es un objeto con campos con nombre.

## Comportamiento

- La lectura no consume el resultado: se puede volver a leer. El nuevo ClientRequest* lo reemplaza.
- Siempre marque ArrayLength(resultado)=5 antes de acceder a los índices.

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

### 2. Leer las coordenadas del mosaico seleccionado - función de script

**Parámetros y flujo de ejecución:**

- resultado[1] - graphic, resultado[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial tiene un resultado[0] igual a 0.
- El tipo, las coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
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

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cancelar es una respuesta, pero no un objeto - clase de script

**Parámetros y flujo de ejecución:**

- CancelTarget cancela la selección local; la devolución de llamada devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda al resultado[0] sin verificar la longitud.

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
}
```
