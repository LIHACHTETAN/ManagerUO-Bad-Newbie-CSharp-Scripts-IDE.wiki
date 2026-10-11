[Українська](API-UO-ClickOnObject) · [Русский](RU-API-UO-ClickOnObject) · [English](EN-API-UO-ClickOnObject) · [Deutsch](DE-API-UO-ClickOnObject) · [Français](FR-API-UO-ClickOnObject) · [Italiano](IT-API-UO-ClickOnObject) · [Español](ES-API-UO-ClickOnObject) · [繁體中文](ZH-TW-API-UO-ClickOnObject) · [日本語](JA-API-UO-ClickOnObject) · [한국어](KO-API-UO-ClickOnObject)

# UO.ClickOnObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ClickOnObject(object? arg0);
```

Envía un solo clic en un objeto a través de GameActions.SingleClick.

## Parámetros

- `ObjID` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no DoubleClick o uso del artículo. La respuesta del servidor llega de forma asincrónica.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Haga clic en el personaje - guión directo

**Parámetros y flujo de ejecución:**

- Se envía un solo clic a self.

```csharp
UO.ClickOnObject("self");
```

### 2. Haga clic en el último objetivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Antes de enviar, se comprueba la existencia local del objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Harán clic en la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
