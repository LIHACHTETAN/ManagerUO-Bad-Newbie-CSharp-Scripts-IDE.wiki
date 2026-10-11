[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de 30 segundos.

## Parámetros

- `targetX` — Mundo objetivo X.
- `x` — Mundo objetivo X.
- `targetY` — Mundo objetivo Y.
- `y` — Mundo objetivo Y.
- `z`: el tercer argumento compatible se acepta pero se ignora. Para controlar la altura, utilice MoveXYZ.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

## Comportamiento

- Se trata de un movimiento simple hacia el objetivo con una pausa 75 ms entre intentos, sin una búsqueda completa de un desvío. Para nuevos escenarios con obstáculos, use NewMoveXY.
- Si no se alcanza el X/Y exacto en 30 segundos, se muestra un mensaje. No se puede obtener éxito con el resultado void; comparar coordenadas.
- MoveOff deshabilita los pasos clave de este comando, MoveOn lo habilita nuevamente. PMove con el movimiento desactivado todavía puede esperar hasta el límite.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Pase la siguiente celda - guión directo

**Parámetros y flujo de ejecución:**

- x/y especifica el destino. MoveOn habilita pasos clave.
- PMove no devuelve un número: la posición se lee por separado.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

### 2. Verificar resultado por coordenadas - función de script

**Parámetros y flujo de ejecución:**

- Reemplace 1445/1690 con su punto accesible.
- La verificación compara ambas coordenadas; La unidad no es adecuada para si UO.PMove(...).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La forma compatible con el tercer argumento es la clase de script.

**Parámetros y flujo de ejecución:**

- X/Y coincide con los actuales, por lo que no es necesario ir.
- z=20 se ignora y no sube al último piso. Para ello necesitas MoveXYZ con un punto de escalera real.

## Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```
