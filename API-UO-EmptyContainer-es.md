# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado. El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente, aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la mochila del personaje actual.

## Sintaxis exacta

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## Parámetros

- `delay` — Primer parámetro requerido: retraso entre transferencias, en milisegundos. Por ejemplo 350 - 0, 35 segundos. Se utilizan valores enteros; los negativos se reducen a 0. GrabDelay no se agrega por separado a este retraso. La última pausa se guarda para que la siguiente línea no supere la última solicitud.
- `source` — Segundo parámetro opcional: serial del contenedor de origen, una cadena numérica/hex o el nombre del objeto guardado. Se admiten lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Si falta el parámetro o es igual a 0, aparece una cruz. Seleccione un artículo contenedor o un cadáver; Esc cancela la acción.
- `destination` — El tercer parámetro opcional es serial o el nombre guardado del contenedor de destino. backpack/self/my selecciona la mochila del personaje. receiving/catchbag selecciona el contenedor SetCatchBag instalado (o mochila, si no está instalado). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos si se resuelven en un contenedor accesible. Un alias desconocido o no establecido genera un error. Si no se especifica el parámetro, se utiliza la mochila; configurar receiving container no reemplaza esta opción. El destino debe existir y ser diferente a source. Ground/0 no es un contenedor de destino válido aquí.

## Devuelve

Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

## Comportamiento

- Formas exactas: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). En el chat del juego con el prefijo estándar: emptycontainer 350; del guión: UO.EmptyContainer(350).
- Al apuntar, el comando espera la selección, cancelación o parada de emergencia. El cliente continúa actualizando la imagen y la red. Esc no envía ningún acarreo, no utiliza el objeto antiguo y devuelve 0. Si otra vista reemplaza esta selección, la acción también se cancela.
- Si el contenido aún no se ha descargado, el cliente abre la fuente y espera hasta 3000 ms para que el servidor responda. El contenido que está oculto al cliente no se puede transferir sin obtener datos del servidor. Un cofre inaccesible/demasiado lejos o una prohibición de servidor resultarán en una falla en lugar de seleccionar otro contenedor.
- Después de recibir los datos, se crea una lista de elementos directos. Cada pila se migra en su totalidad, con una solicitud de captura y restablecimiento a la vez. La bolsa adjunta se transporta íntegramente; su contenido no se busca por separado. Los elementos nuevos agregados posteriormente no se incluyen en la lista actual.
- Antes de cada pedido, se vuelve a comprobar que el artículo aún se encuentra en su envase original. No se puede anidar un contenedor dentro de sí mismo o de su propio hijo. Si el cursor está ocupado por otro elemento, el comando no lo restablece en su nombre.
- Un contenedor de destino faltante no se reemplaza por una mochila. El resultado 1 no significa que el servidor haya aceptado todas las acciones: si es necesario, verifique el contenido después de actualizar el servidor. Una parada de emergencia interrumpe la espera; Las acciones ya enviadas no se revierten.
- Un nombre almacenado desconocido o un formato de argumento no válido provoca el error API en lugar de devolver 0. Distinga esto de un objeto faltante serial válido: para esto, la operación devuelve 0.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado. El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente, aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la mochila del personaje actual. Formas exactas: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). En el chat del juego con el prefijo estándar: emptycontainer 350; del guión: UO.EmptyContainer(350). Al apuntar, el comando espera la selección, cancelación o parada de emergencia. El cliente continúa actualizando la imagen y la red. Esc no envía transferencias, no utiliza el objeto antiguo y devuelve 0. Si otra vista reemplaza esta selección, la acción también se cancela. Si el contenido aún no se ha descargado, el cliente abre la fuente y espera una respuesta del servidor hasta 3000 ms. El contenido que está oculto al cliente no se puede transferir sin obtener datos del servidor. Un cofre inaccesible/demasiado lejos o una prohibición de servidor resultarán en una falla en lugar de seleccionar otro contenedor. Después de recibir los datos, se crea una lista de elementos directos. Cada pila se migra en su totalidad, con una solicitud de captura y restablecimiento a la vez. La bolsa adjunta se transporta íntegramente; su contenido no se busca por separado. Los elementos nuevos agregados posteriormente no se incluyen en la lista actual. Antes de cada pedido, se vuelve a comprobar que el artículo aún se encuentra en su envase original. No se puede anidar un contenedor dentro de sí mismo o de su propio hijo. Si el cursor está ocupado por otro elemento, el comando no lo restablece en su nombre. Un contenedor de destino faltante no se reemplaza por una mochila. El resultado 1 no significa que el servidor haya aceptado todas las acciones: si es necesario, verifique el contenido después de actualizar el servidor. Una parada de emergencia interrumpe la espera; Las acciones ya enviadas no se revierten. Un nombre almacenado desconocido o un formato de argumento no válido provoca el error API en lugar de devolver 0. Distinga esto de un objeto faltante serial válido: para esto, la operación devuelve 0.

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.


## Ejemplos

### Selecciona un cofre o cadáver con tu vista y transfiérelo a tu mochila.

```vb
# Selecciona un cofre o cadáver con tu vista y transfiérelo a tu mochila.
#
# Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
# El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente,
# aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la
# mochila del personaje actual.
#
# Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para
# cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no
# válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las
# solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

# El único parámetro delay=350 establece el intervalo 350 ms. Falta source, por lo que aparece
# la mira.
# También falta destination: el contenido va a la mochila del personaje. Elija el
# contenedor/cadáver en sí, no solo un elemento dentro de él.
# sent recibe 1 o 0. El significado de 0 combina cancelación, vacío y fracaso; Consulte también
# la revista para obtener más detalles.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El único parámetro delay=350 establece el intervalo 350 ms. Falta source, por lo que aparece la mira.
- También falta destination: el contenido va a la mochila del personaje. Elija el contenedor/cadáver en sí, no solo un elemento dentro de él.
- sent recibe 1 o 0. El significado de 0 combina cancelación, vacío y fracaso; Consulte también la revista para obtener más detalles.

### De un cofre famoso a una mochila sin mira

```vb
# De un cofre famoso a una mochila sin mira
#
# Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
# El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente,
# aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la
# mochila del personaje actual.
#
# Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para
# cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no
# válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las
# solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

# delay=350; source es el serial real del cofre, reemplaza el ID aproximado por el tuyo. La
# vista no aparece.
# El tercer parámetro no está especificado, por lo que destination=backpack. Todos los tipos de
# artículos directos y pilas completas se incluyen en el traspaso.
# Print muestra el resultado del envío del cliente, no la cantidad de elementos ni la
# confirmación del servidor.

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350; source es el serial real del cofre, reemplaza el ID aproximado por el tuyo. La vista no aparece.
- El tercer parámetro no está especificado, por lo que destination=backpack. Todos los tipos de artículos directos y pilas completas se incluyen en el traspaso.
- Print muestra el resultado del envío del cliente, no la cantidad de elementos ni la confirmación del servidor.

### Entre dos contenedores seleccionados

```vb
# Entre dos contenedores seleccionados
#
# Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
# El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente,
# aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la
# mochila del personaje actual.
#
# Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para
# cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no
# válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las
# solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

# AddObject con un parámetro le solicita que seleccione un objeto y guarda su nombre. Las dos
# selecciones se realizan secuencialmente.
# En EmptyContainer delay=350; source=source_bag; destination=destination_bag. El tercer
# parámetro especifica un bolso específico en lugar de una mochila.
# Los nombres deben hacer referencia a contenedores diferentes. El AddObject cancelado elimina
# el significado anterior de su nombre, por lo que el bolso viejo no se usa accidentalmente.

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- AddObject con un parámetro le solicita que seleccione un objeto y guarda su nombre. Las dos selecciones se realizan secuencialmente.
- En EmptyContainer delay=350; source=source_bag; destination=destination_bag. El tercer parámetro especifica un bolso específico en lugar de una mochila.
- Los nombres deben hacer referencia a contenedores diferentes. El AddObject cancelado elimina el significado anterior de su nombre, por lo que el bolso viejo no se usa accidentalmente.

### Desde el último contenedor abierto hasta un cofre determinado

```vb
# Desde el último contenedor abierto hasta un cofre determinado
#
# Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
# El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente,
# aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la
# mochila del personaje actual.
#
# Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para
# cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no
# válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las
# solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

# delay=500 - intervalo de medio segundo. source=lastcontainer es el último contenedor abierto
# por el servidor en este cliente.
# destination - ID explícito de tu cofre; reemplace el ejemplo. lastcontainer y lastobject
# tienen significados diferentes: el último contenedor abierto y el último objeto utilizado.
# Antes de comenzar, asegúrese de que la última fuente que abrió fue la que necesita. El carry
# no abre sus bolsas anidadas de forma recursiva.

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=500 - intervalo de medio segundo. source=lastcontainer es el último contenedor abierto por el servidor en este cliente.
- destination - ID explícito de tu cofre; reemplace el ejemplo. lastcontainer y lastobject tienen significados diferentes: el último contenedor abierto y el último objeto utilizado.
- Antes de comenzar, asegúrese de que la última fuente que abrió fue la que necesita. El carry no abre sus bolsas anidadas de forma recursiva.

### Seleccione la fuente con intención, especifique el destino de antemano

```vb
# Seleccione la fuente con intención, especifique el destino de antemano
#
# Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
# El primer parámetro es siempre el retraso en milisegundos. Si no se especifica ninguna fuente,
# aparece un ámbito local: seleccione el contenedor de origen. El destino predeterminado es la
# mochila del personaje actual.
#
# Integer: 1 si la fuente no estaba vacía y se podía enviar una solicitud de transferencia para
# cada artículo directo seleccionado; 0 en origen vacío, cancelación de alcance, destino no
# válido, tiempo de espera de carga o error de envío parcial/total. Este es el resultado de las
# solicitudes de los clientes, no una garantía de vaciado confirmado por el servidor.

# delay=350; source=0 llama específicamente a la vista, al tiempo que conserva la capacidad de
# pasar un tercer parámetro.
# destination=storage apunta a un cofre previamente guardado. Una vez que selecciona una fuente,
# el contenido se transfiere allí.
# Esc devuelve sent=0 sin acarreo. Si storage es desconocido o no existe, no se selecciona
# automáticamente otro contenedor.

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay=350; source=0 llama específicamente a la vista, al tiempo que conserva la capacidad de pasar un tercer parámetro.
- destination=storage apunta a un cofre previamente guardado. Una vez que selecciona una fuente, el contenido se transfiere allí.
- Esc devuelve sent=0 sin acarreo. Si storage es desconocido o no existe, no se selecciona automáticamente otro contenedor.

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
