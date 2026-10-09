# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Selecciona un objetivo de combate adecuado y se lo pasa al responsable del ataque. Los filtros limitan los caracteres aceptables; classMask personalizado establece prioridad de equipo y clase, nearest: elección dentro de una clase.

## Sintaxis exacta

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Parámetros

- `notoriety` — Estado de relación de caracteres recibido del servidor: 0 - desconocido, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "any", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemy y no selecciona automáticamente ningún NPC/monstruo; Los valores reales dependen del servidor.
- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `body` — Cuerpo del personaje Graphic/NPC, no ID de un personaje específico ni type de la armadura usada. Un número, una cadena hex, una cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; [tabla de cuerpos estándar](API-human). Un número negativo (-1 por defecto), 0xFFFF, "any", una cadena vacía o una matriz vacía por separado: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `maxZ` — Máximo abs (objetivo Z - Z de tu personaje) inclusive, en unidades del mundo Z. Este no es el número de pisos o celdas X/Y. maxZ=4 con reproductor Z 10 permite objetivos Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, igual a Z puede eliminar el objetivo deseado. Incluso una pequeña diferencia Z no demuestra la accesibilidad del suelo.
- `nearest` — true/1 utiliza de forma predeterminada el carácter coincidente más cercano; La misma distancia está permitida por un serial más pequeño. false/0 guarda el primer objeto adecuado en el orden de la lista de clientes, no selecciona el más alejado. Con classMask, la prioridad de clase se aplica primero y luego la distancia dentro de la clase.
- `color` — Hue del propio mobile: Integer o cadena numérica/hex. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es precisamente hue 0, y no cualquier valor. Ni el color de la franja notoriety ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `classMask` — Nombres de reglas predefinidas por UO.SetClassMask en el mismo script runtime. Por ejemplo, "DTMH|hunter|spare" - prioridad de izquierda a derecha; También se permite una serie de cadenas. Cualquier nombre, el caso no es importante. Separadores de línea: |, coma o ;. Cualquier nombre desconocido/elemento vacío dentro de la lista deselecciona toda la selección: resultado 0, sin ataque. Esta no es una máscara de bits numérica: 7 no significa tres clases. Un argumento faltante, -1, "-1", "any", "all" o una cadena vacía deshabilita por separado el filtro de clase. Mage/Tank/Archer no están integrados: sin registrar dichas reglas, no habrá coincidencias.
- `aliveOnly` — true/1 excluye mobiles con IsDead != 0; false/0 no agrega esta condición de forma predeterminada. No comparar HP con cero, no buscar elementos de cadáveres y no garantizar que el objetivo permanecerá vivo después de ser convocado.
- `visibleOnly` — true/1 requiere IsVisible=1 según el estado actual de ClassicUO; false/0 no agrega una condición de forma predeterminada. Esta es la visibilidad del objeto cargado para el cliente, no una verificación de la pared/línea de visión. Para la verificación geométrica hay un UO.CheckLOS separado con coordenadas; el servidor aún puede rechazar la acción.

## Devuelve

Integer - serial del mobile seleccionado, o 0 cuando no hay un objetivo adecuado o classMask no es válido. Esta no es la bandera 1/0, ni la body/type, ni la distancia ni la confirmación del golpe. Echa un vistazo a enemy <> 0; enemy = true compara ID con 1 y aquí es incorrecto. Si ID es distinto de cero, el controlador ClassicUO aún puede mostrar la confirmación del ataque Innocent; el servidor puede rechazar la acción.

## Comportamiento

- Búsqueda local: solo mobiles ya descargado. Se tiene en cuenta Ignore; self está excluido, excepto el explícito includeSelf=true en los comandos que lo admiten. Los contenedores y artículos no son mobiles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriety se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriety, la máscara con números válidos usa exactamente estos: "any|5" todavía la limita al valor 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin limitación, transfiera -1 por separado. No transfiera esta regla a classMask: un nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; Utilice true/false claro.
- El nombre es una etiqueta personalizada, no una profesión de servidor. Puedes llamar a la regla DTMH, my_group o cualquier otra palabra. El motor no determina las habilidades/clase en el servidor por el nombre del personaje.
- En required, un type o una matriz plana significa al menos una cosa de la lista. Una variedad de grupos significa: necesitas al menos una cosa de CADA grupo. Por ejemplo, [cuero, duelas] requiere cuero Y un bastón. Este es un conjunto de alternativas y no un requisito para usar todo el guardarropa enumerado.
- Cualquier elemento equipado de forbidden excluye al personaje de esta regla, incluso con required completado. El cuero más lo prohibido chain no pasa la regla del cuero. Se siguen poniendo a prueba otras reglas.
- Solo se tienen en cuenta los artículos cargados usados en las capas 1..24, excepto la mochila 21. El contenido de la mochila/cofre, la montura 25, la tienda 26..28 y el banco 29 no se consideran ropa. Compara graphic/type; Aquí no se utilizan elementos serial, nombre y hue.
- La lista no coincide sin el equipo adecuado cargado. La ausencia de un artículo prohibido en los datos locales no prueba su ausencia en el servidor si el servidor aún no ha enviado el equipo. El cliente no adivina datos ocultos.
- Las reglas pertenecen a un script runtime, incluidas sus funciones y Include; no se transfieren a otros lanzamientos independientes y no se guardan en el perfil. Al comenzar de nuevo, defínalos nuevamente, por ejemplo mediante el procedimiento de configuración general. El SetClassMask repetido reemplaza la regla con el mismo nombre, solo después de que los nuevos datos se hayan verificado por completo.
- Las matrices se copian durante el registro. Cambiar la matriz original no cambia la regla: repita SetClassMask. Varias reglas de coincidencia se resuelven según el orden de los nombres en classMask. No hay mesas de ropa para servidores estándar.
- Se admiten argumentos posicionales 1..9. Puedes saltarte la cola; para especificar classMask, debe pasar los primeros seis argumentos. Utilice el nombre VAR para ver el significado de cada posición.
- Se selecciona un objetivo y el ataque se envía una vez. Este no es un ciclo de combate automático. Sin classMask, el filtro del equipo y la lectura de artículos no se realizan.
- Primero filtros generales, luego prioridad de izquierda a derecha, luego nearest. nearest=false aún conserva la prioridad de clase, pero dentro de la primera clase coincidente selecciona el primer mobile en la lista del cliente.
- El antiguo intento de buscar una subcadena en un nombre/título ha sido reemplazado por reglas de equipo. Mueva dichos scripts a SetClassMask explícito; El nombre del personaje ya no lo identifica como una clase específica.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. CompactAttackNearest

Analiza nueve valores posicionales y sus valores predeterminados.

No crea su propio ciclo de combate.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Resuelve todos los nombres en la instantánea de reglas una vez. Un nombre desconocido rechaza toda la lista.

No se requiere reemplazo con un filtro vacío ni búsqueda por nombre mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Excluye self/Ignore; comprueba distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

Los filtros se aplican hasta la prioridad de clase.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

En una transmisión de juego, en una llamada, elimina graphic de elementos desgastados.

Pasa por el equipamiento de un mobile, no todos los artículos del mundo; no solicita nada al servidor.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

Se pasa por los candidatos: el número de clase inferior, luego la distancia y serial.

No es necesario ordenar completamente la lista. Cuando nearest=false se guarda el primero dentro de la clase.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Llamadas GameActions.Attack, incluida la confirmación de rutina de un ataque potencialmente criminal.

El ID devuelto significa selección de objetivo, no un ataque exitoso.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

El costo depende de la cantidad de candidatos cargados, sus pertenencias y reglas. No hay nuevos hilos, esperas ni sondeos de red para equipos.


## Ejemplos

### Enemy más cercano en cinco celdas: forma abreviada

```vb
SUB Main()
    # 5 = Enemy por notoriety; segundo 5 = radio, estos son parámetros diferentes.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # En este caso no hubo ningún ataque.
        RETURN
    END IF
    # Recordamos ID del objetivo ya seleccionado para las siguientes acciones del script.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask deshabilitado, aliveOnly=false, visibleOnly=false. Para asegurarse de excluir a las personas fallecidas, utilice el formulario completo a continuación.

### Sólo cuerpos dados y misma altura: todas las banderas sin clases.

```vb
SUB Main()
    # Cada variable corresponde a una posición de llamada a continuación.
    VAR status = "5|6"          # Enemy o Murderer, no artículo 5th/6th.
    VAR radius = 8              # Células de radio 8, sin demora.
    VAR bodies = "0x0190|0x0191" # Sólo estos dos body; No es un tipo de armadura.
    VAR heightTolerance = 0     # El Z del objetivo debe coincidir con el Z del jugador.
    VAR chooseNearest = true    # Más cercano filtrado.
    VAR bodyHue = -1            # Los cuerpos Hue no están limitados; 0 significaría hue 0.
    VAR equipmentClasses = -1   # Sin filtro de prioridad de ropa/clase.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- maxZ=0 es útil para comparaciones estrictas de altura, pero puede cortar el objetivo en un escalón. visibleOnly no revisa la pared. Los nueve argumentos están firmados; devuelve ID, no true.

### Tus nombres, tus cosas y orden de ataque.

```vb
FUNCTION Gear(ParamArray values())
    # Devuelve una matriz de valores pasados, sin buscar en el juego.
    RETURN values
END FUNCTION

SUB Main()
    # Aproximado graphic/type. Verifique sus artículos usando Info/GetType.
    # La lista contiene solo los tipos que usted permite, estos no son elementos serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: un artículo de leather Y uno de staves; chain está prohibido.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # cazador: un artículo de bows; No limitamos otras cosas.
    UO.SetClassMask("охотник", bows)
    # pesado: al menos una cosa de placa listada.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy O Murderer.
    VAR distance = 12         # Hasta celdas 12 X/Y inclusive.
    VAR body = -1             # Cualquier cuerpo, no solo human.
    VAR maxZ = 8              # La diferencia de altura no supera las unidades 8 Z.
    VAR nearest = true        # DENTRO más cercano primera clase disponible.
    VAR color = -1            # Cualquier cuerpo hue, ropa de hue no se filtran.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # Eliminamos a los muertos mobiles.
    VAR visibleOnly = true    # Visible para el cliente; Este no es CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest ya ha enviado el objetivo al responsable del ataque; el segundo Attack no es necesario.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero se selecciona DTMH; solo si no hay DTMH adecuados: pesado, entonces cazador. DTMH en las celdas 10 tiene prioridad sobre el pesado en las celdas 2. Para invertir el orden, cambie la línea classMask. De los dos DTMH, se selecciona el más cercano.
- Gear es una función de usuario completamente reducida BASIC, no un comando separado UO. Las dos matrices en Gear(leather, staves) forman dos grupos requeridos. La incorporación del tipo a leather amplía las alternativas; No requiere usar dos prendas de cuero.

### nearest=false: primero en la lista, no el más lejano

```vb
SUB Main()
    # No es necesario realizar pedidos a distancia; Exigimos Enemy, vivo y visible.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 10 - radio, 4 - diferencia permitida Z, ambos -1 después de la bandera desactivan color y classMask. El orden de la lista de clientes no está garantizado entre actualizaciones mundiales. Para una proximidad predecible, utilice true.

### Reordenar grupos personalizados

```vb
FUNCTION Gear(ParamArray values())
    # Devuelve una matriz de valores pasados, sin buscar en el juego.
    RETURN values
END FUNCTION

SUB Main()
    # Aproximado graphic/type. Verifique sus artículos usando Info/GetType.
    # La lista contiene solo los tipos que usted permite, estos no son elementos serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: un artículo de leather Y uno de staves; chain está prohibido.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # cazador: un artículo de bows; No limitamos otras cosas.
    UO.SetClassMask("охотник", bows)
    # pesado: al menos una cosa de placa listada.
    UO.SetClassMask("тяжёлый", plate)

    # La misma ropa, pero ahora el cazador es más importante que DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo cambia el orden de las etiquetas: no es necesario añadir nuevas tablas de ropa ni nombres al cliente. Para prohibir que fallback sea pesado, elimínelo de priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
