# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara un conjunto con nombre de cosas que deben omitirse al buscar: por ejemplo, no seleccione oro o no seleccione cosas de un color determinado. La regla la establecen type y hue, por lo que se aplica a todos los objetos adecuados, incluidos los que aparecieron más tarde. Después de la configuración, habilite la marcación a través de SelectIgnoreList.

## Sintaxis exacta

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parámetros

- `list` — Un nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni serial del contenedor, ni el nombre de FindList.
- `type` — Artículo Graphic/type o body mobile. Por ejemplo, 0x0EED es oro, 0x0191 es un cuerpo humano femenino. Número o cadena numérica ("0x0EED", "3821"); -1/otro negativo/0xFFFF - cualquier type. No se permiten valores mayores a 65535. Para varios type, agregue varias reglas.
- `color` — Hue: 0 - solo sin pintar, 0x0044 - ejemplo de color exacto; negativo o 0xFFFF - cualquiera. No se permiten valores mayores a 65535. En Add el valor predeterminado es -1. Type y hue dentro de una regla están conectados por una condición Y; reglas diferentes - O.

## Devuelve

Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

## Comportamiento

- Se agrega a la lista especificada por el PRIMER argumento, independientemente de la lista seleccionada actualmente. Los pares numéricamente idénticos repetidos no se duplican.
- La lista nombrada contiene las reglas graphic/type + hue, y la lista normal Ignore contiene el serial específico. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; Esto no es Hide y no es una prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente default. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita únicamente el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, donde se proporciona, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos y el verbal FindMobile(human,near,...) no utilizan estas reglas.
- GetIgnoreList devuelve sólo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) borra una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la siguiente búsqueda verá la actualización.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

Analiza el nombre de la lista y los argumentos numéricos; llama a Add/Remove/Clear o cambia a SelectedIgnoreList.

Unit: sin valor. No consulta el servidor y no mueve elementos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

La búsqueda obtiene una instantánea inmutable de la lista seleccionada una vez.

El conjunto serial no crece cuando se cargan nuevos elementos. Un nombre vacío deshabilita el filtro con nombre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Comprueba type/hue exactos y máscaras de cualquier type/hue.

Los pares de números se verifican sin analizar cadenas en cada objeto.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Combina las reglas de la lista seleccionada con el filtro serial y otras condiciones de búsqueda.

El objeto excluido no se incluye en el nuevo resultado/contador.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Aplica una instantánea del filtro con el mismo nombre a las filas del FindList seleccionado.

El modo includeIgnored omite tanto las reglas con nombre como las excepciones serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

Los ejemplos separan la configuración de la lista de la inclusión de la lista y de la búsqueda. Los nombres de las listas son arbitrarios; 0x0EED es graphic de oro, no ID de una pila separada.


## Ejemplos

### Salta todas las pilas de oro cuando busques en el suelo.

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Estamos buscando cualquier type restante, y no oro específico.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- loot_skip es el nombre del conjunto. El color omitido significa cualquier hue. FindType devuelve hex: la cadena ID o la cadena vacía; aquí el resultado se almacena en next_loot y el elemento no se mueve. Al buscar terrenos también se puede encontrar mobile.

### Excluir solo un color de la bata.

```vb
SUB Main()
    # batas 0x1F03 - graphic; 0x0044 es un ejemplo de color protegido. Robu permite otra búsqueda hue. Se trata de protección contra la selección mediante búsqueda por filtrado, no contra MoveItem directo sobre el conocido ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- batas 0x1F03 - graphic; 0x0044 es un ejemplo de color protegido. Robu permite otra búsqueda hue. Se trata de protección contra la selección mediante búsqueda por filtrado, no contra MoveItem directo sobre el conocido ID.

### Crea dos conjuntos independientes e incluye uno.

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Por ahora, sólo se ha excluido el oro. Esta no es una unión de dos listas.
    UO.SelectIgnoreList("skip_robes")
    # Las batas ahora están excluidas; el filtro de oro ya no está activo.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las reglas se almacenan en ambas listas. Para excluir tanto el oro como las túnicas al mismo tiempo, agregue ambos type a una lista.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
