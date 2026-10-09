# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra el otro personaje más cercano/NPC con uno de los estados especificados notoriety. Útil cuando primero necesitas seleccionar un enemigo, aliado u objetivo observado, y solo entonces decidir por separado si atacarlo o seguirlo.

## Sintaxis exacta

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `notoriety` — Estado de relación de caracteres recibido del servidor: 0 - desconocido, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "any", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemy y no selecciona automáticamente ningún NPC/monstruo; los valores reales dependen del servidor. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de valores no da prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales.
- `notoriety2` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety3` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety4` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety5` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety6` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety7` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety8` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety9` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety10` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety11` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety12` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety13` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety14` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety15` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety16` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety17` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety18` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety19` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety20` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety21` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety22` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety23` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety24` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety25` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety26` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety27` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety28` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety29` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety30` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `notoriety31` — Máscara adicional opcional notoriety; Mismas formas que notoriety. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.

## Devuelve

Integer - serial del mobile o 0 seleccionado, si no hay uno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o TRUE/FALSE: use IF found <> 0 THEN, no found = TRUE. Una vez encontrado, ID se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

## Comportamiento

- La búsqueda solo dice mobiles ya descargado por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre target, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es geométrica max(abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, utilice GetMobiles con aliveOnly/visibleOnly o sus propios cheques. El estado Enemy de un servidor no hace que ningún NPC sea elegible.
- No cambia FindItem, FindCount o GetFoundItems. Estos campos pueden contener los resultados de otro comando anterior: use el ID devuelto directamente.
- Al menos dos argumentos: distance, notoriety. Máximo 32: radio y hasta 31 de la máscara. Para obtener más valores, pase la matriz plana como un argumento. Eliminación del filtro: -1/any/0xFFFF/cadena vacía o matriz vacía por separado. Si los códigos específicos aparecen uno al lado del otro, conservan la restricción.
- Excluye self. Cumple con UO.FindVertical() como límite de la diferencia Z; no hay ningún parámetro maxZ en este comando. Siempre elige el más cercano, en caso de igualdad: el más pequeño serial. El argumento después de notoriety sigue siendo notoriety, no nearest ni body.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. RegisterCompactSearchApi

Registra el número exacto de argumentos y nombres de parámetros.

Las opciones no se convierten en opciones para otro comando con un nombre similar.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

Prepara la máscara de solicitud y las restricciones.

Devuelve el primer serial o Integer 0 coincidente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

Convierte escalares y elementos de máscara plana en un conjunto de números enteros.

Una máscara completamente errónea recibe un marcador de no coincidencia; la matriz anidada no se convierte en 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Concatena argumentos individuales y elementos de matrices planas pasadas.

El primer distance no está incluido en la máscara.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

Elimina self/Ignore, verifica distancia, Z y notoriety permitido.

El resultado se ordena por distancia, luego serial; FindItem no está actualizado.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Los ejemplos muestran procedimientos ya preparados y funciones completas definidas por el usuario; Los métodos internos C# no se llaman por separado de BASIC.


## Ejemplos

### Seleccione el objetivo más cercano y guarde su nombre.

```vb
SUB Main()
    # 12 es el radio, 5|6 es Enemy o Murderer, no body.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El opponent guardado se puede utilizar más adelante; este ejemplo no ataca. El actual FindVertical también se aplica, incluso si el objetivo está cerca en X/Y.

### Lista de estados de una matriz más código separado

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # Esta es una acción de juego independiente y no forma parte de la búsqueda.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- allowed contiene Enemy, un 6 separado agrega Murderer. Los estados se combinan en lugar de ordenarse por prioridad. El ejemplo solicita un ataque a un mobile que se encuentra vivo; Las reglas del servidor determinan lo que es aceptable.

### Función de búsqueda completa a la misma altura.

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # Guardamos la configuración de este runtime y la restauramos tras la búsqueda.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- radius: radio de X/Y en celdas. FindVertical(0) requiere el mismo Z; Esta no es una inspección de pisos o paredes. La función devuelve ID/0 y Finally guarda la configuración para otras partes del script.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
