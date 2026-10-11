[Українська](API-UO-GetFlags) · [Русский](RU-API-UO-GetFlags) · [English](EN-API-UO-GetFlags) · [Deutsch](DE-API-UO-GetFlags) · [Français](FR-API-UO-GetFlags) · [Italiano](IT-API-UO-GetFlags) · [Español](ES-API-UO-GetFlags) · [繁體中文](ZH-TW-API-UO-GetFlags) · [日本語](JA-API-UO-GetFlags) · [한국어](KO-API-UO-GetFlags)

# UO.GetFlags

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetFlags(object? arg0);
```

Lee la máscara de bits Entity.Flags de un objeto conocido local.

## Parámetros

- `id` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

## Valor devuelto

int - Entidad.Flags original. La entidad desconocida/faltante devuelve 0; es una máscara, no un resultado lógico.

## Comportamiento

- GetObject resuelve el enlace, luego bridge.World.Get lee Entity.Flags en la transmisión del juego. Un valor nulo podría significar un objeto sin banderas ni modelo; Exists separa estos casos. El comando no solicita una actualización de estado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Marcate a ti mismo - guión directo

**Parámetros y flujo de ejecución:**

- Se muestra la máscara del personaje actual.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

### 2. Banderas de destino conocidas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La prueba Exists distingue el modelo faltante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Falta serial - clase de script

**Parámetros y flujo de ejecución:**

- Un serial nulo generalmente no coincide con una Entidad y devuelve 0.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```
