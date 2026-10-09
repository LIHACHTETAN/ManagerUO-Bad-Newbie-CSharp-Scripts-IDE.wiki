# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve serial el autor de la entrada de diario seleccionada.

## Sintaxis exacta

```text
UO.GetFoundedTextSerial() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección - 0x00000000. Este no es el type del tema ni el índice de la revista.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetFoundedTextSerial

Devuelve serial el autor de la entrada de diario seleccionada. Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelve -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. Getter no ejecuta una búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda. Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFoundedTextSerial`.

El resultado del comando externo: String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección - 0x00000000. Este no es el type del tema ni el índice de la revista.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve serial el autor de la entrada de diario seleccionada.
#
# String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección -
# 0x00000000. Este no es el type del tema ni el índice de la revista.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una
    # búsqueda exitosa.
    # String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección -
    # 0x00000000. Este no es el type del tema ni el índice de la revista.

    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección - 0x00000000. Este no es el type del tema ni el índice de la revista.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve serial el autor de la entrada de diario seleccionada.
#
# String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección -
# 0x00000000. Este no es el type del tema ni el índice de la revista.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o
    # vacío válido.

    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Devuelve serial el autor de la entrada de diario seleccionada.
#
# String - serial del autor en el formato 0x00001234 (8 hex-dígitos). No hay elección -
# 0x00000000. Este no es el type del tema ni el índice de la revista.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved
    # ya contiene una copia del campo obligatorio.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
