# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.

## Sintaxis exacta

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Parámetros

- `pattern` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `Str` — La subcadena buscada o varias alternativas a través de |, por ejemplo success|failed. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `maxLinesOrIgnoreCase` — Sólo la forma de dos argumentos: -1: todo el registro disponible, sin distinguir entre mayúsculas y minúsculas; 0: no marque ninguna fila; número positivo: no marque más de este número de últimas líneas, distingue entre mayúsculas y minúsculas. Otros valores negativos se limitan a 0.
- `serial` — El tercer argumento y los siguientes incluyen la forma ampliada. El segundo argumento de este formulario es el numérico serial del autor del mensaje, no graphic/type. -1 desactiva el filtro; 0 elige serial=0. La cadena Hex con un número también se convierte en un número; El nombre de alias del objeto no está permitido aquí.
- `color` — El tercer argumento de la forma extendida es el numérico UO hue; -1 o 0xFFFF desactiva el filtro. 0 elige hue=0. Esto no es RGB.
- `startTime` — Etiqueta inicial opcional Now(), Integer en milisegundos. Cuando se especifica un endTime positivo, el valor startTime=0 significa el inicio de la ejecución. Si ambas notas faltan o no son positivas, no hay filtro de tiempo.
- `endTime` — Etiqueta final opcional Now(), Integer en milisegundos. Ausente o 0 - hora actual. El orden de los límites positivos no es significativo. La etiqueta futura se limita al tiempo actual.
- `newestOnly` — Opcional Boolean, predeterminado FALSE. TRUE deja de buscar después del primer partido; LineCount luego 0 o 1. FALSE cuenta todas las líneas coincidentes y aún elige la más nueva.
- `caseSensitive` — Formulario extendido opcional Boolean, predeterminado FALSE. TRUE distingue entre mayúsculas y minúsculas. El formulario exclusivo pattern, por otro lado, siempre distingue entre mayúsculas y minúsculas.

## Devuelve

Integer - 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1 es la entrada más nueva, 2 es la anterior). Este no es el número de coincidencias o serial. Consulte result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). Este BASIC API utiliza el índice más 1; cero significa que no hay coincidencia.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- La búsqueda no espera texto nuevo. El patrón vacío en el InJournal actual coincide con cualquier cadena, pero no especifica una alternativa a ID; para comprobar si hay cadenas, utilice HighJournal/LowJournal.
- La forma de dos argumentos especifica el límite/registro, no serial. Para serial, es obligatorio transmitir también color. El SetJournalLine de un argumento puede limitar el área de búsqueda.
- Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. InJournal

Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.

Formularios registrados:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.

Fragmento probado C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InJournal`.

#### 2. InJournal

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La búsqueda no espera texto nuevo. El patrón vacío en el InJournal actual coincide con cualquier cadena, pero no especifica una alternativa a ID; para comprobar si hay cadenas, utilice HighJournal/LowJournal.

Fragmento probado C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InJournal`.

#### 3. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La forma de dos argumentos especifica el límite/registro, no serial. Para serial, es obligatorio transferir también color. El SetJournalLine de un argumento puede limitar el área de búsqueda.

Fragmento probado C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 4. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

Fragmento verificado C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 5. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

Fragmento verificado C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 6. Register

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633; 

Fragmento verificado C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

Integer - 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1 es la entrada más nueva, 2 es la anterior). Este no es el número de coincidencias o serial. Consulte result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). Este BASIC API utiliza el índice más 1; cero significa que no hay coincidencia.


## Ejemplos

### Verificar mensaje con distinción entre mayúsculas y minúsculas

```vb
# Verificar mensaje con distinción entre mayúsculas y minúsculas
#
# Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # pattern=You see es una subcadena, las mayúsculas y minúsculas son importantes. found=0 significa ausencia.
    # El texto se copia de la entrada encontrada; la llegada de un nuevo mensaje no lo reemplaza.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- pattern=You see es una subcadena, las mayúsculas y minúsculas son importantes. found=0 significa ausencia.
- El texto se copia de la entrada encontrada; la llegada de un nuevo mensaje no lo reemplaza.

### Las selecciones múltiples no distinguen entre mayúsculas y minúsculas.

```vb
# Las selecciones múltiples no distinguen entre mayúsculas y minúsculas.
#
# Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # El segundo argumento -1 elimina el límite de líneas y desactiva la distinción entre mayúsculas y minúsculas.
    # outcome=0 para success, 1 para failed; este es el número de la alternativa, no el ID del hablante.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El segundo argumento -1 elimina el límite de líneas y desactiva la distinción entre mayúsculas y minúsculas.
- outcome=0 para success, 1 para failed; este es el número de la alternativa, no el ID del hablante.

### Verifique solo las últimas veinte líneas

```vb
# Verifique solo las últimas veinte líneas
#
# Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # 20: líneas máximas a verificar, las mayúsculas y minúsculas son importantes. matches - número de líneas adecuadas en
    # zona comprobada.
    # found contiene la posición más 1, no matches. Grabar texto de diagnóstico también puede
    # reponer la revista.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 20: líneas máximas a verificar, las mayúsculas y minúsculas son importantes. matches es el número de filas coincidentes en el área marcada.
- found contiene la posición más 1, no matches. La escritura de texto de diagnóstico también se puede agregar al registro.

### Todas las opciones avanzadas

```vb
# Todas las opciones avanzadas
#
# Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # serial=0x00001234 - ejemplo del autor, color=0x0044 - hue. Reemplace con valores reales.
    # started/endTime: marcas de milisegundos.
    # TRUE detiene la búsqueda en la primera línea; FALSE no distingue entre mayúsculas y minúsculas. Esperando 350 ms
    # Por separado, el propio InJournal no espera.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- serial=0x00001234 - ejemplo del autor, color=0x0044 - hue. Reemplace con valores reales. started/endTime: marcas de milisegundos.
- TRUE detiene la búsqueda en la primera línea; FALSE no distingue entre mayúsculas y minúsculas. 350 espera ms por separado, InJournal no espera por sí mismo.

### Filtrar solo por tiempo

```vb
# Filtrar solo por tiempo
#
# Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
#
# Integer — 0, si no hay coincidencia; de lo contrario, el índice actual de la fila coincidente más reciente más 1 (1
# - la entrada más nueva, 2 - la anterior). Este no es el número de coincidencias o serial. comprobar
# result > 0. Para texto utilice GetFoundedText(), para cantidad utilice LineCount(). en esto
# BASIC API se utiliza el índice más 1; cero significa que no hay coincidencia.

SUB Main()
    # serial=-1 y color=-1 desactivan ambos filtros. Dos marcadores limitan el tiempo.
    # Se omiten newestOnly y caseSensitive: FALSE y FALSE. Sin coincidencia, se devuelve 0.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- serial=-1 y color=-1 desactivan ambos filtros. Dos marcadores limitan el tiempo.
- Se omiten newestOnly y caseSensitive: FALSE y FALSE. Sin coincidencia, se devuelve 0.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
