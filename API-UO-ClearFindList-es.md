# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina las definiciones de un conjunto de búsqueda con nombre o de todos los conjuntos AddFindList del runtime actual. Se utiliza antes de reconfigurar los filtros para evitar que se acumulen reglas.

## Sintaxis exacta

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Parámetros

- `list` — El nombre del conjunto de reglas, por ejemplo "loot". Pasar la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados. Si falta el argumento, se eliminan TODAS las definiciones de AddFindList en ese runtime.

## Devuelve

Unit: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe con TRUE/1. El estado de las definiciones se puede inferir mediante UO.InfoFindList(); la búsqueda en sí se inicia por separado mediante UO.FindList().

## Comportamiento

- Las definiciones están en el estado de script indicado runtime. El otro runtime independiente tiene su propio conjunto; Cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList añade la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su equipo, primero llame a ClearFindList("nombre"). El cambio de definiciones no borra los FindItem/FindCount/GetFoundItems ya recibidos.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara exactamente el texto guardado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Un nombre inexistente es seguro: no se elimina nada. El comando no elimina elementos del juego, no borra Ignore ni cancela el movimiento.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. RegisterLegacyManualAliases

Registra el nombre y el número válido de argumentos.

Todas las formas de este comando devuelven Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Sin argumentos ejecuta Clear de todo el grupo; con list elimina filas con un primer campo coincidente.

Funciona con el grupo AddFindList en el state.LegacyLists del actual runtime; no envía paquetes de juegos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Los ejemplos siguientes muestran el uso real de las definiciones. Los nombres internos C# no se llaman desde BASIC.


## Ejemplos

### Reconfigurar un conjunto

```vb
SUB BuildLoot()
    # Borrar solo nuestro conjunto evita duplicados cuando se vuelve a llamar.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # La segunda convocatoria sustituirá las mismas reglas, en lugar de añadir dos más.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Dentro de BuildLoot, solo se borra loot. Se conservan otros conjuntos con nombre de esta escritura.

### Reemplace el juego de temporada, conserve repuesto

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # El nombre se compara sin distinguir entre mayúsculas y minúsculas; Se guarda reserve.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El registro SEASON no es importante. permanece reserve; En season ahora sólo existe el nuevo type/hue. Después de la limpieza, primero se agrega el registro y luego se permite la búsqueda por nombre.

### Restablecimiento completo antes del nuevo modo de script

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Sin argumentos: eliminar intencionalmente ambos conjuntos.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ClearFindList() afecta a todas las definiciones del runtime actual, por lo que un formulario con nombre propio suele ser mejor para un procedimiento de biblioteca.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
