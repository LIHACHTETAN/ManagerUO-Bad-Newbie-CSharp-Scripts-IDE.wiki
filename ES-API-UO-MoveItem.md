[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transporta un artículo/pila específico mediante serial: capturado y arrojado a un contenedor o al suelo.

## Parámetros

- `id` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `item` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `amount`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. El valor predeterminado es 0.
- `targetContainer` — Serie del contenedor o nombre del conjunto AddObject; backpack/self/my elige una mochila, receiving/catchbag - SetCatchBag, y sin ella una mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona explícitamente tierra; -1—el mismo selector de mochila. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `container` — Serie del contenedor o nombre del conjunto AddObject; backpack/self/my elige una mochila, receiving/catchbag - SetCatchBag, y sin ella una mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona explícitamente tierra; -1—el mismo selector de mochila. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `x` — Con un contenedor — X en el gump, predeterminado 65535 (automático). Cuando está en tierra: mundo X, personaje predeterminado X.
- `y` — Y en el gump o mundo Y; El valor predeterminado es 65535 para contenedor o el carácter Y para tierra.
- `z` — Altura, por defecto 0 en un contenedor o Z de un personaje en el suelo.
- `timeout` — Séptimo argumento: espera máxima en ms, valor predeterminado 1000; un valor negativo equivale a 0. Solo se usa con el octavo waitConfirmation=true.
- `waitConfirmation` — Octavo argumento: true/1 incluye la expectativa de un cambio observado en el mundo; false/0 (predeterminado) devuelve el resultado de enviar una solicitud.

## Valor devuelto

int 1: el cliente aceptó la solicitud de captura y reinicio; 0: no se pudo completar la solicitud. Cuando waitConfirmation=true se requiere adicionalmente un cambio observable en el contenedor/coordenadas o una disminución en la pila original. Este no es el serial de la nueva pila ni el número de elementos transferidos. El servidor puede negarse a funcionar.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se admiten argumentos de todas las longitudes desde 1 hasta 8. Dado x, puede omitir y/z: para ellos se utilizan los valores predeterminados descritos.
- El nombre del destino conocido se resuelve antes de la captura. Para tierra, use ground/0 explícitamente; un error tipográfico en el nombre no debería tirar el artículo al suelo.
- El artículo puede estar en un cofre, bolso o mochila: ground establece el destino en el suelo, independientemente del contenedor original. El primer argumento especifica el serial del artículo en sí, no el cofre o type. El equipo realiza el tackle por sí mismo; No es necesario agarrar primero el elemento con el mouse.
- Cuando se activa DropCheckCoord, se rechaza el vertido al suelo más allá de dos celdas. El servidor comprueba además la disponibilidad de espacio. X/Y son celdas de mapa, no píxeles de goma; Z: altura de la superficie seleccionada, incluido el negativo. Para un contenedor, X/Y sigue significando la ubicación dentro de su goma.
- La espera de confirmación utiliza el estado del mundo del cliente: para una pila parcial - una disminución en la cantidad, para una totalidad - un contenedor, para el suelo otro X/Y/Z. Dentro del contenedor, esta expectativa no confirma la ubicación exacta del gump; La desaparición/fusión de pilas puede complicar la verificación.
- Esto no es una confirmación de una transacción separada ID. Si el artículo ya estaba en el mismo contenedor, hacer coincidir el contenedor no prueba un nuevo movimiento dentro del gump.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Todo el artículo de la mochila es un guión directo.

**Parámetros y flujo de ejecución:**

- botín - nombre AddObject; Falta cantidad e igual a 0, el destino es mochila.
- Se transfiere un elemento/pila, no todos los elementos de un tipo determinado.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2. Parte de la pila a una ubicación específica del cofre: función de script

**Parámetros y flujo de ejecución:**

- cantidad=10 unidades de una pila, cofre es el nombre del contenedor, x/y=60/70 dentro del gump, z=0.
- La cantidad no tiene el valor de "diez pilas" adoptado por MassMove.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3. La tierra bajo el personaje es una clase de escenario.

**Parámetros y flujo de ejecución:**

- ground selecciona explícitamente la tierra; Los X/Y/Z que faltan se toman del personaje.
- Para otro punto, pase sus coordenadas mundiales, teniendo en cuenta el rango y DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4. Del cofre al suelo junto al personaje - guión directo

**Parámetros y flujo de ejecución:**

- ground_item: guardado serial del elemento seleccionado en un cofre abierto. El cofre original no se pasa como un parámetro separado. cantidad=0 toma toda la pila; por ejemplo, 10 ocupará hasta diez unidades de esta pila.
- ground selecciona claramente el terreno. x/y — coordenadas absolutas de la celda situada una celda a lo largo de X del carácter; z se toma del carácter y es adecuado si la superficie adyacente está a la misma altura. En una escalera, mesa u otro piso, establezca el Z real de la superficie deseada.
- sent=1 significa enviar una solicitud por parte del cliente; sin el octavo parámetro, no se espera la confirmación del servidor. El valor 0 significa que la solicitud falló. Esta es la bandera numérica int 1/0: cheque enviado != 0 o enviado == 0; la comparación con bool no es válida.
- Para restablecer directamente a tus pies, UO.MoveItem('ground_item', 0, 'ground') es suficiente: las tres coordenadas se tomarán del personaje. Para colocarlo dentro de un cofre, en lugar de ground, especifique serial/el nombre del cofre y las coordenadas de su gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Solicitar confirmación observable: función de script

**Parámetros y flujo de ejecución:**

- timeout=1500 ms se usa porque waitConfirmation=true. x/y=-1 — lugar automático.
- 0 puede indicar un tiempo de espera para una solicitud que ya se ha enviado. No repita la transferencia a ciegas; Primero verifique el estado actual del artículo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
