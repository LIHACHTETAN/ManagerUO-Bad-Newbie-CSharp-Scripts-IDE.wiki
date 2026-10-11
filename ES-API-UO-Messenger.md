[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.Messenger(object? arg0);
```

Crea un objeto para notificaciones de texto y recibir mensajes de Telegram, Discord o Viber. Por ejemplo, el script podría señalar el final de la recopilación de recursos o comprobar si hay una solicitud de detención de un usuario previamente especificado. La creación de un objeto aún no conecta el bot y no envía nada.

## Parámetros

- `provider` - string: "telegrama", "discordia" o "viber"; El caso no es importante. Otros valores provocan un error.

## Valor devuelto

Objeto Messenger. Esto no es bool ni ID. ID los mensajes, remitentes y chats en este objeto son siempre string: compárelos con cadenas, no los convierta mediante Convert.ToInt32/Convert.ToDouble.

## Comportamiento

- `Provider() → string`; `Connected() → 1/0` (true/false): Proveedor y resultado de la última verificación de autorización. Connected no garantiza la disponibilidad de Internet en este segundo.
- `Connect(token) → null`: verifica el token del bot; `ConnectFromFile(path) → null`: Lee el token UTF-8 del archivo hasta 1024 bytes. La ruta relativa se calcula a partir de la carpeta de script actual. La reconexión requiere Disconnect. Los errores pueden detectarse mediante Try/Catch.
- `Disconnect() → null`: detiene la recepción local, borra el token y los cursores; el objeto se puede volver a conectar. `Dispose() → null`: cierra el objeto por completo.
- `SendMessage(text, recipient) → string`: ID mensaje recibido. Parámetros: chat de texto y cadenas ID Telegram, canal ID Discord o ID Suscriptor de Viber. Límites de longitud: 4096/2000/7000 respectivamente; también Viber JSON ≤30000 bytes. Está prohibido el texto en blanco. Discord no crea menciones de todos/roles.
- `WatchChannel(channelId) → null`: Discord, recuerda el último mensaje actual y lee solo los siguientes. `WatchChannel(channelId, afterMessageId) → null`: comienza después de la cadena dada ID; "0" incluye el historial. Hasta 32 canales por objeto.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 tiempo de espera. Rango 0..20 segundos; una matriz vacía significa que no hay mensajes de texto disponibles. Telegram usa sondeo long, Discord sondea los canales seleccionados, Viber lee la cola de webhook. La solicitud de red puede tardar hasta 30 segundos.
- Cada MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Es posible que una publicación de Telegram de un canal no tenga SenderId. No se devolverán archivos adjuntos, eventos que no sean de texto y mensajes de Discord de bots.
- `RetryAfter() → int`: cuántos segundos esperar después de limitar el servicio. Antes de que expire este período, las nuevas solicitudes HTTP no se ejecutan. El envío después de un error no se repite automáticamente: es posible que el servidor ya haya recibido el mensaje.
- `StartReceiver(localPort, publicHttpsUrl) → int`: solo Viber; puerto 1..65535, devuelve el puerto local ocupado. La dirección pública HTTPS debe terminar con /viber/ y reenviar POST a 127.0.0.1:port/viber/ con el cuerpo original y el encabezado de firma por adelantado. El método registra un webhook con Viber.
- Necesita un token de bot, no una contraseña de cuenta personal. Telegram con un webhook existente se rechaza sin eliminarlo. Discord requiere permisos de lectura/envío del canal y MESSAGE_CONTENT para texto accesible; Viber envía a usuarios suscritos.
- Recibir guarda el cursor solo después de analizar toda la pila. Telegram/Discord devuelve hasta 100 entradas por solicitud; llame a Recibir nuevamente para paquetes posteriores. Discord sin el segundo argumento WatchChannel se salta la vieja historia.
- Viber verifica el HMAC-SHA256 del cuerpo fuente. Cola: los mensajes 100 repetidos ID se almacenan para las últimas entregas 2048; el desbordamiento proporciona HTTP 503 para reintentar por servicio. Necesita un proxy HTTPS con longitud de contenido; Las solicitudes fragmentadas en la entrada local se rechazan.
- El token no se registra en el perfil de Connect, el texto de error ni el historial de argumentos. Utilice ConnectFromFile para evitar almacenarlo en variables de script visibles para el depurador. No publique archivos token.
- Crea un objeto dentro de un procedimiento. No más de 32 al mismo tiempo; Usar/Desechar lo libera antes. Cuando un script se completa, falla o se detiene, todos sus objetos de mensajería se cierran. Cerrar el receptor de Viber no elimina el webhook del servicio.
- Esta es una interfaz de texto: no ejecuta el texto recibido como código y no conecta cuentas de juegos. Las condiciones para confiar en el remitente las establece el propio script.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Telegram: notificación después de completar el trabajo - guión directo

**Parámetros y flujo de ejecución:**

- Coloque telegram-token.txt al lado del script, reemplace 12345678 con su chat ID. El ejemplo envía una notificación y devuelve la cadena ID; recibir una respuesta del servidor no confirma la lectura humana.
- Necesitas tu propia configuración de bot. Los ejemplos se prueban con respuestas de pruebas locales; no fueron enviados a usuarios reales.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord: Detener solicitud del usuario seleccionado - Función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ingrese a su canal y ID remitente permitido. true significa que este cheque recibió el texto stop de él; el ejemplo en sí no detiene el movimiento. Este resultado se puede utilizar en su propia condición de ciclo de trabajo.
- Necesitas tu propia configuración de bot. Los ejemplos se prueban con respuestas de pruebas locales; no fueron enviados a usuarios reales.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3. Cargar la configuración del receptor desde el archivo JSON - clase de script

**Parámetros y flujo de ejecución:**

- System.Text.Json lee el puerto local/publicUrl. El token se almacena en un archivo local independiente; Los despachos reales no se realizan en este ejemplo. Se marca SenderId de confianza, no texto entrante arbitrario.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
