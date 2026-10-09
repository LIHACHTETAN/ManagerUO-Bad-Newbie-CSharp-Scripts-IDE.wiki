# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina líneas del registro local compartido.

## Sintaxis exacta

```text
UO.ClearJournal() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

## Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1.
- Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan.
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina líneas del registro local compartido. El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1. Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan. Directorio principal: 

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `DeleteJournal`.

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 3. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 4. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `DeleteJournal`.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 5. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DeleteJournal`.

#### 6. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DeleteJournal`.

Resultado del comando externo: Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.


## Ejemplos

### Borrar el área de registro seleccionada

```vb
# Borrar el área de registro seleccionada
#
# Elimina líneas del registro local compartido.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # No hay argumentos. Se eliminan todas las líneas del búfer compartido.
    # El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de
    # borrarla.

    # No hay argumentos. Se eliminan todas las líneas del búfer compartido.
    UO.ClearJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. Se eliminan todas las líneas del búfer compartido.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

### Limpiar antes de esperar

```vb
# Limpiar antes de esperar
#
# Elimina líneas del registro local compartido.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en
    # milisegundos.
    # Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también
    # afecta a otros scripts.

    # La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
    UO.ClearJournal()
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
# Elimina líneas del registro local compartido.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
    # La variable text almacena la copia leída anteriormente y GetFoundedText ya está borrada.

    # Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
    VAR text = UO.Journal(0)
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable text almacena la copia leída anteriormente y GetFoundedText ya está borrada.

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
