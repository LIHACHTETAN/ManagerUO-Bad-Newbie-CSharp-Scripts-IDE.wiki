# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo timestamp de la fila en el índice actual sin cambiar la entrada seleccionada.

## Sintaxis exacta

```text
UO.JournalTimer(index:Integer) -> Integer
```

## Parámetros

- `index` — Obligatorio Integer es el índice actual: 0 significa la fila más nueva, 1 significa la anterior. Los índices se modifican cuando llegan los mensajes. Este no es un serial, ni una variante ID de la plantilla, ni un resultado positivo de InJournal.

## Devuelve

Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar antes de iniciar runtime; -1 para índice/hora no válidos. Esta no es la antigüedad de la grabación ni décimas de segundo UO.Timer().

## Comportamiento

- Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales.
- Familia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. La marca de milisegundos es una adaptación a Now() de este runtime.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. JournalTimer

Lee el campo timestamp de la fila en el índice actual sin cambiar la entrada seleccionada.

Formularios registrados:
```text
UO.JournalTimer(index:Integer) -> Integer
```

Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales.

Fragmento probado C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `JournalTimer`.

Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar antes de iniciar runtime; -1 para índice/hora no válidos. Esta no es la antigüedad de la grabación ni décimas de segundo UO.Timer().


## Ejemplos

### Nuevo campo de entrada

```vb
# Nuevo campo de entrada
#
# Lee el campo timestamp de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar hasta
# lanzar runtime; -1 para índice/hora no válidos. Esta no es la edad de la grabación ni décimas de segundo
# UO.Timer().

SUB Main()
    # 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
    # Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar hasta
    # lanzar runtime; -1 para índice/hora no válidos. Esta no es la edad de la grabación ni décimas de segundo
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
- Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar antes de iniciar runtime; -1 para índice/hora no válidos. Esta no es la antigüedad de la grabación ni décimas de segundo UO.Timer().

### Campo de publicación anterior

```vb
# Campo de publicación anterior
#
# Lee el campo timestamp de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar hasta
# lanzar runtime; -1 para índice/hora no válidos. Esta no es la edad de la grabación ni décimas de segundo
# UO.Timer().

SUB Main()
    # 1 es la línea anterior, no serial=1.
    # La entrada GetFoundedText/Line* seleccionada por la búsqueda no cambia.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 es la línea anterior, no serial=1.
- La entrada GetFoundedText/Line* seleccionada por la búsqueda no cambia.

### Guardar valor antes de la siguiente acción

```vb
# Guardar valor antes de la siguiente acción
#
# Lee el campo timestamp de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# Integer: sello discográfico en milisegundos desde el inicio de runtime, compatible con Now(). 0 para grabar hasta
# lanzar runtime; -1 para índice/hora no válidos. Esta no es la edad de la grabación ni décimas de segundo
# UO.Timer().

SUB Main()
    # value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
    # Para volver a leer la línea actual 0, llame al comando nuevamente; ya podría ser otra persona
    # registro.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
- Para volver a leer la línea actual 0, llame al comando nuevamente; Es posible que esta ya sea otra entrada.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
