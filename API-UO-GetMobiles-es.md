# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Obtiene la matriz ID de caracteres cargados coincidentes/NPC. Es necesario cuando el script necesita verificar varios objetivos, seleccionar el suyo propio, calcular el entorno o agregar su propia condición antes de una acción.

## Sintaxis exacta

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `notoriety` — Estado de relación de caracteres recibido del servidor: 0 - desconocido, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "any", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemy y no selecciona automáticamente ningún NPC/monstruo; Los valores reales dependen del servidor.
- `body` — Cuerpo del personaje Graphic/NPC, no ID de un personaje específico ni type de la armadura usada. Un número, una cadena hex, una cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; [tabla de cuerpos estándar](API-human). Un número negativo (-1 por defecto), 0xFFFF, "any", una cadena vacía o una matriz vacía por separado: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `maxZ` — Máximo abs (objetivo Z - Z de tu personaje) inclusive, en unidades del mundo Z. Este no es el número de pisos o celdas X/Y. maxZ=4 con reproductor Z 10 permite objetivos Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, igual a Z puede eliminar el objetivo deseado. Incluso una pequeña diferencia Z no demuestra la accesibilidad del suelo.
- `nearest` — true/1 ordena la matriz del más cercano al más lejano, luego por serial si es igual. false/0 conserva el orden del cliente de forma predeterminada. Este no es un radio adicional ni una selección de un objeto.
- `includeSelf` — true/1 le permite habilitar self si todos los demás filtros y Ignore lo permiten. false/0 excluye self de forma predeterminada. La inclusión no garantiza la presencia de self como resultado.
- `aliveOnly` — true/1 excluye mobiles con IsDead != 0; false/0 no agrega esta condición de forma predeterminada. No comparar HP con cero, no buscar elementos de cadáveres y no garantizar que el objetivo permanecerá vivo después de ser convocado.
- `visibleOnly` — true/1 requiere IsVisible=1 según el estado actual de ClassicUO; false/0 no agrega una condición de forma predeterminada. Esta es la visibilidad del objeto cargado para el cliente, no una verificación de la pared/línea de visión. Para la verificación geométrica hay un UO.CheckLOS separado con coordenadas; el servidor aún puede rechazar la acción.

## Devuelve

Array<Integer> - serial mobiles. Una matriz vacía significa que no hay coincidencias; marque GetArrayLength antes de targets[0]. Ni body/type, ni HP total, ni 1/0. El formulario sin argumentos todavía se aplica a FindDistance/FindVertical/Ignore y excluye a self.

## Comportamiento

- Búsqueda local: solo mobiles ya descargado. Se tiene en cuenta Ignore; self está excluido, excepto el explícito includeSelf=true en los comandos que lo admiten. Los contenedores y artículos no son mobiles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriety se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriety, la máscara con números válidos usa exactamente estos: "any|5" todavía la limita al valor 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin limitación, transfiera -1 por separado. No transfiera esta regla a classMask: un nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; Utilice true/false claro.
- Se admiten argumentos posicionales 0..8. classMask y color no están en este comando; no transfiera el orden de los argumentos AttackNearest aquí.
- Matriz: instantánea ID. El objetivo puede desaparecer más tarde; Vuelva a verificar Exists si hubo una espera entre la búsqueda y la acción. Nada ataca por sí solo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. CompactGetMobiles

Analiza los argumentos 0..8; nearest tiene como valor predeterminado false.

Pasa filtros sin parámetros classMask y color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Itera a través del mobiles cargado y aplica las condiciones.

No construye una ruta ni envía un ataque.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

Cuando nearest=true ordena por distancia y serial, crea una matriz de valores Integer.

Una búsqueda vacía devuelve una matriz de longitud 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

Esta es una lista local de objetos, no una solicitud del lado del servidor para toda la población del mapa.


## Ejemplos

### Selecciona el aliado más cercano y habilita el seguimiento.

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; asignado por el servidor.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # La distancia Follow=2 es una configuración independiente de la búsqueda radius=12.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- nearestFirst=true convierte a allies[0] en el aliado más cercano. Follow incluye caminar en segundo plano; UO.Follow(0) se detiene. El nombre/clase del aliado no está determinado por este comando.

### Cuente objetivos peligrosos y elija una acción según su número.

```vb
SUB Main()
    # Estados 5/6, radio 5, cualquier cuerpo, diferencia de Z a 4, sin ordenar/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # Con múltiples objetivos, este escenario no inicia un ataque.
        UO.Alarm()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Aquí nearest=false es apropiado: el contador es importante. GetArrayLength es el número de mobiles, no el número de elementos en la pila. Alarm imprime una notificación en el diario.

### Lista en la misma celda y altura incluyéndose a sí misma.

```vb
SUB Main()
    # Limitamos tanto X/Y como Z, después de lo cual contamos los caracteres restantes.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- distance=0 - X/Y idéntico, maxZ=0 - Z idéntico. body está limitado a dos graphic. includeSelf=true permite self, pero aún debe encajar en body y aliveOnly. El ejemplo muestra otros personajes en el mismo cuadrado.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
