[Українська](API-UO-TargetID) · [Русский](RU-API-UO-TargetID) · [English](EN-API-UO-TargetID) · [Deutsch](DE-API-UO-TargetID) · [Français](FR-API-UO-TargetID) · [Italiano](IT-API-UO-TargetID) · [Español](ES-API-UO-TargetID) · [繁體中文](ZH-TW-API-UO-TargetID) · [日本語](JA-API-UO-TargetID) · [한국어](KO-API-UO-TargetID)

# UO.TargetID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.TargetID();
```

Lee el ID del cursor de destino actual.

## Parámetros

No hay parámetros.

## Valor devuelto

int - 32 bit ID del cursor, no serial del último objeto. Si no hay cursor, se devuelve 0. Si se establece el bit más significativo, int es negativo; Int2Hex guarda sus bits. Real cursorID=0 y el alcance local también pueden dar 0: marque TargetPresent para ver si hay actividad. En este cliente, no se utiliza la sustitución especial no nula para el nulo ID.

## Comportamiento

- LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Imprimir ID del cursor activo - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- Int2Hex le permite ver todos los bits de ID, incluido el bit más significativo.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distinguir entre dos tipos ID - función de script

**Parámetros y flujo de ejecución:**

- cursor - ID de la vista, object - serial del objeto.
- En TargetToObject, se pasa object, no el cursor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

### 3. Verificar después de esperar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1000: tiempo de espera en milisegundos.
- El signo de ocurrencia es el resultado WaitForTarget; Para ello no se comprueba el signo del cursor.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
