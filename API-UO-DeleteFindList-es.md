# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todas las definiciones que coinciden con el prefijo especificado list, list/type o list/type/color. Le permite eliminar un tipo de elemento o un hue específico, manteniendo el resto de reglas establecidas.

## Sintaxis exacta

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parámetros

- `list` — El nombre del conjunto de reglas, por ejemplo "loot". Pasar la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` — El Graphic/type de un artículo es body mobile, en lugar de su serial. Generalmente Integer 0..65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al realizar la búsqueda. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas. Para eliminar, se compara el texto del campo; omitir elimina todas las entradas de nombres.
- `color` — Hue de un objeto/cuerpo, no RGB. Integer 0..65535; 0 - hue normal 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda. Para eliminar, este es un campo literal, no wildcard: -1 solo elimina registros con -1 guardado explícitamente. Al omitir color se eliminan todas las entradas de list/type independientemente de hue.

## Devuelve

Unit: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe con TRUE/1. El estado de las definiciones se puede inferir mediante UO.InfoFindList(); la búsqueda en sí se inicia por separado mediante UO.FindList().

## Comportamiento

- Las definiciones están en el estado de script indicado runtime. El otro runtime independiente tiene su propio conjunto; Cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList añade la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su equipo, primero llame a ClearFindList("nombre"). El cambio de definiciones no borra los FindItem/FindCount/GetFoundItems ya recibidos.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara exactamente el texto guardado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- DeleteFindList(list,type,-1) no elimina el registro de dos parámetros AddFindList(list,type): no tiene un tercer campo. Todos los duplicados coincidentes se eliminan; una coincidencia inexistente no cambia nada.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

En la rama deletefindlist llama a RemoveAll para el grupo AddFindList.

No afecta los últimos resultados de búsqueda.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Divide una entrada guardada por | y compara tantos primeros campos como argumentos se pasan.

Comparación de cadenas que no distingue entre mayúsculas y minúsculas; las representaciones numéricas no están normalizadas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Se eliminan las reglas, los objetos no encontrados; mover elementos requiere una llamada por separado.


## Ejemplos

### Elimina todos los colores del mismo tipo.

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot sigue siendo 0x0F7A; la búsqueda por nombre sigue siendo válida.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Dos argumentos eliminan ambas entradas doradas: cualquier hue y hue 0x0044.

### Eliminar solo un hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Eliminamos únicamente la regla hue 0x0044, dejando la regla hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Tres argumentos: colors, graphic oro, hue específico. Sólo queda hue 0. En otros conjuntos, este tipo de graphic no se elimina.

### Eliminar un conjunto completo y crear un reemplazo

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # Ya no llamamos FindList("old"): este ya es un nombre desconocido.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un argumento elimina todas las entradas old. Si las reglas fueron especificadas por la línea "0x0190", elimínelas con la misma línea o elimine el conjunto por nombre.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
