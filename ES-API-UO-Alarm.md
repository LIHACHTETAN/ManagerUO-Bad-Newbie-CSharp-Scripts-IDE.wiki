[Українська](API-UO-Alarm) · [Русский](RU-API-UO-Alarm) · [English](EN-API-UO-Alarm) · [Deutsch](DE-API-UO-Alarm) · [Français](FR-API-UO-Alarm) · [Italiano](IT-API-UO-Alarm) · [Español](ES-API-UO-Alarm) · [繁體中文](ZH-TW-API-UO-Alarm) · [日本語](JA-API-UO-Alarm) · [한국어](KO-API-UO-Alarm)

# UO.Alarm

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Alarm();
```

Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Ejecutar en una línea separada. Esto no es bool ni una confirmación de que el usuario vio el mensaje.

## Comportamiento

- Sólo se registra el formulario UO.Alarm() sin parámetros. Para su propio texto, utilice UO.Print(text).
- El comando no reproduce ningún sonido, no muestra ningún icono ni activa una ventana. El mensaje sigue siendo local: no se envía al chat del juego.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Marque el diario - guión directo

**Parámetros y flujo de ejecución:**

- No hay parámetros; La palabra Alarm aparece en el registro del sistema.

```csharp
UO.Alarm();
```

### 2. Advertir cuando la salud es baja: función de script

**Parámetros y flujo de ejecución:**

- Alarm no tiene una opción de texto. Life devuelve el número HP; Print agrega una descripción clara del motivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Marcar resultado de búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 0x0EED - tipo dorado, -1 - cualquier color, backpack - mochila. Alarm se llama solo cuando se encuentra serial; No pongas esa llamada en un bucle sin demora.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
