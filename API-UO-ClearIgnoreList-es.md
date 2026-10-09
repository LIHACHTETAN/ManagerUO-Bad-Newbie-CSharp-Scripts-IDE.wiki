# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Restablece las excepciones de búsqueda. Con el nombre, solo un conjunto type/hue. Sin argumentos: todos los conjuntos con nombre y todos los serial agregados mediante Ignore. Es útil empezar una nueva clasificación con reglas claras.

## Sintaxis exacta

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Parámetros

- `list` — Un nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni serial del contenedor, ni el nombre de FindList. Opcional. Su ausencia supone un reseteo general, no sólo de la lista de activos.

## Devuelve

Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

## Comportamiento

- ClearIgnoreList("name") es equivalente en resultado a DeleteIgnoreList("name"). Aquí no se permite una cadena vacía; para deshabilitar sin eliminar use SelectIgnoreList("").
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

### Borrar el conjunto temporal y conservar el resto.

```vb
SUB Main()
    # Se eliminó temporary, keep continúa excluyendo batas. La lista habitual serial no se borra.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se eliminó temporary, keep continúa excluyendo batas. La lista habitual serial no se borra.

### Comienza a buscar sin excepciones previas

```vb
SUB Main()
    # Sin argumentos, se lanzan ambos tipos de excepciones. Las variables/matrices antiguas no se borran. El nuevo FindType regenera el resultado.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos, se lanzan ambos tipos de excepciones. Las variables/matrices antiguas no se borran. El nuevo FindType regenera el resultado.

### Reemplazar el contenido de un conjunto

```vb
SUB Main()
    # Las antiguas reglas sorting se eliminaron antes de que se agregaran otras nuevas: todo dorado y solo el color 0x0044 en la túnica. Entre comandos separados, otro script puede ver un estado intermedio.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las antiguas reglas sorting se eliminaron antes de que se agregaran otras nuevas: todo dorado y solo el color 0x0044 en la túnica. Entre comandos separados, otro script puede ver un estado intermedio.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
