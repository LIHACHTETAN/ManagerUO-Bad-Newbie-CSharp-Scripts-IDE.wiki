[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcula la distancia en celdas entre dos puntos del mundo: la mayor de las diferencias absolutas entre X e Y.

## Parámetros

- `Xfrom` — Coordenada X del punto de partida.
- `Yfrom` — Coordenada Y del punto de partida.
- `Xto`: la coordenada de asignación X.
- `Yto`: la coordenada de asignación Y.

## Valor devuelto

int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.

## Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- De (100,100) a (103,104): las diferencias absolutas son 3 y 4, con un máximo de 4. Principal regresa int 4.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- De (100,100) a (101,99) la distancia es 1. Una comparación separada de la distancia<=2 da true=1. Main devuelve "1:1": la primera unidad es la distancia, la segunda es el resultado lógico de la comparación.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- UO.Dist devuelve 4. RebuildTileDistance calcula las diferencias mediante Abs, las compara y devuelve la mayor, al igual que 4. Principal devuelve "4:4". El asistente se muestra completamente en el ejemplo y no es un comando más del motor.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
