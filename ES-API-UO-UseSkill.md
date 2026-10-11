[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.UseSkill(object? arg0);
```

Le pide al servidor que use la habilidad por su nombre. Exactamente un parámetro: skillName. UO.UseSkill("Hiding") intenta ocultar su propio carácter. Si la habilidad necesita un objetivo, selecciónelo con la mira del juego o con anticipación con un comando separado WaitTargetObject.

## Parámetros

- `skillName` - Cadena requerida: el nombre exacto en inglés de la habilidad, como "Ocultar", "Anatomía" o "Meditación". El caso no es importante; los espacios y guiones bajos no se corrigen automáticamente. El número de habilidad, serial, self, la distancia, la notoriedad, maxZ y la espera no se transfieren aquí. [Todos los nombres](ES-Skill-Catalog).

## Valor devuelto

int: 1/true—el cliente aceptó la solicitud; 0/false: nombre desconocido o error local. Esto no es un éxito de habilidad, un crecimiento de habilidad o una señal de sigilo. Para sigilo, lea Hidden(). Puedes escribir if UO.UseSkill("Hiding") {... } o comparar con 1/true. Un argumento faltante o adicional es un error de llamada.

## Comportamiento

- Forma única: UO.UseSkill(skillName). No hay segundos parámetros ni posteriores. La búsqueda, el objetivo y la espera se realizan mediante otros comandos.
- Esconderse y Meditar no requieren que se seleccione otro objeto. No te prepares WaitTargetObject para ellos: la ráfaga restante puede responder a la vista del siguiente forastero.
- La anatomía utiliza un alcance. Llame a UseSkill("Anatomía") y seleccione el personaje con el mouse. Para responder automáticamente, primero ejecuta WaitTargetObject, luego UseSkill: de esta forma no te perderás la respuesta rápida del servidor.
- UseSkill no crea ni borra la cola de destino. Si ha preparado una respuesta, borrela CancelWaitTarget en caso de falla/tiempo de espera. No ejecute otros escenarios de avistamiento al mismo tiempo.
- El envenenamiento, la provocación y otras habilidades de varios pasos requieren un procesamiento separado de objetivos/herramientas adicionales. Un objeto preseleccionado no completa ninguna habilidad.
- El nombre en el diccionario no garantiza el uso sin herramienta. La minería requiere una herramienta; Los hechizos son lanzados por Cast. Las reglas y el éxito los determina el servidor.
- Una solicitud aceptada actualiza TicksSkill. El equipo no espera sigilo, efecto, aumento de habilidades o consumo de cola.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ocultar mediante Ocultación - script directo

**Parámetros y flujo de ejecución:**

- Esconderse es el único argumento. UO.Wait(1000) da tiempo para responder; Hidden lee la bandera recibida. Regresar 1 desde UseSkill no significa que hayas escapado.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomía con un objetivo preparado por separado: función de script

**Parámetros y flujo de ejecución:**

- La anatomía es el único parámetro UseSkill; mobile se refiere a WaitTargetObject. ASC convierte la cadena hexadecimal GetSerial en un número para verificar el rango. 1500: milisegundos de espera en el ejemplo. Finalmente borra la cola restante; Mira el resultado de Anatomía en el juego.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Meditación y observación de maná - Clase de guión

**Parámetros y flujo de ejecución:**

- La meditación se invoca sin ningún propósito. antes de almacenar el maná anterior, 2000 es el período de observación. El crecimiento de maná puede tener otras razones; Esto no es una prueba de meditación ni una promesa de un ritmo fijo de recuperación.

## Habilidades

[Habilidades](ES-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
