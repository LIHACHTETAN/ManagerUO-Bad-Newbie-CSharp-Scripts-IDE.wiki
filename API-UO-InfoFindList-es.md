# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Las salidas guardaron las definiciones AddFindList en el registro local del cliente. Útil para verificar el nombre, el pedido, type y hue después de agregar o eliminar reglas. No muestra objetos encontrados en el mundo.

## Sintaxis exacta

```text
UO.InfoFindList() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe con TRUE/1. El estado de las definiciones se puede inferir mediante UO.InfoFindList(); la búsqueda en sí se inicia por separado mediante UO.FindList().

## Comportamiento

- No acepta argumentos; imprime todos los conjuntos del runtime actual en una línea.
- La entrada list|type|color no tiene color si se llamó a AddFindList con dos argumentos. " | " se utiliza entre registros. Los literales numéricos se muestran en texto decimal; El pedido corresponde a la adición.
- No ejecuta FindList y no cambia FindItem/FindCount. Para una tienda vacía, se pasa una cadena vacía al canal de mensajes; Este no es un mensaje explícito de "la lista está vacía".
- Las definiciones están en el estado de script indicado runtime. El otro runtime independiente tiene su propio conjunto; Cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList añade la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su equipo, primero llame a ClearFindList("nombre"). El cambio de definiciones no borra los FindItem/FindCount/GetFoundItems ya recibidos.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara exactamente el texto guardado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

Conecta las filas guardadas del grupo AddFindList a través de " | ".

El texto recibido se envía a SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Envía texto a través de bridge.Print con systemMessageColor.

FontColor es utilizado por otro comando, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Para el procesamiento automático de resultados de búsqueda, utilice el análisis de texto GetFoundItems en lugar del análisis de texto InfoFindList.


## Ejemplos

### Verificar reglas creadas

```vb
SUB BuildLoot()
    # Borrar solo nuestro conjunto evita duplicados cuando se vuelve a llamar.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Para esto establezca la línea loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Este es type, no serial del artículo encontrado.

### Comparar definiciones antes y después de la eliminación

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Las definiciones se derivan de aquí, incluso si no existen tales cosas en el mundo.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La salida Before/After le permite ver la eliminación de un solo color; También se mostrarán otros conjuntos con nombre, si existen.

### Distinguir entre reglas y la existencia real de las cosas.

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Primero, una descripción de las reglas, luego una búsqueda por separado en la mochila.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La presencia de la línea stock|3821 confirma la regla, pero no la presencia de oro. La cantidad serial y la suma de unidades se leen después de una búsqueda exitosa.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
