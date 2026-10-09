# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina filas con el nombre del autor System.

## Sintaxis exacta

```text
UO.ClearSystemJournal() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

## Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1.
- System se reconoce por el nombre del autor, no distingue entre mayúsculas y minúsculas; este es el filtro de registro general ClassicUO.
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina filas con el nombre del autor System. En esta etapa se llama `DeleteSystemJournal`. El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1. System se reconoce por el nombre del autor, no distingue entre mayúsculas y minúsculas; Este es el filtro de registro general ClassicUO. Directorio principal: 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

El método `SelectJournalEntry` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SelectJournalEntry`.

#### 3. DeleteSystemJournal

El método `DeleteSystemJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DeleteSystemJournal`.

Resultado del comando externo: Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.


## Ejemplos

### Borrar el área de registro seleccionada

```vb
# Borrar el área de registro seleccionada
#
# Elimina filas con el nombre del autor System.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # No hay argumentos. Sólo se eliminan las filas System.
    # El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de
    # borrarla.

    # No hay argumentos. Sólo se eliminan las filas System.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. Sólo se eliminan las filas System.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

### Limpiar antes de esperar

```vb
# Limpiar antes de esperar
#
# Elimina filas con el nombre del autor System.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en
    # milisegundos.
    # Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también
    # afecta a otros scripts.

    # La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
    UO.ClearSystemJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
- Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también afecta a otros scripts.

### Verificar restablecer entrada seleccionada

```vb
# Verificar restablecer entrada seleccionada
#
# Elimina filas con el nombre del autor System.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
    # La variable text almacena la copia leída anteriormente y GetFoundedText ya está borrada.

    # Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable text almacena la copia leída anteriormente y GetFoundedText ya está borrada.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
