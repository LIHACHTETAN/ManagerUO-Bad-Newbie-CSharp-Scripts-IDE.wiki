[Українська](API-UO-GetBuffBarInfo) · [Русский](RU-API-UO-GetBuffBarInfo) · [English](EN-API-UO-GetBuffBarInfo) · [Deutsch](DE-API-UO-GetBuffBarInfo) · [Français](FR-API-UO-GetBuffBarInfo) · [Italiano](IT-API-UO-GetBuffBarInfo) · [Español](ES-API-UO-GetBuffBarInfo) · [繁體中文](ZH-TW-API-UO-GetBuffBarInfo) · [日本語](JA-API-UO-GetBuffBarInfo) · [한국어](KO-API-UO-GetBuffBarInfo)

# UO.GetBuffBarInfo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetBuffBarInfo();
```

Devuelve una instantánea de los iconos de mejora del personaje actual.

## Parámetros

No hay parámetros.

## Valor devuelto

Matriz de líneas de formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 para Timer=uint.MaxValue; else max(0,Timer-Time.Ticks). Sin caracteres/iconos: matriz vacía.

## Comportamiento

- Los datos se toman de Player.BuffIcons.Values, sin una solicitud al servidor. El valor remainingMilliseconds se refiere al temporizador del cliente y puede estar desactualizado; -1 denota un temporizador indefinido, no un error. El texto puede contener | caracteres, por lo que no se espera que tenga exactamente cuatro palabras simples.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar una instantánea de la barra de mejora: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Cada línea contiene type, graphic, resto del temporizador y texto.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Número de beneficios conocidos: función de script

**Parámetros y flujo de ejecución:**

- El tamaño refleja los iconos del cliente actual.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Toma fresca después de un descanso - clase de guión

**Parámetros y flujo de ejecución:**

- La nueva llamada vuelve a leer el conjunto actual; la antigua matriz sigue siendo una instantánea.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
