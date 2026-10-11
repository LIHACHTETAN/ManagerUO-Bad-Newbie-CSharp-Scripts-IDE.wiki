[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Agrega un filtro de texto local para las entradas del registro de juegos de ClassicUO.

## Parámetros

- `Convert.ToString`: fragmento de texto no vacío para buscar en el texto de la entrada del diario.

## Valor devuelto

`void`. El comando no devuelve el número de coincidencias.

## Comportamiento

- El texto está cortado en los bordes; no se agrega ninguna línea vacía. Al verificar un registro, la búsqueda de una subcadena se realiza sin distinguir entre mayúsculas y minúsculas. La entrada coincidente se oculta localmente en el registro del cliente; el servidor no recibe el filtro. `UO.ClearJournalIgnore()` borra todos los filtros de texto agregados. Las entradas que ya se muestran no se restauran cuando se borran.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ocultar nuevas publicaciones que contengan esta frase. - guión directo

**Parámetros y flujo de ejecución:**

- Ocultar nuevas publicaciones que contengan esta frase.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas. - función de guión

**Parámetros y flujo de ejecución:**

- El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Varias llamadas agregan filtros de texto independientes. - clase de guión

**Parámetros y flujo de ejecución:**

- Varias llamadas agregan filtros de texto independientes.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
