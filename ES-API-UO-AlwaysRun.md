[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Lee o cambia la configuración de ejecución constante del perfil ClassicUO actual.

## Parámetros

- `enabled` - `0` desactiva la ejecución constante; cualquier valor distinto de cero lo activa.

## Valor devuelto

El formulario sin argumentos devuelve `1` si la configuración está habilitada, `0` en caso contrario. La forma del argumento devuelve `null`.

## Comportamiento

- El valor se lee del perfil actual. La configuración cambia `AlwaysRun` y guarda el perfil actual. Sin un perfil activo, el captador devuelve `0` y el configurador informa un error en el registro del cliente y no cambia la configuración.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lea la configuración; 1 significa que la ejecución constante está habilitada. - guión directo

**Parámetros y flujo de ejecución:**

- Lea la configuración; 1 significa que la ejecución constante está habilitada.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Habilite la ejecución constante y guarde la configuración del perfil actual. - función de guión

**Parámetros y flujo de ejecución:**

- Habilite la ejecución constante y guarde la configuración del perfil actual.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Deshabilite la ejecución constante solo si está actualmente habilitada. - clase de guión

**Parámetros y flujo de ejecución:**

- Deshabilite la ejecución constante solo si está actualmente habilitada.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
