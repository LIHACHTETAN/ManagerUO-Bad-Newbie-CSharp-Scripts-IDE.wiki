[Українська](API-UO-GetLastMenuItems) · [Русский](RU-API-UO-GetLastMenuItems) · [English](EN-API-UO-GetLastMenuItems) · [Deutsch](DE-API-UO-GetLastMenuItems) · [Français](FR-API-UO-GetLastMenuItems) · [Italiano](IT-API-UO-GetLastMenuItems) · [Español](ES-API-UO-GetLastMenuItems) · [繁體中文](ZH-TW-API-UO-GetLastMenuItems) · [日本語](JA-API-UO-GetLastMenuItems) · [한국어](KO-API-UO-GetLastMenuItems)

# UO.GetLastMenuItems

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetLastMenuItems();
```

Lee los elementos del menú del servidor antiguo ya abierto.

## Parámetros

No hay parámetros.

## Valor devuelto

Conjunto de cuerdas. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú adecuado da como resultado una matriz vacía.

## Comportamiento

- Se selecciona el último menú de fotos ServerMenus. El comando no abre el menú, no coloca un gancho y no selecciona un elemento. Este no es un menú contextual ni un servidor normal.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar todos los elementos: guión directo

**Parámetros y flujo de ejecución:**

- Una matriz vacía es segura para bucles.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. El primer punto es la función del script.

**Parámetros y flujo de ejecución:**

- El índice 0 se lee sólo después de comprobar el tamaño.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Guardar instantánea antes de cerrar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
