[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calcula la altura estimada del siguiente paso en la dirección especificada.

## Parámetros

- `CurrX` — Mundo inicial X, normalmente UO.GetX().
- `CurrY` — Mundo inicial Y, normalmente UO.GetY().
- `DestX` — X destino. Para verificar un paso específico, pase la celda adyacente.
- `DestY` — Y destino; junto con DestX, establece la dirección de un paso, en lugar de la ruta completa.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.
- `CurrZ` — Altura inicial Z, normalmente UO.GetZ(); El cálculo geométrico utiliza el rango -128...127.

## Valor devuelto

int — Z calculado del siguiente paso; 0 y los números negativos son alturas válidas. Cuando un personaje u otra carta 0 está deshabilitada. El método devuelve el componente Z de la verificación incluso si falla; el número en sí no es una confirmación de paso. Para bandera y altura juntas, use IsWorldCellPassable y lea [0]/[1].

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- El cálculo no da un paso y no abre la puerta. Comprueba la geometría local; el servidor puede rechazar el movimiento real. Si el puente no devuelve Z, se utiliza CurrZ.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Descubra la altura estimada del escalón oriental - guión directo

**Parámetros y flujo de ejecución:**

- Seis parámetros: X/Y original, X/Y adyacente, mapa y Z original. nextZ es la altura, no true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Viaje separado de la altitud real 0 - función de script

**Parámetros y flujo de ejecución:**

- La llamada se realiza sólo cuando existe una conexión conocida. Entre la verificación y la lectura, es posible que se pierda la conexión; Z=0 todavía no es un código de éxito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verifique el siguiente paso desde la altura actual: clase de script

**Parámetros y flujo de ejecución:**

- Las coordenadas de las celdas de origen y de destino se transmiten por separado. El resultado es la altura esperada, incluso con obstrucción; la bandera de paso muestra por separado IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
