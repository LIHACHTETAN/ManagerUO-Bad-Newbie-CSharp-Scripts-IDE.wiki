# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca elementos descargados o mobiles en múltiples type/hue. Devuelve el primer serial como una cadena y almacena el resultado ordenado completo para FindItem, FindCount y GetFoundItems.

## Sintaxis exacta

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Parámetros

- `list` — Nombre de conjunto no vacío AddFindList; o una matriz plana de números type; o una cadena de tipos delimitados por |, coma, punto y coma o espacio, como "0x0EED|0x0F7A". Los tipos de matriz/cadena utilizan cualquier hue. No se admiten pares [type,hue] dentro de una matriz; para hue, cree un conjunto con nombre. El orden de las entradas determina la prioridad. El Graphic/type del artículo es body mobile, no su serial. Generalmente Integer 0..65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al realizar la búsqueda. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `container` — Predeterminado -1: elementos cuyo contenedor raíz es un personaje (incluidas bolsas y equipos anidados). "my" = -1. ground, "ground", UO.Ground(), numérico 0 o 1 seleccionan el mundo: elementos en el suelo y mobiles, excepto self. El contenedor "backpack" o serial >1 busca solo contenido directo, sin recursividad. El alias del objeto se resuelve en serial; un alias incorrecto puede dar como resultado 0, así que verifíquelo con GetSerial de antemano.
- `distance` — Radio de celdas no negativo según max(abs(dx),abs(dy)); diagonal - una celda. Afecta la búsqueda de ground; el contenido directo del contenedor no está limitado por la distancia. Por defecto y con argumento negativo se toma UO.FindDistance(). 0 - el mismo X/Y.
- `notoriety` — Por defecto -1, cualquier código. Un número, una cadena "5|6" o una matriz plana de números especifica los códigos permitidos mobiles; Con este filtro, los Items quedan excluidos. Códigos: 0 desconocido, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; el significado de la relación lo determina el servidor. Una máscara vacía/any/-1 sin códigos específicos no limita. Al mezclar wildcard y códigos, los códigos específicos siguen siendo una limitación. Los tokens no numéricos se ignoran junto a los válidos; una máscara de sólo tokens erróneos no encuentra nada.
- `nearest` — El valor predeterminado es FALSE. FALSE/0: prioridad de escritura primero list, luego menor prioridad serial. TRUE/1: Distancia primero, luego prioridad de grabación, luego serial. Esta es una orden, no un filtro adicional.
- `maxZ` — Aceptable diferencia absoluta entre Z y el personaje inclusive. Por defecto o si el argumento es negativo, se utiliza UO.FindVertical(); 0 solo permite el mismo Z. Para un contenedor serial explícito >1, tome Z del contenedor cargado (si no hay ninguno, cosas Z); para otros modos: candidato Z. Las coordenadas de la cosa en gump no son la altura del mundo.
- `includeIgnored` — De forma predeterminada, se excluyen FALSE: serial de Ignore de un runtime determinado. TRUE/1 solo los incluye en esta búsqueda y no borra Ignore.

## Devuelve

String: hex-serial del primer resultado (por ejemplo "0x40000011") o la cadena vacía "" si no hay coincidencias. Esto es ID, no type, cantidad y no Boolean: marque result <> "", no result = TRUE. Con una solicitud normal no vacía, FindItem almacena el mismo ID como un número, FindCount() - el número de objetos distinct, GetFoundItems() - una matriz de su serial numérico.

## Comportamiento

- Argumentos posicionales de 1 a 7; Solo puedes saltarte la cola. Para especificar maxZ, pase los argumentos anteriores explícitamente. La búsqueda es sincrónica según el estado de carga local: no abre el contenedor, no carga contenido, no verifica la línea de visión/disponibilidad y no ataca.
- Cada objeto se incluye una vez, incluso si coincide con varias reglas. Su prioridad es la primera entrada coincidente. El nombre desconocido intenta analizarse como una cadena de tipo; type/hue ilegible provoca un error de conversión.
- Una consulta no vacía borra el FindItem/FindCount/GetFoundItems anterior antes de la selección; ninguna coincidencia deja resultados vacíos. Excepción: una matriz vacía o una cadena vacía list devuelve "" ANTES de llamar a la búsqueda y conserva los resultados anteriores. No considere FindCount como un nuevo resultado después de dicha llamada.
- Cambiar las definiciones de AddFindList/ClearFindList/DeleteFindList no cambia el conjunto ya encontrado. Otra búsqueda en este runtime reemplaza a FindItem y la matriz general, así que guarde GetFoundItems antes de la búsqueda anidada.
- Las definiciones están en el estado de script indicado runtime. El otro runtime independiente tiene su propio conjunto; Cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList añade la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su equipo, primero llame a ClearFindList("nombre"). El cambio de definiciones no borra los FindItem/FindCount/GetFoundItems ya recibidos.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara exactamente el texto guardado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. CompactFindList

Resuelve una lista con nombre o analiza tipos, sustituye por defaults; convierte el contenedor y la máscara notoriety.

Transfiere arreglos individuales type/hue y todas las restricciones a bridge.FindList; serial se convierte en una cadena hex.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Recoge códigos permitidos; La máscara invalid-only recibe un marcador negativo especial.

Este marcador debe indicar que no hay coincidencias, ni una búsqueda sin restricciones.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Restablece resultados anteriores, verifica type/hue, contenedor, Ignore, distancia, Z y notoriety.

Selecciona solo objetos cargados; La máscara invalid-only deja inmediatamente un resultado vacío.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Distingue entre la raíz de su propio inventario, el suelo y el contenido directo del contenedor especificado.

El radio se aplica en el modo ground.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

Después de ordenar, escribe el serial coincidente y el número de unidades en el resultado general.

El primer serial especifica el valor de retorno; Los objetos duplicados no se agregan.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

El siguiente asistente BASIC muestra la configuración y el uso del resultado; El recorrido de las colecciones internas del mundo permanece dentro del cliente.


## Ejemplos

### Seleccione un recurso por prioridad y mueva una pila

```vb
SUB BuildLoot()
    # Borrar solo nuestro conjunto evita duplicados cuando se vuelve a llamar.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: toda la pila seleccionada. El servidor comprueba la posibilidad de transferencia.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- En FALSE, el oro tiene prioridad sobre el segundo type, incluso a mayor distancia. Los radios 2 y maxZ=5 limitan a los candidatos; no garantizan el derecho a recoger la cosa.
- Esta es una acción de juego real: solo se transfiere el primer objeto encontrado. El resultado MoveItem no significa que el servidor haya confirmado todo el movimiento.

### Guarde el mobile más cercano de dos notoriety

```vb
SUB Main()
    # Una cadena de tipos sin una lista con nombre, cualquier hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Siete parámetros: dos body, mundo, radio 12, códigos 5 o 6, el más cercano primero, diferencia Z no mayor que 10, ignorado excluido. Sólo hay selección y ahorro; el script de ataque debe comprobar por separado las condiciones adecuadas.

### Cuente acciones de varios tipos a partir de una matriz

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> cantidad de esta pila en particular.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DIM types[1] crea los índices 0 y 1 en este motor. Se suman las unidades de los dos tipos, no el número de pilas. backpack se limita a contenido directo; Las bolsas insertadas no están incluidas aquí.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
