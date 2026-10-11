[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# Buscar — 2

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Partes de la referencia

[1](ES-UO-Topic-search) · [2](ES-UO-Topic-search-Part-2)

## Referencia completa de comandos

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uo-ignore) · [Русский](RU-UO-Topic-search-Part-2#uo-ignore) · [English](EN-UO-Topic-search-Part-2#uo-ignore) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignore) · [Français](FR-UO-Topic-search-Part-2#uo-ignore) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignore) · [Español](ES-UO-Topic-search-Part-2#uo-ignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [日本語](JA-UO-Topic-search-Part-2#uo-ignore) · [한국어](KO-UO-Topic-search-Part-2#uo-ignore)

<a name="uo-ignore-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Agrega o elimina serial de la lista de ignorados de búsqueda normal.

<a name="uo-ignore-parámetros"></a>
### Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `stateValue` — Modo opcional. El número 0 se apaga, el número distinto de cero se enciende. Las líneas "off", "false" (no distingue entre mayúsculas y minúsculas) y exactamente "0" están desactivadas; cualquier otra línea incluye. Sin un argumento de modo: agregue.

<a name="uo-ignore-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-ignore-comportamiento"></a>
### Comportamiento

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.
- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-ignore-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ignore-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Agrega o elimina serial de la lista de ignorados de búsqueda normal.

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Ignore(id) llama al puente.Ignore(serial), lo que agrega serial al Estado.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Dejar de ignorar. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="uo-ignore-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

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

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uo-ignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uo-ignoreoff) · [English](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [Français](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignoreoff) · [Español](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uo-ignoreoff)

<a name="uo-ignoreoff-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.IgnoreOff(object? arg0);
```

Elimina un serial de la lista de ignorados normal.

<a name="uo-ignoreoff-parámetros"></a>
### Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

<a name="uo-ignoreoff-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-ignoreoff-comportamiento"></a>
### Comportamiento

- Bridge.Unignore elimina ID del Estado.IgnoredSerials. Otros filtros serial y con nombre AddIgnoreList no se borran; Los elementos no se eliminan del mundo.
- Cambio local de filtro de búsqueda; Los paquetes no se envían.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-ignoreoff-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ignoreoff-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1-llamada-directa---guión-directo"></a>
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

<a name="uo-ignoreoff-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge.Unignore elimina ID del Estado.IgnoredSerials. Otros filtros serial y con nombre AddIgnoreList no se borran; Los elementos no se eliminan del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-ignoreoff-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambio local de filtro de búsqueda; Los paquetes no se envían.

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

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uo-ignorereset) · [Русский](RU-UO-Topic-search-Part-2#uo-ignorereset) · [English](EN-UO-Topic-search-Part-2#uo-ignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignorereset) · [Français](FR-UO-Topic-search-Part-2#uo-ignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignorereset) · [Español](ES-UO-Topic-search-Part-2#uo-ignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [日本語](JA-UO-Topic-search-Part-2#uo-ignorereset) · [한국어](KO-UO-Topic-search-Part-2#uo-ignorereset)

<a name="uo-ignorereset-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.IgnoreReset();
```

Borra la lista normal de serial ignorados.

<a name="uo-ignorereset-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-ignorereset-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-ignorereset-comportamiento"></a>
### Comportamiento

- Puente.IgnoreReset llama al Estado.IgnoredSerials.Borrar. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión puente general.
- No borra el nombre AddIgnoreList, no elimina objetos ni restablece los resultados de FindType.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-ignorereset-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ignorereset-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Borra la lista normal de serial ignorados.

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.IgnoreReset llama al Estado.IgnoredSerials.Borrar. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión puente general.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No borra el nombre AddIgnoreList, no elimina objetos ni restablece los resultados de FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

[Українська](UO-Topic-search-Part-2#uo-infofindlist) · [Русский](RU-UO-Topic-search-Part-2#uo-infofindlist) · [English](EN-UO-Topic-search-Part-2#uo-infofindlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-infofindlist) · [Français](FR-UO-Topic-search-Part-2#uo-infofindlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-infofindlist) · [Español](ES-UO-Topic-search-Part-2#uo-infofindlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [日本語](JA-UO-Topic-search-Part-2#uo-infofindlist) · [한국어](KO-UO-Topic-search-Part-2#uo-infofindlist)

<a name="uo-infofindlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.InfoFindList();
```

Envía las definiciones guardadas AddFindList al registro local del cliente. Útil para verificar el nombre, el orden, type y hue después de agregar o eliminar reglas. No muestra objetos encontrados en el mundo.

<a name="uo-infofindlist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-infofindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="uo-infofindlist-comportamiento"></a>
### Comportamiento

- No acepta argumentos; imprime todos los conjuntos del tiempo de ejecución actual en una línea.
- La lista de entradas|type|color no tiene color si se llamó a AddFindList con dos argumentos. "|" se utiliza entre entradas. Los literales numéricos se muestran en texto decimal; El pedido corresponde a la adición.
- No ejecuta FindList y no cambia FindItem/FindCount. Para una tienda vacía, se pasa una cadena vacía al canal de mensajes; Este no es un mensaje explícito de "la lista está vacía".
- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-infofindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-infofindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.InfoFindList");
UO.InfoFindList();
```

<a name="uo-infofindlist-1-verificar-reglas-creadas---script-directo"></a>
#### 1. Verificar reglas creadas - script directo

**Parámetros y flujo de ejecución:**

- Para esto, configure el botín de línea|3821|-1 | botín|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Esto es type, no serial de lo encontrado.

```csharp
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-infofindlist-2-comparar-definiciones-antes-y-después-de-la-eliminación-función-de-script"></a>
#### 2. Comparar definiciones antes y después de la eliminación: función de script

**Parámetros y flujo de ejecución:**

- La salida Antes/Después le permite ver la eliminación de un solo color; También se mostrarán otros conjuntos con nombre, si existen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("check");
    UO.AddFindList("check", 0x0EED, 0);
    UO.AddFindList("check", 0x0EED, 0x0044);
    UO.Print("Before:");
    UO.InfoFindList();
    UO.DeleteFindList("check", 0x0EED, 0x0044);
    UO.Print("After:");
    UO.InfoFindList();
    return null;
}
```

<a name="uo-infofindlist-3-distinguir-entre-reglas-y-la-presencia-real-de-las-cosas---clase-de-escenario"></a>
#### 3. Distinguir entre reglas y la presencia real de las cosas - clase de escenario

**Parámetros y flujo de ejecución:**

- La presencia de stock|3821 confirma la regla, pero no la presencia de oro. El número de serial y la suma de unidades se leen después de una búsqueda exitosa.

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
        UO.ClearFindList("stock");
        UO.AddFindList("stock", 0x0EED);
        UO.InfoFindList();
        var first = UO.FindList("stock", "backpack");
        if (Truth(first == ""))
        {
            UO.Print("Rule exists, but no matching item is loaded");
        }
        else
        {
            UO.Print("Objects: " + Convert.ToString(UO.FindCount()));
            UO.Print("Units: " + Convert.ToString(UO.FindFullQuantity()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uo-mfgi) · [Русский](RU-UO-Topic-search-Part-2#uo-mfgi) · [English](EN-UO-Topic-search-Part-2#uo-mfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uo-mfgi) · [Français](FR-UO-Topic-search-Part-2#uo-mfgi) · [Italiano](IT-UO-Topic-search-Part-2#uo-mfgi) · [Español](ES-UO-Topic-search-Part-2#uo-mfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-mfgi) · [日本語](JA-UO-Topic-search-Part-2#uo-mfgi) · [한국어](KO-UO-Topic-search-Part-2#uo-mfgi)

<a name="uo-mfgi-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.MFGI();
```

Imprime la lista actual de resultados de búsqueda.

<a name="uo-mfgi-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-mfgi-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-mfgi-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="uo-mfgi-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-mfgi-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime la lista actual de resultados de búsqueda.

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uo-selectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-selectignorelist) · [English](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-selectignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-selectignorelist)

<a name="uo-selectignorelist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SelectIgnoreList(object? arg0);
```

Alterna el filtro de búsqueda con nombre activo. Es útil cambiar el conjunto de excepciones entre minería, clasificación y orientación sin eliminar las reglas guardadas. Este comando no realiza la búsqueda en sí.

<a name="uo-selectignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList. La cadena vacía "" también es aceptable aquí: deshabilite las reglas con nombre.

<a name="uo-selectignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="uo-selectignorelist-comportamiento"></a>
### Comportamiento

- Un nombre inexistente selecciona un filtro vacío. El difunto AddIgnoreList con este nombre empezará a actuar en las próximas búsquedas. Normal Ignore(serial) continúa funcionando independientemente de la elección.
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-selectignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-selectignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1-cambiar-modo-de-clasificación-guión-directo"></a>
#### 1. Cambiar modo de clasificación: guión directo

**Parámetros y flujo de ejecución:**

- SORT y ordenar son una lista. La búsqueda selecciona el primer objeto de mochila permitido; guardar el nombre no lo transfiere.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2-desactivar-reglas-type-guardando-los-conjuntos-mismos---función-de-script"></a>
#### 2. Desactivar reglas type, guardando los conjuntos mismos - función de script

**Parámetros y flujo de ejecución:**

- Una línea vacía deshabilita solo el filtro nombrado. Para restaurarlo más tarde, vuelva a pasar el nombre del conjunto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3-prepare-un-filtro-después-de-elegir-un-nombre-clase-de-script"></a>
#### 3. Prepare un filtro después de elegir un nombre: clase de script

**Parámetros y flujo de ejecución:**

- Antes de agregar la regla más tarde está vacía. Una vez agregada, ninguna pila de oro pasa la siguiente búsqueda, incluso si acaba de aparecer.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uo-setbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [English](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [Français](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [Español](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadlocation)

<a name="uo-setbadlocation-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ, PMove y solicita GetPathArray/GetPathArray3D.

<a name="uo-setbadlocation-parámetros"></a>
### Parámetros

- `X` — Mundo X de celda excluida.
- `Y` — Mundo Y de celda excluida.

<a name="uo-setbadlocation-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-setbadlocation-comportamiento"></a>
### Comportamiento

- La clave consta de X/Y, sin mapa y Z. Las coordenadas deben ser números enteros dentro de 0..65535; salirse del rango provoca un error de secuencia de comandos.
- Las prohibiciones se aplican al tiempo de ejecución del script de llamada. La nueva ruta o solicitud recibe una instantánea de la misma. Una ruta que ya se está ejecutando guarda su instantánea, incluido el recálculo interno. Después de cambiar la lista, comience una nueva ruta.
- Esto no es un cambio de mapa: el movimiento manual normal y otras rutas en tiempo de ejecución no reciben esta prohibición. Puedes abandonar el cuadrado original, incluso si está marcado como prohibido.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-setbadlocation-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setbadlocation-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1-excluir-la-celda-vecina-del-cálculo-secuencia-de-comandos-directa"></a>
#### 1. Excluir la celda vecina del cálculo: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- X/Y: celda al este del personaje.
- Si es posible atravesarlo, se devuelve otra ruta completa; el personaje no se mueve.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-agregar-dos-celdas---función-de-script"></a>
#### 2. Agregar dos celdas - función de script

**Parámetros y flujo de ejecución:**

- Cada llamada agrega un par X/Y.
- La repetición de un par no crea una segunda prohibición separada; Z no es un parámetro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3-establecer-un-obstáculo-conocido-en-una-celda-adyacente---clase-de-escenario"></a>
#### 3. Establecer un obstáculo conocido en una celda adyacente - clase de escenario

**Parámetros y flujo de ejecución:**

- Reemplace las coordenadas con una celda realmente intransitable. El comando configura datos de ruta local y no crea un objeto en el mundo.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uo-setbadobject) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadobject) · [English](EN-UO-Topic-search-Part-2#uo-setbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadobject) · [Français](FR-UO-Topic-search-Part-2#uo-setbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadobject) · [Español](ES-UO-Topic-search-Part-2#uo-setbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadobject) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadobject)

<a name="uo-setbadobject-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.

<a name="uo-setbadobject-parámetros"></a>
### Parámetros

- `ObjType` - Gráfico/type del artículo, 0...65535. 0xFFFF o -1 permite cualquier tipo. Este no es un caso específico de serial.
- `Color` — Tono del elemento, 0...65535. 0xFFFF o -1 permite cualquier color; 0 significa exactamente hue 0.
- `Radius` — Radio en celdas, 0...255 inclusive. 0 excluye una celda de elemento. R excluye el cuadrado max(abs(dx),abs(dy)) <= R a su alrededor, incluidas las celdas diagonales.

<a name="uo-setbadobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-setbadobject-comportamiento"></a>
### Comportamiento

- Se requieren parámetros. Un rango inadecuado provoca un error de secuencia de comandos en lugar de un truncamiento silencioso del número.
- Las reglas se acumulan en el tiempo de ejecución actual. Las reglas de coincidencia se combinan: el radio más grande se aplica a un elemento. ClearBadObjectList elimina todas estas reglas.
- Se tienen en cuenta los elementos dinámicos cargados con Container=0, incluidas las puertas accesibles al cliente. Este filtro no selecciona los elementos dentro de contenedores, NPC y la estática del mapa. Para caracteres use avoidMobiles, para celdas individuales use SetBadLocation.
- Cuando inicia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, se crea una instantánea de las reglas y posiciones de los elementos. Otros cambios en el mundo y la lista no cambian esta instantánea; un nuevo lanzamiento recibe nuevos datos.
- El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen un límite Z separado.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-setbadobject-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-setbadobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1-omitir-objetos-de-cierto-tipo-script-directo"></a>
#### 1. Omitir objetos de cierto tipo: script directo

**Parámetros y flujo de ejecución:**

- ObjType=0x398C - ejemplo graphic: reemplace con el tipo de obstáculo en su servidor. Color=0xFFFF selecciona cualquier color; Radius=1 elimina un cuadrado 3×3 alrededor de cada elemento coincidente.
- NewMoveXY va cinco celdas hacia el este, con X/Y exacto, a pie, sin devolución de llamada y con tiempo de espera=5000 ms. ok=1 significa lograr el objetivo; 0 no confirma la derivación.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2-verificar-ruta-con-color-exacto-sin-movimiento---función-de-script"></a>
#### 2. Verificar ruta con color exacto sin movimiento - función de script

**Parámetros y flujo de ejecución:**

- Color=0x0044 selecciona solo ese hue, y Radius=0 excluye solo la celda ocupada por el elemento. ClearBadObjectList elimina las reglas de tipo y color anteriores.
- GetPathArray devuelve las entradas [x,y,z], incluido el origen. Una matriz vacía significa que no existe una ruta completa dadas las restricciones actuales. El personaje permanece en su lugar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3-excluir-temporalmente-celdas-de-cualquier-objeto-del-mundo---clase-de-script"></a>
#### 3. Excluir temporalmente celdas de cualquier objeto del mundo - clase de script

**Parámetros y flujo de ejecución:**

- ObjType=-1 y Color=-1 son comodines. Radius=0 excluye las celdas de todos los elementos del mundo cargados, pero no NPC ni el contenido de las bolsas.
- La limpieza se aplica a solicitudes futuras. La ruta ya recibida se guarda; Este es un conjunto de coordenadas, no la ruta activa.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
