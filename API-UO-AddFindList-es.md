# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega la regla type/hue al conjunto con nombre para UO.FindList. El conjunto le permite buscar repetidamente varios tipos de objetos o cuerpos mobiles y establecer la prioridad de los tipos según el orden de adición.

## Sintaxis exacta

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parámetros

- `list` — El nombre del conjunto de reglas, por ejemplo "loot". Pasar la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` — El Graphic/type de un artículo es body mobile, en lugar de su serial. Generalmente Integer 0..65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al realizar la búsqueda. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `color` — Hue de un objeto/cuerpo, no RGB. Integer 0..65535; 0 - hue normal 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda.

## Devuelve

Unit: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe con TRUE/1. El estado de las definiciones se puede inferir mediante UO.InfoFindList(); la búsqueda en sí se inicia por separado mediante UO.FindList().

## Comportamiento

- Las definiciones están en el estado de script indicado runtime. El otro runtime independiente tiene su propio conjunto; Cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList añade la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su equipo, primero llame a ClearFindList("nombre"). El cambio de definiciones no borra los FindItem/FindCount/GetFoundItems ya recibidos.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara exactamente el texto guardado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Los argumentos se almacenan inmediatamente; el valor numérico type/hue se verifica en FindList. AddFindList no busca, transporta artículos ni agrega serial a Ignore.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. RegisterLegacyManualAliases

Registra el nombre y el número válido de argumentos.

Todas las formas de este comando devuelven Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

En la rama addfindlist conecta los campos transferidos vía | y agrega la entrada al final de la lista.

Funciona con el grupo AddFindList en el state.LegacyLists del actual runtime; no envía paquetes de juegos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Los ejemplos siguientes muestran el uso real de las definiciones. Los nombres internos C# no se llaman desde BASIC.


## Ejemplos

### Prepara tu propio botín y obtén resultados

```vb
SUB BuildLoot()
    # Borrar solo nuestro conjunto evita duplicados cuando se vuelve a llamar.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: objetos del mundo cargados; 2: radio, -1: cualquier notoriety.
    # FALSE: primer oro, luego segundo type; maxZ=5; Ignore es válido.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0EED - dorado, 0x0F7A - segundo graphic del conjunto. Si los datos del servidor son diferentes, reemplace graphics. El procedimiento completo de BuildLoot se proporciona arriba.
- FindCount(item) lee el número de unidades de una pila particular; GetFoundItems contiene distinct serial. Este ejemplo no realiza ninguna transferencia.

### Busca solo un artículo del color deseado en la mochila.

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Reemplace type y hue con los valores de su artículo.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Filtros 0x0044 hue; Este no es serial. backpack busca el contenido directo de la mochila. AddObject guarda el objeto seleccionado con un nombre en este runtime.

### Tipos de cuerpo y múltiples valores notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: la distancia es más importante que el orden de dos body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- En cada entrada, el color que falta significa cualquier hue. La línea "5|6" permite dos códigos notoriety; este filtro excluye el Item habitual. La búsqueda no ataca ni inicia Follow.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
