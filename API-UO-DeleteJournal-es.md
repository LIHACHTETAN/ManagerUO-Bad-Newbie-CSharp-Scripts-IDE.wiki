# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina líneas del registro local compartido.

## Sintaxis exacta

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## Parámetros

- `text` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía. Opcional solo para DeleteJournal: al transferir, las cadenas coincidentes se eliminan sin distinguir entre mayúsculas y minúsculas; sin un argumento, se elimina todo el búfer.

## Devuelve

Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

## Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1.
- Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan.
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. DeleteJournal

Elimina líneas del registro local compartido. En esta etapa se llama `DeleteJournal`. El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice se convertirá en -1. Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan. Directorio principal: 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 2. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 3. DeleteJournal

El método `DeleteJournal` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `DeleteJournal`.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteJournal`.

#### 4. DeleteJournal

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

#### 5. DeleteJournal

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
    UO.DeleteJournal()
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
    UO.DeleteJournal()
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
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de borrar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable text almacena la copia leída anteriormente y GetFoundedText ya está borrada.

### Eliminar solo el texto coincidente

```vb
# Eliminar solo el texto coincidente
#
# Elimina líneas del registro local compartido.
#
# Unit: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el
# contador de visitas y la selección de script actual.

SUB Main()
    # text contiene dos subcadenas. Las líneas de cualquiera de ellos se eliminan sin tener en
    # cuenta mayúsculas y minúsculas; los mensajes restantes permanecen.
    # found=0 si no hay nuevos mensajes adecuados después de la eliminación. El patrón vacío en esta
    # implementación coincide con todas las cadenas.

    # text contiene dos subcadenas. Las líneas de cualquiera de ellos se eliminan sin tener en cuenta mayúsculas y minúsculas; los mensajes restantes permanecen.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- text contiene dos subcadenas. Las líneas de cualquiera de ellos se eliminan sin tener en cuenta mayúsculas y minúsculas; los mensajes restantes permanecen.
- found=0 si no hay nuevos mensajes adecuados después de la eliminación. El patrón vacío en esta implementación coincide con todas las cadenas.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
