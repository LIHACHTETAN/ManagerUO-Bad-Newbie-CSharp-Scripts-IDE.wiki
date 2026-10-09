# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre de una entrada por posición.

## Sintaxis exacta

```text
UO.GListPosName(index:Integer) -> String
```

## Parámetros

- `index` — Integer entre 0 y GListSize()-1; no es serial, graphic ni cantidad de pila.

## Devuelve

String: nombre con las últimas mayúsculas guardadas. Índice inválido o clave vacía devuelven "".

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Lee el nombre de una entrada por posición.

#### 1. GListPosName

GListPosName comprueba 0 <= index < Count: Key o String.Empty.

String: nombre con las últimas mayúsculas guardadas. Índice inválido o clave vacía devuelven "".

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListPosName`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListPosName — 1

```vb
# GListPosName — 1
#
# Lee el nombre de una entrada por posición.
#
# String: nombre con las últimas mayúsculas guardadas. Índice inválido o clave vacía devuelven
# "".

SUB Main()
    # El índice 0 es la primera regla; se comprueba primero que haya entradas.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 0 es la primera regla; se comprueba primero que haya entradas.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Lee el nombre de una entrada por posición.
#
# String: nombre con las últimas mayúsculas guardadas. Índice inválido o clave vacía devuelven
# "".

SUB Main()
    # HasEntry devuelve TRUE para el contador cero guardado y FALSE para el nombre ausente.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- HasEntry devuelve TRUE para el contador cero guardado y FALSE para el nombre ausente.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Lee el nombre de una entrada por posición.
#
# String: nombre con las últimas mayúsculas guardadas. Índice inválido o clave vacía devuelven
# "".

SUB Main()
    # El primer nombre cambia a BANDAGE; gold sigue segundo.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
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

- El primer nombre cambia a BANDAGE; gold sigue segundo.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
