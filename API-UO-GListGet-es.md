# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee una regla o contador temporal por nombre.

## Sintaxis exacta

```text
UO.GListGet(nameValue:Any) -> Any
```

## Parámetros

- `nameValue` — Any se convierte en texto. No distingue mayúsculas: bandage y BANDAGE son una clave. Es preferible un nombre no vacío; vacío también es válido.

## Devuelve

Any: valor guardado con su tipo. Una clave ausente devuelve Integer 0, indistinguible aquí de un cero guardado.

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Lee una regla o contador temporal por nombre.

#### 1. GListGet

GListGet: búsqueda del nombre, luego Value o InjectionValue.Zero.

Any: valor guardado con su tipo. Una clave ausente devuelve Integer 0, indistinguible aquí de un cero guardado.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListGet`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListGet — 1

```vb
# GListGet — 1
#
# Lee una regla o contador temporal por nombre.
#
# Any: valor guardado con su tipo. Una clave ausente devuelve Integer 0, indistinguible aquí de
# un cero guardado.

SUB Main()
    # BANDAGE encuentra bandage. 0x0E21 es el graphic de la venda, no un serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- BANDAGE encuentra bandage. 0x0E21 es el graphic de la venda, no un serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Lee una regla o contador temporal por nombre.
#
# Any: valor guardado con su tipo. Una clave ausente devuelve Integer 0, indistinguible aquí de
# un cero guardado.

SUB Main()
    # La función completa HasEntry recorre nombres ASCII y distingue cero guardado de ausencia.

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

- La función completa HasEntry recorre nombres ASCII y distingue cero guardado de ausencia.

### GListGet — 3

```vb
# GListGet — 3
#
# Lee una regla o contador temporal por nombre.
#
# Any: valor guardado con su tipo. Una clave ausente devuelve Integer 0, indistinguible aquí de
# un cero guardado.

SUB Main()
    # delay usa milisegundos. El rango 50–5000 permite aquí WAIT(350).

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- delay usa milisegundos. El rango 50–5000 permite aquí WAIT(350).

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
