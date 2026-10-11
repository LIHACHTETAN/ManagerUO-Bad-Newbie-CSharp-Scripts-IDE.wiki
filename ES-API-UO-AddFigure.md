[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.AddFigure(object? arg0);
```

Agrega una figura local al mapa mundial de ClassicUO y devuelve su ID. La cifra se almacena en el lado del cliente, no se notifica al servidor del juego.

## Parámetros

## Valor devuelto

`int` es el ID positivo de la cifra sumada. `0` se devuelve si los datos de la cifra son incorrectos o la tarjeta se niega a agregarlos. Transfiera el ID recibido a `UO.UpdateFigure` o `UO.RemoveFigure`.

## Comportamiento

- Crea una figura local para `WorldMapGump`. Se admiten líneas, elipses, rectángulos, flechas direccionales y texto. Las coordenadas `fcWorld` siguen la transformación y escala del mapa; `fcScreen` se miden en relación con la ventana del mapa. Se muestran las formas de la faceta seleccionada.

Formato de matriz: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` línea, `1` elipse, `2` rectángulo, `3` flecha direccional, `4` texto. `coord`: pantalla `0` world, `1`. `color` utiliza el orden de bytes `TColor` (`0x00BBGGRR`) de Delphi. Para una flecha con coordenadas mundiales y `x2=0,y2=0`, el punto de partida es el carácter actual. Los `brushColor` y `brushStyle` históricos se adoptan por motivos de compatibilidad; El sombreado visual no garantiza una coincidencia completa con Delphi.

La figura permanece en la colección del cliente hasta que se elimina/purga o finaliza el proceso. Cambiar de faceta sólo oculta figuras que pertenecen a otra faceta.
- Se acepta un mínimo de campos 9. Si falta worldNum, se utiliza la tarjeta actual; sin texto, se toma una cadena vacía. el tipo está limitado a 0..4, coord - 0..1; otros significados dan 0. El worldNum negativo permite la visualización en cualquier faceta. El contador ID se incrementa antes de marcar SetYokoMapFigure, por lo que una pieza rechazada puede dejar un espacio en ID. Colección WorldMapGump estática en progreso; Los scripts habituales de un administrador utilizan un estado de ejecución persistente común.
- brushColor y brushStyle se guardan en la entrada, pero el renderizador actual no los usa. La línea y el rectángulo se dibujan como un contorno; la elipse consta de segmentos 32. La firma del texto se dibuja sólo para kind=4; otros tipos no lo generan. color especifica el contorno en el formato COLORREF 0x00BBGGRR.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Contorno rojo de un rectángulo en el mapa del juego - guión directo

**Parámetros y flujo de ejecución:**

- kind=2 dibuja un contorno rojo. El campo de texto con el valor Área se guarda, pero para este tipo no se dibuja la etiqueta; el texto genera kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2. Una flecha desde un personaje hasta un punto en el mapa del juego: una función de script

**Parámetros y flujo de ejecución:**

- Con coordenadas world y x2=0,y2=0 el origen de la flecha se toma de la posición del personaje cuando se dibuja. El texto con el valor Este para kind=3 no se genera.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3. Crea una línea azul entre dos puntos de la faceta actual. - clase de guión

**Parámetros y flujo de ejecución:**

- Crea una línea azul entre dos puntos de la faceta actual.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
