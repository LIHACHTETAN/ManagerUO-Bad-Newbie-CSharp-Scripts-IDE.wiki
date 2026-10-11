[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Agrega una entrada estática personalizada al estado del script local. El graphic numérico se utiliza para la verificación de obstáculos locales mediante el buscador de ruta; el objeto no se crea en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores heredados y no agrega estática al buscador de ruta.

## Parámetros

- `StaticItem`: valor numérico graphic o de texto heredado.
- `WorldNum` - índice de la tarjeta para grabación o estática local.
- `graphic` — ID estático de `0` a `65535`.
- `z` — altura. Cuando se agrega al buscador de rutas, el valor se limita al rango firmado byte.
- `hue` - hue; cuando se agrega, se limita al rango de `0` a `65535`.
- `map` — índice del mapa; para el procesamiento del administrador, el rango está limitado a `0`–`255`.
- `x` — Estática personalizada del Mundo X; int. El administrador acepta coordenadas dentro del mapa cargado actualmente.
- `y` — Estática personalizada del Mundo Y; int. El administrador acepta coordenadas dentro del mapa cargado actualmente.

## Valor devuelto

Positivo ID de la entrada creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map` negativos, así como `graphic` encima de `65535` dan como resultado `-1`. ID se puede pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar un registro heredado. El ID devuelto por sí solo no confirma que la estática será visible o aplicada en el servidor.

## Comportamiento

- - `UO.AddUserStatic('tree', 0)`: dado que `tree` no es un número, guarda un par de valores originales como un registro heredado en el estado de ejecución; Pathfinder no lo usa.
- Una llamada de dos parámetros con el numérico graphic agrega la estática de ese graphic a las coordenadas actuales del personaje, con los `z` y hue `0` del personaje.
- La llamada de seis parámetros agrega una estática con el graphic, las coordenadas, la altitud, el hue y el mapa dados. Pathfinding solo lo tiene en cuenta en el mapa activo y de acuerdo con las banderas graphic en los datos del mosaico del cliente.

Estas entradas son locales para el cliente de script: no crean un objeto de juego, no realizan una solicitud de red ni modifican datos de fragmentos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Guarde el par como datos heredados; El texto StaticItem no crea un obstáculo para el buscador de caminos. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde el par como datos heredados; El texto StaticItem no crea un obstáculo para el buscador de caminos.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. El número graphic se agrega a la posición del personaje en el mapa actual. - función de guión

**Parámetros y flujo de ejecución:**

- El número graphic se agrega a la posición del personaje en el mapa actual.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Agregue explícitamente graphic estático local a la posición especificada y al mapa especificado. - clase de guión

**Parámetros y flujo de ejecución:**

- Agregue explícitamente graphic estático local a la posición especificada y al mapa especificado.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
