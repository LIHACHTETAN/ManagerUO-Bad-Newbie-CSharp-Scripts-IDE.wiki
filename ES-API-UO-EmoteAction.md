[Українська](API-UO-EmoteAction) · [Русский](RU-API-UO-EmoteAction) · [English](EN-API-UO-EmoteAction) · [Deutsch](DE-API-UO-EmoteAction) · [Français](FR-API-UO-EmoteAction) · [Italiano](IT-API-UO-EmoteAction) · [Español](ES-API-UO-EmoteAction) · [繁體中文](ZH-TW-API-UO-EmoteAction) · [日本語](JA-API-UO-EmoteAction) · [한국어](KO-API-UO-EmoteAction)

# UO.EmoteAction

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.EmoteAction(object? arg0);
```

Envía el nombre de la cadena de acción/animación del personaje a GameActions.EmoteAction.

## Parámetros

- `action`: nombre de la acción, como reverencia o saludo; convertido a string. El reconocimiento de acciones lo realiza GameActions.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Esta es una acción de personaje, no imprimir una frase en una revista. El comando no devuelve una confirmación del servidor y no espera la animación.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Arco - guión directo

**Parámetros y flujo de ejecución:**

- El nombre de la acción es arco.

```csharp
UO.EmoteAction("bow");
```

### 2. Bienvenido - función de script

**Parámetros y flujo de ejecución:**

- Se pasa el saludo del nombre de la acción.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

### 3. Nombre de la variable - clase de script

**Parámetros y flujo de ejecución:**

- La cadena de acción se pasa sin asignar un objetivo de objeto.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```
