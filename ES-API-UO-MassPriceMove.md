[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario de su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere en su totalidad y se considera un artículo; Después de su solicitud de precio, el cliente responde y sólo entonces continúa la cola.

## Parámetros

- `delay`: el primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa 0,35 segundos. Con 0 no se envía más de un siguiente acarreo por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere una notación UO.MassPriceMove() clara.
- `quantity`: el segundo parámetro es el límite TOTAL de artículos individuales (artículos), incluida la primera transferencia manual. Una pila/pila se considera un artículo, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas enteras o 50 artículos individuales. La pila NO se divide en este límite. 0 - todos los elementos adecuados. No se permiten valores negativos.
- `type` - El tercer parámetro es el código de tipo de artículo (Gráfico/Tipo), el número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `price`: el cuarto parámetro requerido es el precio total 0...2147483647 de cada artículo/pila completa que se muestra. 0 significa libre, sin cierre. Se rechaza el precio negativo.
- `destination`: el quinto parámetro opcional es serial o el nombre guardado del contenedor en el inventario de su proveedor. Si no está, se toma del reset manual. Una mochila normal, un cofre en el suelo y un destino=0 se desvían aquí: es imposible fijar un precio en el suelo.
- `x` - Sexto parámetro - X dentro del contenedor del proveedor: -1 o 65535 para colocación automática, en caso contrario 0..65535. Indicado sólo junto con Y y Z.
- `y` - Séptimo parámetro - Y dentro del contenedor del proveedor: -1/65535 para colocación automática, de lo contrario 0..65535. Sólo se indica junto con X y Z.
- `z` — El octavo parámetro es la altura -128...127, dentro del contenedor generalmente 0. Sin X/Y/Z explícito, con un destino determinado, se utilizan -1,-1,0; Al asignar manualmente, se toma la ubicación de reinicio.

## Valor devuelto

void: sin valor. Activar MassPriceMove habilita la espera de muestra manual. Los mensajes de transferencia y precio indican solicitudes enviadas y no una garantía de aceptación del servidor.

## Comportamiento

- Formularios con argumentos 0, 4, 5 o 8. Orden exacto: retraso, cantidad, type, precio, destino, x, y, z. No se admiten tripletas de coordenadas parciales.
- Primero, llame al comando, luego levante y arrastre todo el elemento correspondiente. El tipo 0 lo recuerda TYPE; un tipo explícito omite ajustes manuales de otros tipos. La fuente siempre se toma del primer elemento adecuado.
- La cantidad incluye el primer artículo manual. 50 significa 50 pilas completas de 100, no unidades 50 de la pila. 0 - todos los objetos rectos adecuados. El color no se filtra y los contenedores anidados no se expanden.
- Se aplican las reglas de reconocimiento de solicitud de precio AllPrice, incluidas ASCII/Unicode y 10-segundo de espera. Retraso de pausa - intervalo mínimo: un servidor lento lo aumenta para no confundir precios.
- No es necesario habilitar el modo general AllPrice. El precio de esta operación tiene prioridad sobre AllPrice. No se recomienda cambiar el precio AllPrice o transferir manualmente artículos adicionales durante la cola: una respuesta desconocida o una falla del servidor interrumpe la cola.
- MassPriceMove() desactiva la cola de transferencia actual y cancela la respuesta de precio pendiente; se conserva el AllPrice general, si se habilitó por separado. TerminateAll() desactiva ambos modos. Esta es una cola en común con MassMove: la nueva activación reemplaza a la anterior.
- Si no se reconoce la solicitud de precio, el comando abandona el cuadro de diálogo para entrada manual y detiene más transferencias. La falla del servidor, la muerte, el cambio de mapa y el elemento/contenedor no disponible también dejan de funcionar.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Desactivar MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mueva las pilas 50 con el precio, determinando el tipo con el mouse - script directo

**Parámetros y flujo de ejecución:**

- retraso=350 ms; cantidad=50 de artículos individuales, incluido el primer manual; type=0 recuerda TYPE muestra; precio=125 para cada artículo completo.
- Faltan destino y coordenadas: arrastre la muestra directamente al inventario de su proveedor.
- Si las pilas originales son 100, se transfieren un máximo de 50 pilas completas. Cada uno recibe un precio 125 después de que el servidor lo solicite.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2. Todos los artículos de un tipo conocido en la bolsa del proveedor seleccionado - función de script

**Parámetros y flujo de ejecución:**

- AddObject le solicita que seleccione una bolsa de proveedor y la guarda como seller_bag. Este es el destino ID; type sigue siendo el código 0x0F7A.
- demora=500, cantidad=0 sin límite, type=0x0F7A, precio=250, destino=vendor_bag.
- Falta X/Y/Z: -1,-1,0. Para iniciar una cola, arrastre manualmente un elemento del tipo apropiado; a partir de ahí se determina la bolsa original.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3. Especifique los ocho parámetros y la ubicación dentro de la bolsa - clase de escenario

**Parámetros y flujo de ejecución:**

- retraso=350 ms; cantidad=10 artículos completos; type=itemType=0x0EED; precio=1000 por cada pila completa.
- destino=vendorBag es el ID real de las bolsas de su proveedor, reemplace el ejemplo. Este es el quinto parámetro, no el cuarto.
- x=60, y=70 es el lugar dentro de esta bolsa, z=0. Estas no son las coordenadas del personaje en el mapa.
- Una vez llamado, arrastre y suelte manualmente la muestra adecuada desde la fuente. Si el servidor rechaza la ubicación, se detiene cualquier solicitud adicional.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4. Cancelar cola y respuesta de precio pendiente - script directo

**Parámetros y flujo de ejecución:**

- Sin argumentos, el comando apaga la cola general de transferencias masivas y borra su respuesta de precio pendiente.
- Los precios y transferencias ya aceptados por el servidor no se revierten. Para detener otros procedimientos y habilitar por separado AllPrice, use UO.TerminateAll().

## Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
UO.MassPriceMove();
```
