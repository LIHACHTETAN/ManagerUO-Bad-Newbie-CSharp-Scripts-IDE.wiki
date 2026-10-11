[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.

## Parámetros

- `ClilocID` - Obligatorio int - ID de un mensaje localizado, no serial de un objeto y no graphic. Por ejemplo, el número de la fila [0] del resultado GetTooltipRec.
- `Params` — Matriz obligatoria<string> de sustituciones en orden ~1_...~, ~2_...~. Se permite un valor escalar: se convierte en una matriz de una cadena. Para una plantilla sin parámetros, puede pasar una cadena vacía. El elemento #number hace referencia a otro cliloc. Los elementos se convierten en cadenas; Es preferible pasar cadenas explícitamente.

## Valor devuelto

string: plantilla traducida con sustituciones de Params. Si no hay ningún cargador cliloc, se devuelve una cadena vacía. Si se desconoce ID, el ClilocLoader cargado devuelve el texto de diagnóstico MegaCliloc: falta con este número y parámetros sustituidos. No devuelve cliloc ID ni un signo de éxito.

## Comportamiento

- Para las propiedades del objeto, primero GetTooltipRec(ObjID): el número de mensaje y el objeto son diferentes ID. Para obtener texto listo para usar de todas las propiedades, use GetTooltip(ObjID).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Plantilla sin comodines - script directo

**Parámetros y flujo de ejecución:**

- ClilocID=1042971 — número de ejemplo; reemplázalo con lo que necesites. Params es una cadena vacía que se pasa como un único valor vacío.
- Para un patrón sin marcadores comodín, un parámetro vacío no cambia el texto. Si la plantilla espera datos, pase una matriz como en el siguiente ejemplo.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Pasar dos valores: función de script

**Parámetros y flujo de ejecución:**

- ClilocID=1042971 es un ejemplo de plantilla. args[0] y args[1] ocupan las posiciones del primer y segundo parámetro.
- La declaración de la variable de índice [1] crea dos elementos: 0 a 1. Utilice la plantilla ID, que espera los parámetros adecuados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Traducir la primera propiedad inmobiliaria - clase de script

**Parámetros y flujo de ejecución:**

- El primer argumento son las propiedades clilocID; el segundo es su conjunto de Params ya preparado.
- Se comprueba la presencia de al menos un registro. Todos los parámetros se reciben del servidor y se transmiten junto con su ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
