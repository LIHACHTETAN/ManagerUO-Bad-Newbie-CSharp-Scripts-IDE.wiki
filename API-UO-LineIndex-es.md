# UO.LineIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.

## Sintaxis exacta

```text
UO.LineIndex() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer es el índice actual de 0 (fila más nueva). -1 significa que no hay opción o que la entrada seleccionada ya ha sido eliminada/desalojada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- El índice se vuelve a calcular en función de la identidad del registro. Los nuevos mensajes lo aumentan. El antiguo índice almacenado no es permanente ID; GetFoundedText es más seguro para enviar mensajes de texto.
- Directorio principal: ; el orden del índice se adapta a Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.

Formularios registrados:
```text
UO.LineIndex() -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetFoundedTextIndex

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El índice se vuelve a calcular en función de la identidad del registro. Los nuevos mensajes lo aumentan. El antiguo índice guardado no es permanente ID; GetFoundedText es más seguro para enviar mensajes de texto.

Fragmento probado C#:
```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFoundedTextIndex`.

Integer es el índice actual de 0 (fila más nueva). -1 significa que no hay opción o que la entrada seleccionada ya ha sido eliminada/desalojada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.


## Ejemplos

### Índice del registro encontrado

```vb
# Índice del registro encontrado
#
# Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.
#
# Integer es el índice actual de 0 (fila más nueva). -1 significa que no hay elección ni selección
# la entrada ya ha sido eliminada/desalojada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.

SUB Main()
    # Getter sin argumentos lee la selección del script actual. 0 - nueva línea, -1 - sin línea
    # buffer actual.
    # El texto se toma de la entrada guardada para que los mensajes nuevos no lo reemplacen.

    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.LineIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Getter sin argumentos lee la selección del script actual. 0 - nueva línea, -1 - ninguna línea en el búfer actual.
- El texto se toma de la entrada guardada para que los mensajes nuevos no lo reemplacen.

### Consultar lectura anticipada

```vb
# Consultar lectura anticipada
#
# Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.
#
# Integer es el índice actual de 0 (fila más nueva). -1 significa que no hay elección ni selección
# la entrada ya ha sido eliminada/desalojada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.

SUB Main()
    # Journal(0) selecciona la última entrada; la verificación excluye un registro vacío.
    # Se permite un text vacío para una entrada válida.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Journal(0) selecciona la última entrada; la verificación excluye un registro vacío.
- Se permite un text vacío para una entrada válida.

### Actualizar índice después de esperar

```vb
# Actualizar índice después de esperar
#
# Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.
#
# Integer es el índice actual de 0 (fila más nueva). -1 significa que no hay elección ni selección
# la entrada ya ha sido eliminada/desalojada. Este no es el resultado de InJournal: no es necesario restar 1 del índice.

SUB Main()
    # Esperar 100 ms permite que lleguen nuevos mensajes. after vuelve a encontrar la misma entrada.
    # after puede aumentar o convertirse en -1 cuando se elimina; GetFoundedText todavía contiene datos guardados
    # texto.

    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.LineIndex()
        UO.Wait(100)
        VAR after = UO.LineIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Esperar 100 ms permite que lleguen nuevos mensajes. after vuelve a encontrar la misma entrada.
- after puede aumentar o convertirse en -1 cuando se elimina; GetFoundedText todavía contiene el texto guardado.

---

[ru](API-UO-LineIndex) · [en](API-UO-LineIndex-en) · [uk](API-UO-LineIndex-uk) · [de](API-UO-LineIndex-de) · [fr](API-UO-LineIndex-fr) · [it](API-UO-LineIndex-it) · [es](API-UO-LineIndex-es) · [zh-tw](API-UO-LineIndex-zh-tw) · [ja](API-UO-LineIndex-ja) · [ko](API-UO-LineIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
