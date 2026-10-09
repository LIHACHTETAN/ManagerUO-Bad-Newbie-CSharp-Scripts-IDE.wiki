# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.

## Sintaxis exacta

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Parámetros

- `pattern` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `text` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `startTime` — Etiqueta requerida Now(): Integer milisegundos desde el inicio de runtime. 0 - inicio de ejecución. Esta no es la antigüedad del registro ni la fecha fraccionaria LineTime.
- `endTime` — Etiqueta final opcional Now(). Si se omite o no es positivo, se utiliza la hora actual. Los límites positivos se pueden transmitir en orden inverso; el límite futuro se limita al tiempo actual.
- `limit` — Cuarto argumento opcional: -1: sin límite y sin distinción entre mayúsculas y minúsculas; número positivo: líneas máximas en el intervalo, distingue entre mayúsculas y minúsculas; 0 y valores negativos excepto -1: no verifique las filas.
- `maxLinesOrIgnoreCase` — Otro nombre para el cuarto argumento de limit en el registro compatible es: -1 deshabilita el límite y la distinción entre mayúsculas y minúsculas; de lo contrario, el límite de filas no negativo.

## Devuelve

Integer - 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1 es la entrada más nueva, 2 es la anterior). Este no es el número de coincidencias o serial. Consulte result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). Este BASIC API utiliza el índice más 1; cero significa que no hay coincidencia.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Los formularios con dos o tres argumentos distinguen entre mayúsculas y minúsculas. Se incluyen las fronteras. Calcular el intervalo no detiene el guión.
- Aquí, pase etiquetas completas a Now(). LineTime devuelve otra unidad. Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. InJournalBetweenTimes

Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.

Formularios registrados:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Los formularios con dos o tres argumentos distinguen entre mayúsculas y minúsculas. Se incluyen las fronteras. Calcular el intervalo no detiene el guión.

Fragmento probado C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Aquí, pase etiquetas completas a Now(). LineTime devuelve otra unidad. Directorio principal: 

Fragmento probado C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Aquí, pase etiquetas completas a Now(). LineTime devuelve otra unidad. Directorio principal: 

Fragmento probado C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1 es la entrada más nueva, 2 es la anterior). Este no es el número de coincidencias o serial. Consulte result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). Este BASIC API utiliza el índice más 1; cero significa que no hay coincidencia.


## Ejemplos

### Comprobar mensajes después de la acción

```vb
# Comprobar mensajes después de la acción
#
# Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # started se guarda hasta UseSkill. endTime omitido - hasta la hora actual; hidden - ejemplo
    # texto del servidor.
    # Se tiene en cuenta el caso. El mensaje no prueba el estado actual; UO.Hidden() lee el estado
    # personaje.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- started se guarda hasta UseSkill. endTime omitido - hasta la hora actual; hidden es un ejemplo de texto de servidor.
- Se tiene en cuenta el caso. El mensaje no prueba el estado actual; UO.Hidden() lee el estado del personaje.

### Intervalo fijo desde el inicio.

```vb
# Intervalo fijo desde el inicio.
#
# Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # startTime=0 — inicio de ejecución; ended es la etiqueta final guardada en milisegundos.
    # Los mensajes nuevos posteriores a ended no están incluidos. También están disponibles las entradas antiguas anteriores al lanzamiento de runtime
    # intervalo.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- startTime=0 — inicio de ejecución; ended es la etiqueta final guardada en milisegundos.
- Los mensajes nuevos posteriores a ended no están incluidos. Los registros antiguos anteriores al lanzamiento de runtime también están fuera del intervalo.

### Alternativas de intervalo y que no distinguen entre mayúsculas y minúsculas

```vb
# Alternativas de intervalo y que no distinguen entre mayúsculas y minúsculas
#
# Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # El último -1 elimina el límite de filas y desactiva mayúsculas y minúsculas. El tercer argumento es la etiqueta final,
    # no es un retraso.
    # Resultado ID: 0 para success, 1 para failed. Es necesario marcar found > 0.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El último -1 elimina el límite de filas y desactiva mayúsculas y minúsculas. El tercer argumento es la etiqueta final, no el retraso.
- Resultado ID: 0 para success, 1 para failed. Es necesario marcar found > 0.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
