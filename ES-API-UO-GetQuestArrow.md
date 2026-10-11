[Українська](API-UO-GetQuestArrow) · [Русский](RU-API-UO-GetQuestArrow) · [English](EN-API-UO-GetQuestArrow) · [Deutsch](DE-API-UO-GetQuestArrow) · [Français](FR-API-UO-GetQuestArrow) · [Italiano](IT-API-UO-GetQuestArrow) · [Español](ES-API-UO-GetQuestArrow) · [繁體中文](ZH-TW-API-UO-GetQuestArrow) · [日本語](JA-API-UO-GetQuestArrow) · [한국어](KO-API-UO-GetQuestArrow)

# UO.GetQuestArrow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? arg0);
```

Lee la posición de la flecha de la tarea servidor. Permite que el script sepa hacia dónde apunta la flecha recibida del servidor; no lee el comando Track.

## Parámetros

- `point`: marcador de posición opcional obsoleto. El formulario UO.GetQuestArrow(point) se conserva por motivos de compatibilidad; el argumento no se lee ni se modifica. Utilice UO.GetQuestArrow() y su matriz de retorno.

## Valor devuelto

Matriz [existe, x, y], exactamente tres números enteros. [0] - 1 (true), si hay una flecha de servidor, en caso contrario 0 (false); [1] - X, [2] - Y. Sin flecha [0, 0, 0]. Sólo el campo [0] es un atributo booleano; toda la matriz no es bool. Si hay varias flechas se lee la primera guardada, no queda elección por ID.

## Comportamiento

- Las flechas locales y del servidor se almacenan por separado. Track(0) no elimina la flecha del servidor. Sin gráficos, el marcador se guarda y aparece cuando se abre la ventana. Cerrar la ventana del juego no elimina los marcadores; romper la conexión los borra. El servidor puede mover o quitar su flecha. Las coordenadas no prueban que el objetivo sea alcanzable.
- Coordenadas de celda en el mapa actual, no píxeles de ventana. No se aceptan Z ni número de tarjeta. Seleccione un punto existente en su mapa; el equipo no comprueba el terreno, no traza una ruta ni sigue un objetivo en movimiento.
- Marcador de posición opcional obsoleto. El formulario UO.GetQuestArrow(point) se conserva por motivos de compatibilidad; el argumento no se lee ni se modifica. Utilice UO.GetQuestArrow() y su matriz de retorno.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- Primero, se marca [0]; entonces [1]/[2] se puede leer como X/Y. No pase toda la matriz como serial o bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Condición de juego - función de escenario

**Parámetros y flujo de ejecución:**

- Copia las coordenadas de la flecha del servidor al marcador local Track. Esto no es un movimiento. Si luego el servidor mueve la flecha, el local se quedará en el mismo punto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- ArrowDistance devuelve la distancia UO.GetDistance(x,y) al punto del servidor o −1 si no hay flecha. A una distancia de hasta dos celdas, solo se elimina el Track local, permanece la flecha del servidor.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
