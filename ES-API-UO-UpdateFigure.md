[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Reemplaza la descripción de una figura de mapa local existente.

## Parámetros

- `FigureID` - int ID en estado. MapFigures recibido por AddFigure. Desconocido ID da 0.
- `figure` — Matriz o cadena con |: [tipo,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,texto]. Primeros campos numéricos 9 mínimos; worldNum es el mapa actual de forma predeterminada, el texto está vacío de forma predeterminada.
- `figure[0] (kind)` - el tipo debe ser 0..4, coord - 0..1, FigureID - positivo. WorldMapGump.SetYokoMapFigure devuelve 0 cuando se violan estos límites.
- `figure[1] (coord)` - el tipo debe ser 0..4, coord - 0..1, FigureID - positivo. WorldMapGump.SetYokoMapFigure devuelve 0 cuando se violan estos límites.

## Valor devuelto

Indicador numérico int: 1: el análisis se realizó correctamente y se puenteó. SetMapFigure devolvió un resultado distinto de cero, después de lo cual se actualizó el registro; 0 - no ID, error en el campo de texto numérico/estructura o error en el puente.

## Comportamiento

- TryMapFigureArg acepta Array o |string. Los primeros campos 9 se convierten; El texto numérico se verifica con TryStr2Int. Vista no compatible/notación corta: 0, otros errores de conversión de vista pueden romper el script.
- Si el puente falla, la entrada de tiempo de ejecución existente no se reemplaza. Si tiene éxito, guarda SerializeMapFigure con 10 campos numéricos y texto. La figura es sólo local, no un elemento del servidor.
- tipo: 0 línea, 1 elipse (32 segmento de contorno), 2 contorno de rectángulo, 3 flecha, 4 texto. coord=0 — coordenadas mundiales con conversión al mapa, coord=1 — píxeles relativos al área de dibujo del mapa. x1/y1 y x2/y2 - extremos/límites; para la flecha mundial x2=y2=0 establece el comienzo del Jugador y la meta de x1/y1. color: 0x00BBGGRR (byte bajo rojo), color de contorno. brushColor/brushStyle se guardan, pero el render no los lee: no hay relleno. worldNum<0 se muestra en cualquier mapa; de lo contrario, solo en el especificado. El texto se dibuja en el primer punto (+3 píxeles para formas que no son de texto) en la fuente del mapa, no en el color del contorno.
- WorldMapGump almacena imágenes en el diccionario estático del proceso. Los scripts/chat/macros regulares de un mundo/perfil usan un GetPersistentState común y un contador ID; Los procesos de Individual Manager no comparten dibujos. World.Clear/YokoScripts.Clear y el estado de carga del perfil no borran ni restauran este diccionario (el cargador solo restaura UserStatics). Por tanto, los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso, teniendo en cuenta worldNum; el nuevo estado puede volver a enfatizar un dibujo ID ya existente. ClearFigures borra explícitamente los dibujos y los registros del estado actual. Éxito: escritura/eliminación de datos, no prueba de visualización.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Reemplaza la descripción de una figura de mapa local existente.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- TryMapFigureArg acepta Array o |string. Los primeros campos 9 se convierten; El texto numérico se verifica con TryStr2Int. Vista no compatible/notación corta: 0, otros errores de conversión de vista pueden romper el script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si el puente falla, la entrada de tiempo de ejecución existente no se reemplaza. Si tiene éxito, guarda SerializeMapFigure con 10 campos numéricos y texto. La figura es sólo local, no un elemento del servidor.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
