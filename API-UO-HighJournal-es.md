# UO.HighJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el índice de registro máximo disponible.

## Sintaxis exacta

```text
UO.HighJournal() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: número de líneas menos 1 para un diario no vacío, -1 para uno vacío. En Basic, el índice 0 es la fila más nueva, el índice máximo es la más antigua. Este es el límite del índice, no el número de coincidencias.

## Comportamiento

- Los nuevos mensajes y la limpieza cambian los límites. El orden aquí es Journal(0) del registro nuevo al antiguo.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve el índice de registro máximo disponible.

Formularios registrados:
```text
UO.HighJournal() -> Any
```

Los nuevos mensajes y la limpieza cambian los límites. El orden aquí es Journal(0) desde el registro nuevo hasta el antiguo.

Fragmento probado C#:
```csharp
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorio principal: 

Fragmento probado C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `JournalEntryCount`.

Integer: número de líneas menos 1 para un diario no vacío, -1 para uno vacío. En Basic, el índice 0 es la fila más nueva, el índice máximo es la más antigua. Este es el límite del índice, no el número de coincidencias.


## Ejemplos

### Verificar entradas

```vb
# Verificar entradas
#
# Devuelve el índice de registro máximo disponible.
#
# Integer: número de líneas menos 1 para un diario no vacío, -1 para uno vacío. En Basic el índice 0 es
# En la fila más nueva, el índice máximo es el más antiguo. Este es el límite del índice, no el número.
# coincidencias.

SUB Main()
    # Un límite negativo significa un búfer vacío.
    # Si el búfer no está vacío, Journal(0) lee una nueva entrada.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un límite negativo significa un búfer vacío.
- Si el búfer no está vacío, Journal(0) lee una nueva entrada.

### Número de líneas disponibles

```vb
# Número de líneas disponibles
#
# Devuelve el índice de registro máximo disponible.
#
# Integer: número de líneas menos 1 para un diario no vacío, -1 para uno vacío. En Basic el índice 0 es
# En la fila más nueva, el índice máximo es el más antiguo. Este es el límite del índice, no el número.
# coincidencias.

SUB Main()
    # HighJournal=-1 cuando el diario está vacío, entonces total=0. LowJournal describe el límite inferior, no
    # número de líneas.
    # Este es el número total de filas almacenadas localmente; LineCount se refiere a la última búsqueda.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- HighJournal=-1 cuando el diario está vacío, entonces total=0. LowJournal describe el límite inferior, no el número de filas.
- Este es el número total de filas almacenadas localmente; LineCount se refiere a la última búsqueda.

### Leer línea en el borde

```vb
# Leer línea en el borde
#
# Devuelve el índice de registro máximo disponible.
#
# Integer: número de líneas menos 1 para un diario no vacío, -1 para uno vacío. En Basic el índice 0 es
# En la fila más nueva, el índice máximo es el más antiguo. Este es el límite del índice, no el número.
# coincidencias.

SUB Main()
    # index se transfiere directamente a Journal, sin restar uno.
    # El índice puede cambiar con los mensajes entrantes; El búfer no se congela entre llamadas.

    VAR index = UO.HighJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- index se transfiere directamente a Journal, sin restar uno.
- El índice puede cambiar con los mensajes entrantes; El búfer no se congela entre llamadas.

---

[ru](API-UO-HighJournal) · [en](API-UO-HighJournal-en) · [uk](API-UO-HighJournal-uk) · [de](API-UO-HighJournal-de) · [fr](API-UO-HighJournal-fr) · [it](API-UO-HighJournal-it) · [es](API-UO-HighJournal-es) · [zh-tw](API-UO-HighJournal-zh-tw) · [ja](API-UO-HighJournal-ja) · [ko](API-UO-HighJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
