[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.BandageSelf();
```

Coloca al personaje como UO.Wait-objetivo y usa un vendaje del tipo `0x0E21` seleccionado de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor.

## Parámetros

No hay parámetros.

## Valor devuelto

`void`. El método no devuelve el estado del tratamiento y no espera a que se complete el vendaje.

## Comportamiento

- Runtime establece el objetivo `Self`, luego busca en la mochila el elemento de tipo `0x0E21` que coincida más con cualquier hue y lo usa. Si no se encuentra el vendaje, la búsqueda lo informa en el registro del sistema; el resultado de la búsqueda no se devuelve al script de llamada. La posibilidad y el resultado del tratamiento dependen del estado servidor del personaje.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez. - guión directo

**Parámetros y flujo de ejecución:**

- Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.

```csharp
UO.BandageSelf();
```

### 2. Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento. - función de guión

**Parámetros y flujo de ejecución:**

- Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento. - clase de guión

**Parámetros y flujo de ejecución:**

- El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
