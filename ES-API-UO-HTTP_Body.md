[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.HTTP_Body();
```

Lee el texto de la última respuesta HTTP de este script. Por ejemplo, después de HTTP_Get puedes analizar JSON con la configuración o comparar la respuesta de tu servicio con la cadena esperada. La lectura en sí no va a la red.

## Parámetros

No hay parámetros.

## Valor devuelto

string — texto guardado. Antes de la primera solicitud en este tiempo de ejecución, después de GET en la secuencia y después del error de red: una línea vacía. Una respuesta normal también tiene un cuerpo vacío, por ejemplo HTTP 204. No compare el resultado con true/false como indicación de entrega.

## Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- HTTP_Body solo lee el último búfer: no repite la solicitud, no borra la respuesta y no devuelve datos de otro script. Después del binario GET, use MemoryStream.ToArray() o un archivo almacenado, no este búfer de texto.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Permitir acción solo con el texto esperado: guión directo

**Parámetros y flujo de ejecución:**

- El servicio debe volver a permitir. Otra respuesta, incluida una vacía, da false. El ejemplo simplemente calcula la resolución; no desencadena movimiento ni combate.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Recopile una descripción de dos respuestas: función de script

**Parámetros y flujo de ejecución:**

- Primero, se almacena el nombre de la ruta y luego se solicita una descripción. Sin routeName, el segundo GET reemplazaría la primera respuesta.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3. Separar flujo binario del búfer de texto - clase de script

**Parámetros y flujo de ejecución:**

- Después de GET con System.IO.MemoryStream, los bytes están en la secuencia y HTTP_Body está vacío. Esta regla también se aplica a una respuesta binaria correcta; El texto vacío no significa que no haya bytes.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
