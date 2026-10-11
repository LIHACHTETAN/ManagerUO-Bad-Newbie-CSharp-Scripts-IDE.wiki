[Українська](API-UO-UOAMessage) · [Русский](RU-API-UO-UOAMessage) · [English](EN-API-UO-UOAMessage) · [Deutsch](DE-API-UO-UOAMessage) · [Français](FR-API-UO-UOAMessage) · [Italiano](IT-API-UO-UOAMessage) · [Español](ES-API-UO-UOAMessage) · [繁體中文](ZH-TW-API-UO-UOAMessage) · [日本語](JA-API-UO-UOAMessage) · [한국어](KO-API-UO-UOAMessage)

# UO.UOAMessage

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UOAMessage(object? arg0);
```

Imprime un mensaje local en ClassicUO con hue configurado en UO.FontColor. Adecuado para notificaciones de script sobre inventario, estado de ruta o finalización de etapa.

## Parámetros

## Valor devuelto

void: No devuelve texto, índice de registro ni true/false. La llamada realiza una salida local; No se devuelve ninguna confirmación de visualización.

## Comportamiento

- Utiliza el estado.FontColor del tiempo de ejecución actual, originalmente 0x03B2. La grabación pasa por el área inferior de mensajes y el registro del cliente, así como por la salida IDE.
- No envía voz al servidor, no genera una ventana emergente, no envía un mensaje a otro jugador. El UO.Print normal tiene su propio color.
- Para el color de un mensaje sin cambiar de estado.FontColor puedes usar UO.Print(text,color).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Alerta de inventario destacado: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- 0x0021 — índice hue; El tono final depende de la ficha de tonos del cliente. El mensaje es visible localmente; no lo dice el personaje.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Procedimiento general de notificación de color: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Aviso completo acepta texto y hue. El último hue instalado permanece para el próximo UOAMessage de este tiempo de ejecución. No hay FontColor() incorporado para leer aquí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Volver al color base conocido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x03B2: valor inicial FontColor del nuevo tiempo de ejecución. Finalmente devuelve exactamente la base seleccionada en el manejo normal de finalización/error; no restaura el valor anterior desconocido.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
