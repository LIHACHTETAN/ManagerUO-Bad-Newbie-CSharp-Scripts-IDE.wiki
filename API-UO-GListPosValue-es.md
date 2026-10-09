# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee un valor por posición, por ejemplo un graphic guardado.

## Sintaxis exacta

```text
UO.GListPosValue(index:Integer) -> Any
```

## Parámetros

- `index` — Integer entre 0 y GListSize()-1; no es serial, graphic ni cantidad de pila.

## Devuelve

Any: valor tipado; índice inválido devuelve Integer 0. Un cero real también es válido.

## Comportamiento

- La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.
- Un nombre nuevo se añade al final. Reescribirlo sustituye su valor y mayúsculas en la misma posición. Leer no elimina. No vaciar ni añadir durante un recorrido que necesite índices estables.
- Operaciones locales sin paquetes, búsqueda de objetos ni espera. Set/Get buscan linealmente; use Dictionary para colecciones grandes. Esta familia no elimina una sola clave; Clear elimina todo.

### Funciones internas: de la llamada al resultado

Lee un valor por posición, por ejemplo un graphic guardado.

#### 1. GListPosValue

GListPosValue comprueba esos límites: Value o InjectionValue.Zero.

Any: valor tipado; índice inválido devuelve Integer 0. Un cero real también es válido.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GListPosValue`.

La lista pertenece a una instancia runtime. Ejecuciones distintas tienen listas distintas. No escribe archivos ni forma parte del estado de perfil guardado; un runtime nuevo empieza vacío. GList es independiente de VAR/Dim y UO.SetGlobal.


## Ejemplos

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Lee un valor por posición, por ejemplo un graphic guardado.
#
# Any: valor tipado; índice inválido devuelve Integer 0. Un cero real también es válido.

SUB Main()
    # El índice 1 elige gold, la segunda regla; se comprueban antes los límites.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 1 elige gold, la segunda regla; se comprueban antes los límites.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Lee un valor por posición, por ejemplo un graphic guardado.
#
# Any: valor tipado; índice inválido devuelve Integer 0. Un cero real también es válido.

SUB Main()
    # El bucle busca en reglas, no en el mundo; no envía solicitudes al juego.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El bucle busca en reglas, no en el mundo; no envía solicitudes al juego.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Lee un valor por posición, por ejemplo un graphic guardado.
#
# Any: valor tipado; índice inválido devuelve Integer 0. Un cero real también es válido.

SUB Main()
    # El índice 0 existe: cero es un contador válido, no una prueba de ausencia.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 0 existe: cero es un contador válido, no una prueba de ausencia.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
