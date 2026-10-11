[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Carga datos en HTTP/HTTPS. Adecuado para leer configuraciones de su servicio o recibir un archivo; no gestiona la conexión del juego ni ejecuta el código descargado.

## Parámetros

- `URL` - Requerido string: dirección completa http:// o https://. Reemplace ejemplo.com con la dirección de su servicio. El juego y el servidor del juego no son necesarios para esta solicitud; Se utiliza la conexión de red normal del proceso y no el perfil de proxy del juego.
- `LStream` es un estándar opcional .NET System.IO.Stream, grabable: por ejemplo, nuevo System.IO.MemoryStream() o System.IO.File.Create(ruta). Sin él o con 0/null el texto dice HTTP_Body(). El hilo recibe los bytes originales. Para una secuencia buscable, el contenido anterior se restablece a cero y la posición antes y después de la escritura se convierte en 0; El hilo no buscable recibe una escritura en la posición actual. Crear FileStream a través de File.Create anula el archivo inmediatamente; el directorio principal debe existir. Un argumento inapropiado o una secuencia de solo lectura se rechaza antes de la solicitud.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; el resultado no se puede utilizar como bool, ID o número de bytes. HTTP_Body() lee el texto después de una solicitud normal, los datos binarios se leen del flujo transmitido.

## Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- GET sin hilo actualiza texto y encabezados. GET con flujo escribe bytes, borra HTTP_Body y guarda encabezados. Incluso una respuesta vacía/error de red reemplaza el contenido de la transmisión con datos vacíos: para guardar el archivo antiguo, primero descárguelo a MemoryStream y verifique los datos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer JSON-configuración con verificación de rango - script directo

**Parámetros y flujo de ejecución:**

- ejemplo.com - dirección de demostración; reemplázalo por el tuyo. System.Text.Json lee el cuerpo de la respuesta y solo acepta el número entero minMana de 0 a 100. Un JSON vacío/no válido proporciona el valor predeterminado 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. Verifique los bytes binarios antes de guardar el archivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se transmite el sistema estándar.IO.MemoryStream. Recibe los bytes originales de la respuesta; HTTP_Body queda vacío. El download.bin existente se reemplaza solo después de recibir datos que no estén vacíos. Verificar la longitud no prueba que el contenido sea correcto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. Descargue la respuesta binaria directamente en FileStream - clase de script

**Parámetros y flujo de ejecución:**

- System.IO.File.Create crea o anula inmediatamente un archivo; GET escribe los bytes originales. Si la respuesta está vacía, el archivo permanecerá vacío. Para guardar la versión anterior, primero use MemoryStream como en el script anterior. El uso cierra la transmisión.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
