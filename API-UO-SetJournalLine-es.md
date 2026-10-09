# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.

## Sintaxis exacta

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Parámetros

- `index` — Para el formulario (index,text): el índice actual es de 0, donde 0 es una nueva fila. Para el formulario (index): el número de líneas antiguas que se omitirán desde el principio del búfer interno, no el índice Journal; 0 elimina la restricción. Un límite negativo de un argumento se limita a 0.
- `StringIndex` — Nombre index en registro compatible de dos argumentos: índice actual Journal de 0.
- `text` — Nuevo texto para una línea existente, incluida la línea vacía. Requerido en forma de reemplazo de texto.
- `Text` — Mismo valor de text en registro compatible.

## Devuelve

Unit: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no cambia nada. La forma de un argumento no cambia el texto.

## Comportamiento

- El reemplazo es local, no se envía nada al servidor. Los campos de autor/hora se conservan. Una instantánea de texto ya seleccionada permanece igual hasta que se repita Journal o la búsqueda.
- El límite de un argumento es una extensión obsoleta: el número de líneas antiguas en el búfer actual; cuando los registros se eliminan/eliminan, su significado cambia. Para establecer un límite confiable entre acciones, use InJournalBetweenTimes con Now().
- Referencia principal en forma de dos argumentos: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetJournalLine

Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.

Formularios registrados:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

El reemplazo es local, no se envía nada al servidor. Los campos de autor/hora se conservan. Una instantánea de texto ya seleccionada permanece igual hasta que se repita Journal o la búsqueda.

Fragmento probado C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetJournalLine`.

#### 2. SetJournalLine

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El límite de un argumento es una extensión obsoleta: el número de líneas antiguas en el búfer actual; cuando los registros se eliminan/eliminan, su significado cambia. Para establecer un límite confiable entre acciones, use InJournalBetweenTimes con Now().

Fragmento probado C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Referencia principal en forma de dos argumentos: 

Fragmento probado C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Referencia principal en forma de dos argumentos: 

Fragmento probado C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetJournalLine`.

#### 5. SetJournalLine

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Referencia principal en forma de dos argumentos: 

Fragmento probado C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetJournalLine`.

Unit: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no cambia nada. La forma de un argumento no cambia el texto.


## Ejemplos

### Marcar la última línea

```vb
# Marcar la última línea
#
# Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.
#
# Unit: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no hace nada
# cambios. La forma de un argumento no cambia el texto.

SUB Main()
    # 0 - nueva línea; el segundo argumento es su nuevo texto completo.
    # Esto cambia el búfer local. Entre lectura y escritura pueden llegar nuevos mensajes; sin índice
    # es constante ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 - nueva línea; el segundo argumento es su nuevo texto completo.
- Esto cambia el búfer local. Entre lectura y escritura pueden llegar nuevos mensajes; el índice no es constante ID.

### Reemplazar texto con cadena vacía

```vb
# Reemplazar texto con cadena vacía
#
# Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.
#
# Unit: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no hace nada
# cambios. La forma de un argumento no cambia el texto.

SUB Main()
    # Una línea vacía reemplaza el texto, pero no elimina la entrada ni su autor.
    # Se omite el índice no válido. exists puede ser TRUE incluso con text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una línea vacía reemplaza el texto, pero no elimina la entrada ni su autor.
- Se omite el índice no válido. exists puede ser TRUE incluso con text="".

### Eliminar restricción de búsqueda

```vb
# Eliminar restricción de búsqueda
#
# Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.
#
# Unit: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no hace nada
# cambios. La forma de un argumento no cambia el texto.

SUB Main()
    # Un argumento 0 significa no omitir líneas antiguas; esta es otra forma de mando.
    # Busque sin restricciones y sin distinguir entre mayúsculas y minúsculas. Ningún texto es reemplazado por este formulario.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un argumento 0 significa no omitir líneas antiguas; esta es otra forma de mando.
- Busque sin restricciones y sin distinguir entre mayúsculas y minúsculas. Ningún texto es reemplazado por este formulario.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
