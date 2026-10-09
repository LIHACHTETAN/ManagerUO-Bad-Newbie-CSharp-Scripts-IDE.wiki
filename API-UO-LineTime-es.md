# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.LineTime() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Decimal — OLE Automation Date, número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. No hay elección 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia de dos de estas marcas se multiplica por 86400000 durante milisegundos.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.

Formularios registrados:
```text
UO.LineTime() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date, número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. No hay elección 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia de dos de estas marcas se multiplica por 86400000 durante milisegundos.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.
#
# Decimal — OLE Automation Date, el número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. sin
# seleccione 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia entre dos de esas marcas.
# multiplicado por 86400000 durante milisegundos.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # Decimal — OLE Automation Date, el número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. sin
    # seleccione 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia entre dos de esas marcas.
    # multiplicado por 86400000 durante milisegundos.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Decimal — OLE Automation Date, número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. No hay elección 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia de dos de estas marcas se multiplica por 86400000 durante milisegundos.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.
#
# Decimal — OLE Automation Date, el número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. sin
# seleccione 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia entre dos de esas marcas.
# multiplicado por 86400000 durante milisegundos.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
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
# Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.
#
# Decimal — OLE Automation Date, el número de días desde 30.12.1899, la parte fraccionaria especifica la hora del día. sin
# seleccione 0. Esto no son milisegundos Now() ni el Unix timestamp completo. La diferencia entre dos de esas marcas.
# multiplicado por 86400000 durante milisegundos.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
