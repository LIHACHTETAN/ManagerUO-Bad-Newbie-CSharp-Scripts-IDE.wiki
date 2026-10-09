# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra el mobile cargado más cercano con uno de los cuerpos graphic dados. Se utiliza para buscar un tipo específico de criatura. Este equipo no busca objetos en el cofre ni en el suelo: requieren FindType/FindList.

## Sintaxis exacta

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `type` — Graphic cuerpo mobile, no serial ni artículo graphic. Número de cadena 0..65534 o hex, por ejemplo 0x003B. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de valores no da prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales.
- `type2` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type3` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type4` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type5` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type6` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type7` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type8` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type9` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type10` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type11` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type12` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type13` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type14` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type15` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type16` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type17` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type18` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type19` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type20` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type21` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type22` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type23` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type24` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type25` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type26` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type27` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type28` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type29` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type30` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.
- `type31` — Máscara adicional opcional type; Mismas formas que type. Combina con los anteriores hasta OR, no establece radio separado, hue, Z ni prioridad.

## Devuelve

Integer - serial del mobile o 0 seleccionado, si no hay uno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o TRUE/FALSE: use IF found <> 0 THEN, no found = TRUE. Una vez encontrado, ID se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

## Comportamiento

- La búsqueda solo dice mobiles ya descargado por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre target, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es geométrica max(abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, utilice GetMobiles con aliveOnly/visibleOnly o sus propios cheques. El estado Enemy de un servidor no hace que ningún NPC sea elegible.
- No cambia FindItem, FindCount o GetFoundItems. Estos campos pueden contener los resultados de otro comando anterior: use el ID devuelto directamente.
- De 2 a 32 argumentos: distance y a 31 máscaras type. Una matriz plana le permite pasar más valores. Cada valor posterior después de type sigue siendo body/type, no hue o notoriety.
- Este equipo no tiene filtro Z, notoriety, raza de jugador o clase de ropa. Self NO está excluido: si tu propio graphic está incluido en la máscara y self no está en Ignore, puedes obtener tu propio serial a una distancia de 0.
- Selecciona el más cercano; la misma distancia la permite un serial más pequeño. -1/any/0xFFFF/una máscara vacía sin tipos concretos da 0: el comando requiere al menos un type explícito. Se ignora el type wildcard cercano al específico.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. RegisterCompactSearchApi

Registra el número exacto de argumentos y nombres de parámetros.

Las opciones no se convierten en opciones para otro comando con un nombre similar.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Prepara la máscara de solicitud y las restricciones.

Devuelve el primer serial o Integer 0 coincidente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Convierte escalares y elementos de máscara plana en un conjunto de números enteros.

Una máscara completamente errónea recibe un marcador de no coincidencia; la matriz anidada no se convierte en 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Expande máscaras planas individuales en una única matriz de valores.

No construye pares body/hue; el número de argumentos está limitado por el registro.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Devuelve serial de mobiles cargado y no eliminado, incluido self.

FindAnyType verifica Ignore, radio y graphic, luego ordena por distancia y serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

Los ejemplos muestran procedimientos ya preparados y funciones completas definidas por el usuario; Los métodos internos C# no se llaman por separado de BASIC.


## Ejemplos

### Guarda la criatura más cercana del tipo deseado.

```vb
SUB Main()
    # Reemplaza 0x003B con graphic en el cuerpo de la criatura de tu servidor.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x003B - body, no ID. Devuelve creature - ID del mobile específico encontrado. El equipo no revisa Z, salud ni agresividad.

### Conjunto de vistas y vista adicional

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Protección del propio ID si posteriormente se cambia la mascarilla.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se combinan bodies y 0x000C separados. Si se encuentra self, este ejemplo simplemente omitirá la acción; No está buscando al próximo candidato. Para excluir self en la consulta misma, utilice el filtro GetMobiles correspondiente.

### Devuelve la distancia a la vista deseada más cercana

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 es una ayuda aquí y no es un retorno de FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- body - graphic, radius - límite de búsqueda X/Y. El asistente devuelve la distancia o su propio código -1; El propio UO.FindAnyType devuelve serial o 0.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
