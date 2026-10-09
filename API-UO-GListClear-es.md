# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Vacía toda la lista temporal antes de otro lote.

## Sintaxis exacta

```text
UO.GListClear() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor; después Size es 0.

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Vacía toda la lista temporal antes de otro lote.

#### 1. GListClear

GListClear llama a Clear de globalList privada.

Unit: sin valor; después Size es 0.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListClear`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListClear — 1

```vb
# GListClear — 1
#
# Vacía toda la lista temporal antes de otro lote.
#
# Unit: sin valor; después Size es 0.

SUB Main()
    # Clear elimina ambas reglas; Size confirma que está vacía. Los objetos permanecen.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Clear elimina ambas reglas; Size confirma que está vacía. Los objetos permanecen.

### GListClear — 2

```vb
# GListClear — 2
#
# Vacía toda la lista temporal antes de otro lote.
#
# Unit: sin valor; después Size es 0.

SUB Main()
    # Tras vaciar, se añade solo ore con graphic 0x19B9.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Tras vaciar, se añade solo ore con graphic 0x19B9.

### GListClear — 3

```vb
# GListClear — 3
#
# Vacía toda la lista temporal antes de otro lote.
#
# Unit: sin valor; después Size es 0.

SUB Main()
    # El número copiado en retained sigue disponible; la lista tiene 0 entradas.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El número copiado en retained sigue disponible; la lista tiene 0 entradas.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
