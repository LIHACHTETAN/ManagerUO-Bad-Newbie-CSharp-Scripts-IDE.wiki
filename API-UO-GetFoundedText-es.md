# UO.GetFoundedText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el texto guardado de la entrada del diario seleccionada por este script.

## Sintaxis exacta

```text
UO.GetFoundedText() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String — texto seleccionado o cadena vacía si no hay selección. Una entrada existente también puede tener texto vacío. No es un serial, un índice ni un indicador booleano de éxito.

## Comportamiento

- InJournal, InJournalBetweenTimes, Journal/GetJournal y LastJournalMessage cambian la selección. Una búsqueda sin resultados, un índice Journal inválido o el borrado mediante este script la restablece. No recibe argumentos ni realiza otra búsqueda.
- Los mensajes nuevos no sustituyen el texto guardado. Si la entrada se elimina o se descarta del búfer, el texto permanece, pero GetFoundedTextIndex/LineIndex devuelve -1. Otro script puede vaciar el diario compartido; las variables guardadas no cambian.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetFoundedText

Devuelve el texto de la entrada de registro seleccionada. Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelve -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. Getter no ejecuta una búsqueda y no selecciona la fila más nueva. Los valores nulos/vacíos pueden ser datos válidos; considere el resultado de la búsqueda. Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFoundedText`.

Resultado del comando externo: String - texto de la entrada seleccionada; Línea vacía sin selección. Se acepta texto en blanco para una entrada existente.


## Ejemplos

### Leer un mensaje encontrado

```vb
# Leer un mensaje encontrado
#
# Lee el texto guardado de la entrada del diario seleccionada por este script.
#
# String — texto seleccionado o cadena vacía si no hay selección. Una entrada existente también
# puede tener texto vacío. No es un serial, un índice ni un indicador booleano de éxito.

SUB Main()
    # needle es una subcadena que distingue mayúsculas y minúsculas. Compruebe InJournal > 0:
    # devuelve la posición más 1, no el número de coincidencias.

    IF UO.InJournal('needle') > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- needle es una subcadena que distingue mayúsculas y minúsculas. Compruebe InJournal > 0: devuelve la posición más 1, no el número de coincidencias.

### Leer una línea seleccionada

```vb
# Leer una línea seleccionada
#
# Lee el texto guardado de la entrada del diario seleccionada por este script.
#
# String — texto seleccionado o cadena vacía si no hay selección. Una entrada existente también
# puede tener texto vacío. No es un serial, un índice ni un indicador booleano de éxito.

SUB Main()
    # Journal(0) selecciona la entrada más reciente. Guarde texto e índice antes de Print, que puede
    # añadir un mensaje. Un texto vacío no demuestra que falte la entrada.

    VAR latest = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR text = UO.GetFoundedText()
    IF index >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Journal(0) selecciona la entrada más reciente. Guarde texto e índice antes de Print, que puede añadir un mensaje. Un texto vacío no demuestra que falte la entrada.

### Guardar el texto antes de otra búsqueda

```vb
# Guardar el texto antes de otra búsqueda
#
# Lee el texto guardado de la entrada del diario seleccionada por este script.
#
# String — texto seleccionado o cadena vacía si no hay selección. Una entrada existente también
# puede tener texto vacío. No es un serial, un índice ni un indicador booleano de éxito.

SUB Main()
    # saved copia el primer resultado antes de que la segunda búsqueda cambie la selección. Los
    # mensajes y búsquedas posteriores no modifican esa variable.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedText()
        VAR another = UO.InJournal('failed')
        UO.Print(saved)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- saved copia el primer resultado antes de que la segunda búsqueda cambie la selección. Los mensajes y búsquedas posteriores no modifican esa variable.

---

[ru](API-UO-GetFoundedText) · [en](API-UO-GetFoundedText-en) · [uk](API-UO-GetFoundedText-uk) · [de](API-UO-GetFoundedText-de) · [fr](API-UO-GetFoundedText-fr) · [it](API-UO-GetFoundedText-it) · [es](API-UO-GetFoundedText-es) · [zh-tw](API-UO-GetFoundedText-zh-tw) · [ja](API-UO-GetFoundedText-ja) · [ko](API-UO-GetFoundedText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
