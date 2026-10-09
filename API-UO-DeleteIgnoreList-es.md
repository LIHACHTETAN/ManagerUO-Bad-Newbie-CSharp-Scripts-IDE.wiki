# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todo el filtro con nombre o las reglas seleccionadas dentro de él. Utilícelo cuando sea necesario volver a incluir un type o hue específico en la búsqueda, manteniendo otras exclusiones.

## Sintaxis exacta

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parámetros

- `list` — Un nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni serial del contenedor, ni el nombre de FindList.
- `type` — Artículo Graphic/type o body mobile. Por ejemplo, 0x0EED es oro, 0x0191 es un cuerpo humano femenino. Número o cadena numérica ("0x0EED", "3821"); -1/otro negativo/0xFFFF - cualquier type. No se permiten valores superiores a 65535. Para varios type, agregue varias reglas. Si no se transfiere, elimine la lista completa; si se transmite sin color - todas las reglas de este type en particular.
- `color` — Hue: 0 - solo sin pintar, 0x0044 - ejemplo de color exacto; negativo o 0xFFFF - cualquiera. No se permiten valores mayores a 65535. En Add el valor predeterminado es -1. Type y hue dentro de una regla están conectados por una condición Y; reglas diferentes - O. Al eliminar, establece la máscara de regla exacta; -1 elimina la regla de "cualquier color" en lugar de todos los colores individuales.

## Devuelve

Unit: sin valor. Úselo como una línea separada sin VAR result = y sin marcar =True. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

## Comportamiento

- El número 3821 y la cadena "0x0EED" indican un type. Eliminar una regla inexistente no cambia nada. El nombre de la lista seleccionada se conserva incluso si se elimina la lista misma; se vuelve vacío.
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

### Eliminar todo el conjunto

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Ahora el resultado depende del mundo y de las habituales excepciones serial.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se elimina temporary. Se conservan otras listas y Ignore(serial).

### Permitir todos los colores de un type

```vb
SUB Main()
    # Se han eliminado ambas reglas de la túnica, pero la regla del oro permanece. Una regla general -1,type-any de otro tipo, si se agrega, no se elimina.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se han eliminado ambas reglas de la túnica, pero la regla del oro permanece. Una regla general -1,type-any de otro tipo, si se agrega, no se elimina.

### Eliminar solo la regla de color exacta

```vb
SUB Main()
    # 68 = 0x0044: las formas numéricas son las mismas. Las túnicas sin teñir quedan excluidas. Si también hay una regla para este type con hue=-1, seguirá excluyendo el color 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 68 = 0x0044: las formas numéricas son las mismas. Las túnicas sin teñir quedan excluidas. Si también hay una regla para este type con hue=-1, seguirá excluyendo el color 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
