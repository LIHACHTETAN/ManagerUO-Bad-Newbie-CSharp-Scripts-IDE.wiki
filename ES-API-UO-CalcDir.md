[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcula la dirección de un punto del mundo a otro. El personaje no se mueve.

## Parámetros

- `Xfrom` — Coordenada X del punto de partida.
- `Yfrom` — Coordenada Y del punto de partida.
- `Xto`: la coordenada de asignación X.
- `Yto`: la coordenada de asignación Y.

## Valor devuelto

int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.

## Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- Origen (100,100), destino (101,100): X aumenta, Y no cambia. Retornos principales int 2 - este. El comando de movimiento no se llama.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- Ambos puntos son iguales (100,100). dirección=100 significa una coincidencia, por lo que Main devuelve string "ya está allí". En diferentes puntos funcionará otra sucursal. Es 100 el que está marcado, no true.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- Al pasar de (20,20) a (19,21), X disminuye, Y aumenta: UO.CalcDir devuelve 5. RebuildDirection muestra todas las ramas de este algoritmo y también proporciona 5. Principal devuelve "5:5". Los cuatro parámetros del asistente tienen el mismo significado de coordenadas.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
