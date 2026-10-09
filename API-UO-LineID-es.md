# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el valor numérico serial del autor de la entrada de diario seleccionada.

## Sintaxis exacta

```text
UO.LineID() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Autor de Integer - 32-bit serial. No hay elección - 0. El bit más significativo puede resultar en un número negativo debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. Este no es graphic/type.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve el valor numérico serial del autor de la entrada de diario seleccionada.

Formularios registrados:
```text
UO.LineID() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Autor de Integer - 32-bit serial. No hay elección - 0. El bit más significativo puede resultar en un número negativo debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. Este no es graphic/type.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve el valor numérico serial del autor de la entrada de diario seleccionada.
#
# Integer - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede dar un número negativo.
# debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. esto no es
# graphic/type.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # Integer - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede dar un número negativo.
    # debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. esto no es
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Autor de Integer - 32-bit serial. No hay elección - 0. El bit más significativo puede resultar en un número negativo debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. Este no es graphic/type.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve el valor numérico serial del autor de la entrada de diario seleccionada.
#
# Integer - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede dar un número negativo.
# debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. esto no es
# graphic/type.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Devuelve el valor numérico serial del autor de la entrada de diario seleccionada.
#
# Integer - 32-bit serial del autor. No hay elección - 0. El bit más significativo puede dar un número negativo.
# debido a signed Integer; GetFoundedTextSerial conserva la representación completa de hex. esto no es
# graphic/type.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
