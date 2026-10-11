[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetProfile(object? arg0);
```

Lee la descripción del carácter público que envía el servidor para la ventana Perfil. Útil para leer notas o buscar texto en la descripción del personaje seleccionado. Estas no son configuraciones de perfil de administrador.

## Parámetros

- `serial` — Serie de caracteres: un número, una cadena con ID 0x... o un selector de objetos como "self" o "lasttarget". Este no es un tipo de cuerpo, un nombre de archivo ni un perfil de administrador.

## Valor devuelto

string — texto de la descripción principal, sin título ni firma. La descripción vacía es legal; También es posible obtener un resultado en blanco si no hay respuesta en 3 segundos. Esto no es true/false. Se envía una solicitud en cada llamada; si la descripción ya está guardada en la sesión, se devuelve inmediatamente, incluido un borrador de la ventana abierta. Esto no es garantía de una nueva respuesta del servidor.

## Comportamiento

- La descripción y su borrador pertenecen a la sesión. Cerrar la ventana del juego los guarda sin publicarlos, abrirlos restaura la ventana de Perfil. Al cerrar explícitamente su propio perfil, se envía el texto modificado una vez; el texto de otra persona no se envía. La nueva respuesta del servidor reemplaza los datos antiguos; desconectar la conexión los borra. GetProfile no edita nada por sí mismo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Aplicación directa - guión directo

**Parámetros y flujo de ejecución:**

- "self" - descripción de tu personaje; no configuración de cuenta. Se muestra el texto recibido del servidor o ya guardado en la sesión.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Condición de juego - función de escenario

**Parámetros y flujo de ejecución:**

- Requiere lasttarget existente. FindText busca la palabra "Sanador" que distingue entre mayúsculas y minúsculas en texto libre. Si hay una coincidencia, AddObject guarda el serial seleccionado con el nombre healerNote. Esta es una nota de usuario, no una prueba de profesión NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La función completa HasPublicNote se detalla a continuación. Prueba la existencia de un objeto y una subcadena y devuelve true/false. "Gremio" - texto de demostración; una respuesta vacía no confirma la ausencia de dicho registro en el servidor.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
