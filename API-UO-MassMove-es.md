# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove, arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor de origen. Otros elementos de este tipo de la misma fuente siguen automáticamente. El tercer parámetro es TYPE/Graphic, no ID del artículo. Todos los formularios incluyen espera de la primera transferencia manual; el destino explícito especifica adónde irá.

## Sintaxis exacta

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parámetros

- `delay` — El primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa segundos 0, 35. Con 0, no se envía más de una siguiente transferencia por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere la notación clara UO.MassMove().
- `quantity` — El segundo parámetro es el límite TOTAL de elementos de objetos individuales (items), incluida la primera transferencia manual. Una pila/pila cuenta como un item, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas completas o 50 artículos individuales. La pila NO se divide en este límite. 0 o sin parámetro: todos adecuados para items. No se permiten valores negativos.
- `type` — El tercer parámetro es el código de tipo de artículo (Graphic/Type), un número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 o ausencia determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `destination` — El cuarto parámetro es el destino. Chest Serial (número/cadena hex) o nombre guardado AddObject selecciona un contenedor; X/Y - un lugar dentro de su ventana. backpack, self y my seleccionan la mochila del personaje actual, también con las coordenadas dentro de la mochila. ground o 0 selecciona el terreno: X/Y/Z: posición absoluta en el mapa, los tres parámetros son obligatorios. lastcontainer - último contenedor abierto; lastobject, lasttarget, lastcorpse, finditem, laststatus son válidos si apuntan a un contenedor disponible. receiving y catchbag seleccionan el contenedor SetCatchBag instalado, y si no está instalado, la mochila. self/my aquí significa exactamente la mochila, aunque GetX(self) lee la posición del personaje. Los nombres se comparan sin distinguir entre mayúsculas y minúsculas; un nombre desconocido o aún no establecido genera un error en lugar de dejar caer el artículo al suelo. Sin destination, la ubicación se recuerda desde el primer reinicio manual: puedes poner la muestra dentro del contenedor o en el suelo. Para la Tierra, se recuerda el mundo X/Y/Z del primer reinicio.
- `x` — Quinto parámetro. Para un contenedor, la coordenada dentro del contenedor; -1 o 65535 significa colocación automática. Para el terreno: la coordenada absoluta del mapa, desde 0 hasta 65535. Para un formulario sin X/Y/Z, se utiliza -1 en el contenedor explícito.
- `y` — Sexto parámetro. Para un contenedor: la coordenada dentro del contenedor, -1/65535 para ubicación automática; para el terreno: la coordenada absoluta del mapa 0..65535. Para un formulario sin coordenadas en un contenedor explícito, se utiliza -1.
- `z` — El séptimo parámetro es la altura de destino, número entero -128..127. El contenedor suele contener 0; en el suelo indican la altura real. En forma abreviada, la altura y X/Y se toman de la transferencia manual.

## Devuelve

Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. La línea total informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. La pila se considera un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

## Comportamiento

- Formularios registrados con argumentos 0, 1, 2, 3, 4 y 7. X/Y/Z solo se pueden especificar juntos. No se admiten formularios con argumentos 5, 6 o 8. Orden: delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) y el comando de consola massmove 350 0 habilitan el modo. Con el prefijo de cliente estándar en el chat del juego, ingresa massmove 350 0. Se puede asignar un comando a una tecla mediante la acción de la macro Basic Command.
- Active el modo ANTES de captura del mouse. La primera transferencia manual cuenta como un item: se transfiere toda la pila de 1000 y solo consume un espacio del límite de 50. El modo habilitado requiere pilas completas sin un diálogo dividido. Si se tomó parte de la pila antes de la inclusión, se rechaza la transferencia: se devuelve la parte y se comienza de nuevo.
- Una activación se refiere a una transferencia manual. Después de seleccionar una muestra, el modo de selección se apaga; la cola restante se procesa automáticamente. Simplemente llamar a MoveItem desde otro script no cuenta como selección manual de muestras.
- Se compara el tipo Graphic. El color no se filtra en este comando. Sólo se procesa el contenido directo del contenedor de origen; Las bolsas cerradas no se abren. Los elementos nuevos que aparecen después de crear la cola no se agregan a ella. Si la muestra estaba en el suelo, se tienen en cuenta los objetos cargados del mismo tipo dentro del radio de captura.
- La cantidad es el límite superior de solicitudes. El comando no reintenta automáticamente las transferencias rechazadas por el servidor. Si el servidor falla, el destino no está disponible, el personaje muere o no se puede tomar el siguiente elemento, la operación finaliza. Cuando el cursor está ocupado, la cola espera hasta 5 segundos para quedar libre.
- UO.MassMove() desactiva el modo y cancela la cola restante. UO.TerminateAll() y salir del personaje también lo cancela. Una solicitud que ya ha sido enviada no se revierte mediante cancelación. El cliente ejecuta la cola después de que regresa el comando; La siguiente línea del script no significa que el servidor ya haya completado la transferencia.
- Para migrar completamente diferentes tipos de contenido, utilice EmptyContainer. Para transferir un artículo específico: MoveItem. Los ocho argumentos source, type, color, destination, x, y, z, delay se refieren a MoveItems, no a MassMove.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Deactivate MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove, arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor de origen. Otros elementos de este tipo de la misma fuente siguen automáticamente. El tercer parámetro es TYPE/Graphic, no ID del artículo. Todos los formularios incluyen espera de la primera transferencia manual; el destino explícito especifica adónde irá.

Formularios registrados:
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Formularios registrados con argumentos 0, 1, 2, 3, 4 y 7. X/Y/Z solo se pueden especificar juntos. No se admiten formularios con argumentos 5, 6 o 8. Orden: delay, quantity, type, destination, x, y, z.

Fragmento probado C#:
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. MassMove

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

UO.MassMove(350, 0) y el comando de consola massmove 350 0 habilitan el modo. Con el prefijo de cliente estándar en el chat del juego, ingresa massmove 350 0. Se puede asignar un comando a una tecla mediante la acción macro Basic Command.

Fragmento probado C#:
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MassMove`.

Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. La línea total informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. La pila se considera un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.


## Ejemplos

### Habilitar el arrastre del mouse sin límite

```vb
# Habilitar el arrastre del mouse sin límite
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# delay=350: Las siguientes solicitudes están separadas por al menos 350 ms. quantity=0: superior personalizado
# no hay límite.
# type, destination y X/Y/Z no se transmiten. Después de Activate MassMove arrastre la muestra de la bolsa a
# cofre: el tipo y la fuente se toman de él, el destino, de la ubicación del vertedero.
# Si la muestra es oro, se mueven las pilas de oro cargadas del mismo contenedor original.
# Quedan artículos de otros tipos. Print solo explica la acción manual posterior.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350: Las siguientes solicitudes están separadas por al menos 350 ms. quantity=0: No hay límite superior de usuarios.
- type, destination y X/Y/Z no se transmiten. Después de Activate MassMove, arrastre la muestra desde la bolsa hasta el cofre: el tipo y la fuente se toman de allí, el destino es desde la ubicación de colocación.
- Si la muestra es oro, se mueven las pilas de oro cargadas del mismo contenedor original. Quedan artículos de otros tipos. Print solo explica la acción manual posterior.

### Mueva pilas enteras de 50 desde 100

```vb
# Mueva pilas enteras de 50 desde 100
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# delay establece 350 ms. total se pasa al segundo parámetro quantity y limita TODA la operación
# 50 separado items.
# Si la fuente contiene pilas 100 del mismo tipo, se transferirán todas las pilas 50: la primera
# manual y también 49. Cada pila puede contener una cantidad diferente; No afecta el contador. si
# Estos son artículos individuales, se transportan artículos individuales 50.
# No hay otras opciones: la primera captura y asignación se seleccionan con el mouse después de llamar.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay establece 350 ms. total se pasa al segundo parámetro quantity y limita TODA la operación de 50 a items individual.
- Si el origen contiene pilas 100 del mismo tipo, se transferirán las pilas 50 completas: la primera manual y otra 49. Cada pila puede contener una cantidad diferente; No afecta el contador. Si se trata de artículos individuales, se transfieren artículos individuales 50.
- No hay otras opciones: la primera captura y asignación se seleccionan con el mouse después de llamar.

### Seleccione el tipo de oro y configure el cofre con anticipación.

```vb
# Seleccione el tipo de oro y configure el cofre con anticipación.
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# goldType - TYPE oro, no ID una pila separada. AddObject guarda el cofre serial en chest;
# reemplace 0x40005678 con su ID.
# delay=350 ms, quantity=50 individual items, type=0x0EED, destination=chest. El límite incluye
# la primera pila y no más 49; todo el asunto.
# x=-1 y y=-1 configuran la ubicación automática en el cofre, z=0. Estos son los siete parámetros.
# La cola comenzará después de arrastrar manualmente el oro. Su bolso original se convertirá en la fuente.
# Un chest explícito reemplaza la ubicación de reinicio del mouse; un elemento de otro tipo no inicia la cola.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- goldType - TYPE oro, no ID una pila separada. AddObject guarda el cofre serial en chest; reemplace 0x40005678 con su ID.
- delay=350 ms, quantity=50 individual items, type=0x0EED, destination=chest. El límite incluye la primera pila y no más de 49; todo el asunto.
- x=-1 y y=-1 configuran la ubicación automática en el cofre, z=0. Estos son los siete parámetros.
- La cola comenzará después de arrastrar manualmente el oro. Su bolso original se convertirá en la fuente. Un chest explícito reemplaza la ubicación de reinicio del mouse; un elemento de otro tipo no inicia la cola.

### Seleccione una muestra con el mouse, pero establezca el terreno de antemano

```vb
# Seleccione una muestra con el mouse, pero establezca el terreno de antemano
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# delay=350 ms, quantity=0 - todos adecuados items. type=0 toma el tipo del futuro manual
# transferencia.
# destination=0 significa tierra, por lo que se indica la tripleta completa x,y,z. GetX/GetY/GetZ aquí
# devuelve la posición actual del personaje.
# Después de llamar, levante y suelte la muestra con el mouse. El equipo lo enviará a él y al resto adecuados.
# items a las coordenadas especificadas, incluso si el mouse estaba sobre el contenedor. Comprobaciones del servidor
# disponibilidad de tierra.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350 ms, quantity=0 - todos adecuados items. type=0 toma el tipo de la futura transferencia manual.
- destination=0 significa tierra, por lo que se indica la tripleta completa x,y,z. GetX/GetY/GetZ aquí devuelve la posición actual del personaje.
- Después de llamar, levante y suelte la muestra con el mouse. El comando lo enviará junto con otros items coincidentes a las coordenadas especificadas, incluso si el mouse estaba sobre el contenedor. El servidor comprueba la disponibilidad de terreno.

### Lleva hasta diez artículos de un tipo conocido en una mochila.

```vb
# Lleva hasta diez artículos de un tipo conocido en una mochila.
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# delay=500 - medio segundo; quantity=10: diez elementos/pilas individuales para toda la operación.
# type=0x0F7A - tipo gráfico del artículo. Por favor indique su tipo; número de serie de la especie 0x40001234 aquí
# inaceptable.
# destination=backpack — mochila del personaje. Las coordenadas no se transmiten, por lo que dentro de él.
# Se utilizan x=-1, y=-1, z=0.
# La fuente se selecciona transfiriendo primero manualmente un elemento adecuado. Si la fuente ya es una mochila,
# Elija una bolsa de origen diferente para un transporte útil.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=500 - medio segundo; quantity=10: diez elementos/pilas individuales para toda la operación.
- type=0x0F7A - tipo gráfico del artículo. Por favor indique su tipo; Aquí no se permite el número de serie del formato 0x40001234.
- destination=backpack — mochila del personaje. Las coordenadas no se transmiten, por lo que en su interior se utilizan x=-1, y=-1, z=0.
- La fuente se selecciona transfiriendo primero manualmente un elemento adecuado. Si la fuente ya es una mochila, elija una bolsa de fuente diferente para llevarla útil.

### Detener la transferencia restante

```text
UO.MassMove()
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos: este formulario está diseñado específicamente para desactivar el modo y cancelar la cola.
- Asigne una cadena a una clave separada a través de Basic Command. Para detener otros procedimientos al mismo tiempo, utilice UO.TerminateAll().
- Las solicitudes ya enviadas al servidor no se recuperan. El modo detenido no se reinicia automáticamente después del siguiente arrastre manual.

### Seleccione un lugar dentro del cofre basándose en un elemento que ya se encuentra allí

```vb
# Seleccione un lugar dentro del cofre basándose en un elemento que ya se encuentra allí
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# Primero, coloque manualmente el artículo en la ubicación deseada en el cofre. El primer AddObject elige el cofre en sí.
# y lo guarda ID en chest. El segundo selecciona el elemento que contiene y almacena ID en
# position_sample.
# GetX/GetY para un artículo dentro de un contenedor devuelve sus coordenadas dentro de ese contenedor.
# No dependen de dónde esté ubicada la ventana del cofre en la pantalla.
# delay=350 ms, quantity=50 entero items, type=0 se determina mediante una futura transferencia manual desde
# fuente, destination=chest.
# x y y establecen la ubicación seleccionada dentro del cofre, este último z=0. El artículo position_sample sirve
# coordenadas de sólo lectura; La fuente y el tipo transportado están determinados por el manual posterior.
# transferencia.
# Para una mochila, reemplace chest con backpack o self. Para uso terrestre ground y coordenadas
# tarjetas, por ejemplo UO.GetX(), UO.GetY(), UO.GetZ() sin argumentos para la posición actual del personaje.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero, coloque manualmente el artículo en la ubicación deseada en el cofre. El primer AddObject selecciona el cofre y lo almacena ID en chest. El segundo selecciona el elemento que contiene y almacena ID en position_sample.
- GetX/GetY para un artículo dentro de un contenedor devuelve sus coordenadas dentro de ese contenedor. No dependen de dónde esté ubicada la ventana del cofre en la pantalla.
- delay=350 ms, quantity=50 entero items, type=0 se determina mediante una futura transferencia manual desde la fuente, destination=chest.
- x y y establecen la ubicación seleccionada dentro del cofre, este último z=0. El elemento position_sample se utiliza únicamente para leer coordenadas; el origen y el tipo que se migran están determinados por la migración manual posterior.
- Para una mochila, reemplace chest con backpack o self. Para uso terrestre ground y coordenadas de mapa como UO.GetX(), UO.GetY(), UO.GetZ() sin argumentos para la posición actual del personaje.

### Del cofre al suelo: seleccione la ubicación con el mouse

```vb
# Del cofre al suelo: seleccione la ubicación con el mouse
#
# Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activate MassMove
# arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor inicial. el resto
# los elementos de este tipo de la misma fuente siguen automáticamente. Tercer parámetro -
# TYPE/Graphic, no artículo ID. Todos los formularios incluyen espera de la primera transferencia manual; explícito
# el destino determina adónde irá.
#
# Unit: sin valor. Activate MassMove significa habilitar la espera de transferencia manual. finales
# La línea informa el número de items individuales para los cuales se enviaron solicitudes, incluida la primera. pila
# cuenta como un item; el resultado no confirma la aceptación de cada solicitud por parte del servidor.

# delay=350: al menos 350 ms entre solicitudes posteriores. quantity=50 - hasta 50 individual
# items/pilas enteras, incluida la muestra; Estas no son unidades 50 de una pila.
# Después de Activate MassMove, toma el objeto del cofre abierto y colócalo en el suelo con el mouse. su tipo
# y el cofre original están determinados por la muestra; Los destinos mundiales X/Y/Z se recuerdan localmente
# este reinicio.
# Los elementos restantes del mismo tipo cargados en este cofre se envían al mismo punto.
# tierra. El contenido de las bolsas encajables y de otros tipos no se ve afectado. Para todos los items adecuados
# En lugar de 50, ingrese 0.
# MassMove no tiene valor de retorno. El procedimiento finaliza después de encender el modo, gire
# continúa trabajando en el cliente. El mensaje final cuenta las solicitudes enviadas, no
# confirmación del servidor. Para cancelar la cola restante, llame a UO.MassMove().

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350: al menos 350 ms entre solicitudes posteriores. quantity=50: hasta 50 individuales, items/pilas completas, incluida una muestra; Estas no son unidades 50 de una pila.
- Después de Activate MassMove, toma el objeto del cofre abierto y colócalo en el suelo con el mouse. Su tipo y cofre original están determinados por el patrón; Los destinos mundiales X/Y/Z se recuerdan en la ubicación de este reinicio.
- Los elementos restantes del mismo tipo cargados en este cofre se envían al mismo punto en el suelo. El contenido de las bolsas encajables y de otros tipos no se ve afectado. Para todos los items aplicables, reemplace 50 con 0.
- MassMove no tiene valor de retorno. El procedimiento finaliza después de habilitar el modo, la cola continúa funcionando en el cliente. El mensaje final cuenta las solicitudes enviadas, no las confirmaciones del servidor. Para cancelar la cola restante, llame a UO.MassMove().

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
