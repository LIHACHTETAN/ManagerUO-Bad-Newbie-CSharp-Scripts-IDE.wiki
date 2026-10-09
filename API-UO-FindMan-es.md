# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra un serial por notoriety, distancia, altura, cuerpo y hue. Se utiliza para preseleccionar un objetivo sin ataque automático.

## Sintaxis exacta

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Parámetros

- `notoriety` — Estado de relación de caracteres recibido del servidor: 0 - desconocido, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "any", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemy y no selecciona automáticamente ningún NPC/monstruo; Los valores reales dependen del servidor.
- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `nearest` — true/1 por defecto: el más cercano, si la distancia es igual, el más pequeño serial; false/0 es el primero en la lista de clientes, no el más lejano.
- `maxZ` — Máximo abs (objetivo Z - Z de tu personaje) inclusive, en unidades del mundo Z. Este no es el número de pisos o celdas X/Y. maxZ=4 con reproductor Z 10 permite objetivos Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, igual a Z puede eliminar el objetivo deseado. Incluso una pequeña diferencia Z no demuestra la accesibilidad del suelo.
- `body` — Cuerpo del personaje Graphic/NPC, no ID de un personaje específico ni type de la armadura usada. Un número, una cadena hex, una cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; [tabla de cuerpos estándar](API-human). Un número negativo (-1 por defecto), 0xFFFF, "any", una cadena vacía o una matriz vacía por separado: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `color` — Hue del propio mobile: Integer o cadena numérica/hex. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es precisamente hue 0, y no cualquier valor. Ni el color de la franja notoriety ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `includeSelf` — true/1 permite self si se cumplen otros filtros; false/0 excluye de forma predeterminada. Ignore también se aplica a self.

## Devuelve

Integer serial, o 0 sin resultado. Echa un vistazo a id <> 0; Esto no es Boolean ni una cantidad. No cambia FindItem/FindCount/GetFoundItems y no inicia un ataque.

## Comportamiento

- Búsqueda local: solo mobiles ya descargado. Se tiene en cuenta Ignore; self está excluido, excepto el explícito includeSelf=true en los comandos que lo admiten. Los contenedores y artículos no son mobiles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriety se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriety, la máscara con números válidos usa exactamente estos: "any|5" todavía la limita al valor 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin limitación, transfiera -1 por separado. No transfiera esta regla a classMask: un nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; Utilice true/false claro.
- Orden exacto: notoriety, distance, nearest, maxZ, body, color, includeSelf. Diferente de AttackNearest y GetMobiles.
- No hay parámetros classMask, aliveOnly o visibleOnly. Si es necesario, verifique el ID encontrado por separado; para seleccionar entre todos los vivos/visibles, use GetMobiles para que el muerto más cercano no oscurezca al resto.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. CompactFindMan

Analiza los argumentos 1..7.

Aplica filtros generales vía FilterMobiles.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Devuelve mobiles coincidente.

Cuando nearest=true ordene por distancia y serial; FirstOrDefault devuelve ID/0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

La búsqueda no tiene el efecto secundario de un ataque.


## Ejemplos

### Encuentra y salva al aliado más cercano.

```vb
SUB Main()
    # La búsqueda no ataca nada: guardamos el resultado para la siguiente acción.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 2 - Ally, 12 - radio. El resto: nearest=true, maxZ=FindVertical(), cualquier body/hue, self excluido. El equipo solo salva al objetivo, no ataca.

### Especifique cada condición antes de continuar

```vb
SUB Main()
    # Aquí nearest ocupa el tercer lugar: el orden es diferente al de AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsDead se comprobó por separado. body especifica cuerpos; bodyHue=-1 no los limita a hue. Este equipo no clasifica por vestimenta.

### Encuentra el primer mobile con un hue específico

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Ejemplo CUERPO hue; reemplace con el valor deseado.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # Lo guardamos para inspección/guión adicional, no hay ningún ataque.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer -1 desactiva notoriety, el segundo -1 desactiva body. false en la tercera posición desactiva la clasificación; el último false excluye self. La ropa Hue no se revisa.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
