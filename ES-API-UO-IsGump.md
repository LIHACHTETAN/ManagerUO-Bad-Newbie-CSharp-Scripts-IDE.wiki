[Українська](API-UO-IsGump) · [Русский](RU-API-UO-IsGump) · [English](EN-API-UO-IsGump) · [Deutsch](DE-API-UO-IsGump) · [Français](FR-API-UO-IsGump) · [Italiano](IT-API-UO-IsGump) · [Español](ES-API-UO-IsGump) · [繁體中文](ZH-TW-API-UO-IsGump) · [日本語](JA-API-UO-IsGump) · [한국어](KO-API-UO-IsGump)

# UO.IsGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.IsGump();
```

Comprueba si hay al menos un servidor activo.

## Parámetros

No hay parámetros.

## Valor devuelto

int — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lectura condicional: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. GetGumpInfo(0) lee el primer elemento y puede devolver una matriz vacía si la ventana ya se ha cerrado.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distinguir entre cantidad y presencia - función de script

**Parámetros y flujo de ejecución:**

- Con tres ventanas estables presentes=1, cuenta=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

### 3. Espera limitada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No espere más de aproximadamente 3000 ms, verifique cada 50 ms. El regalo final muestra el estado después de la espera.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
