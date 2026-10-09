# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Alterna el filtro de búsqueda con nombre activo. Es útil cambiar el conjunto de excepciones entre minería, clasificación y orientación sin eliminar las reglas guardadas. Este comando no realiza la búsqueda en sí.

## Sintaxis exacta

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## Parámetros

- `list` — Un nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni serial del contenedor, ni el nombre de FindList. Aquí también se acepta una cadena vacía "": deshabilitar reglas con nombre.

## Devuelve

Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

## Comportamiento

- Un nombre inexistente selecciona un filtro vacío. El desaparecido AddIgnoreList con este nombre empezará a actuar en las próximas búsquedas. El Ignore(serial) normal continúa funcionando independientemente de la elección.
- La lista nombrada contiene las reglas graphic/type + hue, y la lista normal Ignore contiene el serial específico. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; Esto no es Hide y no es una prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente default. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita únicamente el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, donde se proporciona, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos y el verbal FindMobile(human,near,...) no utilizan estas reglas.
- GetIgnoreList devuelve sólo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) borra una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la siguiente búsqueda verá la actualización.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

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

### Cambiar modo de clasificación

```vb
# Cambiar modo de clasificación
#
# Alterna el filtro de búsqueda con nombre activo. Es útil cambiar el conjunto de excepciones entre producciones,
# ordenar y seleccionar un objetivo sin eliminar las reglas guardadas. La búsqueda en sí no es
# realiza.
#
# Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True.
# El comando cambia el filtro local; no devuelve el número de artículos y no envía nada
# servidor.

SUB Main()
    # SORT y sort son una lista. La búsqueda selecciona el primer objeto de mochila permitido; guardando nombre
    # No puedo soportarlo.

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SORT y sort son una lista. La búsqueda selecciona el primer objeto de mochila permitido; guardar el nombre no lo transfiere.

### Deshabilitar reglas type, guardando los propios conjuntos.

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # El oro vuelve a ser aceptable siempre que no se ignore por separado su serial.
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una línea vacía deshabilita solo el filtro nombrado. Para restaurarlo más tarde, vuelva a pasar el nombre del conjunto.

### Prepare un filtro después de elegir un nombre

```vb
# Prepare un filtro después de elegir un nombre
#
# Alterna el filtro de búsqueda con nombre activo. Es útil cambiar el conjunto de excepciones entre producciones,
# ordenar y seleccionar un objetivo sin eliminar las reglas guardadas. La búsqueda en sí no es
# realiza.
#
# Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True.
# El comando cambia el filtro local; no devuelve el número de artículos y no envía nada
# servidor.

SUB Main()
    # Antes de agregar la regla, later está vacío. Después de agregar, ninguna pila de oro pasa a la siguiente.
    # buscar, incluso si acaba de aparecer.

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Antes de agregar la regla, later está vacío. Una vez agregada, ninguna pila de oro pasa la siguiente búsqueda, incluso si acaba de aparecer.

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
