# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea o reemplaza una clase de equipo personalizada para classMask en UO.AttackNearest. Eliges un nombre y cosas graphic/type; No se requieren títulos de trabajo incorporados.

## Sintaxis exacta

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Parámetros

- `name` — Una cadena no vacía con su nombre, por ejemplo "DTMH", "my_group", "archer_with_shield". El caso no es importante, se eliminan los espacios alrededor de los bordes. | , ; prohibido: estos son separadores de prioridad. any/all/-1 están reservados para desactivar el filtro.
- `required` — Un type, un conjunto plano de alternativas o un conjunto de grupos obligatorios. Cada grupo es type o una matriz plana. Necesitas al menos una cosa de cada grupo; No se permiten grupos requeridos vacíos. Cada type es una cadena Integer/numérica/hex 1..65534. No se acepta anidar a mayor profundidad que una serie de grupos. Se trata de cosas de graphic, no de serial ni de caracteres de body.
- `forbidden` — type opcional o matriz plana de tipos ilegales. Por defecto, no hay artículos prohibidos; También se permite una matriz vacía. Si se usa alguno de estos artículos, la regla no coincide. Los mismos límites 1..65534; Aquí no se aceptan -1/any. Es imposible prohibir por completo todas las alternativas a un grupo obligatorio.

## Devuelve

Integer 1: la regla ha sido verificada y registrada. Un tipo/nombre/grupo requerido vacío/inconsistencia no válido provoca un error de script que puede ser detectado por TRY/CATCH; se mantiene la regla anterior. No devuelve serial ni caracteres encontrados, no inicia un ataque.

## Comportamiento

- El nombre es una etiqueta personalizada, no una profesión de servidor. Puedes llamar a la regla DTMH, my_group o cualquier otra palabra. El motor no determina las habilidades/clase en el servidor por el nombre del personaje.
- En required, un type o una matriz plana significa al menos una cosa de la lista. Una variedad de grupos significa: necesitas al menos una cosa de CADA grupo. Por ejemplo, [cuero, duelas] requiere cuero Y un bastón. Este es un conjunto de alternativas y no un requisito para usar todo el guardarropa enumerado.
- Cualquier elemento equipado de forbidden excluye al personaje de esta regla, incluso con required completado. El cuero más lo prohibido chain no pasa la regla del cuero. Se siguen poniendo a prueba otras reglas.
- Solo se tienen en cuenta los artículos cargados usados en las capas 1..24, excepto la mochila 21. El contenido de la mochila/cofre, la montura 25, la tienda 26..28 y el banco 29 no se consideran ropa. Compara graphic/type; Aquí no se utilizan elementos serial, nombre y hue.
- La lista no coincide sin el equipo adecuado cargado. La ausencia de un artículo prohibido en los datos locales no prueba su ausencia en el servidor si el servidor aún no ha enviado el equipo. El cliente no adivina datos ocultos.
- Las reglas pertenecen a un script runtime, incluidas sus funciones y Include; no se transfieren a otros lanzamientos independientes y no se guardan en el perfil. Al comenzar de nuevo, defínalos nuevamente, por ejemplo mediante el procedimiento de configuración general. El SetClassMask repetido reemplaza la regla con el mismo nombre, solo después de que los nuevos datos se hayan verificado por completo.
- Las matrices se copian durante el registro. Cambiar la matriz original no cambia la regla: repita SetClassMask. Varias reglas de coincidencia se resuelven según el orden de los nombres en classMask. No hay mesas de ropa para servidores estándar.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ReadClassName

Comprueba el nombre y los delimitadores reservados.

No hay diccionario de profesiones fijas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Comprueba tipos y crea conjuntos separados graphic.

Las matrices de script no cambian la regla después de ser llamadas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Comprueba si hay inconsistencias y reemplaza atómicamente la regla bajo el bloqueo del diccionario.

Devuelve 1; Si hay un error, no hay reemplazo.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

Las reglas se almacenan en la instancia InjectionApiUO, sin paquetes de red y sin configuración de perfil de grabación.


## Ejemplos

### DTMH: tu propia piel sin chain

```vb
FUNCTION Gear(ParamArray values())
    # Devuelve una matriz de valores pasados, sin buscar en el juego.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Cualquier artículo de cuero listado; ni un solo chain de la prohibición.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DTMH: solo tu nombre. Los valores en myLeather/forbiddenChain son ejemplos: reemplazar/complementar con graphic real de su servidor. Una lista plana significa OR, no un conjunto completo.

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

### Conjunto completo de tipos requeridos a través de DIM

```vb
SUB Main()
    # Dos grupos separados: debes usar AMBOS tipos enumerados.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # Las cosas en la mochila no son adecuadas. Hue las cosas no se tienen en cuenta.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DIM required[1] crea dos elementos con índices 0 y 1. Los dos grupos anidados requieren torso Y weapon; plano [torsoType,weaponType] significaría torso O weapon.

### Cambiarse de ropa por regla general antes del próximo ataque.

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Ahora queremos buscar otro graphic: simplemente cambiar la matriz no es suficiente.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La reinscripción reemplaza una copia de la regla. El nombre anterior sigue siendo el mismo, por lo que no es necesario volver a escribir la línea de prioridad.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
