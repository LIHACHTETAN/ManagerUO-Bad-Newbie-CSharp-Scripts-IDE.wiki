[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación geométrica sin búsqueda de caminos.

## Parámetros

- `id` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `ObjID` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `x` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `y` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `id1` — En forma de tres argumentos, el serial/alias del objeto cuyas coordenadas sirven como origen.
- `x1` — En forma de cuatro argumentos, las coordenadas del origen. No se necesita ningún objeto para este formulario.
- `y1` — En forma de cuatro argumentos, las coordenadas del origen. No se necesita ningún objeto para este formulario.
- `x2` — En formularios con tres/cuatro argumentos, las coordenadas finales. No los confundas con serial del segundo objeto.
- `y2` — En formularios con tres/cuatro argumentos, las coordenadas finales. No los confundas con serial del segundo objeto.

## Valor devuelto

int - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente tienen una distancia 1. No se tienen en cuenta la altura Z ni los obstáculos. Para la incógnita serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia de un carácter: 65535. Para id1 desconocido, el formulario de tres argumentos usa (0,0), así que verifique Exists(id1) primero.

## Comportamiento

- La forma de un solo objeto utiliza el centro de rango actual World.RangeSize y la última posición en la cola de pasos de la mafia en movimiento. Durante el movimiento, el resultado puede diferir del cálculo realizado mediante GetX/GetY.
- Los formularios de coordenadas funcionan con números pasados. Para las coordenadas del juego, use el rango 0..65535; Los valores int extremos y el desbordamiento de diferencia no son coordenadas admitidas.
- El equipo no promete que el objetivo sea alcanzable. Para moverse, necesita MoveXY/NewMoveXY y verificar su resultado; Las paredes pueden hacer que el camino sea más largo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprobar el alcance hasta el objetivo: guión directo

**Parámetros y flujo de ejecución:**

- El objetivo es serial, no type. La comprobación Exists evita que el cero de un objeto desconocido se confunda con un objetivo cercano.
- distancia<=2 comprueba el rango X/Y. La visibilidad y la transitabilidad se comprueban por separado.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distancia entre dos puntos - función de script

**Parámetros y flujo de ejecución:**

- x1=100, y1=200, x2=103, y2=204. Las diferencias son 3 y 4.
- El resultado es 4, no 7 ni el euclidiano 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. Comienza desde un objeto y desde tu personaje - clase de script

**Parámetros y flujo de ejecución:**

- Los dos argumentos x/y usan la posición actual self. Los tres argumentos id1/x2/y2 le permiten especificar explícitamente el objeto inicial.
- En una posición constante, ambas cantidades son iguales a 3. Las coordenadas deben permanecer dentro de los límites del mapa.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
