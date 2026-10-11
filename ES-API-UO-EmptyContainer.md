[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado. El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente, aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la mochila del personaje actual.

## Parámetros

- `delay` — Primer parámetro requerido: retraso entre transferencias, en milisegundos. Por ejemplo 350 - 0,35 segundos. Se utilizan valores enteros; los negativos se reducen a 0. GrabDelay no se agrega por separado a este retraso. La última pausa se guarda para que la siguiente línea no supere la última solicitud.
- `source` — Segundo parámetro opcional: serial del contenedor de origen, una cadena numérica/hexadecimal o el nombre del objeto guardado. Se admiten lastobject, lastcontainer, lasttarget, último cadáver, backpack/my. Si falta el parámetro o es igual a 0, aparece una cruz. Seleccione un artículo contenedor o un cadáver; Esc cancela la acción.
- `destination`: el tercer parámetro opcional es serial o el nombre guardado del contenedor de destino. backpack/self/my selecciona la mochila del personaje. receiving/catchbag seleccione el contenedor SetCatchBag instalado (o mochila si no está instalado). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos si se resuelven en un contenedor accesible. Un alias desconocido o no establecido genera un error. Si no se especifica el parámetro, se utiliza la mochila; la configuración del contenedor receiving no cambia esta elección. El destino debe existir y ser diferente del origen. Ground/0 no es un contenedor de destino válido aquí.

## Valor devuelto

int: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para cada artículo directo seleccionado; 0 cuando el origen está vacío, el alcance se cancela, el destino es incorrecto, se agota el tiempo de espera de descarga o se produce un error de envío parcial/completo. Este es el resultado de las solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

## Comportamiento

- Formas exactas: EmptyContainer(retraso), EmptyContainer(retraso, origen), EmptyContainer(retraso, origen, destino). En el chat del juego con el prefijo estándar: ,emptycontainer 350; del guión: UO.EmptyContainer(350).
- Al apuntar, el comando espera la selección, cancelación o parada de emergencia. El cliente continúa actualizando la imagen y la red. Esc no envía ningún acarreo, no utiliza el objeto antiguo y devuelve 0. Si otra vista reemplaza esta selección, la acción también se cancela.
- Si el contenido aún no se ha descargado, el cliente abre la fuente y espera hasta 3000 ms para que el servidor responda. El contenido que está oculto al cliente no se puede transferir sin obtener los datos del servidor. Un cofre inaccesible/demasiado lejos o una prohibición de servidor resultarán en una falla en lugar de seleccionar otro contenedor.
- Después de recibir los datos, se crea una lista de elementos directos. Cada pila se migra en su totalidad, con una solicitud de captura y restablecimiento a la vez. The enclosed bag is carried entirely; its contents are not searched separately. Los elementos nuevos agregados posteriormente no se incluyen en la lista actual.
- Antes de cada pedido, se vuelve a comprobar que el artículo aún se encuentra en su envase original. No se puede anidar un contenedor dentro de sí mismo o de su propio hijo. Si el cursor está ocupado por otro elemento, el comando no lo restablece en su nombre.
- Un contenedor de destino faltante no se reemplaza por una mochila. Un resultado de 1 no significa que el servidor haya aceptado todas las acciones: si es necesario, verifique el contenido después de actualizar el servidor. Una parada de emergencia interrumpe la espera; Las acciones ya enviadas no se revierten.
- Un nombre almacenado desconocido o un formato de argumento no válido provoca un error API en lugar de un retorno 0. Distinga esto de un objeto serial perdido válido: para esto, la operación devuelve 0.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Seleccione un cofre o cadáver con mira y transfiéralo a la mochila - guión directo

**Parámetros y flujo de ejecución:**

- El único parámetro delay=350 especifica el intervalo 350 ms. Falta la fuente, por lo que aparece la mira.
- También falta el destino: el contenido va a la mochila del personaje. Elija el contenedor/cadáver en sí, no solo un elemento dentro de él.
- enviado recibe 1 o 0. El significado de 0 combina cancelación, vacío y fracaso; Consulte también la revista para obtener más detalles.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. De un cofre famoso a una mochila sin alcance - función de script

**Parámetros y flujo de ejecución:**

- retraso=350; La fuente es el serial real del cofre, reemplaza el ID aproximado por el tuyo. La vista no aparece.
- El tercer parámetro no está especificado, por lo que destino=backpack. Todos los tipos de artículos directos y pilas completas se incluyen en el traspaso.
- Print muestra el resultado del envío del cliente, no la cantidad de elementos ni la confirmación del servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3. Entre dos contenedores seleccionados - clase de script

**Parámetros y flujo de ejecución:**

- AddObject con un parámetro le solicita que seleccione un objeto y guarda su nombre. Las dos selecciones se realizan secuencialmente.
- Ud. EmptyContainer delay=350; fuente=fuente_bolsa; destino=bolsa_destino. El tercer parámetro especifica un bolso específico en lugar de una mochila.
- Los nombres deben hacer referencia a contenedores diferentes. El AddObject cancelado elimina el significado anterior de su nombre, por lo que la bolsa vieja no se usa accidentalmente.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4. Desde el último contenedor abierto hasta un cofre determinado: guión directo

**Parámetros y flujo de ejecución:**

- delay=500 - intervalo de medio segundo. source=lastcontainer: el último contenedor abierto por el servidor en este cliente.
- destino - ID explícito de tu pecho; reemplace el ejemplo. lastcontainer y lastobject tienen significados diferentes: el último contenedor abierto y el último objeto utilizado.
- Antes de comenzar, asegúrese de que la última fuente que abrió fue la que necesita. El carry no abre sus bolsas anidadas de forma recursiva.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5. Seleccione una fuente visualmente, especifique el destino de antemano - función de script

**Parámetros y flujo de ejecución:**

- retraso=350; source=0 llama específicamente al alcance, manteniendo la capacidad de pasar un tercer parámetro.
- destino=almacenamiento apunta a un cofre previamente guardado. Una vez que selecciona una fuente, el contenido se transfiere allí.
- Esc devuelve enviado=0 sin envolver. Si el almacenamiento es desconocido o no existe, no se selecciona automáticamente otro contenedor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
