[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Muestra una línea local en la ventana del juego y registra una visualización aproximada del diseño especificado. Útil para mensajes de diagnóstico de script distinguibles.

## Parámetros

- `TextColor`: color del texto en formato 0xRRGGBB, no UO hue. El canal alfa no se utiliza. Ejemplo 0xFF8800 - naranja; el motor selecciona el color más cercano de la paleta UO.
- `BGColor` - Número negativo - fondo predeterminado; no negativo - RGB 0xRRGGBB. El fondo solicitado se escribe en la salida de IDE, pero no se dibuja un rectángulo de color separado detrás de la línea en la ventana del juego.
- `FontSize` — Tamaño solicitado en puntos: el valor <= 0 se reemplaza por 10, luego se aplica el rango 4..72. El número de fuente del juego se calcula como un número entero como (tamaño + 1) / 3; No hay un tamaño de escritorio exacto en la ventana del juego.
- `FontName`: nombre de la fuente para escribir información de diseño en la salida IDE. Se eliminan los espacios en blanco alrededor de los bordes; valor vacío significa Consolas. Este comando no carga una fuente arbitraria de Windows en la ventana del juego.

## Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

## Comportamiento

- Se requieren los cinco argumentos: Texto, TextColor, BGColor, FontSize, FontName. El texto es visible localmente; en IDE se guarda adicionalmente el diseño solicitado. El color de fondo y el nombre de la fuente son señales de diseño y no se garantiza que se reproduzcan exactamente. ConColor no cambia el RGB pasado explícitamente.
- El mensaje va al área inferior izquierda de la ventana del juego y al registro local. Hay una copia disponible en la salida IDE. En el registro general del manager, habilita el filtro de mensajes de script: la entrada está disponible sin la ventana del juego. El filtro de mensajes del sistema del servidor no selecciona dichos registros. El paquete de voz de la red no se envía. Para la inscripción sobre la cabeza hay UO.CharPrint.
- [UO.Print](ES-API-UO-Print) · [UO.CharPrint](ES-API-UO-CharPrint) · [UO.ClientPrintEx](ES-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](ES-API-UO-AddToSystemJournalEx)

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.AddToSystemJournalEx - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Mensaje naranja, fondo predeterminado - 1, tamaño 12: esto hace que la fuente del juego sea 4. Consolas se almacena en la información IDE. El color puede variar del RGB exacto debido a la paleta del juego.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un valor BGColor positivo de 0x112233 almacena la solicitud en segundo plano en IDE. Para FontSize=0 se usa 10, el FontName vacío se convierte en Consolas. En la ventana del juego, el fondo no se pinta de acuerdo con este parámetro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ReportCount es un procedimiento completamente declarado. Solo informa cambios en cantidad, seleccionando verde RGB para aumentar y rojo para disminuir. Devuelve una nueva cantidad para la siguiente comparación; el resultado pertenece a ReportCount, no a AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
