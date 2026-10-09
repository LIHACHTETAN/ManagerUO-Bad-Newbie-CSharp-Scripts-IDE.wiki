# UO.LineName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el nombre del autor de la entrada del diario seleccionada.

## Sintaxis exacta

```text
UO.LineName() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; cadena vacía sin selección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve el nombre del autor de la entrada del diario seleccionada.

Formularios registrados:
```text
UO.LineName() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; cadena vacía sin selección/sin nombre. Un nombre no garantiza la singularidad de un personaje.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve el nombre del autor de la entrada del diario seleccionada.
#
# String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; línea vacía sin
# elección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; línea vacía sin
    # elección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineName()
        UO.Print('Speaker: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; cadena vacía sin selección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve el nombre del autor de la entrada del diario seleccionada.
#
# String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; línea vacía sin
# elección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineName()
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
# Devuelve el nombre del autor de la entrada del diario seleccionada.
#
# String: el nombre del autor de la entrada seleccionada, por ejemplo System o el nombre del personaje; línea vacía sin
# elección/sin nombre. Un nombre no garantiza la singularidad de un personaje.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineName()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineName) · [en](API-UO-LineName-en) · [uk](API-UO-LineName-uk) · [de](API-UO-LineName-de) · [fr](API-UO-LineName-fr) · [it](API-UO-LineName-it) · [es](API-UO-LineName-es) · [zh-tw](API-UO-LineName-zh-tw) · [ja](API-UO-LineName-ja) · [ko](API-UO-LineName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
