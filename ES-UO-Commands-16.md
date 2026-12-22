# Comandos UO 16

<a name="entry-api-uo-hex2int"></a>

[Українська](UO-Commands-19#entry-api-uo-hex2int) · [Русский](RU-UO-Commands-19#entry-api-uo-hex2int) · [English](EN-UO-Commands-15#entry-api-uo-hex2int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hex2int) · [Français](FR-UO-Commands-16#entry-api-uo-hex2int) · [Italiano](IT-UO-Commands-15#entry-api-uo-hex2int) · [Español](ES-UO-Commands-16#entry-api-uo-hex2int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hex2int) · [日本語](JA-UO-Commands-17#entry-api-uo-hex2int) · [한국어](KO-UO-Commands-16#entry-api-uo-hex2int)

<a name="entry-api-uo-hex2int-uohex2int"></a>
## UO.Hex2Int

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-hex2int-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Hex2Int(object? value);
```

Convierte un valor numérico o texto numérico en un int.

<a name="entry-api-uo-hex2int-parámetros"></a>
### Parámetros

- `value` — int, double, double-texto o texto hexadecimal con 0x. Se permiten espacios alrededor de los bordes y del letrero. Las cadenas de alias "self"/"lasttarget" no están permitidas aquí.

<a name="entry-api-uo-hex2int-valor-devuelto"></a>
### Valor devuelto

int con bits 32; hexadecimal 0xFFFFFFFF da -1. double se trunca a cero con una verificación de rango. Matriz y null en NumberConversions.ToInt da 0.

<a name="entry-api-uo-hex2int-comportamiento"></a>
### Comportamiento

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, el tipo no admitido indica InvalidCastException; desbordamiento double: error de conversión.
- El formato inverso es UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

<a name="entry-api-uo-hex2int-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-hex2int-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-hex2int-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Convierte un valor numérico o texto numérico en un int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="entry-api-uo-hex2int-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, el tipo no admitido indica InvalidCastException; desbordamiento double: error de conversión.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="entry-api-uo-hex2int-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El formato inverso es UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hex2int-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](ES-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hidden"></a>

[Українська](UO-Commands-19#entry-api-uo-hidden) · [Русский](RU-UO-Commands-19#entry-api-uo-hidden) · [English](EN-UO-Commands-15#entry-api-uo-hidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hidden) · [Français](FR-UO-Commands-16#entry-api-uo-hidden) · [Italiano](IT-UO-Commands-15#entry-api-uo-hidden) · [Español](ES-UO-Commands-16#entry-api-uo-hidden) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hidden) · [日本語](JA-UO-Commands-17#entry-api-uo-hidden) · [한국어](KO-UO-Commands-16#entry-api-uo-hidden)

<a name="entry-api-uo-hidden-uohidden"></a>
## UO.Hidden

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-hidden-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Hidden();
int UO.Hidden(object? id);
```

Pone a prueba el sigilo del personaje.

<a name="entry-api-uo-hidden-parámetros"></a>
### Parámetros

- `id`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="entry-api-uo-hidden-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsHidden, 0 no tiene bandera o mobile falta. Esta es una bandera del servidor, no visibilidad detrás de una pared.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-hidden-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-hidden-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-hidden-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Hidden();
UO.Print("Hidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-hidden-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
#### 2. Objeto seleccionado y función completa ReadState - función de script

**Parámetros y flujo de ejecución:**

- lasttarget – objeto previamente seleccionado. Exists comprueba su presencia. obj es el único parámetro ReadState; la función devuelve el resultado del comando sin modificación. Su definición está incluida en el código copiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
#### 3. Observe un cambio en medio segundo - clase de script

**Parámetros y flujo de ejecución:**

- Dos llamadas sin argumentos leen self, UO.Wait(500) establece 500 milisegundos. Se comparan dos imágenes; se pueden omitir las transiciones intermedias. No hay una espera interminable.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hidden-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-hidden-uohidden--uohidden"></a>
#### `UO.Hidden()` — `UO.Hidden()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ES-Runtime-Helpers-6#helper-6c9510d369830259).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ES-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0): `Hidden("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddeninteger"></a>
#### `UO.Hidden(id)` — `UO.Hidden(Integer)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ES-Runtime-Helpers-F#helper-fb1ebcc94971dab1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ES-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddenstring"></a>
#### `UO.Hidden(id)` — `UO.Hidden(String)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ES-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ES-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-highjournal"></a>

[Українська](UO-Commands-19#entry-api-uo-highjournal) · [Русский](RU-UO-Commands-19#entry-api-uo-highjournal) · [English](EN-UO-Commands-15#entry-api-uo-highjournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-highjournal) · [Français](FR-UO-Commands-16#entry-api-uo-highjournal) · [Italiano](IT-UO-Commands-15#entry-api-uo-highjournal) · [Español](ES-UO-Commands-16#entry-api-uo-highjournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-highjournal) · [日本語](JA-UO-Commands-17#entry-api-uo-highjournal) · [한국어](KO-UO-Commands-16#entry-api-uo-highjournal)

<a name="entry-api-uo-highjournal-uohighjournal"></a>
## UO.HighJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-highjournal-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.HighJournal();
```

Devuelve el índice de registro máximo disponible.

<a name="entry-api-uo-highjournal-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-highjournal-valor-devuelto"></a>
### Valor devuelto
int: -1 cuando el cargador está vacío; de lo contrario, el número de registros almacenados menos 1 es el índice del registro más antiguo disponible. Journal/GetJournal usa índices cero desde el registro nuevo hasta el antiguo; un resultado positivo InJournal utiliza un conteo único diferente.

<a name="entry-api-uo-highjournal-comportamiento"></a>
### Comportamiento

- Los nuevos mensajes y la limpieza cambian los límites. El orden aquí es Journal(0) del registro nuevo al antiguo.

<a name="entry-api-uo-highjournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-highjournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.HighJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-highjournal-1-buscar-entradas---guión-directo"></a>
#### 1. Buscar entradas - guión directo

**Parámetros y flujo de ejecución:**

- Un límite negativo significa un búfer vacío.
- Si el búfer no está vacío, Journal(0) lee una nueva entrada.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-highjournal-2-número-de-líneas-disponibles---función-de-script"></a>
#### 2. Número de líneas disponibles - función de script

**Parámetros y flujo de ejecución:**

- HighJournal=-1 cuando el registro está vacío, entonces total=0. LowJournal describe el límite inferior, no el número de líneas.
- Este es el número total de filas almacenadas localmente; LineCount se refiere a la última búsqueda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

<a name="entry-api-uo-highjournal-3-leer-línea-en-el-borde---clase-de-script"></a>
#### 3. Leer línea en el borde - Clase de script

**Parámetros y flujo de ejecución:**

- El índice se pasa directamente a Journal, sin restar uno.
- El índice puede cambiar con los mensajes entrantes; El búfer no se congela entre llamadas.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-highjournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-highjournal-uohighjournal--uohighjournal"></a>
#### `UO.HighJournal()` — `UO.HighJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d9c13e4475dd62d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](ES-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignore"></a>

[Українська](UO-Commands-19#entry-api-uo-ignore) · [Русский](RU-UO-Commands-19#entry-api-uo-ignore) · [English](EN-UO-Commands-15#entry-api-uo-ignore) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignore) · [Français](FR-UO-Commands-16#entry-api-uo-ignore) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignore) · [Español](ES-UO-Commands-16#entry-api-uo-ignore) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignore) · [日本語](JA-UO-Commands-17#entry-api-uo-ignore) · [한국어](KO-UO-Commands-16#entry-api-uo-ignore)

<a name="entry-api-uo-ignore-uoignore"></a>
## UO.Ignore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ignore-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

Agrega o elimina serial de la lista de ignorados de búsqueda normal.

<a name="entry-api-uo-ignore-parámetros"></a>
### Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `objID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `stateValue` — Modo opcional. El número 0 se apaga, el número distinto de cero se enciende. Las líneas "off", "false" (no distingue entre mayúsculas y minúsculas) y exactamente "0" están desactivadas; cualquier otra línea incluye. Sin un argumento de modo: agregue.

<a name="entry-api-uo-ignore-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-ignore-comportamiento"></a>
### Comportamiento

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.
- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-ignore-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Agrega o elimina serial de la lista de ignorados de búsqueda normal.

```csharp
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="entry-api-uo-ignore-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignore-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**Parámetros:** `objID` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-7548cbe7e24542d9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ES-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**Parámetros:** `objID` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ES-Runtime-Helpers-6#helper-648ab5d0b9c490ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ES-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**Parámetros:** `objID` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ES-Runtime-Helpers-F#helper-f539198b3c3c5dc6).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ES-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="entry-api-uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**Parámetros:** `id` (Any), `stateValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ES-Runtime-Helpers-C#helper-c16646f8f796896c).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ES-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ES-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignoredistancecheck"></a>

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck"></a>
<a name="entry-api-uo-ignoredistancecheck-uoignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-ignoredistancecheck)

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-signatures"></a>
<a name="entry-api-uo-ignoredistancecheck-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-purpose"></a>
<a name="entry-api-uo-ignoredistancecheck-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — omisión del control local de distancia.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-parameters"></a>
<a name="entry-api-uo-ignoredistancecheck-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-returns"></a>
<a name="entry-api-uo-ignoredistancecheck-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-ownership"></a>
<a name="entry-api-uo-ignoredistancecheck-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-behavior"></a>
<a name="entry-api-uo-ignoredistancecheck-comportamiento-real"></a>
### Comportamiento real

El indicador omite los controles locales de distancia correspondientes al recoger/arrastrar y Follow. No carga objetos desconocidos; `DropCheckCoord` y las comprobaciones del servidor siguen activos.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-examples"></a>
<a name="entry-api-uo-ignoredistancecheck-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-chat"></a>
<a name="entry-api-uo-ignoredistancecheck-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-related"></a>
<a name="entry-api-uo-ignoredistancecheck-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)


<a name="entry-api-uo-ignoreoff"></a>

[Українська](UO-Commands-19#entry-api-uo-ignoreoff) · [Русский](RU-UO-Commands-19#entry-api-uo-ignoreoff) · [English](EN-UO-Commands-15#entry-api-uo-ignoreoff) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignoreoff) · [Français](FR-UO-Commands-16#entry-api-uo-ignoreoff) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignoreoff) · [Español](ES-UO-Commands-16#entry-api-uo-ignoreoff) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignoreoff) · [日本語](JA-UO-Commands-17#entry-api-uo-ignoreoff) · [한국어](KO-UO-Commands-16#entry-api-uo-ignoreoff)

<a name="entry-api-uo-ignoreoff-uoignoreoff"></a>
## UO.IgnoreOff

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ignoreoff-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.IgnoreOff(object? objID);
```

Elimina un serial de la lista de ignorados normal.

<a name="entry-api-uo-ignoreoff-parámetros"></a>
### Parámetros

- `objID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

<a name="entry-api-uo-ignoreoff-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-ignoreoff-comportamiento"></a>
### Comportamiento

- Bridge.Unignore elimina ID del Estado.IgnoredSerials. Otros filtros serial y con nombre AddIgnoreList no se borran; Los elementos no se eliminan del mundo.
- Cambio local de filtro de búsqueda; Los paquetes no se envían.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-ignoreoff-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ignoreoff-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-ignoreoff-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Elimina un serial de la lista de ignorados normal.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge.Unignore elimina ID del Estado.IgnoredSerials. Otros filtros serial y con nombre AddIgnoreList no se borran; Los elementos no se eliminan del mundo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambio local de filtro de búsqueda; Los paquetes no se envían.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignoreoff-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-773dbe2e8f23effc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ES-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorereset"></a>

[Українська](UO-Commands-19#entry-api-uo-ignorereset) · [Русский](RU-UO-Commands-19#entry-api-uo-ignorereset) · [English](EN-UO-Commands-15#entry-api-uo-ignorereset) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignorereset) · [Français](FR-UO-Commands-16#entry-api-uo-ignorereset) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignorereset) · [Español](ES-UO-Commands-16#entry-api-uo-ignorereset) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignorereset) · [日本語](JA-UO-Commands-17#entry-api-uo-ignorereset) · [한국어](KO-UO-Commands-16#entry-api-uo-ignorereset)

<a name="entry-api-uo-ignorereset-uoignorereset"></a>
## UO.IgnoreReset

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ignorereset-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.IgnoreReset();
```

Borra la lista normal de serial ignorados.

<a name="entry-api-uo-ignorereset-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-ignorereset-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-ignorereset-comportamiento"></a>
### Comportamiento

- Puente.IgnoreReset llama al Estado.IgnoredSerials.Borrar. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión puente general.
- No borra el nombre AddIgnoreList, no elimina objetos ni restablece los resultados de FindType.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-ignorereset-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ignorereset-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Borra la lista normal de serial ignorados.

```csharp
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.IgnoreReset llama al Estado.IgnoredSerials.Borrar. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión puente general.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="entry-api-uo-ignorereset-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No borra el nombre AddIgnoreList, no elimina objetos ni restablece los resultados de FindType.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignorereset-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ES-Runtime-Helpers-5#helper-54efd6ebcecd42b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](ES-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorestaminacheck"></a>

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck"></a>
<a name="entry-api-uo-ignorestaminacheck-uoignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-ignorestaminacheck)

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-signatures"></a>
<a name="entry-api-uo-ignorestaminacheck-firmas-de-c"></a>
### Firmas de C

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-purpose"></a>
<a name="entry-api-uo-ignorestaminacheck-finalidad"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — omisión del umbral local de resistencia.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-parameters"></a>
<a name="entry-api-uo-ignorestaminacheck-parámetros"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-returns"></a>
<a name="entry-api-uo-ignorestaminacheck-valor-devuelto"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `true`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-ownership"></a>
<a name="entry-api-uo-ignorestaminacheck-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-behavior"></a>
<a name="entry-api-uo-ignorestaminacheck-comportamiento-real"></a>
### Comportamiento real

En esta ejecución true fija `moveCheckStamina=0`, false fija 1. El paso entre personajes usa el umbral separado `moveThroughNPC`, que GUI IgnoreStamina no sustituye. El servidor puede rechazar el movimiento.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-examples"></a>
<a name="entry-api-uo-ignorestaminacheck-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-chat"></a>
<a name="entry-api-uo-ignorestaminacheck-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-related"></a>
<a name="entry-api-uo-ignorestaminacheck-órdenes-relacionadas"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)


<a name="entry-api-uo-injournal"></a>

[Українська](UO-Commands-19#entry-api-uo-injournal) · [Русский](RU-UO-Commands-19#entry-api-uo-injournal) · [English](EN-UO-Commands-15#entry-api-uo-injournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournal) · [Français](FR-UO-Commands-16#entry-api-uo-injournal) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournal) · [Español](ES-UO-Commands-16#entry-api-uo-injournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournal) · [日本語](JA-UO-Commands-17#entry-api-uo-injournal) · [한국어](KO-UO-Commands-16#entry-api-uo-injournal)

<a name="entry-api-uo-injournal-uoinjournal"></a>
## UO.InJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-injournal-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.InJournal(object? pattern);
int UO.InJournal(object? pattern, object? maxLinesOrIgnoreCase);
int UO.InJournal(object? pattern, object? serial, object? color);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly, object? caseSensitive);
```

Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.

<a name="entry-api-uo-injournal-parámetros"></a>
### Parámetros

- `pattern`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `maxLinesOrIgnoreCase`: solo la forma de dos argumentos: -1: todo el registro disponible, sin distinguir entre mayúsculas y minúsculas; 0 - no marque ninguna línea; número positivo: no marque más de este número de últimas líneas, distingue entre mayúsculas y minúsculas. Otros valores negativos se limitan a 0.
- `serial`: el tercer argumento y los siguientes incluyen la forma extendida. El segundo argumento de este formulario es el numérico serial del autor del mensaje, no graphic/type. -1 desactiva el filtro; 0 selecciona serial=0. Una cadena hexadecimal que contiene un número también se convierte en un número; El nombre de alias del objeto no está permitido aquí.
- `color` — El tercer argumento de la forma extendida es numérico UO hue; -1 o 0xFFFF desactiva el filtro. 0 selecciona hue=0. Esto no es RGB.
- `startTime` — Etiqueta de inicio opcional Now(), int en milisegundos. Dado un endTime positivo, el valor startTime=0 significa el inicio de la ejecución. Si ambas notas faltan o no son positivas, no hay filtro de tiempo.
- `endTime` — Etiqueta final opcional Now(), int en milisegundos. Ausente o 0 - hora actual. El orden de los límites positivos no es significativo. La etiqueta futura se limita al tiempo actual.
- `newestOnly`: opcional bool, predeterminado false. true deja de buscar después del primer partido; LineCount luego 0 o 1. false cuenta todas las líneas coincidentes y aún elige la más nueva.
- `caseSensitive` - Opcional bool forma extendida, predeterminado false. true distingue entre mayúsculas y minúsculas. Por otro lado, un formulario de solo patrón siempre distingue entre mayúsculas y minúsculas.

<a name="entry-api-uo-injournal-valor-devuelto"></a>
### Valor devuelto
int: 0 – no hay línea adecuada; un número positivo es la posición de la entrada coincidente más reciente, contando desde el final de todo el registro, comenzando con 1. Este no es el número de coincidencias ni el número alternativo del patrón. Para el índice cero use LineIndex/GetFoundedTextIndex, para el número de coincidencias use LineCount, para el número alternativo use GetFoundedTextID. Los mensajes nuevos posteriores pueden cambiar el índice, pero los campos guardados del registro seleccionado permanecen disponibles.

<a name="entry-api-uo-injournal-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- La búsqueda no espera texto nuevo. El patrón vacío en el InJournal actual coincide con cualquier cadena, pero no le da a ID una alternativa; para comprobar si hay cadenas, utilice HighJournal/LowJournal.
- La forma de dos argumentos especifica el límite/caso, no serial. Para serial es obligatorio pasar también el color. Un único argumento SetJournalLine puede limitar el área de búsqueda.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() proporciona el host de la ejecución actual: este es un número entero de milisegundos del mismo reloj nativo que utiliza el registro. No lo reemplaces con Environment.TickCount, hora Unix o tu propio Cronómetro: el origen será diferente. En un programa .cs/.csproj normal, llame a context.Now() en el CSharpScriptGlobals pasado.

<a name="entry-api-uo-injournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-injournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.InJournal("You see");
UO.Print("InJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournal-1-verificar-mensaje-que-distinga-entre-mayúsculas-y-minúsculas-script-directo"></a>
#### 1. Verificar mensaje que distinga entre mayúsculas y minúsculas: script directo

**Parámetros y flujo de ejecución:**

- patrón=Lo que ves es una subcadena, las mayúsculas y minúsculas son importantes. encontrado=0 significa ausente.
- El texto se copia de la entrada encontrada; la llegada de un nuevo mensaje no lo reemplaza.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-2-las-selecciones-múltiples-no-distinguen-entre-mayúsculas-y-minúsculas-función-de-secuencia-de-comandos"></a>
#### 2. Las selecciones múltiples no distinguen entre mayúsculas y minúsculas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El segundo argumento -1 elimina el límite de líneas y desactiva la distinción entre mayúsculas y minúsculas.
- resultado=0 para éxito, 1 para fracaso; este es el número de la alternativa, no el ID del hablante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-3-verifique-solo-las-últimas-veinte-líneas-clase-de-script"></a>
#### 3. Verifique solo las últimas veinte líneas: clase de script

**Parámetros y flujo de ejecución:**

- 20: número máximo de líneas a verificar, las mayúsculas y minúsculas son importantes. coincidencias: el número de líneas coincidentes en el área marcada.
- encontrado contiene la posición más 1, no coincide. La escritura de texto de diagnóstico también se puede agregar al registro.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

<a name="entry-api-uo-injournal-4-todas-las-opciones-avanzadas---script-directo"></a>
#### 4. Todas las opciones avanzadas - script directo

**Parámetros y flujo de ejecución:**

- serial=0x00001234 - ejemplo del autor, color=0x0044 - hue. Reemplace con valores reales. iniciado/endTime - marcas de milisegundos.
- true detiene la búsqueda en la primera línea; false no distingue entre mayúsculas y minúsculas. Esperando 350 ms por separado, InJournal no espera solo.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-5-filtrar-solo-por-tiempo-función-de-script"></a>
#### 5. Filtrar solo por tiempo: función de script

**Parámetros y flujo de ejecución:**

- serial=-1 y color=-1 desactivan ambos filtros. Dos marcadores limitan el tiempo.
- newestOnly y caseSensitive se omiten: false y false. Sin coincidencia, se devuelve 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalany"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(Any)`

**Parámetros:** `pattern` (Any/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-63120908418238ad).
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ES-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalstring"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(String)`

**Parámetros:** `pattern` (Any/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ES-Runtime-Helpers-0#helper-09adaceb2be61ed2).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](ES-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, -1, ignoreCase: false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-maxlinesorignorecase--uoinjournalstringinteger"></a>
#### `UO.InJournal(pattern, maxLinesOrIgnoreCase)` — `UO.InJournal(String,Integer)`

**Parámetros:** `pattern` (String), `maxLinesOrIgnoreCase` (Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ES-Runtime-Helpers-6#helper-68c36f19cb529c1a).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](ES-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase), ignoreCase: maxLinesOrIgnoreCase == -1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color--uoinjournalanyanyany"></a>
#### `UO.InJournal(pattern, serial, color)` — `UO.InJournal(Any,Any,Any)`

**Parámetros:** `pattern` (Any), `serial` (Any), `color` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ES-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime--uoinjournalanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime)` — `UO.InJournal(Any,Any,Any,Any)`

**Parámetros:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ES-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime--uoinjournalanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime)` — `UO.InJournal(Any,Any,Any,Any,Any)`

**Parámetros:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ES-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly--uoinjournalanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly)` — `UO.InJournal(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ES-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly-casesensitive--uoinjournalanyanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly, caseSensitive)` — `UO.InJournal(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any), `caseSensitive` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ES-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-injournalbetweentimes"></a>

[Українська](UO-Commands-19#entry-api-uo-injournalbetweentimes) · [Русский](RU-UO-Commands-19#entry-api-uo-injournalbetweentimes) · [English](EN-UO-Commands-15#entry-api-uo-injournalbetweentimes) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Français](FR-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Español](ES-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournalbetweentimes) · [日本語](JA-UO-Commands-17#entry-api-uo-injournalbetweentimes) · [한국어](KO-UO-Commands-16#entry-api-uo-injournalbetweentimes)

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimes"></a>
## UO.InJournalBetweenTimes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-injournalbetweentimes-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.InJournalBetweenTimes(object? pattern, object? startTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime, object? limit);
```

Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.

<a name="entry-api-uo-injournalbetweentimes-parámetros"></a>
### Parámetros

- `pattern`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía.
- `startTime` — Etiqueta obligatoria Now(): int milisegundos desde el inicio del tiempo de ejecución. 0 - inicio de ejecución. Esta no es la antigüedad del registro ni la fecha fraccionaria LineTime.
- `endTime` — Etiqueta final opcional Now(). Si se omite o no es positivo, se utiliza la hora actual. Los límites positivos se pueden transmitir en orden inverso; el límite futuro se limita al tiempo actual.
- `limit` - Cuarto argumento opcional: -1 - sin límite y sin distinción entre mayúsculas y minúsculas; número positivo: líneas máximas en el intervalo, distingue entre mayúsculas y minúsculas; 0 y valores negativos excepto -1: no verifique las cadenas.

<a name="entry-api-uo-injournalbetweentimes-valor-devuelto"></a>
### Valor devuelto
int: 0 – no hay línea adecuada; un número positivo es la posición de la entrada coincidente más reciente, contando desde el final de todo el registro, comenzando con 1. Este no es el número de coincidencias ni el número alternativo del patrón. Para el índice cero use LineIndex/GetFoundedTextIndex, para el número de coincidencias use LineCount, para el número alternativo use GetFoundedTextID. Los mensajes nuevos posteriores pueden cambiar el índice, pero los campos guardados del registro seleccionado permanecen disponibles.

<a name="entry-api-uo-injournalbetweentimes-comportamiento"></a>
### Comportamiento

- Busque y Journal/GetJournal/LastJournalMessage guarde el texto y los campos de una sola entrada en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se elimina un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza mediante este script restablecen la selección.
- En formularios con dos o tres argumentos, se distingue entre mayúsculas y minúsculas. Se incluyen las fronteras. Calcular el intervalo no detiene el guión.
- Aquí, pase etiquetas completas a Now(). LineTime devuelve otra unidad. Directorio principal: .

Now() proporciona el host de la ejecución actual: este es un número entero de milisegundos del mismo reloj nativo que utiliza el registro. No lo reemplaces con Environment.TickCount, hora Unix o tu propio Cronómetro: el origen será diferente. En un programa .cs/.csproj normal, llame a context.Now() en el CSharpScriptGlobals pasado.

<a name="entry-api-uo-injournalbetweentimes-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-injournalbetweentimes-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.InJournalBetweenTimes("You see", 0, Now());
UO.Print("InJournalBetweenTimes: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournalbetweentimes-1-comprobar-mensajes-después-de-la-acción-guión-directo"></a>
#### 1. Comprobar mensajes después de la acción: guión directo

**Parámetros y flujo de ejecución:**

- iniciado se guarda hasta UseSkill. endTime omitido - hasta la hora actual; oculto es un ejemplo de texto del lado del servidor.
- Se tiene en cuenta el caso. El mensaje no prueba el estado actual; UO.Hidden() lee el estado del personaje.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournalbetweentimes-2-intervalo-fijo-desde-el-inicio-función-de-script"></a>
#### 2. Intervalo fijo desde el inicio: función de script

**Parámetros y flujo de ejecución:**

- startTime=0 — inicio de ejecución; finalizado: etiqueta final guardada en milisegundos.
- Los mensajes nuevos una vez finalizados no se incluyen. Los registros antiguos anteriores al tiempo de ejecución también están fuera del intervalo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-injournalbetweentimes-3-alternativas-que-no-distinguen-entre-mayúsculas-y-minúsculas-e-intervalos-clase-de-secuencia-de-comandos"></a>
#### 3. Alternativas que no distinguen entre mayúsculas y minúsculas e intervalos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El último -1 elimina el límite de líneas y desactiva mayúsculas y minúsculas. El tercer argumento es la etiqueta final, no el retraso.
- Resultado ID: 0 para éxito, 1 para error. Es necesario marcar encontrado > 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournalbetweentimes-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(Any,Any)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesstringinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(String,Integer)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-0#helper-0c02891ca0c0f4fa).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ES-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](ES-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(Any,Any,Any)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesstringintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(String,Integer,Integer)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-B#helper-b775a713963ea1f5).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ES-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesanyanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(Any,Any,Any,Any)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesstringintegerintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(String,Integer,Integer,Integer)`

**Parámetros:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-D#helper-dbe2274817a55478).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ES-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inparty"></a>

[Українська](UO-Commands-19#entry-api-uo-inparty) · [Русский](RU-UO-Commands-19#entry-api-uo-inparty) · [English](EN-UO-Commands-15#entry-api-uo-inparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inparty) · [Français](FR-UO-Commands-16#entry-api-uo-inparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-inparty) · [Español](ES-UO-Commands-16#entry-api-uo-inparty) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inparty) · [日本語](JA-UO-Commands-17#entry-api-uo-inparty) · [한국어](KO-UO-Commands-16#entry-api-uo-inparty)

<a name="entry-api-uo-inparty-uoinparty"></a>
## UO.InParty

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-inparty-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.InParty();
```

Comprueba la presencia de un grupo actual según el estado de Parte del cliente.

<a name="entry-api-uo-inparty-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-inparty-valor-devuelto"></a>
### Valor devuelto

int 1: un líder serial distinto de cero es conocido en el Partido. int 0 - no hay líder. Este no es el número de participantes ni el índice de su propio personaje en la lista.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-inparty-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Este cliente verifica Party.Leader, no solo el número de líneas de lista no vacías. Si se acepta la invitación, el estado cambiará después de la actualización del servidor.

<a name="entry-api-uo-inparty-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-inparty-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="entry-api-uo-inparty-1-guión-de-bifurcación-basado-en-la-presencia-del-grupo---guión-directo"></a>
#### 1. Guión de bifurcación basado en la presencia del grupo - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. El grupo del personaje actual está marcado.
- El equipo no crea un grupo y no acepta la invitación.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-inparty-2-guardar-estado-una-vez-función-de-secuencia-de-comandos"></a>
#### 2. Guardar estado una vez: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- inParty es numérico bool, no el número de participantes.
- La reutilización de una variable no vuelve a leer el grupo modificado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="entry-api-uo-inparty-3-espere-una-actualización-no-más-que-unas-pocas-comprobaciones-clase-de-script"></a>
#### 3. Espere una actualización, no más que unas pocas comprobaciones: clase de script

**Parámetros y flujo de ejecución:**

- No más de 10 pausas durante 200 ms; El ciclo está limitado a aproximadamente dos segundos más la ejecución del comando.
- Esperar no envía invitaciones ni garantiza la membresía en el grupo.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inparty-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](ES-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inj2euo"></a>

[Українська](UO-Commands-19#entry-api-uo-inj2euo) · [Русский](RU-UO-Commands-19#entry-api-uo-inj2euo) · [English](EN-UO-Commands-15#entry-api-uo-inj2euo) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inj2euo) · [Français](FR-UO-Commands-16#entry-api-uo-inj2euo) · [Italiano](IT-UO-Commands-16#entry-api-uo-inj2euo) · [Español](ES-UO-Commands-16#entry-api-uo-inj2euo) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inj2euo) · [日本語](JA-UO-Commands-17#entry-api-uo-inj2euo) · [한국어](KO-UO-Commands-16#entry-api-uo-inj2euo)

<a name="entry-api-uo-inj2euo-uoinj2euo"></a>
## UO.Inj2EUO

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-inj2euo-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.Inj2EUO(object? serialValue);
```

Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

<a name="entry-api-uo-inj2euo-parámetros"></a>
### Parámetros

- `serialValue`: número hasta NumberConversions.ToInt, luego uint sin firmar con bits conservados. Para un alias, primero obtenga GetSerial/Hex2Int.

<a name="entry-api-uo-inj2euo-valor-devuelto"></a>
### Valor devuelto

string son los dígitos base habituales 26 con A=0..Z=25. Cero da "A". Este no es un hexadecimal ni un nombre de objeto.

<a name="entry-api-uo-inj2euo-comportamiento"></a>
### Comportamiento

- El algoritmo inserta la letra A + valor % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna de Excel A1.
- EUO2Inj realiza la conversión inversa a una cadena hexadecimal. La codificación no crea un objeto y no lo solicita al cliente.

<a name="entry-api-uo-inj2euo-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-inj2euo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="entry-api-uo-inj2euo-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="entry-api-uo-inj2euo-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- El algoritmo inserta la letra A + valor % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna de Excel A1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="entry-api-uo-inj2euo-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- EUO2Inj realiza la conversión inversa a una cadena hexadecimal. La codificación no crea un objeto y no lo solicita al cliente.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inj2euo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**Parámetros:** `serialValue` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](ES-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int"></a>

[Українська](UO-Commands-19#entry-api-uo-int) · [Русский](RU-UO-Commands-19#entry-api-uo-int) · [English](EN-UO-Commands-15#entry-api-uo-int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int) · [Français](FR-UO-Commands-16#entry-api-uo-int) · [Italiano](IT-UO-Commands-16#entry-api-uo-int) · [Español](ES-UO-Commands-16#entry-api-uo-int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int) · [日本語](JA-UO-Commands-17#entry-api-uo-int) · [한국어](KO-UO-Commands-17#entry-api-uo-int)

<a name="entry-api-uo-int-uoint"></a>
## UO.Int

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-int-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Int();
```

Lee la inteligencia actual (Intelligence, INT) del personaje.

<a name="entry-api-uo-int-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-int-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-int-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Intelligence si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-int-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-int-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Int();
UO.Print("Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-int-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-int-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-int-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
#### 3. Función de validación de requisitos completa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- mínimo=80 es un ejemplo de requisito, no de límite de clientes. AttributeAtLeast(mínimo) rechaza el carácter faltante, lee la característica una vez y devuelve bool: true o false si >= mínimo. El significado lógico lo da la comparación, no la característica en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-int-uoint--uoint"></a>
#### `UO.Int()` — `UO.Int()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-ea8e5b28b58951f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int2hex"></a>

[Українська](UO-Commands-19#entry-api-uo-int2hex) · [Русский](RU-UO-Commands-19#entry-api-uo-int2hex) · [English](EN-UO-Commands-15#entry-api-uo-int2hex) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int2hex) · [Français](FR-UO-Commands-17#entry-api-uo-int2hex) · [Italiano](IT-UO-Commands-16#entry-api-uo-int2hex) · [Español](ES-UO-Commands-16#entry-api-uo-int2hex) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) · [日本語](JA-UO-Commands-17#entry-api-uo-int2hex) · [한국어](KO-UO-Commands-17#entry-api-uo-int2hex)

<a name="entry-api-uo-int2hex-uoint2hex"></a>
## UO.Int2Hex

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-int2hex-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.Int2Hex(object? value);
```

Formatea un int como una cadena serial hexadecimal.

<a name="entry-api-uo-int2hex-parámetros"></a>
### Parámetros

- `value` — texto int o numérico/hexadecimal; double se trunca a cero con una comprobación de desbordamiento. No se puede encontrar el alias del objeto.

<a name="entry-api-uo-int2hex-valor-devuelto"></a>
### Valor devuelto

string "0xXXXXXXXX": ocho dígitos hexadecimales, todos 32 bits int. Un valor negativo se representa en complemento a dos.

<a name="entry-api-uo-int2hex-comportamiento"></a>
### Comportamiento

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.
- Para representar un número, la conversión es suficiente; la presencia del objeto se comprueba mediante UO.Exists por separado.

<a name="entry-api-uo-int2hex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-int2hex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="entry-api-uo-int2hex-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Formatea un int como una cadena serial hexadecimal.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="entry-api-uo-int2hex-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="entry-api-uo-int2hex-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Para representar un número, la conversión es suficiente; la presencia del objeto se comprueba mediante UO.Exists por separado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int2hex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](ES-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-intelligence"></a>

[Українська](UO-Commands-19#entry-api-uo-intelligence) · [Русский](RU-UO-Commands-19#entry-api-uo-intelligence) · [English](EN-UO-Commands-15#entry-api-uo-intelligence) · [Deutsch](DE-UO-Commands-16#entry-api-uo-intelligence) · [Français](FR-UO-Commands-17#entry-api-uo-intelligence) · [Italiano](IT-UO-Commands-16#entry-api-uo-intelligence) · [Español](ES-UO-Commands-16#entry-api-uo-intelligence) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) · [日本語](JA-UO-Commands-18#entry-api-uo-intelligence) · [한국어](KO-UO-Commands-17#entry-api-uo-intelligence)

<a name="entry-api-uo-intelligence-uointelligence"></a>
## UO.Intelligence

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-intelligence-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Intelligence();
```

Lee la inteligencia actual (Intelligence, INT) del personaje.

<a name="entry-api-uo-intelligence-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-intelligence-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-intelligence-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Intelligence si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-intelligence-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-intelligence-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-intelligence-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-intelligence-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-intelligence-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
#### 3. Función de validación de requisitos completa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- mínimo=80 es un ejemplo de requisito, no de límite de clientes. AttributeAtLeast(mínimo) rechaza el carácter faltante, lee la característica una vez y devuelve bool: true o false si >= mínimo. El significado lógico lo da la comparación, no la característica en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-intelligence-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-intelligence-uointelligence--uointelligence"></a>
#### `UO.Intelligence()` — `UO.Intelligence()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`](ES-Runtime-Helpers-5#helper-5302cdcf012ea22f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-invitetoparty"></a>

[Українська](UO-Commands-19#entry-api-uo-invitetoparty) · [Русский](RU-UO-Commands-20#entry-api-uo-invitetoparty) · [English](EN-UO-Commands-15#entry-api-uo-invitetoparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-invitetoparty) · [Français](FR-UO-Commands-17#entry-api-uo-invitetoparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-invitetoparty) · [Español](ES-UO-Commands-16#entry-api-uo-invitetoparty) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-invitetoparty) · [日本語](JA-UO-Commands-18#entry-api-uo-invitetoparty) · [한국어](KO-UO-Commands-17#entry-api-uo-invitetoparty)

<a name="entry-api-uo-invitetoparty-uoinvitetoparty"></a>
## UO.InviteToParty

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-invitetoparty-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.InviteToParty(object? objID);
```

Solicita una invitación para que un personaje se una al grupo.

<a name="entry-api-uo-invitetoparty-parámetros"></a>
### Parámetros

- `objID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

<a name="entry-api-uo-invitetoparty-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-invitetoparty-comportamiento"></a>
### Comportamiento

- PartyInvite pasa el serial a través de _manager.QueueTarget, luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="entry-api-uo-invitetoparty-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-invitetoparty-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-invitetoparty-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita una invitación para que un personaje se una al grupo.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PartyInvite pasa el serial a través de _manager.QueueTarget, luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-invitetoparty-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](ES-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isactivespellability"></a>

[Українська](UO-Commands-19#entry-api-uo-isactivespellability) · [Русский](RU-UO-Commands-20#entry-api-uo-isactivespellability) · [English](EN-UO-Commands-15#entry-api-uo-isactivespellability) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isactivespellability) · [Français](FR-UO-Commands-17#entry-api-uo-isactivespellability) · [Italiano](IT-UO-Commands-16#entry-api-uo-isactivespellability) · [Español](ES-UO-Commands-16#entry-api-uo-isactivespellability) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isactivespellability) · [日本語](JA-UO-Commands-18#entry-api-uo-isactivespellability) · [한국어](KO-UO-Commands-17#entry-api-uo-isactivespellability)

<a name="entry-api-uo-isactivespellability-uoisactivespellability"></a>
## UO.IsActiveSpellAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isactivespellability-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

Comprueba si el servidor ha informado del estado activo de la habilidad/hechizo seleccionado. Útil antes de reactivar una habilidad canalizada. No enciende nada, no lanza ni selecciona un objetivo.

<a name="entry-api-uo-isactivespellability-parámetros"></a>
### Parámetros

- `spellName`: el único parámetro requerido: un nombre en inglés del catálogo de hechizos o el ID completo. Por ejemplo, "Confianza" y 402 representan el mismo hechizo Bushido. El caso no es importante; los guiones bajos en el nombre se reemplazan por espacios. También se reconoce la recta numérica. No pases el carácter ID, el elemento type o el número de habilidad.

<a name="entry-api-uo-isactivespellability-valor-devuelto"></a>
### Valor devuelto

int: 1 - el servidor informó el estado activo de este ID; 0: ahora no existe tal estado activo. En C# verifica el resultado numérico: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Este es un signo lógico, no el número, tiempo o resultado del último lanzamiento. Nombre desconocido, ID fuera de 1…65535 y ningún estado resultante también proporciona 0.

<a name="entry-api-uo-isactivespellability-comportamiento"></a>
### Comportamiento

- La lista actualiza el paquete del servidor 0xBF/0x25: habilitar agrega ID, deshabilitarlo lo elimina. Funciona sin ventana gráfica y sin botón de hechizo en la pantalla. Cerrar una ventana guarda el estado; romper la conexión la borra. Responder 0 no prueba que el personaje no pueda lanzar el hechizo. El servidor debería enviar este estado; Esta no es una verificación universal para todos los aficionados. Para curación/recuperación instantánea, un ejemplo de este tipo no confirma un lanzamiento exitoso. Este comando no determina la duración del hechizo, el maná restante, la disponibilidad y el éxito.

<a name="entry-api-uo-isactivespellability-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isactivespellability-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isactivespellability-1-comprobando-el-estado-usando-id---script-directo"></a>
#### 1. Comprobando el estado usando ID - script directo

**Parámetros y flujo de ejecución:**

- 402 - ID Confianza. La variable activa contiene 1 o 0; true es equivalente a 1 aquí. El mensaje describe el estado recibido, no el resultado del intento de transmisión.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-2-no-repetir-habilidad-activa-función-de-secuencia-de-comandos"></a>
#### 2. No repetir habilidad activa: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- "Confianza" - lo mismo ID 402. Cast solo acepta el nombre. La solicitud se envía una vez si no hay ningún estado activo; no garantiza el éxito en el servidor. No ejecute este fragmento en un bucle rápido; la respuesta del servidor puede retrasarse.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-3-esperando-reconocimiento-con-límite-clase-de-secuencia-de-comandos"></a>
#### 3. Esperando reconocimiento con límite: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- deletrear - nombre o ID; esperado: true para encender, false para apagar; timeoutMs: límite de espera en milisegundos. Main espera hasta 500 ms con comprobaciones cada 25 ms y no emite nada. La función devuelve true si hay una coincidencia; en caso contrario, false. Ésta es una expectativa limitada de un estado local, no una prueba del motivo de su cambio; El tiempo real puede aumentar si el script está en pausa o bajo carga.

<a name="entry-api-uo-isactivespellability-hechizos--hechizos"></a>
### Hechizos / Hechizos

[Hechizos/Hechizos](ES-Spell-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isactivespellability-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**Parámetros:** `spellName` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](ES-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](ES-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isalive"></a>

[Українська](UO-Commands-19#entry-api-uo-isalive) · [Русский](RU-UO-Commands-20#entry-api-uo-isalive) · [English](EN-UO-Commands-15#entry-api-uo-isalive) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isalive) · [Français](FR-UO-Commands-17#entry-api-uo-isalive) · [Italiano](IT-UO-Commands-16#entry-api-uo-isalive) · [Español](ES-UO-Commands-16#entry-api-uo-isalive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isalive) · [日本語](JA-UO-Commands-18#entry-api-uo-isalive) · [한국어](KO-UO-Commands-17#entry-api-uo-isalive)

<a name="entry-api-uo-isalive-uoisalive"></a>
## UO.IsAlive

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isalive-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsAlive();
int UO.IsAlive(object? value);
```

Comprueba la presencia de un objeto sin signos de muerte.

<a name="entry-api-uo-isalive-parámetros"></a>
### Parámetros

- `value`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="entry-api-uo-isalive-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1: el serial positivo existe y no está marcado como muerto. El famoso elemento también indica 1: este no es el filtro mobile. Un objeto muerto/perdido da 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-isalive-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-isalive-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isalive-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-isalive-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.IsAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
#### 2. Objeto seleccionado y función completa ReadState - función de script

**Parámetros y flujo de ejecución:**

- lasttarget – objeto previamente seleccionado. Exists comprueba su presencia. obj es el único parámetro ReadState; la función devuelve el resultado del comando sin modificación. Su definición está incluida en el código copiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
#### 3. Observe un cambio en medio segundo - clase de script

**Parámetros y flujo de ejecución:**

- Dos llamadas sin argumentos leen self, UO.Wait(500) establece 500 milisegundos. Se comparan dos imágenes; se pueden omitir las transiciones intermedias. No hay una espera interminable.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isalive-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isalive-uoisalive--uoisalive"></a>
#### `UO.IsAlive()` — `UO.IsAlive()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](ES-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d27c0376e06b53de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](ES-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](ES-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isalive-uoisalivevalue--uoisaliveany"></a>
#### `UO.IsAlive(value)` — `UO.IsAlive(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](ES-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-F#helper-f87b1785b761fc95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](ES-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](ES-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iscontainer"></a>

[Українська](UO-Commands-20#entry-api-uo-iscontainer) · [Русский](RU-UO-Commands-20#entry-api-uo-iscontainer) · [English](EN-UO-Commands-15#entry-api-uo-iscontainer) · [Deutsch](DE-UO-Commands-16#entry-api-uo-iscontainer) · [Français](FR-UO-Commands-17#entry-api-uo-iscontainer) · [Italiano](IT-UO-Commands-16#entry-api-uo-iscontainer) · [Español](ES-UO-Commands-16#entry-api-uo-iscontainer) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iscontainer) · [日本語](JA-UO-Commands-18#entry-api-uo-iscontainer) · [한국어](KO-UO-Commands-17#entry-api-uo-iscontainer)

<a name="entry-api-uo-iscontainer-uoiscontainer"></a>
## UO.IsContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-iscontainer-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsContainer(object? objID);
```

Comprueba la bandera del contenedor en los datos del mosaico del tipo gráfico del elemento cargado.

<a name="entry-api-uo-iscontainer-parámetros"></a>
### Parámetros

- `objID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo.

<a name="entry-api-uo-iscontainer-valor-devuelto"></a>
### Valor devuelto

int 1: un elemento conocido tiene un atributo de contenedor en sus datos graphic. int 0: no existe tal signo, el objeto es mobile, desconocido o eliminado. Esta no es la cantidad de cosas en el contenedor, ni una señal de que el contenedor está abierto, ni una confirmación del acceso al contenido.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-iscontainer-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.

<a name="entry-api-uo-iscontainer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-iscontainer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-iscontainer-1-verifique-el-último-elemento-usado-secuencia-de-comandos-directa"></a>
#### 1. Verifique el último elemento usado: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El elemento es el serial del objeto lastobject, no su type.
- El comando solo lee el atributo del contenedor y no lo abre.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-2-seleccionar-contenedor-antes-de-buscar---función-de-script"></a>
#### 2. Seleccionar contenedor antes de buscar - función de script

**Parámetros y flujo de ejecución:**

- La bolsa debe ser seleccionada con antelación y el cliente debe conocer su contenido.
- FindType recibe oro type, cualquier contenedor hue y serial. Un resultado vacío no prueba que el contenedor del servidor esté vacío.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-3-verifique-por-separado-la-presencia-y-clasificación---clase-de-escenario"></a>
#### 3. Verifique por separado la presencia y clasificación - clase de escenario

**Parámetros y flujo de ejecución:**

- Exists y IsContainer responden preguntas diferentes sobre el mismo serial.
- Si los TileData no son adecuados o aún no están disponibles, la clasificación puede diferir de lo esperado; no lo utilices como control de los derechos del cofre.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iscontainer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f9cab30a51909ffd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](ES-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isdead"></a>

[Українська](UO-Commands-20#entry-api-uo-isdead) · [Русский](RU-UO-Commands-20#entry-api-uo-isdead) · [English](EN-UO-Commands-15#entry-api-uo-isdead) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isdead) · [Français](FR-UO-Commands-17#entry-api-uo-isdead) · [Italiano](IT-UO-Commands-16#entry-api-uo-isdead) · [Español](ES-UO-Commands-16#entry-api-uo-isdead) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isdead) · [日本語](JA-UO-Commands-18#entry-api-uo-isdead) · [한국어](KO-UO-Commands-17#entry-api-uo-isdead)

<a name="entry-api-uo-isdead-uoisdead"></a>
## UO.IsDead

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isdead-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? objID);
```

Comprueba la muerte del personaje.

<a name="entry-api-uo-isdead-parámetros"></a>
### Parámetros

- `objID`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="entry-api-uo-isdead-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsDead, 0 no tiene signo o mobile está ausente. HP=0 por sí solo no significa muerte.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-isdead-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-isdead-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isdead-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-isdead-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.IsDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
#### 2. Objeto seleccionado y función completa ReadState - función de script

**Parámetros y flujo de ejecución:**

- lasttarget – objeto previamente seleccionado. Exists comprueba su presencia. obj es el único parámetro ReadState; la función devuelve el resultado del comando sin modificación. Su definición está incluida en el código copiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
#### 3. Observe un cambio en medio segundo - clase de script

**Parámetros y flujo de ejecución:**

- Dos llamadas sin argumentos leen self, UO.Wait(500) establece 500 milisegundos. Se comparan dos imágenes; se pueden omitir las transiciones intermedias. No hay una espera interminable.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isdead-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isdead-uoisdead--uoisdead"></a>
#### `UO.IsDead()` — `UO.IsDead()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`](ES-Runtime-Helpers-9#helper-96941adfa07041f7).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-ded22418210aa33d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isdead-uoisdeadobjid--uoisdeadany"></a>
#### `UO.IsDead(objID)` — `UO.IsDead(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a5b0db07c0e3ce69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](ES-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfemale"></a>

[Українська](UO-Commands-20#entry-api-uo-isfemale) · [Русский](RU-UO-Commands-20#entry-api-uo-isfemale) · [English](EN-UO-Commands-15#entry-api-uo-isfemale) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfemale) · [Français](FR-UO-Commands-17#entry-api-uo-isfemale) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfemale) · [Español](ES-UO-Commands-16#entry-api-uo-isfemale) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfemale) · [日本語](JA-UO-Commands-18#entry-api-uo-isfemale) · [한국어](KO-UO-Commands-17#entry-api-uo-isfemale)

<a name="entry-api-uo-isfemale-uoisfemale"></a>
## UO.IsFemale

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isfemale-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsFemale(object? objID);
```

Comprueba el atributo de género femenino mobile.

<a name="entry-api-uo-isfemale-parámetros"></a>
### Parámetros

- `objID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="entry-api-uo-isfemale-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo IsFemale. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. No determina la raza, nombre, edad o tipo del propietario del objeto.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-isfemale-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- No determina la raza, nombre, edad o tipo del propietario del objeto.

<a name="entry-api-uo-isfemale-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isfemale-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfemale-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- No determina la raza, nombre, edad o tipo del propietario del objeto.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo IsFemale. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
#### 3. Comparar el estado antes y después de la pausa - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
- Se comparan dos fotografías. Es posible que se pierdan los cambios intermedios y esta no es una suscripción continua a los eventos del servidor.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfemale-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isfemale-uoisfemaleobjid--uoisfemaleany"></a>
#### `UO.IsFemale(objID)` — `UO.IsFemale(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1b6cddb396f31ce2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](ES-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isflying"></a>

[Українська](UO-Commands-20#entry-api-uo-isflying) · [Русский](RU-UO-Commands-20#entry-api-uo-isflying) · [English](EN-UO-Commands-15#entry-api-uo-isflying) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isflying) · [Français](FR-UO-Commands-17#entry-api-uo-isflying) · [Italiano](IT-UO-Commands-16#entry-api-uo-isflying) · [Español](ES-UO-Commands-16#entry-api-uo-isflying) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isflying) · [日本語](JA-UO-Commands-18#entry-api-uo-isflying) · [한국어](KO-UO-Commands-17#entry-api-uo-isflying)

<a name="entry-api-uo-isflying-uoisflying"></a>
## UO.IsFlying

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isflying-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsFlying();
int UO.IsFlying(object? value);
```

Comprueba si el personaje está volando actualmente. Esto suele ser necesario para Gargoyle: por ejemplo, antes de iniciar una ruta o antes de solicitar habilitar un vuelo. Responde a la pregunta “¿mi personaje está volando ahora?” sin argumento. El comando sólo lee el estado: no permite volar, aterrizar ni mover al personaje.

<a name="entry-api-uo-isflying-parámetros"></a>
### Parámetros

- `value`: carácter serial opcional: número, cadena hexadecimal, self, lasttarget o nombre almacenado mediante UO.AddObject. Sin argumentos, se utiliza tu personaje. Esto es ID de mobile específico, no graphic/type y no la coordenada de Z. Un nombre desconocido, falta/eliminado mobile o un elemento indica 0.

<a name="entry-api-uo-isflying-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsFlying, 0 no tiene bandera o mobile falta. La altitud Z por sí sola no significa vuelo.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-isflying-comportamiento"></a>
### Comportamiento

- La principal aplicación del juego es el vuelo de Gargoyle. Sin embargo, el captador no verifica la carrera: en este cliente lee el bit 0x04 de mobile con la versión de protocolo 7.0.0.0 y posterior. En el protocolo anterior, devuelve 0. Pararse sobre un techo, Z alto, animaciones de alas o la carrera de Gárgolas en sí no son pruebas de vuelo habilitadas.
- Hay un UO.ToggleFly() separado para cambiar de estado: envía una solicitud de cambio en lugar de un comando de "encendido". Si ya está volando, una nueva llamada solicita el aterrizaje. El servidor puede fallar; después de que se le indique, lea Flying nuevamente con una espera limitada. false también es posible sin caracteres/datos disponibles, así que marca Connected antes de realizar la acción.
- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-isflying-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isflying-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="entry-api-uo-isflying-1-modo-de-verificación-antes-del-siguiente-paso-del-guión-guión-directo"></a>
#### 1. Modo de verificación antes del siguiente paso del guión: guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos indican self. true es igual a 1, false es igual a 0; si UO.Flying() {...} es aceptable. Este ejemplo no cambia nada.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-2-verificar-carácter-previamente-seleccionado---función-script"></a>
#### 2. Verificar carácter previamente seleccionado - función script

**Parámetros y flujo de ejecución:**

- ReadState(obj) toma serial/alias y devuelve el estado. La definición completa se encuentra a continuación; la ausencia de un objeto se maneja antes de la lectura. El carácter de otra persona también se compara con los datos ya recibidos por el cliente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-3-solicite-un-vuelo-una-vez-y-espere-el-resultado---clase-de-escenario"></a>
#### 3. Solicite un vuelo una vez y espere el resultado - clase de escenario

**Parámetros y flujo de ejecución:**

- El ejemplo es para tu Gargoyle en un servidor que admite vuelos. EnsureFlight(timeoutMs) devuelve 1/true si se observa vuelo; en caso contrario, 0/false. 2000 — límite de espera en milisegundos; comprueba cada 50 ms. Si ya estás volando, no se llama a ToggleFly. Se envía como máximo una solicitud y luego se verifica el estado de la respuesta. La pausa del script/el retraso del programador pueden aumentar el tiempo real.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isflying-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isflying-uoisflying--uoisflying"></a>
#### `UO.IsFlying()` — `UO.IsFlying()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](ES-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-3#helper-3e35189ea9b694e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](ES-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isflying-uoisflyingvalue--uoisflyingany"></a>
#### `UO.IsFlying(value)` — `UO.IsFlying(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](ES-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d63df6285de649f8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](ES-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfrozen"></a>

[Українська](UO-Commands-20#entry-api-uo-isfrozen) · [Русский](RU-UO-Commands-20#entry-api-uo-isfrozen) · [English](EN-UO-Commands-15#entry-api-uo-isfrozen) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfrozen) · [Français](FR-UO-Commands-17#entry-api-uo-isfrozen) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfrozen) · [Español](ES-UO-Commands-16#entry-api-uo-isfrozen) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfrozen) · [日本語](JA-UO-Commands-18#entry-api-uo-isfrozen) · [한국어](KO-UO-Commands-17#entry-api-uo-isfrozen)

<a name="entry-api-uo-isfrozen-uoisfrozen"></a>
## UO.IsFrozen

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isfrozen-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? value);
```

Comprueba la bandera de parálisis del personaje conocida por el cliente.

<a name="entry-api-uo-isfrozen-parámetros"></a>
### Parámetros

- `value` - Opcional serial/ID mobile: número, cadena hexadecimal, self, lasttarget u otro nombre de objeto estándar o nombre AddObject. Esto no es graphic/type. Sin argumento, se utiliza self. El nombre desconocido se resuelve en 0; El objetivo no se abre.

<a name="entry-api-uo-isfrozen-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): cargado mobile tiene el indicador IsParalyzed; 0 (condición no cumplida): sin indicador, mobile desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.

<a name="entry-api-uo-isfrozen-comportamiento"></a>
### Comportamiento

- Utilice Paralyzed para comprobar la bandera de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.
- El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.
- El resultado de este comando es de tipo int: use if (valor!= 0) o if (valor == 0). No se permiten comparaciones directas con true/false y si (valor) en C#. El valor conserva el significado de la bandera, no la cantidad o ID.

<a name="entry-api-uo-isfrozen-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isfrozen-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfrozen-1-ponte-a-prueba-a-través-de-true---script-directo"></a>
#### 1. Ponte a prueba a través de true - script directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos seleccionan self. el estado almacena una instantánea de la bandera; true es la constante numérica 1.
- Un resultado de false no descarta una pared, falta de resistencia u otra razón para detenerse.

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- El objetivo almacena la cadena hexadecimal serial del último objetivo. IsNpc comprueba que sea el mobile cargado, incluidos los jugadores.
- El comando con el argumento dice objetivo. Ella no elige un nuevo personaje ni cambia lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-3-espera-limitada-para-que-se-elimine-la-parálisis-clase-de-escenario"></a>
#### 3. Espera limitada para que se elimine la parálisis: clase de escenario

**Parámetros y flujo de ejecución:**

- No más de 10 pausas durante 100 ms. Cada llamada sin argumento se lee self nuevamente.
- Después del ciclo, se comprueba por separado la presencia de self. Esta es una observación durante aproximadamente un segundo más la ejecución de comandos, y no una eliminación garantizada de la parálisis.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfrozen-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isfrozen-uoisfrozen--uoisfrozen"></a>
#### `UO.IsFrozen()` — `UO.IsFrozen()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](ES-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d7ddb55b1954e5a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isfrozen-uoisfrozenvalue--uoisfrozenany"></a>
#### `UO.IsFrozen(value)` — `UO.IsFrozen(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](ES-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-2#helper-20411d1e34bf6bde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgump"></a>

[Українська](UO-Commands-20#entry-api-uo-isgump) · [Русский](RU-UO-Commands-20#entry-api-uo-isgump) · [English](EN-UO-Commands-15#entry-api-uo-isgump) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgump) · [Français](FR-UO-Commands-17#entry-api-uo-isgump) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgump) · [Español](ES-UO-Commands-16#entry-api-uo-isgump) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgump) · [日本語](JA-UO-Commands-18#entry-api-uo-isgump) · [한국어](KO-UO-Commands-17#entry-api-uo-isgump)

<a name="entry-api-uo-isgump-uoisgump"></a>
## UO.IsGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isgump-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsGump();
```

Comprueba si hay al menos un servidor activo.

<a name="entry-api-uo-isgump-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-isgump-valor-devuelto"></a>
### Valor devuelto

int — 1, si la lista no está vacía; 0 si está vacío. Esta es una señal de disponibilidad, no del número de ventanas.

<a name="entry-api-uo-isgump-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

<a name="entry-api-uo-isgump-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgump-1-lectura-condicional-guión-directo"></a>
#### 1. Lectura condicional: guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. GetGumpInfo(0) lee el primer elemento y puede devolver una matriz vacía si la ventana ya se ha cerrado.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgump-2-distinguir-entre-cantidad-y-presencia---función-de-script"></a>
#### 2. Distinguir entre cantidad y presencia - función de script

**Parámetros y flujo de ejecución:**

- Con tres ventanas estables presentes=1, cuenta=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="entry-api-uo-isgump-3-espera-limitada-clase-de-secuencia-de-comandos"></a>
#### 3. Espera limitada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No espere más de aproximadamente 3000 ms, verifique cada 50 ms. El regalo final muestra el estado después de la espera.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](ES-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgumpcanbeclosed"></a>

[Українська](UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [Русский](RU-UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [English](EN-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Français](FR-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Español](ES-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [日本語](JA-UO-Commands-18#entry-api-uo-isgumpcanbeclosed) · [한국어](KO-UO-Commands-17#entry-api-uo-isgumpcanbeclosed)

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isgumpcanbeclosed-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.

<a name="entry-api-uo-isgumpcanbeclosed-parámetros"></a>
### Parámetros

- `gumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar.

<a name="entry-api-uo-isgumpcanbeclosed-valor-devuelto"></a>
### Valor devuelto

int — 1, si la ventana existe y CanCloseWithRightClick está habilitado; en caso contrario 0. Esto no es el resultado del cierre o de la presencia de un botón Cancelar.

<a name="entry-api-uo-isgumpcanbeclosed-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- NoClose prohíbe CloseSimpleGump; la capacidad de enviar ButtonID al servidor es una acción separada.

<a name="entry-api-uo-isgumpcanbeclosed-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isgumpcanbeclosed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgumpcanbeclosed-1-cierre-condicional---guión-directo"></a>
#### 1. Cierre condicional - guión directo

**Parámetros y flujo de ejecución:**

- 0 — índice de ventana. La verificación y el cierre son desafíos diferentes; el índice puede cambiar entre ellos.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-2-mostrar-cerrar-desactivar---función-de-secuencia-de-comandos"></a>
#### 2. Mostrar Cerrar Desactivar - Función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- closeable=0 en una ventana existente significa que la ventana no se puede cerrar, no la ausencia de la ventana.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-3-índice-no-válido-clase-de-script"></a>
#### 3. Índice no válido: clase de script

**Parámetros y flujo de ejecución:**

- -1 no es válido para este comando de índice y da 0; Esta no es la última selección de ventana.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgumpcanbeclosed-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**Parámetros:** `gumpIndex` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](ES-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishidden"></a>

[Українська](UO-Commands-20#entry-api-uo-ishidden) · [Русский](RU-UO-Commands-20#entry-api-uo-ishidden) · [English](EN-UO-Commands-15#entry-api-uo-ishidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ishidden) · [Français](FR-UO-Commands-17#entry-api-uo-ishidden) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishidden) · [Español](ES-UO-Commands-16#entry-api-uo-ishidden) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishidden) · [日本語](JA-UO-Commands-18#entry-api-uo-ishidden) · [한국어](KO-UO-Commands-17#entry-api-uo-ishidden)

<a name="entry-api-uo-ishidden-uoishidden"></a>
## UO.IsHidden

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ishidden-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? objID);
```

Pone a prueba el sigilo del personaje.

<a name="entry-api-uo-ishidden-parámetros"></a>
### Parámetros

- `objID`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="entry-api-uo-ishidden-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsHidden, 0 no tiene bandera o mobile falta. Esta es una bandera del servidor, no visibilidad detrás de una pared.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-ishidden-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-ishidden-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ishidden-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishidden-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.IsHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
#### 2. Objeto seleccionado y función completa ReadState - función de script

**Parámetros y flujo de ejecución:**

- lasttarget – objeto previamente seleccionado. Exists comprueba su presencia. obj es el único parámetro ReadState; la función devuelve el resultado del comando sin modificación. Su definición está incluida en el código copiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
#### 3. Observe un cambio en medio segundo - clase de script

**Parámetros y flujo de ejecución:**

- Dos llamadas sin argumentos leen self, UO.Wait(500) establece 500 milisegundos. Se comparan dos imágenes; se pueden omitir las transiciones intermedias. No hay una espera interminable.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishidden-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ishidden-uoishidden--uoishidden"></a>
#### `UO.IsHidden()` — `UO.IsHidden()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`](ES-Runtime-Helpers-4#helper-4469d9c3922925cf).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-7#helper-7cd04e3477019c82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ES-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ishidden-uoishiddenobjid--uoishiddenany"></a>
#### `UO.IsHidden(objID)` — `UO.IsHidden(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e5c948ce33aa8324).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ES-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishouse"></a>

[Українська](UO-Commands-20#entry-api-uo-ishouse) · [Русский](RU-UO-Commands-20#entry-api-uo-ishouse) · [English](EN-UO-Commands-16#entry-api-uo-ishouse) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ishouse) · [Français](FR-UO-Commands-17#entry-api-uo-ishouse) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishouse) · [Español](ES-UO-Commands-16#entry-api-uo-ishouse) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) · [日本語](JA-UO-Commands-18#entry-api-uo-ishouse) · [한국어](KO-UO-Commands-17#entry-api-uo-ishouse)

<a name="entry-api-uo-ishouse-uoishouse"></a>
## UO.IsHouse

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ishouse-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsHouse(object? objID);
```

Comprueba la bandera múltiple para detectar un objeto cargado: una casa, un barco u otra estructura de múltiples mosaicos.

<a name="entry-api-uo-ishouse-parámetros"></a>
### Parámetros

- `objID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo.

<a name="entry-api-uo-ishouse-valor-devuelto"></a>
### Valor devuelto

int 1: un elemento con el atributo IsMulti. int 0: un objeto ordinario, mobile, un objeto desconocido o remoto. El nombre no limita el resultado a casas: un barco también puede dar 1. El equipo no regresa propietario de casa, región o área.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-ishouse-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.

<a name="entry-api-uo-ishouse-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ishouse-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishouse-1-consulta-el-diseño-seleccionado---guión-directo"></a>
#### 1. Consulta el diseño seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- El objetivo debe contener el serial del objeto múltiple, no el graphic de la pared individual.
- 1 significa clase múltiple; Esto no es prueba de que la estructura sea un edificio residencial.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-2-separe-el-elemento-múltiple-del-normal-función-de-secuencia-de-comandos"></a>
#### 2. Separe el elemento múltiple del normal: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero se comprueba la presencia y luego se elimina mobile.
- Un cero sin Exists podría significar que no hay ningún objeto, en lugar de un objeto ordinario.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-3-no-confundas-la-posición-del-personaje-con-el-objeto-de-la-casa---clase-de-escenario"></a>
#### 3. No confundas la posición del personaje con el objeto de la casa - clase de escenario

**Parámetros y flujo de ejecución:**

- self es mobile, por lo que el primer resultado es 0 incluso dentro de la casa.
- Para probar una construcción, pase su propia serial; El equipo no busca una casa alrededor del personaje.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishouse-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](ES-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isminetile"></a>

[Українська](UO-Commands-20#entry-api-uo-isminetile) · [Русский](RU-UO-Commands-20#entry-api-uo-isminetile) · [English](EN-UO-Commands-16#entry-api-uo-isminetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isminetile) · [Français](FR-UO-Commands-17#entry-api-uo-isminetile) · [Italiano](IT-UO-Commands-16#entry-api-uo-isminetile) · [Español](ES-UO-Commands-16#entry-api-uo-isminetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) · [日本語](JA-UO-Commands-18#entry-api-uo-isminetile) · [한국어](KO-UO-Commands-17#entry-api-uo-isminetile)

<a name="entry-api-uo-isminetile-uoisminetile"></a>
## UO.IsMineTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-isminetile-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.IsMineTile(object? x, object? y);
```

Comprueba las características de una celda con los datos del mapa local.

<a name="entry-api-uo-isminetile-parámetros"></a>
### Parámetros

- `x` — int X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — int Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

<a name="entry-api-uo-isminetile-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1: se encontró un objeto que coincidía con la condición; 0 - no existe tal objeto o la celda/tarjeta es inaccesible.

<a name="entry-api-uo-isminetile-comportamiento"></a>
### Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Estática/Multi con StaticFilters.IsRock o un nombre que contenga cueva, montaña o roca, sin distinguir entre mayúsculas y minúsculas.
- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

<a name="entry-api-uo-isminetile-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-isminetile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-isminetile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Comprueba las características de una celda con los datos del mapa local.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-isminetile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Estática/Multi con StaticFilters.IsRock o un nombre que contenga cueva, montaña o roca, sin distinguir entre mayúsculas y minúsculas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isminetile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isminetile-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Parámetros:** `x` (Any), `y` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](ES-Runtime-Helpers-3#helper-3488b2e2badf1f09).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](ES-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


