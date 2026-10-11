[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registra un enlace de menú persistente: cuando aparece un menú de servidor con un título adecuado, el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de forma síncrona.

## Parámetros

- `prompt`: subcadena del título del menú del servidor.
- `choice`: subcadena de la firma del elemento del menú.

## Valor devuelto

`void`. La llamada solo registra un gancho y no informa si se encontró el menú o si el elemento se seleccionó exitosamente.

## Comportamiento

- Cada vez que se actualiza el cliente, el gancho busca un menú del servidor que aún no se ha cerrado y cuyo título contiene `prompt`. Si se encuentra un elemento cuya firma contiene `choice`, el cliente lo selecciona. El gancho permanece registrado después de la selección, por lo que funcionará en menús coincidentes posteriores. Puedes quitar los ganchos usando `UO.CancelMenu()`.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre". - guión directo

**Parámetros y flujo de ejecución:**

- Espere un menú con el título "Elegir material" y seleccione el elemento con el texto "Cobre".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores. - función de guión

**Parámetros y flujo de ejecución:**

- Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; El gancho también afecta a los menús coincidentes posteriores.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Registre un enlace mientras dure esta tarea y luego elimine todos los enlaces para este cliente. - clase de guión

**Parámetros y flujo de ejecución:**

- Registre un enlace mientras dure esta tarea y luego elimine todos los enlaces para este cliente.
- Se pueden realizar otras acciones del script antes de que aparezca el menú.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
