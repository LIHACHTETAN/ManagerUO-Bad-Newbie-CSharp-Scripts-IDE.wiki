# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Espera un mensaje adecuado en el registro local.

## Sintaxis exacta

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Parámetros

- `StartTime` — Etiqueta de inicio requerida: Integer Now() en milisegundos, 0 es el inicio de la ejecución. También se acepta Decimal OLE date desde LineTime (fechas modernas 20000...100000 días). Los números enteros 20000...100000 son siempre milisegundos, no una fecha. No transmita la edad de la entrada.
- `Str` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía. Búsqueda que no distingue entre mayúsculas y minúsculas.
- `MaxWaitTimeMS` — Tiempo de espera obligatorio de Integer en milisegundos; un valor positivo limita la espera, 0 significa espera sin límite. Los valores negativos se limitan a 0. Detener el guión interrumpe la espera.

## Devuelve

Boolean - TRUE si se encuentra el texto, FALSE si hay un tiempo de espera positivo sin coincidencia. Esto no es un índice ni una cantidad. Los valores booleanos también pueden aparecer en el script como 1/0.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- El límite inicial se fija cuando se llama, el sondeo se produce aproximadamente cada 25 ms. La anticipación en sí misma no activa la habilidad o el objeto. LineCount después de esperar se refiere a la última búsqueda.
- Para filtrar solo cadenas del sistema, use WaitJournalLineSystem.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Espera un mensaje adecuado en el registro local.

Formularios registrados:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El límite inicial se fija cuando se llama, el sondeo se produce aproximadamente cada 25 ms. La anticipación en sí misma no activa la habilidad o el objeto. LineCount después de esperar se refiere a la última búsqueda.

Fragmento probado C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para filtrar solo cadenas del sistema, use WaitJournalLineSystem.

Fragmento probado C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorio principal: 

Fragmento probado C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `InJournalBetweenTimes`.

#### 5. Wait

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorio principal: 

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

Boolean - TRUE si se encuentra el texto, FALSE si hay un tiempo de espera positivo sin coincidencia. Esto no es un índice ni una cantidad. Los valores booleanos también pueden aparecer en el script como 1/0.


## Ejemplos

### Esperando después de la etiqueta guardada

```vb
# Esperando después de la etiqueta guardada
#
# Espera un mensaje adecuado en el registro local.
#
# Boolean - TRUE si se encuentra el texto, FALSE si hay un tiempo de espera positivo sin coincidencia. esto no es
# índice y no cantidad. Los valores booleanos también pueden aparecer en el script como 1/0.

SUB Main()
    # started: frontera antes de esperar. 3000: espera máxima en milisegundos. La plantilla contiene dos
    # resultado.
    # FALSE: texto no encontrado durante este período; el servidor podría haber usado una redacción diferente.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- started: frontera antes de esperar. 3000: espera máxima en milisegundos. El patrón contiene dos resultados.
- FALSE: texto no encontrado durante este período; el servidor podría haber usado una redacción diferente.

### Una breve comprobación desde el inicio de la ejecución.

```vb
# Una breve comprobación desde el inicio de la ejecución.
#
# Espera un mensaje adecuado en el registro local.
#
# Boolean - TRUE si se encuentra el texto, FALSE si hay un tiempo de espera positivo sin coincidencia. esto no es
# índice y no cantidad. Los valores booleanos también pueden aparecer en el script como 1/0.

SUB Main()
    # 0 es el inicio de runtime, no el tiempo de espera. 100 - tiempo de espera.
    # Es posible que la línea encontrada ya esté en el registro antes de la llamada.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el inicio de runtime, no el tiempo de espera. 100 - tiempo de espera.
- Es posible que la línea encontrada ya esté en el registro antes de la llamada.

### Límite de calendario de la fila seleccionada

```vb
# Límite de calendario de la fila seleccionada
#
# Espera un mensaje adecuado en el registro local.
#
# Boolean - TRUE si se encuentra el texto, FALSE si hay un tiempo de espera positivo sin coincidencia. esto no es
# índice y no cantidad. Los valores booleanos también pueden aparecer en el script como 1/0.

SUB Main()
    # stamp almacena Decimal LineTime sin CInt/STR: esta es una fecha del calendario, no Now(). 1500—
    # Milisegundos de espera.
    # La frontera está encendida. La cadena seleccionada en sí puede ser adecuada si contiene response.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- stamp almacena Decimal LineTime sin CInt/STR: esta es una fecha del calendario, no Now(). 1500: milisegundos de espera.
- La frontera está encendida. La cadena seleccionada en sí puede ser adecuada si contiene response.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
