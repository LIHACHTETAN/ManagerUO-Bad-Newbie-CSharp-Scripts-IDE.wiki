# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el texto de la entrada del registro local más reciente.

## Sintaxis exacta

```text
UO.LastJournalMessage() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene texto vacío.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Actualiza la selección y los campos de Line* de la misma manera que Journal(0).
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el texto de la entrada del registro local más reciente.

Formularios registrados:
```text
UO.LastJournalMessage() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Actualiza la selección y los campos de Line* de la misma manera que Journal(0).

Fragmento probado C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetJournalText`.

String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene texto vacío.


## Ejemplos

### Leer y guardar texto

```vb
# Leer y guardar texto
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # No hay argumentos; text copia la última línea actual.
    # La impresión después de la lectura puede convertirse en sí misma en el último mensaje.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; text copia la última línea actual.
- La impresión después de la lectura puede convertirse en sí misma en el último mensaje.

### Comprobar subcadena

```vb
# Comprobar subcadena
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # InStr devuelve la posición de 1 o 0. Sólo se marca la última línea.
    # Para buscar en toda la revista, utilice InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- InStr devuelve la posición de 1 o 0. Sólo se marca la última línea.
- Para buscar en toda la revista, utilice InJournal.

### Comparar con el resultado de la búsqueda

```vb
# Comparar con el resultado de la búsqueda
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # matched se guarda hasta que se lee latest, por lo que no cambia con una nueva selección.
    # El último mensaje puede ser diferente al encontrado; found > 0 significa búsqueda exitosa.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- matched se guarda hasta que se lee latest, por lo que no cambia con una nueva selección.
- El último mensaje puede ser diferente al encontrado; found > 0 significa búsqueda exitosa.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
