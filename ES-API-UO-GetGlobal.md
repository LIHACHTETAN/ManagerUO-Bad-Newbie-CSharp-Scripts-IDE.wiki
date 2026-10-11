[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

## Parámetros

- `name` — Nombre en forma abreviada. El caso es importante: "Botín" y "botín" son claves diferentes. Esta no es una ruta de archivo.
- `GlobalRegion` - GlobalRegion - etiqueta de área personalizada, VarName - nombre dentro de ella; ambos se convierten en cadenas. De esta forma, el caso de ambas partes no es importante. Las etiquetas 0 y 1 son válidas, pero NO habilitan el uso compartido entre perfiles y NO seleccionan el almacenamiento del servidor. No utilice el delimitador de control U+001F en estos nombres.
- `VarName` - GlobalRegion - etiqueta de área personalizada, VarName - nombre dentro de ella; ambos se convierten en cadenas. De esta forma, el caso de ambas partes no es importante. Las etiquetas 0 y 1 son válidas, pero NO habilitan el uso compartido entre perfiles y NO seleccionan el almacenamiento del servidor. No utilice el delimitador de control U+001F en estos nombres.

## Valor devuelto

Siempre string: GetGlobal(nombre) devuelve la cadena almacenada o "N/A" si falta la clave. GetGlobal(GlobalRegion, VarName) en realidad devuelve una cadena o "" si está ausente, aunque esté registrado como object?. Este no es bool ni un número recuperado automáticamente.

## Comportamiento

- El formulario corto y el formulario de región son dos almacenes independientes en el estado de ejecución actual. SetGlobal("x", valor) no escribe en GetGlobal(0, "x"). La instantánea incluye ambos almacenes, pero la llamada en sí no guarda el archivo: la escritura en el disco se realiza mediante el mecanismo de guardado del perfil. El otro perfil no recibe automáticamente estos valores. La declaración global var/variable y GList son mecanismos separados.
- Los "N/A" (forma abreviada) y "" (forma regional) retenidos son indistinguibles de la ausencia de un GetGlobal. Para la configuración, seleccione valores válidos distintos del marcador de ausencia o cree una clave de presencia separada. Primero verifique la cadena y luego convierta el número.
- [UO.GetGlobal](ES-API-UO-GetGlobal) · [UO.SetGlobal](ES-API-UO-SetGlobal) · [UO.GListGet](ES-API-UO-GListGet)

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. GetGlobal - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Retraso: manual.delay - nombre; 350/600 - milisegundos. GetGlobal lee la línea, IsNumeric la verifica antes que Val. UO.Wait detiene solo este script. El ejemplo no cambia la velocidad de la red.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. GetGlobal — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Modo: manual y recolectar - etiquetas de diferentes áreas; modo - clave. Al leer MANUAL/MODE se encuentra manual/modo. Sólo el modo Ocultar activa la habilidad Ocultar; SetGlobal por sí solo no hace nada en el juego.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetGlobal - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ReadDelay(nombre, respaldo) se muestra completo: devuelve 350 ms de repuesto para la configuración faltante, no numérica o fuera del rango 50–5000. El ciclo está limitado a tres intentos de espera, no infinito.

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
