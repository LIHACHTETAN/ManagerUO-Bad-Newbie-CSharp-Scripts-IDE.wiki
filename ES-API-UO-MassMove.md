[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activar MassMove, arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor de origen. Otros elementos de este tipo de la misma fuente siguen automáticamente. El tercer parámetro es TYPE/Gráfico, no el ID del elemento. Todos los formularios incluyen espera de la primera transferencia manual; el destino explícito especifica adónde irá.

## Parámetros

- `delay`: el primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa 0,35 segundos. Con 0 no se envía más de un siguiente acarreo por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere una notación UO.MassMove() clara.
- `quantity`: el segundo parámetro es el límite TOTAL de artículos individuales (artículos), incluida la primera transferencia manual. Una pila/pila se considera un artículo, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas enteras o 50 artículos individuales. La pila NO se divide en este límite. 0 o ningún parámetro: todos los elementos adecuados. No se permiten valores negativos.
- `type` - El tercer parámetro es el código de tipo de artículo (Gráfico/Tipo), el número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 o ausencia determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `destination`: el cuarto parámetro es el propósito. La serie del cofre (número/cadena hexadecimal) o el nombre almacenado AddObject selecciona el contenedor; X/Y es un lugar dentro de su ventana. backpack, self y my seleccionan la mochila del personaje actual, también con coordenadas dentro de la mochila. ground o 0 selecciona tierra: X/Y/Z - posición absoluta en el mapa, los tres parámetros son obligatorios. lastcontainer — último contenedor abierto; lastobject, lasttarget, lastcorpse, finditem, laststatus son válidos si apuntan a un contenedor disponible. receiving y catchbag seleccionan el contenedor SetCatchBag instalado, y si no está instalado, la mochila. self/my aquí significa la mochila, aunque GetX(self) lee la posición del personaje. Los nombres se comparan sin distinguir entre mayúsculas y minúsculas; un nombre desconocido o aún no establecido genera un error en lugar de dejar caer el artículo al suelo. Sin destino, la ubicación se recuerda desde el primer reinicio manual: puedes poner la muestra dentro del contenedor o en el suelo. Para la Tierra, se recuerda el mundo X/Y/Z del primer reinicio.
- `x` — Quinto parámetro. Para un contenedor, la coordenada dentro del contenedor; -1 o 65535 significa colocación automática. Para tierra, la coordenada absoluta del mapa, de 0 a 65535. Para un formulario sin X/Y/Z, -1 se usa en un contenedor explícito.
- `y` — Sexto parámetro. Para un contenedor: la coordenada dentro del contenedor, -1/65535 para ubicación automática; para el terreno: la coordenada absoluta del mapa 0..65535. Para un formulario sin coordenadas en un contenedor explícito, utilice -1.
- `z`: el séptimo parámetro es la altura de destino, número entero -128..127. El contenedor suele contener 0; en el suelo indican la altura real. En forma abreviada, la altura y X/Y se toman de la transferencia manual.

## Valor devuelto

void: sin valor. Activar MassMove significa habilitar la espera de transferencia manual. La línea total informa la cantidad de artículos individuales para los cuales se enviaron solicitudes, incluido el primero. Una pila se considera un artículo; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

## Comportamiento

- Se registran formularios con argumentos 0, 1, 2, 3, 4 y 7. X/Y/Z se especifican solo juntos. No se admiten formularios con argumentos 5, 6 o 8. Orden: retraso, cantidad, type, destino, x, y, z.
- Active el modo ANTES de captura del mouse. La primera transferencia manual se considera un elemento: la pila de 1000 se transfiere por completo y consume solo un espacio del límite 50. El modo habilitado requiere pilas completas sin un diálogo dividido. Si se tomó parte de la pila antes de la inclusión, se rechaza la transferencia: se devuelve la parte y se comienza de nuevo.
- Una activación se refiere a una transferencia manual. Después de seleccionar una muestra, el modo de selección se apaga; la cola restante se procesa automáticamente. Una llamada normal a MoveItem desde otro script no cuenta como selección de muestra manual.
- Se compara el tipo de gráfico. El color no se filtra en este comando. Sólo se procesa el contenido directo del contenedor de origen; Las bolsas cerradas no se abren. Los elementos nuevos que aparecen después de crear la cola no se agregan a ella. Si la muestra estaba en el suelo, se tienen en cuenta los objetos cargados del mismo tipo dentro del radio de captura.
- La cantidad es el límite superior de solicitudes. El comando no reintenta automáticamente las transferencias rechazadas por el servidor. Si el servidor falla, el destino no está disponible, el personaje muere o no se puede tomar el siguiente elemento, la operación finaliza. Cuando el cursor está ocupado, la cola espera hasta 5 segundos para quedar libre.
- UO.MassMove() apaga el modo y cancela la cola restante. UO.TerminateAll() y dejando el personaje también lo cancela. Una solicitud que ya ha sido enviada no se revierte mediante cancelación. El cliente ejecuta la cola después de que regresa el comando; La siguiente línea del script no significa que el servidor ya haya completado la transferencia.
- Para migrar completamente diferentes tipos de contenido, use EmptyContainer. Para llevar un artículo específico: MoveItem. Los ocho argumentos fuente, type, color, destino, x, y, z, retraso se refieren a MoveItems, no a MassMove.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Desactivar MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Habilite la transferencia del mouse sin limitar el número: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- delay=350: Las siguientes solicitudes están separadas por al menos 350 ms. cantidad=0: No hay límite superior de usuarios.
- type, destino y X/Y/Z no se transmiten. Después de Activar MassMove, arrastre la muestra desde la bolsa hasta el cofre: el tipo y la fuente se toman de allí, el destino es desde la ubicación de colocación.
- Si la muestra es oro, se mueven las pilas de oro cargadas del mismo contenedor original. Quedan artículos de otros tipos. Print solo explica la acción manual posterior.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2. Transferir 50 pilas completas desde 100 - función de script

**Parámetros y flujo de ejecución:**

- el retardo establece 350 ms. el total se pasa al segundo parámetro de cantidad y limita TODA la operación 50 a artículos individuales.
- Si la fuente contiene pilas 100 del mismo tipo, se transferirán pilas 50 enteras: la primera manual una y otra 49. Cada pila puede contener una cantidad diferente; No afecta el contador. Si se trata de artículos individuales, se transfieren 50 artículos individuales.
- No hay otras opciones: la primera captura y asignación se seleccionan con el mouse después de llamar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3. Seleccione el tipo de oro y configure el cofre con anticipación - clase de escenario

**Parámetros y flujo de ejecución:**

- goldType - TYPE oro, no ID una pila separada. AddObject guarda serial del cofre en el cofre; reemplace 0x40005678 con su ID.
- retraso=350 ms, cantidad=50 artículos individuales, type=0x0EED, destino=cofre. El límite incluye la primera pila y no más de 49; todo el asunto.
- x=-1 e y=-1 establecen la ubicación automática en el cofre, z=0. Estos son los siete parámetros.
- La cola comenzará después de arrastrar manualmente el oro. Su bolso original se convertirá en la fuente. Un cofre explícito reemplaza la ubicación de reinicio del mouse; un elemento de otro tipo no inicia la cola.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4. Seleccione una muestra con el mouse, pero establezca el terreno de antemano: guión directo

**Parámetros y flujo de ejecución:**

- retardo=350 ms, cantidad=0 - todos los elementos adecuados. type=0 toma el tipo de la futura transferencia manual.
- destino=0 significa tierra, por lo que se proporciona el triple completo x,y,z. GetX/GetY/GetZ aquí devuelve la posición actual del personaje.
- Después de llamar, levante y suelte la muestra con el mouse. El comando lo enviará junto con otros elementos coincidentes a las coordenadas especificadas, incluso si el mouse estaba sobre el contenedor. El servidor comprueba la disponibilidad de terreno.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5. Mover hasta diez artículos de un tipo conocido a una mochila - función de script

**Parámetros y flujo de ejecución:**

- retraso=500 — medio segundo; cantidad=10 - diez artículos/pilas individuales para toda la operación.
- type=0x0F7A — tipo gráfico del elemento. Por favor indique su tipo; El número de serie del formulario 0x40001234 no está permitido aquí.
- destino=backpack - mochila del personaje. Las coordenadas no se transmiten, por lo que x=-1, y=-1, z=0 se utilizan en su interior.
- La fuente se selecciona transfiriendo primero manualmente un elemento adecuado. Si la fuente ya es una mochila, elija una bolsa de fuente diferente para llevarla útil.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6. Seleccione un lugar dentro de un cofre basándose en un objeto que ya se encuentra - clase de escenario

**Parámetros y flujo de ejecución:**

- Primero, coloque manualmente el artículo en la ubicación deseada en el cofre. El primer AddObject selecciona el cofre y lo almacena ID en el cofre. El segundo selecciona el elemento que contiene y almacena ID en position_sample.
- GetX/GetY para un elemento dentro de un contenedor devuelve sus coordenadas dentro de ese contenedor. No dependen de dónde esté ubicada la ventana del cofre en la pantalla.
- retraso=350 ms, cantidad=50 elementos enteros, type=0 determinado por futura transferencia manual desde la fuente, destino=cofre.
- xey definen la ubicación seleccionada dentro del cofre, el último z=0. El objeto position_sample sólo sirve para leer coordenadas; el origen y el tipo que se migran están determinados por la migración manual posterior.
- Para una mochila, reemplace el cofre con backpack o self. Para tierra, use ground y coordenadas del mapa como UO.GetX(), UO.GetY(), UO.GetZ() sin argumentos para la posición actual del personaje.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7. Del cofre al suelo: selecciona un lugar con el mouse - guión directo

**Parámetros y flujo de ejecución:**

- delay=350: al menos 350 ms entre solicitudes posteriores. cantidad=50 - hasta 50 artículos individuales/pilas completas, incluida una muestra; estas no son unidades 50 de la misma pila.
- Después de Activar MassMove, recoge el objeto en el cofre abierto y colócalo en el suelo con el mouse. Su tipo y cofre original están determinados por el patrón; Los destinos mundiales X/Y/Z se recuerdan en la ubicación de este reinicio.
- Los elementos restantes del mismo tipo cargados en este cofre se envían al mismo punto en el suelo. El contenido de las bolsas encajables y de otros tipos no se ve afectado. Para todos los elementos coincidentes, reemplace 50 con 0.
- MassMove no tiene valor de retorno. El procedimiento finaliza después de habilitar el modo, la cola continúa funcionando en el cliente. El mensaje final cuenta las solicitudes enviadas, no las confirmaciones del servidor. Para cancelar la cola restante, llame a UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
