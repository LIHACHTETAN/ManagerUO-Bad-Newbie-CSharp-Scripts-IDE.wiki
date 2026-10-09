# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Transfiere todos los artículos adecuados directamente de un contenedor a otro o al suelo. Los artículos son seleccionados por graphic y hue; cada pila se transfiere por completo. Se trata de llevar cosas, no del personaje que camina ni de la inclusión interactiva de MassMove.

## Sintaxis exacta

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Parámetros

- `Container` — Serial del contenedor original, como backpack, "backpack", nombre AddObject o hex-ID. El contenido ya debe estar descargado. 0 no es una fuente válida; ground no selecciona cosas relacionadas con el personaje. Para una mochila, especifique backpack, no self.
- `ItemsType` — Graphic de un artículo, por ejemplo 0x0EED - oro. Ni cosas de ID ni el cuerpo de mobile. Número negativo o 0xFFFF: todos los tipos. No se acepta máscara de tipo/matriz.
- `ItemsColor` — Cosas Hue. -1 (u otro número negativo) y 0xFFFF - cualquiera; 0 - sólo hue 0. Ni serial ni notoriety.
- `MoveIntoID` — Serial del contenedor de destino o alias del objeto. Para tu mochila - backpack. Para terrenos: el número 0 (también ground/"ground"/UO.Ground()). El origen y el destino deben ser diferentes. -1 no es la abreviatura de backpack en este comando. Self - serial mobile, y no reemplaza automáticamente su mochila.
- `X` — Si el contenedor es distinto de cero, la posición está DENTRO de su goma; -1, -1 deja la ubicación al servidor. En tierra, las coordenadas mundiales son 0..65535, ambas son obligatorias y no negativas. Ni los píxeles de la pantalla del mundo del juego ni el punto final de la ruta.
- `Y` — Si el contenedor es distinto de cero, la posición está DENTRO de su goma; -1, -1 deja la ubicación al servidor. En tierra, las coordenadas mundiales son 0..65535, ambas son obligatorias y no negativas. Ni los píxeles de la pantalla del mundo del juego ni el punto final de la ruta.
- `Z` — La altura del mundo cuando se extiende sobre el suelo; utilice la altitud real del sitio (rango de protocolo -128..127). En el ejemplo del contenedor, se indica 0. Este no es un índice de capa de equipo.
- `DelayMS` — Retraso entre solicitudes aceptadas en milisegundos. En realidad, max(GrabDelay, max(0, DelayMS)); También hay una espera después de la última transferencia enviada. 350 no significa elementos 350 y no garantiza la confirmación dentro de 350 ms.

## Devuelve

El registro Any en realidad devuelve Integer 1/TRUE si se acepta al menos una solicitud de transferencia; en caso contrario, 0/FALSE. Esto no es una cantidad de elementos ni una garantía de que TODAS las coincidencias se transferirán. Verifique el contenido después de que el servidor responda. Una cancelación de emergencia interrumpe el procedimiento y no es necesario devolver FALSE.

## Comportamiento

- Se requieren los ocho argumentos. Una vez se crea una lista de hijos directos del contenedor original; No hay recorrido recursivo. Una vez que una bolsa se incluye en la lista, se mueve como un solo artículo junto con su contenido, en lugar de descomprimirla.
- Toma toda la pila actual de cada partido. Este comando no establece el límite en la cantidad de artículos o unidades; para tales escenarios consulte [UO.MassMove](API-UO-MassMove-es). Ignore no se utiliza como filtro adicional para esta muestra.
- Antes de cada acción, vuelve a comprobar que el artículo todavía está en su envase original. La prohibición de anidar un contenedor en sí mismo/descendiente y la falta de disponibilidad del artículo pueden dar lugar a una omisión. Una cola no es una transacción: las acciones ya enviadas no se revierten.
- Si source=0, source/destination idéntico o tierra con X/Y negativo devuelve 0 e informa un error. El servidor determina la resolución, el alcance, la capacidad y el resultado final. No realice otras operaciones con elementos elevados al mismo tiempo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

En la rama, MoveItems convierte ocho argumentos y llama a bridge.MoveItems.

El guión en sí no construye una ruta ni camina.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Selecciona contenido directo por type/hue; para cada artículo disponible, solicita una transferencia y tolera un retraso.

Cuenta los artículos seleccionados y enviados; hacia afuera MoveItems devuelve solo Sent > 0 como 1/0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Comprueba el artículo/asignación, recoge toda la pila y envía DropItem.

Las coordenadas dependen de si el contenedor es serial o ground=0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

Los ejemplos especifican contenedores existentes y coordenadas explícitas; El contenido final se confirma mediante actualizaciones del servidor.


## Ejemplos

### Recoge oro del cofre seleccionado en tu mochila.

```vb
SUB Main()
    # Abra el cofre original con anticipación y selecciónelo target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0EED - type oro; -1 a ItemsColor - cualquier hue. -1,-1 después de backpack es una posición automática en el gump, no en el suelo. 350 ms: el retraso mínimo deseado, teniendo en cuenta GrabDelay. Todas las pilas de oro seguidas se toman enteras.

### Coloque los vendajes en la ubicación especificada del gumpa del pecho.

```vb
SUB Main()
    # Abra el cofre de destino y selecciónelo target antes de comenzar.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30, 40: coordenadas DENTRO de la ventana destination.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0E21: vendajes, no el cuerpo humano. backpack - fuente, destination - cofre serial. Todas las coincidencias se envían a un punto 30,40; el servidor puede fusionar las pilas o ajustar la posición.

### Coloque todas las pilas rectas del type seleccionado una al lado de la otra en el suelo

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - tierra. X/Y/Z son las coordenadas del mundo, no el gump.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # El ejemplo presenta oro. Antes de comenzar, verifique la celda libre X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- itemType especifica el tipo, no la cantidad; todas sus pilas rectas se llevan en una mochila. X+1/Y/Z es un ejemplo de un punto adyacente a la misma altura: para una pendiente/pared, seleccione la coordenada correcta. Se requiere la asignación 0 para el modo mundial. TRUE solo habla de la solicitud aceptada, no de la mochila liberada.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
