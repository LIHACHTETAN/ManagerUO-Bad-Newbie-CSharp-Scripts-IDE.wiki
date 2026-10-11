[Українська](API-UO-ApiNameExists) · [Русский](RU-API-UO-ApiNameExists) · [English](EN-API-UO-ApiNameExists) · [Deutsch](DE-API-UO-ApiNameExists) · [Français](FR-API-UO-ApiNameExists) · [Italiano](IT-API-UO-ApiNameExists) · [Español](ES-API-UO-ApiNameExists) · [繁體中文](ZH-TW-API-UO-ApiNameExists) · [日本語](JA-API-UO-ApiNameExists) · [한국어](KO-API-UO-ApiNameExists)

# UO.ApiNameExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.ApiNameExists(object? arg0);
```

Comprueba el registro del nombre de la función nativa que se llama.

## Parámetros

- `name` - Obligatorio string: el nombre registrado exacto, no la expresión de llamada. Los espacios entre mayúsculas y minúsculas no son importantes; UO. no se agrega automáticamente. Un nombre vacío o desconocido da 0. No se tienen en cuenta los procedimientos del usuario.

## Valor devuelto

int 1 si existe registro, en caso contrario 0. Las comparaciones con true/false o 1/0 son aceptables. El resultado no confirma la existencia del objeto del juego, el éxito de la acción ni la resolución del servidor.

## Comportamiento

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.ApiNameExists - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo prueba el nombre del juego con un UO explícito. y devuelve 1. El nombre exacto que se está probando y la cantidad de argumentos cuando se requiere son visibles en la llamada.

```csharp
return UO.ApiNameExists("UO.GetType");
```

### 2. UO.ApiNameExists — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El segundo ejemplo prueba C# o un selector de argumentos almacenados. Int(valor) existe, Int() no; backpack es un selector. El script devuelve 1 o "1:0" según las llamadas mostradas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

### 3. UO.ApiNameExists - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El tercer ejemplo contiene una función auxiliar completa. Compara la forma corta eliminada o la aridad no compatible con la forma disponible. Los parámetros nombre, primero, segundo y recuento pasan nombres/cuentas sin cambios. El resultado es 0 para verificaciones de llamadas y 0:1 para verificaciones de valores.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) && UO.ApiNameExists(second);
    }
}
```
