[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transfiere todos los artículos adecuados directamente de un contenedor a otro o al suelo. Los elementos se seleccionan mediante graphic y hue; cada pila se transfiere por completo. Se trata de cargar cosas, no de caminar con personajes o de activar interactivamente MassMove.

## Parámetros

- `Container`: número de serie del contenedor de origen, como backpack, "backpack", nombre AddObject o hexadecimal-ID. El contenido ya debe estar descargado. 0 no es una fuente válida; ground no selecciona cosas relacionadas con el personaje. Para una mochila, use backpack en lugar de self.
- `ItemsType` - Elemento gráfico, por ejemplo 0x0EED - oro. Ni ID cosas ni mobile cuerpo. Número negativo o 0xFFFF: todos los tipos. No se acepta máscara de tipo/matriz.
- `ItemsColor` — Tono de cosas. -1 (u otro número negativo) y 0xFFFF - cualquiera; 0 - solo hue 0. Ni serial ni notoriedad.
- `MoveIntoID`: Serie del contenedor de destino o alias del objeto. Para tu mochila - backpack. Para terrenos: el número 0 (también ground/"ground"/UO.Ground()). El origen y el destino deben ser diferentes. -1 no es la abreviatura de backpack en este comando. Self - serial mobile en lugar de reemplazar automáticamente su mochila.
- `X` — Para un contenedor distinto de cero, la posición DENTRO de su goma; -1,-1 deja la ubicación al servidor. En tierra: coordenadas mundiales 0..65535, ambas son obligatorias y no negativas. Ni los píxeles de la pantalla del mundo del juego ni el punto final de la ruta.
- `Y` — Para un contenedor distinto de cero, la posición DENTRO de su goma; -1,-1 deja la ubicación al servidor. En tierra: coordenadas mundiales 0..65535, ambas son obligatorias y no negativas. Ni los píxeles de la pantalla del mundo del juego ni el punto final de la ruta.
- `Z` — Altura del mundo cuando se coloca en el suelo; utilice la altitud real del sitio (rango de protocolo -128..127). En el ejemplo del contenedor, indique 0. Este no es un índice de capa de equipo.
- `DelayMS`: retraso entre solicitudes aceptadas en milisegundos. En realidad, max(GrabDelay, max(0, DelayMS)); También hay una espera después de la última transferencia enviada. 350 no significa elementos 350 y no garantiza la confirmación en 350 ms.

## Valor devuelto

¿Registro object? en realidad devuelve int 1/true si se acepta al menos una solicitud de transferencia; en caso contrario, 0/false. Esto no es una cantidad de elementos ni una garantía de que TODAS las coincidencias se transferirán. Verifique el contenido después de que el servidor responda. Una cancelación de emergencia aborta el trámite y no es necesario regresar false.

## Comportamiento

- Se requieren los ocho argumentos. Una vez se crea una lista de hijos directos del contenedor original; No hay recorrido recursivo. Una vez que una bolsa se incluye en la lista, se mueve como un solo artículo junto con su contenido, en lugar de descomprimirla.
- Toma toda la pila actual de cada partido. Este comando no establece el límite en la cantidad de artículos o unidades; para tales escenarios, consulte [UO.MassMove](ES-API-UO-MassMove). Ignore no se utiliza como filtro adicional para esta muestra.
- Antes de cada acción, vuelve a comprobar que el artículo todavía está en su envase original. La prohibición de anidar un contenedor en sí mismo/descendiente y la falta de disponibilidad del artículo pueden dar lugar a una omisión. Una cola no es una transacción: las acciones ya enviadas no se revierten.
- Si fuente=0, fuente/destino idéntico o tierra con X/Y negativo, devuelve 0 e informa un error. El servidor determina la resolución, el alcance, la capacidad y el resultado final. No realice otras operaciones con elementos elevados al mismo tiempo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Recoge oro de un cofre seleccionado en una mochila - guión directo

**Parámetros y flujo de ejecución:**

- 0x0EED - type oro; -1 a ItemsColor - cualquier hue. -1,-1 después de backpack es la posición automática en el gump, no en el suelo. 350 ms: el retraso mínimo deseado, teniendo en cuenta GrabDelay. Todas las pilas de oro seguidas se toman enteras.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Coloque vendajes en la ubicación especificada de la encía del pecho - función de script

**Parámetros y flujo de ejecución:**

- 0x0E21 - vendajes, no el cuerpo humano. backpack es el origen, el destino es serial del cofre. Todos los partidos están dirigidos a un punto 30,40; el servidor puede fusionar las pilas o ajustar la posición.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Coloque todas las pilas rectas del type seleccionado una al lado de la otra en el suelo - clase de escenario

**Parámetros y flujo de ejecución:**

- itemType especifica el tipo, no la cantidad; todas sus pilas rectas se llevan en una mochila. X+1/Y/Z es un ejemplo de un punto adyacente a la misma altura: para una pendiente/pared, seleccione la coordenada correcta. Se requiere la asignación 0 para el modo mundial. true solo indica una solicitud aceptada, no una mochila liberada.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
