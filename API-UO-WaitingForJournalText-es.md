# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.

## Sintaxis exacta

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Parámetros

- `startTime` — Etiqueta obligatoria Now(), Integer milisegundos desde el inicio de runtime. Se marcan las líneas con una etiqueta no menor a startTime; 0 incluye entradas con una etiqueta cero.
- `maxDelay` — Tiempo máximo de espera obligatorio en milisegundos. 0 y valores negativos significan un paso inmediato en lugar de una espera infinita.
- `text` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `equals` — Opcional Integer: 0 (predeterminado) - subcadena; valor distinto de cero: todo el texto debe coincidir con una alternativa.
- `ignoreCase` — Opcional Integer: 0 (predeterminado): distingue entre mayúsculas y minúsculas; distinto de cero: ignorar.
- `skillNameOrObjectId` — Habilidad opcional por nombre, cadena serial/hex o alias de objeto resoluble. Primero se reconoce el nombre de la habilidad; en caso contrario, se utiliza el objeto. 0/cadena vacía deshabilita la acción. La habilidad/objeto se activa una vez antes de la búsqueda.

## Devuelve

Unit: sin valor de retorno, no asigne la llamada a una variable. Después de completar GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1: no encontrado/registro eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de tiempo de espera cero.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitingForJournalText

Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.

Formularios registrados:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingForJournalText`.

#### 2. WaitingForJournalText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado de Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

Fragmento probado C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingForJournalText`.

#### 3. WaitingForJournalText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado de Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

Fragmento probado C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingForJournalText`.

#### 4. WaitingForJournalText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado de Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

Fragmento probado C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingForJournalText`.

#### 5. JournalEntryCount

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado de Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

Fragmento probado C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `JournalEntryCount`.

#### 6. Wait

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Encuesta con pausa hasta 25 ms; detener el guión lo interrumpe. Una lista vacía de alternativas no encuentra texto. Para el resultado de Boolean, utilice WaitJournalLine con sus propios parámetros y el significado de un tiempo de espera cero.

Fragmento probado C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Wait`.

Unit: sin valor de retorno, no asigne la llamada a una variable. Después de completar GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1: no encontrado/registro eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.


## Ejemplos

### Espere una subcadena

```vb
# Espere una subcadena
#
# Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.
#
# Unit: sin valor de retorno, no asigne la llamada a una variable. Después de la finalización
# GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1 - no encontrado/registro
# eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.

SUB Main()
    # startTime — marcar antes de esperar; maxDelay=2000 ms; comparación de subcadenas que distingue entre mayúsculas y minúsculas.
    # El comando no devuelve TRUE/FALSE: la entrada seleccionada está marcada.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- startTime — marcar antes de esperar; maxDelay=2000 ms; comparación de subcadenas que distingue entre mayúsculas y minúsculas.
- El comando no devuelve TRUE/FALSE: la entrada seleccionada está marcada.

### Coincidencia exacta sin caso

```vb
# Coincidencia exacta sin caso
#
# Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.
#
# Unit: sin valor de retorno, no asigne la llamada a una variable. Después de la finalización
# GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1 - no encontrado/registro
# eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.

SUB Main()
    # startTime=0; maxDelay=0 - una pasada. equals=1 - todo texto, ignoreCase=1 - sin mayúsculas y minúsculas.
    # Se muestra el número alternativo 0 o 1; una fila larga con palabras adicionales no funcionará.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- startTime=0; maxDelay=0 - una pasada. equals=1 - todo texto, ignoreCase=1 - sin mayúsculas y minúsculas.
- Se muestra el número alternativo 0 o 1; una fila larga con palabras adicionales no funcionará.

### Ejecute la habilidad y espere resultados.

```vb
# Ejecute la habilidad y espere resultados.
#
# Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.
#
# Unit: sin valor de retorno, no asigne la llamada a una variable. Después de la finalización
# GetFoundedTextIndex >= 0 significa que la entrada seleccionada todavía está disponible; -1 - no encontrado/registro
# eliminado. GetFoundedTextID muestra la alternativa coincidente solo si la selección es exitosa.

SUB Main()
    # El sexto argumento Hiding ejecuta la habilidad una vez. equals=0 - subcadena, ignoreCase=1 - sin
    # registrarse.
    # Las palabras hidden/failed son ejemplos, reemplázalas con el texto de tu servidor. En lugar de una habilidad, puedes especificar
    # serial o lastobject para usar el artículo.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El sexto argumento Hiding ejecuta la habilidad una vez. equals=0 - subcadena, ignoreCase=1 - sin mayúsculas y minúsculas.
- Las palabras hidden/failed son ejemplos, reemplázalas con el texto de tu servidor. En lugar de una habilidad, puedes especificar serial o lastobject para usar el elemento.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
