[Українська](API-UO-GetCharsListForShard) · [Русский](RU-API-UO-GetCharsListForShard) · [English](EN-API-UO-GetCharsListForShard) · [Deutsch](DE-API-UO-GetCharsListForShard) · [Français](FR-API-UO-GetCharsListForShard) · [Italiano](IT-API-UO-GetCharsListForShard) · [Español](ES-API-UO-GetCharsListForShard) · [繁體中文](ZH-TW-API-UO-GetCharsListForShard) · [日本語](JA-API-UO-GetCharsListForShard) · [한국어](KO-API-UO-GetCharsListForShard)

# UO.GetCharsListForShard

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetCharsListForShard();
```

Devuelve los nombres de los personajes del fragmento actual conocido por el cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

Conjunto de cuerdas. No hay nombres conocidos y el carácter actual es una matriz vacía.

## Comportamiento

- La sesión del administrador dice SessionControl.Caracteres. De forma independiente, LastCharacterManager se usa primero para la cuenta/servidor; si la lista está vacía, lea LoginScene.Caracteres sin nombres vacíos; entonces el Player.Name actual se utiliza como único elemento.
- Estos son nombres locales famosos; el comando no solicita una lista completa del servidor y no garantiza la actualización del caché.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Imprimir nombres - guión directo

**Parámetros y flujo de ejecución:**

- El bucle opera sobre una serie real de nombres conocidos.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Primer nombre conocido: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El índice 0 solo se usa para una matriz que no está vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Número de nombres - clase de script

**Parámetros y flujo de ejecución:**

- El tamaño de la lista no indica la cantidad de espacios de cuenta en el servidor.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
