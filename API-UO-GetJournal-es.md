# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el texto de la línea en el índice actual y selecciona esta entrada para GetFoundedText/Line*.

## Sintaxis exacta

```text
UO.GetJournal(index:Integer) -> String
```

## Parámetros

- `index` — Obligatorio Integer es el índice actual: 0 significa la fila más nueva, 1 significa la anterior. Los índices se modifican cuando llegan los mensajes. Este no es un serial, ni una variante ID de la plantilla, ni un resultado positivo de InJournal.
- `StringIndex` — Obligatorio Integer es el índice actual: 0 significa la fila más nueva, 1 significa la anterior. Los índices se modifican cuando llegan los mensajes. Este no es un serial, ni una variante ID de la plantilla, ni un resultado positivo de InJournal.

## Devuelve

String: texto de la línea, o una línea vacía si el índice es incorrecto/la revista está vacía. Una fila existente también puede tener texto vacío: después de leer LineIndex >= 0 confirma que la entrada ha sido seleccionada. No es el número de líneas.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- La lectura directa restablece las alternativas ID; GetFoundedTextID/FoundedParamId después da 0. El propio Journal no recalcula el LineCount.
- Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetJournalText

Lee el texto de la línea en el índice actual y selecciona esta entrada para GetFoundedText/Line*. Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. La lectura directa restablece las alternativas ID; GetFoundedTextID/FoundedParamId después da 0. El propio Journal no recalcula el LineCount. Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetJournalText`.

Resultado del comando externo: String - texto de la línea, o una línea vacía si el índice es incorrecto/registro vacío. Una fila existente también puede tener texto vacío: después de leer LineIndex >= 0 confirma que la entrada ha sido seleccionada. No es el número de líneas.


## Ejemplos

### La última línea y su autor.

```vb
# La última línea y su autor.
#
# Lee el texto de la línea en el índice actual y selecciona esta entrada para
# GetFoundedText/Line*.
#
# String: texto de la línea, o una línea vacía si el índice es incorrecto/la revista está vacía.
# Una fila existente también puede tener texto vacío: después de leer LineIndex >= 0 confirma
# que la entrada ha sido seleccionada. No es el número de líneas.

SUB Main()
    # 0 es la línea más nueva. Primero se lee el texto y el autor, luego se muestra el resultado.
    # Print puede agregar un mensaje; Los text/author guardados se refieren a la entrada
    # seleccionada previamente.

    # 0 es la línea más nueva. Primero se lee el texto y el autor, luego se muestra el resultado.
    VAR text = UO.GetJournal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es la línea más nueva. Primero se lee el texto y el autor, luego se muestra el resultado.
- Print puede agregar un mensaje; Los text/author guardados se refieren a la entrada seleccionada previamente.

### Línea anterior si existe

```vb
# Línea anterior si existe
#
# Lee el texto de la línea en el índice actual y selecciona esta entrada para
# GetFoundedText/Line*.
#
# String: texto de la línea, o una línea vacía si el índice es incorrecto/la revista está vacía.
# Una fila existente también puede tener texto vacío: después de leer LineIndex >= 0 confirma
# que la entrada ha sido seleccionada. No es el número de líneas.

SUB Main()
    # 1 es la entrada anterior, HighJournal es el índice máximo disponible.
    # El registro puede cambiar entre llamadas. Para datos de fila que ya se han encontrado, utilice
    # GetFoundedText.

    # 1 es la entrada anterior, HighJournal es el índice máximo disponible.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 es la entrada anterior, HighJournal es el índice máximo disponible.
- El registro puede cambiar entre llamadas. Para datos de fila que ya se han encontrado, utilice GetFoundedText.

### Distinguir entre texto vacío y sin línea

```vb
# Distinguir entre texto vacío y sin línea
#
# Lee el texto de la línea en el índice actual y selecciona esta entrada para
# GetFoundedText/Line*.
#
# String: texto de la línea, o una línea vacía si el índice es incorrecto/la revista está vacía.
# Una fila existente también puede tener texto vacío: después de leer LineIndex >= 0 confirma
# que la entrada ha sido seleccionada. No es el número de líneas.

SUB Main()
    # LineIndex=-1 significa que la entrada seleccionada falta o está eliminada. Len(text)=0 en sí
    # mismo no significa esto.
    # Guarde el resultado de la prueba hasta que se agregue el resultado del diagnóstico al
    # registro.

    # LineIndex=-1 significa que la entrada seleccionada falta o está eliminada. Len(text)=0 en sí mismo no significa esto.
    VAR text = UO.GetJournal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- LineIndex=-1 significa que la entrada seleccionada falta o está eliminada. Len(text)=0 en sí mismo no significa esto.
- Guarde el resultado de la prueba hasta que se agregue el resultado del diagnóstico al registro.

---

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
