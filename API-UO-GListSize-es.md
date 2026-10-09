# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cuenta entradas para detectar una lista vacía o limitar su recorrido.

## Sintaxis exacta

```text
UO.GListSize() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer >= 0: número de nombres únicos, no objetos ni unidades apiladas.

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Cuenta entradas para detectar una lista vacía o limitar su recorrido.

#### 1. GListSize

GListSize lee Count de globalList.

Integer >= 0: número de nombres únicos, no objetos ni unidades apiladas.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListSize`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListSize — 1

```vb
# GListSize — 1
#
# Cuenta entradas para detectar una lista vacía o limitar su recorrido.
#
# Integer >= 0: número de nombres únicos, no objetos ni unidades apiladas.

SUB Main()
    # La lista vacía sale de la rutina antes de procesar.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La lista vacía sale de la rutina antes de procesar.

### GListSize — 2

```vb
# GListSize — 2
#
# Cuenta entradas para detectar una lista vacía o limitar su recorrido.
#
# Integer >= 0: número de nombres únicos, no objetos ni unidades apiladas.

SUB Main()
    # Son válidos los índices 0 y 1; i < Size impide leer 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- Son válidos los índices 0 y 1; i < Size impide leer 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Cuenta entradas para detectar una lista vacía o limitar su recorrido.
#
# Integer >= 0: número de nombres únicos, no objetos ni unidades apiladas.

SUB Main()
    # Sustituir BANDAGE mantiene Size en 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sustituir BANDAGE mantiene Size en 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
