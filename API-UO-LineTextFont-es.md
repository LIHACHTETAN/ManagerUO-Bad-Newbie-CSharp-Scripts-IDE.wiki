# UO.LineTextFont

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la fuente de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.LineTextFont() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente del juego ID, no el tamaño de fuente IDE.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve la fuente de la entrada de registro seleccionada.

Formularios registrados:
```text
UO.LineTextFont() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente del juego ID, no el tamaño de fuente IDE.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve la fuente de la entrada de registro seleccionada.
#
# Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente para juegos ID,
# no el tamaño de fuente IDE.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente para juegos ID,
    # no el tamaño de fuente IDE.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextFont()
        UO.Print('Font ID: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente del juego ID, no el tamaño de fuente IDE.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve la fuente de la entrada de registro seleccionada.
#
# Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente para juegos ID,
# no el tamaño de fuente IDE.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextFont()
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
# Devuelve la fuente de la entrada de registro seleccionada.
#
# Integer — UO font ID del registro seleccionado (0...255 en el cliente); sin seleccionar 0. Esta es la fuente para juegos ID,
# no el tamaño de fuente IDE.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextFont()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineTextFont) · [en](API-UO-LineTextFont-en) · [uk](API-UO-LineTextFont-uk) · [de](API-UO-LineTextFont-de) · [fr](API-UO-LineTextFont-fr) · [it](API-UO-LineTextFont-it) · [es](API-UO-LineTextFont-es) · [zh-tw](API-UO-LineTextFont-zh-tw) · [ja](API-UO-LineTextFont-ja) · [ko](API-UO-LineTextFont-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
