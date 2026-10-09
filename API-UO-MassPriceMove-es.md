# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Permite la transferencia masiva de artículos desde un TYPE con precios automáticos en el inventario de su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere como un todo y se considera un item; Después de su solicitud de precio, el cliente responde y sólo entonces continúa la cola.

## Sintaxis exacta

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parámetros

- `delay` — El primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa segundos 0, 35. Con 0, no se envía más de una siguiente transferencia por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere la notación clara UO.MassPriceMove().
- `quantity` — El segundo parámetro es el límite TOTAL de elementos de objetos individuales (items), incluida la primera transferencia manual. Una pila/pila cuenta como un item, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas completas o 50 artículos individuales. La pila NO se divide en este límite. 0 - todos compatibles con items. No se permiten valores negativos.
- `type` — El tercer parámetro es el código de tipo de artículo (Graphic/Type), un número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `price` — El cuarto parámetro requerido es el precio total 0..2147483647 por cada item/stack completo expuesto. 0 significa gratis, sin cierre. Se rechaza el precio negativo.
- `destination` — El quinto parámetro opcional es serial o el nombre guardado del contenedor en el inventario de su proveedor. Si no está, se toma del reset manual. Una mochila normal, un cofre en el suelo y destination=0 se desvían aquí: es imposible fijar un precio en el suelo.
- `x` — El sexto parámetro es X dentro del contenedor del proveedor: -1 o 65535 para ubicación automática; de lo contrario, 0..65535. Indicado únicamente junto con Y y Z.
- `y` — El séptimo parámetro es Y dentro del contenedor del proveedor: -1/65535 para colocación automática; de lo contrario, 0..65535. Indicado únicamente junto con X y Z.
- `z` — El octavo parámetro es la altura -128..127, generalmente 0 dentro del contenedor. Sin X/Y/Z explícito, con un destination dado, se utilizan -1,-1,0; Al asignar manualmente, se toma la ubicación de reinicio.

## Devuelve

Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Los mensajes de transferencia y precio indican solicitudes enviadas y no una garantía de aceptación del servidor.

## Comportamiento

- Formularios con argumentos 0, 4, 5 o 8. Orden exacto: delay, quantity, type, price, destination, x, y, z. No se admiten tripletas de coordenadas parciales.
- Primero, llame al comando, luego levante y arrastre todo el elemento correspondiente. El tipo 0 lo recuerda TYPE; un tipo explícito omite ajustes manuales de otros tipos. La fuente siempre se toma del primer elemento adecuado.
- La cantidad incluye el primer manual item. 50 significa pilas completas 50 de 100, no unidades 50 de la pila. 0: todos los objetos rectos adecuados. El color no se filtra y los contenedores anidados no se expanden.
- Se aplican las reglas de reconocimiento de solicitud de precio AllPrice, incluidas las esperas de segundo ASCII/Unicode y 10. Pausa delay - intervalo mínimo: un servidor lento lo aumenta para no confundir precios.
- No es necesario habilitar el modo general AllPrice. El precio de esta operación tiene prioridad sobre AllPrice. No se recomienda cambiar el precio de AllPrice o transferir manualmente artículos adicionales durante la cola: una respuesta desconocida o una falla del servidor interrumpe la cola.
- MassPriceMove() desactiva la cola de transferencia actual y cancela la respuesta de precio pendiente; Se conserva el AllPrice general, si se habilitó por separado. TerminateAll() desactiva ambos modos. Esta es la misma cola con MassMove: la nueva activación reemplaza a la anterior.
- Si no se reconoce la solicitud de precio, el comando abandona el cuadro de diálogo para entrada manual y detiene más transferencias. La falla del servidor, la muerte, el cambio de mapa y el elemento/contenedor no disponible también dejan de funcionar.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Deactivate MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Permite la transferencia masiva de artículos desde un TYPE con precios automáticos en el inventario de su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere como un todo y se considera un item; Después de su solicitud de precio, el cliente responde y sólo entonces continúa la cola.

Formularios registrados:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Formularios con argumentos 0, 4, 5 o 8. Orden exacto: delay, quantity, type, price, destination, x, y, z. No se admiten tripletas de coordenadas parciales.

Fragmento verificado C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Primero, llame al comando, luego levante y arrastre todo el elemento correspondiente. El tipo 0 lo recuerda TYPE; un tipo explícito omite ajustes manuales de otros tipos. La fuente siempre se toma del primer elemento adecuado.

Fragmento probado C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MassPriceMove`.

Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Los mensajes de transferencia y precio indican solicitudes enviadas y no una garantía de aceptación del servidor.


## Ejemplos

### Mueva pilas 50 con precio, determinando el tipo con el mouse

```vb
# Mueva pilas 50 con precio, determinando el tipo con el mouse
#
# Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario.
# su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere por completo
# y se considera un item; después de preguntar un precio, el cliente responde y solo entonces continúa
# cola.
#
# Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Mensajes sobre
# transferencia y precio significan solicitudes enviadas, y no una garantía de aceptación por parte del servidor.

# delay=350 ms; quantity=50 items individual, incluido el primer manual; type=0 recuerda TYPE
# muestra; price=125 para cada item en su totalidad.
# Faltan destination y coordenadas: arrastre la muestra directamente al inventario de su proveedor.
# Si las pilas originales son 100, se transfieren un máximo de pilas completas 50. Cada uno recibe un precio de 125.
# después de la solicitud del servidor.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350 ms; quantity=50 items individual, incluido el primer manual; type=0 recuerda la muestra TYPE; price=125 por cada item en su totalidad.
- Faltan destination y coordenadas: arrastre la muestra directamente al inventario de su proveedor.
- Si las pilas originales son 100, se transfieren un máximo de pilas completas 50. Cada uno recibe un precio de 125 después de una solicitud del servidor.

### Todos los artículos de tipo conocido en la bolsa del proveedor seleccionado.

```vb
# Todos los artículos de tipo conocido en la bolsa del proveedor seleccionado.
#
# Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario.
# su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere por completo
# y se considera un item; después de preguntar un precio, el cliente responde y solo entonces continúa
# cola.
#
# Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Mensajes sobre
# transferencia y precio significan solicitudes enviadas, y no una garantía de aceptación por parte del servidor.

# AddObject le solicita que seleccione una bolsa de proveedor y la guarda como vendor_bag. Este es el destino ID;
# type sigue siendo el código 0x0F7A.
# delay=500, quantity=0 sin límite, type=0x0F7A, price=250, destination=vendor_bag.
# Faltan X/Y/Z: -1,-1,0. Para iniciar la cola manualmente, arrastre un elemento
# tipo apropiado; a partir de ahí se determina la bolsa original.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- AddObject le solicita que seleccione una bolsa de proveedor y la guarda como vendor_bag. Este es el destino ID; type sigue siendo el código 0x0F7A.
- delay=500, quantity=0 sin límite, type=0x0F7A, price=250, destination=vendor_bag.
- Faltan X/Y/Z: -1,-1,0. Para iniciar una cola, arrastre manualmente un elemento del tipo apropiado; a partir de ahí se determina la bolsa original.

### Especifique los ocho parámetros y colóquelos dentro de la bolsa.

```vb
# Especifique los ocho parámetros y colóquelos dentro de la bolsa.
#
# Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario.
# su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere por completo
# y se considera un item; después de preguntar un precio, el cliente responde y solo entonces continúa
# cola.
#
# Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Mensajes sobre
# transferencia y precio significan solicitudes enviadas, y no una garantía de aceptación por parte del servidor.

# delay=350 ms; quantity=10 completo items; type=itemType=0x0EED; price=1000 por cada lleno
# pila
# destination=vendorBag: bolsas ID reales de su proveedor, reemplace el ejemplo. Este es el quinto parámetro.
# no el cuarto.
# x=60, y=70 - espacio dentro de esta bolsa, z=0. Estas no son las coordenadas del personaje en el mapa.
# Una vez llamado, arrastre y suelte manualmente la muestra adecuada desde la fuente. Si el servidor rechaza
# colocación, se cancelarán futuras solicitudes.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350 ms; quantity=10 completo items; type=itemType=0x0EED; price=1000 para cada pila completa.
- destination=vendorBag: bolsas ID reales de su proveedor, reemplace el ejemplo. Este es el quinto parámetro, no el cuarto.
- x=60, y=70 - espacio dentro de esta bolsa, z=0. Estas no son las coordenadas del personaje en el mapa.
- Una vez llamado, arrastre y suelte manualmente la muestra adecuada desde la fuente. Si el servidor rechaza la ubicación, se detiene cualquier solicitud adicional.

### Cancelar cola y respuesta de precio pendiente

```vb
# Cancelar cola y respuesta de precio pendiente
#
# Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario.
# su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere por completo
# y se considera un item; después de preguntar un precio, el cliente responde y solo entonces continúa
# cola.
#
# Unit: sin valor. Activate MassPriceMove incluye espera de muestra manual. Mensajes sobre
# transferencia y precio significan solicitudes enviadas, y no una garantía de aceptación por parte del servidor.

# Sin argumentos, el comando desactiva la cola de transferencias masivas compartida y borra su cola pendiente.
# respuesta del precio.
# Los precios y transferencias ya aceptados por el servidor no se revierten. Para detener otros procedimientos y
# El AllPrice incluido por separado utiliza el UO.TerminateAll().

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos, el comando apaga la cola general de transferencias masivas y borra su respuesta de precio pendiente.
- Los precios y transferencias ya aceptados por el servidor no se revierten. Para detener otros procedimientos y habilitar AllPrice por separado, utilice UO.TerminateAll().

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
