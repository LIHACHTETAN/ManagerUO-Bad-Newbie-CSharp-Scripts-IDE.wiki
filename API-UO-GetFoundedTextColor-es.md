# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el color de la entrada de registro seleccionada.

## Sintaxis exacta

```text
UO.GetFoundedTextColor() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también es aceptable para el mensaje. Este no es RGB.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Getter no ejecuta la búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda.
- Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetFoundedTextColor

Devuelve el color de la entrada de registro seleccionada. Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelve -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. Getter no ejecuta una búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda. Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFoundedTextColor`.

Resultado del comando externo: String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también es aceptable para el mensaje. Este no es RGB.


## Ejemplos

### Leer campo después de la búsqueda

```vb
# Leer campo después de la búsqueda
#
# Devuelve el color de la entrada de registro seleccionada.
#
# String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también
# es aceptable para el mensaje. Este no es RGB.

SUB Main()
    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una
    # búsqueda exitosa.
    # String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también
    # es aceptable para el mensaje. Este no es RGB.

    # notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- notice es un ejemplo del texto buscado. Getter se llama sin parámetros solo después de una búsqueda exitosa.
- String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también es aceptable para el mensaje. Este no es RGB.

### Leer campo de una línea específica

```vb
# Leer campo de una línea específica
#
# Devuelve el color de la entrada de registro seleccionada.
#
# String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también
# es aceptable para el mensaje. Este no es RGB.

SUB Main()
    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    # La verificación index le permite distinguir entre la ausencia de un registro y un campo nulo o
    # vacío válido.

    # Journal(0) selecciona una nueva entrada. index y value se leen antes que Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# Devuelve el color de la entrada de registro seleccionada.
#
# String - UO hue en el formato 0x0044 (4 hex-dígitos). No hay elección - 0x0000; hue=0 también
# es aceptable para el mensaje. Este no es RGB.

SUB Main()
    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved
    # ya contiene una copia del campo obligatorio.
    # El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

    # La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera búsqueda selecciona success, la segunda reemplaza o restablece la selección. saved ya contiene una copia del campo obligatorio.
- El VAR guardado no cambia con una nueva búsqueda, borrado o recepción de mensajes.

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
