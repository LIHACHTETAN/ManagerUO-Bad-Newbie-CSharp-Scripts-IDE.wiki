[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Comprueba si el servidor ha informado del estado activo de la habilidad/hechizo seleccionado. Útil antes de reactivar una habilidad canalizada. No enciende nada, no lanza ni selecciona un objetivo.

## Parámetros

- `SpellName`: el único parámetro requerido: un nombre en inglés del catálogo de hechizos o el ID completo. Por ejemplo, "Confianza" y 402 representan el mismo hechizo Bushido. El caso no es importante; los guiones bajos en el nombre se reemplazan por espacios. También se reconoce la recta numérica. No pases el carácter ID, el elemento type o el número de habilidad.

## Valor devuelto

int: 1 - el servidor informó el estado activo de este ID; 0: ahora no existe tal estado activo. En C# verifica el resultado numérico: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Este es un signo lógico, no el número, tiempo o resultado del último lanzamiento. Nombre desconocido, ID fuera de 1…65535 y ningún estado resultante también proporciona 0.

## Comportamiento

- La lista actualiza el paquete del servidor 0xBF/0x25: habilitar agrega ID, deshabilitarlo lo elimina. Funciona sin ventana gráfica y sin botón de hechizo en la pantalla. Cerrar una ventana guarda el estado; romper la conexión la borra. Responder 0 no prueba que el personaje no pueda lanzar el hechizo. El servidor debería enviar este estado; Esta no es una verificación universal para todos los aficionados. Para curación/recuperación instantánea, un ejemplo de este tipo no confirma un lanzamiento exitoso. Este comando no determina la duración del hechizo, el maná restante, la disponibilidad y el éxito.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Comprobando el estado usando ID - script directo

**Parámetros y flujo de ejecución:**

- 402 - ID Confianza. La variable activa contiene 1 o 0; true es equivalente a 1 aquí. El mensaje describe el estado recibido, no el resultado del intento de transmisión.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. No repetir habilidad activa: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- "Confianza" - lo mismo ID 402. Cast solo acepta el nombre. La solicitud se envía una vez si no hay ningún estado activo; no garantiza el éxito en el servidor. No ejecute este fragmento en un bucle rápido; la respuesta del servidor puede retrasarse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Esperando reconocimiento con límite: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- deletrear - nombre o ID; esperado: true para encender, false para apagar; timeoutMs: límite de espera en milisegundos. Main espera hasta 500 ms con comprobaciones cada 25 ms y no emite nada. La función devuelve true si hay una coincidencia; en caso contrario, false. Ésta es una expectativa limitada de un estado local, no una prueba del motivo de su cambio; El tiempo real puede aumentar si el script está en pausa o bajo carga.

## Hechizos / Hechizos

[Hechizos/Hechizos](ES-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
