# UO.LineType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la categoría de texto de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.LineType() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve la categoría de texto de la entrada de registro seleccionada.

Formularios registrados:
```text
UO.LineType() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve la categoría de texto de la entrada de registro seleccionada.
#
# Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección
# 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección
    # 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineType()
        UO.Print('Text category: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve la categoría de texto de la entrada de registro seleccionada.
#
# Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección
# 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineType()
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
# Devuelve la categoría de texto de la entrada de registro seleccionada.
#
# Integer - categoría de cliente TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No hay elección
# 0. Esta es una categoría de visualización, no serial, no graphic ni MessageType.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineType) · [en](API-UO-LineType-en) · [uk](API-UO-LineType-uk) · [de](API-UO-LineType-de) · [fr](API-UO-LineType-fr) · [it](API-UO-LineType-it) · [es](API-UO-LineType-es) · [zh-tw](API-UO-LineType-zh-tw) · [ja](API-UO-LineType-ja) · [ko](API-UO-LineType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
