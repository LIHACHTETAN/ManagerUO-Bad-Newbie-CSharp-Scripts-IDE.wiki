# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda un valor con nombre en una lista temporal, por ejemplo una regla de botín o un contador.

## Sintaxis exacta

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Parámetros

- `nameValue` — Any se convierte en texto. No distingue mayúsculas: bandage y BANDAGE son una clave. Es preferible un nombre no vacío; vacío también es válido.
- `value` — Any mantiene el tipo BASIC: Integer para graphic/contador o String para un modo. No crea objetos del juego.

## Devuelve

Unit: no devuelve valor.

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Guarda un valor con nombre en una lista temporal, por ejemplo una regla de botín o un contador.

#### 1. GListSet

GListSet: ToString del nombre, FindIndex/OrdinalIgnoreCase, sustitución o Add.

Unit: no devuelve valor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListSet`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListSet — 1

```vb
# GListSet — 1
#
# Guarda un valor con nombre en una lista temporal, por ejemplo una regla de botín o un
# contador.
#
# Unit: no devuelve valor.

SUB Main()
    # bandage/gold son reglas con graphics. BANDAGE sustituye la primera sin crear una tercera.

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

- bandage/gold son reglas con graphics. BANDAGE sustituye la primera sin crear una tercera.

### GListSet — 2

```vb
# GListSet — 2
#
# Guarda un valor con nombre en una lista temporal, por ejemplo una regla de botín o un
# contador.
#
# Unit: no devuelve valor.

SUB Main()
    # processed pasa de 0 a 3 en tres pasos; no mueve objetos.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- processed pasa de 0 a 3 en tres pasos; no mueve objetos.

### GListSet — 3

```vb
# GListSet — 3
#
# Guarda un valor con nombre en una lista temporal, por ejemplo una regla de botín o un
# contador.
#
# Unit: no devuelve valor.

SUB Main()
    # mode es texto; limit vale 2. La condición elige dos pasos limitados.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- mode es texto; limit vale 2. La condición elige dos pasos limitados.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
