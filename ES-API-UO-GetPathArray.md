[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Devuelve la ruta desde la posición actual del personaje a X/Y sin realizar ningún movimiento.

## Parámetros

- `Xdst` — Coordenada mundial X del destino, 0...65535. Esto no es serial ni una posición dentro de una encía.
- `x` — Coordenada mundial X del destino, 0...65535. Esto no es serial ni una posición dentro de una encía.
- `Ydst` — Coordenada mundial Y de destino, 0...65535.
- `y` — Coordenada mundial Y de destino, 0...65535.
- `Optimized` - true permite transiciones diagonales; false deja cuatro direcciones rectas en esta forma compatible. Esto es diferente del significado Optimizado de MoveXY.
- `Accuracy` — Tolerancia para X e Y en las celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.

## Valor devuelto

Matriz de registros `[x,y,z]`, cada campo es un int. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es ArrayLength(ruta)-1 solo para una matriz que no esté vacía. Una matriz vacía `[]` significa que no se obtiene la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

## Comportamiento

- El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para ejecutar, use NewMoveXY/MoveXYZ y verifique su propio resultado.
- La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente.
- No más de 4096 nodos abiertos y no más de 4096 pasos. El límite de trabajo puede dar como resultado una matriz vacía incluso si hay una ruta larga y compleja; Divida las rutas largas en secciones.
- En el cliente, el cálculo se divide en porciones de hasta 32 nodos con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo.
- El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor.
- SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas de tiempo de ejecución en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar una Z arbitraria dentro de una pared como posición inicial válida.
- La carta actual, la fuente X/Y/Z y el objetivo Z se toman del personaje. Tolerancia Z=255. No hay filtros móviles/estáticos adicionales ni permiso para puertas cerradas en forma de cuatro argumentos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Descubra el número de pasos: guión directo

**Parámetros y flujo de ejecución:**

- Xdst: cinco celdas al este; Ydst ex; Optimizado=true; Precisión=0.
- El recuento incluye el punto de partida. La resta 1 se realiza solo después de verificar si hay una matriz que no esté vacía.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Enumerar coordenadas de ruta: función de script

**Parámetros y flujo de ejecución:**

- Objetivo 1445/1690; Optimizado=false excluye diagonales; Precisión=1 resuelve la celda más cercana en el cuadrado de tolerancia.
- punto[0]/[1]/[2] - X/Y/Z. No es graphic, serial ni tipo de superficie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comprobar ruta antes del comando de movimiento individual: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El primer equipo sólo cuenta el camino. El segundo verifica/ejecuta el movimiento nuevamente, callback=0, timeout=5000.
- Si solo necesitas ir, el GetPathArray preliminar es opcional y agrega trabajo.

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
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
