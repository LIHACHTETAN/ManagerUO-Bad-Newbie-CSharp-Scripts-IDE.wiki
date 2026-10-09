# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.GetFoundedTextTimer() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetFoundedTextTimer

Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada. Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelve -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. Getter no ejecuta una búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda. Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFoundedTextTimer`.

Resultado del comando externo: Integer - momento de grabación en milisegundos desde el inicio de runtime, compatible con Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada.
#
# Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con
# Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de
# calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una
    # búsqueda exitosa.
    # Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con
    # Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de
    # calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada.
#
# Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con
# Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de
# calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o
    # vacío válido.

    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
- La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

### Guardar campo antes de la siguiente búsqueda

```vb
# Guardar campo antes de la siguiente búsqueda
#
# Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada.
#
# Integer: momento de grabación en milisegundos desde el comienzo de runtime, compatible con
# Now(). Las inscripciones antes de la salida dan 0. No hay elección también 0; una marca de
# calendario incorrecta da -1. Esto no es tiempo pasado ni décimas de segundo UO.Timer().

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved
    # ya contiene una copia del campo obligatorio.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
