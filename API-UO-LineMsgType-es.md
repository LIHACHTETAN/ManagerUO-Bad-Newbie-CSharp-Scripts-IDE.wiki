# UO.LineMsgType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.LineMsgType() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No hay elección 0. Estos códigos son Classic UO; no los reemplace con números diferentes de ejemplos de terceros.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.

Formularios registrados:
```text
UO.LineMsgType() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No hay elección 0. Estos códigos son Classic UO; no los reemplace con números diferentes de ejemplos de terceros.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.
#
# Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No hay elección 0. Estos son los códigos Classic UO; no los sustituyas por números diferentes de terceros
# ejemplos.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de tener éxito
    # buscar.
    # Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
    # Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
    # Party. No hay elección 0. Estos son los códigos Classic UO; no los sustituyas por números diferentes de terceros
    # ejemplos.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineMsgType()
        UO.Print('Message type: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No hay elección 0. Estos códigos son Classic UO; no los reemplace con números diferentes de ejemplos de terceros.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.
#
# Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No hay elección 0. Estos son los códigos Classic UO; no los sustituyas por números diferentes de terceros
# ejemplos.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o vacío válido.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineMsgType()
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
# Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.
#
# Integer - código MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No hay elección 0. Estos son los códigos Classic UO; no los sustituyas por números diferentes de terceros
# ejemplos.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia
    # el campo requerido.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineMsgType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-LineMsgType) · [en](API-UO-LineMsgType-en) · [uk](API-UO-LineMsgType-uk) · [de](API-UO-LineMsgType-de) · [fr](API-UO-LineMsgType-fr) · [it](API-UO-LineMsgType-it) · [es](API-UO-LineMsgType-es) · [zh-tw](API-UO-LineMsgType-zh-tw) · [ja](API-UO-LineMsgType-ja) · [ko](API-UO-LineMsgType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
