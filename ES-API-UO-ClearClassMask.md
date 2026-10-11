[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

Elimina una regla de equipo personalizada o todas las reglas del tiempo de ejecución del script actual. Útil antes de reconfigurar conjuntos o deshabilitar la prioridad temporal.

## Parámetros

- `name`: nombre opcional pasado a SetClassMask. El caso no es importante. Sin argumentos, se eliminan todas las reglas para este tiempo de ejecución. Esta no es una cadena de prioridad: "mago|tanque" no está permitido aquí; eliminar uno a la vez o llamar sin argumentos.

## Valor devuelto

int: número de reglas eliminadas. Con el nombre 1 significa eliminado, 0 - no existía tal regla. Sin argumentos, se devuelve 0..N, no un indicador booleano. Por lo tanto, compare el resultado general con > 0 y no con true.

## Comportamiento

- No cancela un ataque que ya ha sido enviado y no detiene el script. No cambia el equipo del personaje.
- Una vez eliminado, el nombre permanece desconocido para el siguiente AttackNearest. Elimínelo también de classMask o regístrelo nuevamente; un nombre desconocido bloquea toda selección.
- Los tiempos de ejecución de otras personas y sus reglas no se ven afectados. Para una búsqueda normal sin clases, utilice classMask=-1 en lugar del conjunto de ropa obligatorio vacío.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Elimine la clase temporal y use la restante: script directo

**Parámetros y flujo de ejecución:**

- La eliminación no cambia de arma ni finaliza la pelea. Sólo cambia la clasificación adicional.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Recrea todas las reglas para otra tarea: función de script

**Parámetros y flujo de ejecución:**

- eliminado: número de reglas eliminadas. Se crea un nuevo conjunto en el mismo tiempo de ejecución, sin reiniciar el cliente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Restablecer las reglas y pasar al objetivo inmediato normal: clase de escenario

**Parámetros y flujo de ejecución:**

- No pase el nombre del control remoto: el resultado sería 0. -1 desactiva solo la ropa; Otros filtros siguen funcionando.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
