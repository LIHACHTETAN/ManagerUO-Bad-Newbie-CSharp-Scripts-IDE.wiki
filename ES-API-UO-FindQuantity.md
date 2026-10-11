[Українська](API-UO-FindQuantity) · [Русский](RU-API-UO-FindQuantity) · [English](EN-API-UO-FindQuantity) · [Deutsch](DE-API-UO-FindQuantity) · [Français](FR-API-UO-FindQuantity) · [Italiano](IT-API-UO-FindQuantity) · [Español](ES-API-UO-FindQuantity) · [繁體中文](ZH-TW-API-UO-FindQuantity) · [日本語](JA-API-UO-FindQuantity) · [한국어](KO-API-UO-FindQuantity)

# UO.FindQuantity

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.FindQuantity();
```

Lee la cantidad actual en el primer resultado de la búsqueda.

## Parámetros

No hay parámetros.

## Valor devuelto

int: cantidad actual del artículo con serial FindItem, 1 para un carácter existente, 0 para un objeto faltante/eliminado. Otras pilas encontradas no son acumulativas. A diferencia de FindFullQuantity, la cantidad se lee del objeto actual cuando se llama.

## Comportamiento

- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Medir los resultados de búsqueda de oro: script directo

**Parámetros y flujo de ejecución:**

- type=0x0EED – oro; color=-1 - cualquier hue; backpack - solo el contenido directo de la mochila en este formulario FindType.
- int: cantidad actual del artículo con serial FindItem, 1 para un carácter existente, 0 para un objeto faltante/eliminado. Otras pilas encontradas no son acumulativas. A diferencia de FindFullQuantity, la cantidad se lee del objeto actual cuando se llama.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

### 2. Comparar artículos y unidades: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las cuatro lecturas pertenecen a una búsqueda hasta que se llama a otra búsqueda en el medio.
- Por ejemplo, dos pilas de 50: Artículos=2, Primera pila=50, Todas las unidades=100; El primero ID contiene el ID único de una pila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Guardar resultado hasta la próxima búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- El primer type es oro, el segundo 0x0F7A es un tipo de reactivo independiente. El nuevo equipo cambia el panorama general.
- guardado sigue siendo el número de la primera búsqueda. La segunda lectura se aplica al reactivo incluso si no hay coincidencia.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```
