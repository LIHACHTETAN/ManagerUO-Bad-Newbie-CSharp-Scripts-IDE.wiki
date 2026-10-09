# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca otro mobile, un body/type y el permitido notoriety. Adecuado cuando se necesita cierto tipo de carácter con la actitud adecuada; Las formas avanzadas le permiten limitar el radio, la altura y hue. Esto es sólo una selección de objeto, no un ataque.

## Sintaxis exacta

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Parámetros

- `type` — Un cuerpo numérico graphic o cadena hex; no serial, no type del artículo usado y no una matriz. 0x0190 (400) - humano masculino, 0x0191 (401) - humana femenina; Estos son diferentes filtros de precisión. Dos body requieren llamadas separadas o GetMobiles con máscara. -1 o 0xFFFF: cualquier carrocería.
- `notoriety` — Estado de relación de caracteres recibido del servidor: 0 - desconocido, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "any", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemy y no selecciona automáticamente ningún NPC/monstruo; Los valores reales dependen del servidor. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de valores no da prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales. Característica de la forma numérica de dos argumentos: sólo un código negativo desactiva el filtro, el numérico 0xFFFF se considera un código literal y normalmente no se encuentra nadie.
- `distance` — Radio horizontal en celdas inclusive: 5 permite distancia 0..5. La distancia es max(abs(dx),abs(dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se utiliza UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `nearest` — Valor predeterminado de FALSE/0: primera coincidencia en el orden del listado mundial, no hay garantía de que el ID sea el más cercano o el más pequeño. TRUE/1: serial más cercano, si es igual, más pequeño.
- `maxZ` — Máximo abs (objetivo Z - Z de tu personaje) inclusive, en unidades del mundo Z. Este no es el número de pisos o celdas X/Y. maxZ=4 con reproductor Z 10 permite objetivos Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, igual a Z puede eliminar el objetivo deseado. Incluso una pequeña diferencia Z no demuestra la accesibilidad del suelo.
- `color` — Hue del propio mobile: Integer o cadena numérica/hex. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es precisamente hue 0, y no cualquier valor. Ni el color de la franja notoriety ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `container` — Ausente por defecto: mundo. Cuando se especifica, ground/"ground"/UO.Ground(), los números 0/1, así como -1/"my" son aceptables como designaciones mundiales compatibles en este comando en particular. Un contenedor serial explícito o "backpack" devuelve 0: no hay ningún mobiles dentro del contenedor. No agrega búsqueda de cosas.

## Devuelve

Integer - serial del mobile o 0 seleccionado, si no hay uno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o TRUE/FALSE: use IF found <> 0 THEN, no found = TRUE. Una vez encontrado, ID se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

## Comportamiento

- La búsqueda solo dice mobiles ya descargado por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre target, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es geométrica max(abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, utilice GetMobiles con aliveOnly/visibleOnly o sus propios cheques. El estado Enemy de un servidor no hace que ningún NPC sea elegible.
- De los argumentos 2 a 7. Para transferir maxZ, debe especificar los distance y nearest anteriores. Para múltiples notoriety en este comando, use una única máscara "5|6" o una matriz plana en el segundo argumento; el tercer argumento es distance, no el segundo estado.
- Una diferencia importante en la forma: dos argumentos NUMÉRICOS notoriety llaman a bridge.FindNotoriety, restablecen el antiguo FindItem/FindCount/GetFoundItems y registran todas las coincidencias. Dos argumentos STRING/ARAY, así como cualquier formulario con argumentos 3..7, devuelven solo ID, conservando los campos Find* anteriores. No lea FindCount como resultado de una consulta extendida.
- Todos los formularios excluyen self y Ignore, use el límite Z; Filtros en vivo/visibles y sin línea de visión. No hay coincidencias devuelve 0. type/distance/maxZ/color ilegibles provocan un error de conversión.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. RegisterCompactSearchApi

Registra el número exacto de argumentos y nombres de parámetros.

Las opciones no se convierten en opciones para otro comando con un nombre similar.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Prepara la máscara de solicitud y las restricciones.

Devuelve el primer serial o Integer 0 coincidente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Convierte escalares y elementos de máscara plana en un conjunto de números enteros.

Una máscara completamente errónea recibe un marcador de no coincidencia; la matriz anidada no se convierte en 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Para dos argumentos numéricos, notoriety restablece Find* y registra todos los mobiles coincidentes.

Devuelve el primer ID encontrado; tiene en cuenta FindDistance y FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

La cadena/matriz notoriety o el formulario extendido utiliza FilterMobiles y una intercalación opcional.

Devuelve ID/0 sin cambiar los resultados generales de Find*.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Los ejemplos muestran procedimientos ya preparados y funciones completas definidas por el usuario; Los métodos internos C# no se llaman por separado de BASIC.


## Ejemplos

### Cuente hombres y mujeres con reputación Enemy

```vb
SUB Main()
    # Numérico notoriety=5: cada llamada recarga Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Guardamos la primera cantidad ANTES de la segunda búsqueda.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0190 (400) es un cuerpo humano masculino, 0x0191 (401) es un cuerpo humano femenino. 5 - Enemy. Cada llamada es contestada por ONE body; la cadena 0x0190|0x0191 no se admite en esta posición. Se utilizan los actuales FindDistance/FindVertical.
- Después de la segunda convocatoria, FindItem/FindCount/GetFoundItems se refieren únicamente a cuerpos femeninos; la primera cantidad se almacena en menCount. man/woman devuelto: primer serial o 0, no cantidad. NPC con tales cuerpos también se puede incluir en el resultado; Los fantasmas y otras razas no están incluidos en estos dos body.

### Más cerca de dos estados de altura limitada

```vb
SUB Main()
    # Cualquier body; Enemy/Murderer; radio 12; más cercano; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- -1 en el primer parámetro es cualquier cuerpo; -1 en el sexto - cualquier hue. ground - paz. FindCount no se actualizó después de este formulario; Utilice found.

### Matriz de estados en el segundo parámetro.

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Esta opción devuelve ID, pero no reemplaza el conjunto genérico Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz contiene dos códigos. Los argumentos de cola que faltan significan el radio actual/Z, nearest=FALSE y cualquier hue. Esta no es la entrada UO.FindNotoriety(type,5,6): ahí 6 estaría el radio.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
