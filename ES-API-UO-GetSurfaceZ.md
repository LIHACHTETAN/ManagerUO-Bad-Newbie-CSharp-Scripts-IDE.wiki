[Українська](API-UO-GetSurfaceZ) · [Русский](RU-API-UO-GetSurfaceZ) · [English](EN-API-UO-GetSurfaceZ) · [Deutsch](DE-API-UO-GetSurfaceZ) · [Français](FR-API-UO-GetSurfaceZ) · [Italiano](IT-API-UO-GetSurfaceZ) · [Español](ES-API-UO-GetSurfaceZ) · [繁體中文](ZH-TW-API-UO-GetSurfaceZ) · [日本語](JA-API-UO-GetSurfaceZ) · [한국어](KO-API-UO-GetSurfaceZ)

# UO.GetSurfaceZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Lee la altura promedio de la superficie del suelo en una celda.

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

## Valor devuelto

int: Land.AverageZ, incluida la altura negativa y 0. Si no hay ningún mapa/terreno o el mapa no coincide, se devuelve 0, por lo que este valor no distingue los datos faltantes de la altura real 0. Esto no es bool, el piso o la altura de la estática más cercana.

## Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Altura promedio bajo personaje - guión directo

**Parámetros y flujo de ejecución:**

- Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no el resultado del movimiento.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

### 2. Verifique la disponibilidad de terreno antes de leer: función de script

**Parámetros y flujo de ejecución:**

- GetMapCell es necesario para distinguir los datos faltantes de la altura 0. El mapa aún puede cambiar entre dos llamadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Mostrar cambio en la altura promedio hacia el este: clase de escenario

**Parámetros y flujo de ejecución:**

- La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la ruta.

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
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
