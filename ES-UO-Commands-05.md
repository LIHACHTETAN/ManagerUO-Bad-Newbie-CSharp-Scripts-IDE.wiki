# Comandos UO 5

<a name="entry-api-uo-date"></a>

[Українська](UO-Commands-05#entry-api-uo-date) · [Русский](RU-UO-Commands-05#entry-api-uo-date) · [English](EN-UO-Commands-04#entry-api-uo-date) · [Deutsch](DE-UO-Commands-05#entry-api-uo-date) · [Français](FR-UO-Commands-05#entry-api-uo-date) · [Italiano](IT-UO-Commands-05#entry-api-uo-date) · [Español](ES-UO-Commands-05#entry-api-uo-date) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-date) · [日本語](JA-UO-Commands-05#entry-api-uo-date) · [한국어](KO-UO-Commands-05#entry-api-uo-date)

<a name="entry-api-uo-date-uodate"></a>
## UO.Date

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-date-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Date();
```

Lee la fecha del calendario local de la computadora con el número YYMMDD. Útil para nombrar una serie diaria de actividades o detectar cambios de fecha.

<a name="entry-api-uo-date-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-date-valor-devuelto"></a>
### Valor devuelto

int YYMMDD: 2026-09-30 -> 260930. No se almacenan delimitadores ni ceros a la izquierda. No es la duración, ni el tiempo de Unix, ni true/false.

<a name="entry-api-uo-date-comportamiento"></a>
### Comportamiento

- No hay parámetros, ni formularios con argumentos. Los paréntesis vacíos solo leen la hora: la llamada no espera, no inicia un cronómetro ni envía paquetes al juego.
- RealTimeSource. Ahora se lee DateTime. Ahora: la fecha/hora local de la computadora, no UTC, ni la hora del fragmento ni el reloj del juego. La zona horaria, el horario de verano y el cambio manual del reloj afectan los resultados. Cada llamada captura un momento diferente.
- Solo se conservan los dos últimos dígitos del año: tanto 2000-01-01 como 2100-01-01 dan 101. Los diferentes siglos no son diferentes. Las llamadas individuales Date y Time pueden aterrizar en lados opuestos de la medianoche.
- No reste los códigos del calendario para calcular el retraso. Utilice Timer() y dos marcas de una ejecución. El reloj del calendario puede retroceder.

<a name="entry-api-uo-date-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-date-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Date();
UO.Print("Date: " + Convert.ToString(result));
```

<a name="entry-api-uo-date-1-nombra-la-serie-de-recopilación-diaria-de-recursos-guión-directo"></a>
#### 1. Nombra la serie de recopilación diaria de recursos: guión directo

**Parámetros y flujo de ejecución:**

- El resultado de la llamada sin parámetros se guarda una vez. sessionLabel es una cadena como cosecha-260930. Print solo muestra el nombre: el archivo no se crea, la recopilación de recursos no comienza.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

<a name="entry-api-uo-date-2-finalizar-serie-cuando-cambia-el-día-local-función-de-script"></a>
#### 2. Finalizar serie cuando cambia el día local: función de script

**Parámetros y flujo de ejecución:**

- originalDate almacena la fecha original. Timer limita la observación a 60 segundos, UO.Wait(1000) comprueba aproximadamente una vez por segundo. El cambio de fecha finaliza en Principal. El ejemplo no espera indefinidamente hasta la medianoche y no afirma que el día haya cambiado en el servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-date-3-seleccione-año-mes-y-día---clase-de-guión"></a>
#### 3. Seleccione año, mes y día - clase de guión

**Parámetros y flujo de ejecución:**

- MonthPart(sello) se muestra en su totalidad: división redondeada hacia abajo y MOD 100 extrae el mes. día: dos últimos dígitos; shortYear—año incompleto. Para 260930 obtenemos 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-date-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-date-uodate--uodate"></a>
#### `UO.Date()` — `UO.Date()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Date`](ES-Runtime-Helpers-7#helper-7f10b330acaf02c0).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dead"></a>

[Українська](UO-Commands-05#entry-api-uo-dead) · [Русский](RU-UO-Commands-05#entry-api-uo-dead) · [English](EN-UO-Commands-04#entry-api-uo-dead) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dead) · [Français](FR-UO-Commands-05#entry-api-uo-dead) · [Italiano](IT-UO-Commands-05#entry-api-uo-dead) · [Español](ES-UO-Commands-05#entry-api-uo-dead) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dead) · [日本語](JA-UO-Commands-05#entry-api-uo-dead) · [한국어](KO-UO-Commands-05#entry-api-uo-dead)

<a name="entry-api-uo-dead-uodead"></a>
## UO.Dead

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dead-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Comprueba la muerte del personaje.

<a name="entry-api-uo-dead-parámetros"></a>
### Parámetros

- `id`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="entry-api-uo-dead-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsDead, 0 no tiene signo o mobile está ausente. HP=0 por sí solo no significa muerte.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-dead-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="entry-api-uo-dead-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dead-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="entry-api-uo-dead-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.Dead();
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

<a name="entry-api-uo-dead-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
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
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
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
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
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
<a name="entry-api-uo-dead-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](ES-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="entry-api-uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](ES-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](ES-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](ES-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletefindlist"></a>

[Українська](UO-Commands-05#entry-api-uo-deletefindlist) · [Русский](RU-UO-Commands-05#entry-api-uo-deletefindlist) · [English](EN-UO-Commands-04#entry-api-uo-deletefindlist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletefindlist) · [Français](FR-UO-Commands-05#entry-api-uo-deletefindlist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletefindlist) · [Español](ES-UO-Commands-05#entry-api-uo-deletefindlist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) · [日本語](JA-UO-Commands-05#entry-api-uo-deletefindlist) · [한국어](KO-UO-Commands-05#entry-api-uo-deletefindlist)

<a name="entry-api-uo-deletefindlist-uodeletefindlist"></a>
## UO.DeleteFindList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-deletefindlist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

Elimina todas las definiciones que coinciden con la lista especificada, lista/type o lista/type/prefijo de color. Permite eliminar un tipo de elemento o un hue específico, manteniendo el resto de reglas establecidas.

<a name="entry-api-uo-deletefindlist-parámetros"></a>
### Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` - Gráfico/type de un elemento o body mobile, no su serial. Normalmente int 0...65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas. Para eliminar, se compara el texto del campo; omitir elimina todas las entradas de nombres.
- `color` — Tono de un objeto/cuerpo, no RGB. int 0..65535; 0 - regular hue 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda. Para eliminar, este es un campo literal, no un comodín: -1 solo elimina entradas con -1 almacenadas explícitamente. Omitir el color elimina todas las entradas de la lista/type independientemente de hue.

<a name="entry-api-uo-deletefindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="entry-api-uo-deletefindlist-comportamiento"></a>
### Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- DeleteFindList(lista,type,-1) no elimina la entrada de dos parámetros AddFindList(lista,type): no tiene un tercer campo. Todos los duplicados coincidentes se eliminan; una coincidencia inexistente no cambia nada.

<a name="entry-api-uo-deletefindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-deletefindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="entry-api-uo-deletefindlist-1-excluir-todos-los-colores-del-mismo-tipo-escritura-directa"></a>
#### 1. Excluir todos los colores del mismo tipo: escritura directa

**Parámetros y flujo de ejecución:**

- Dos argumentos eliminan ambas entradas de oro: tanto hue como hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-deletefindlist-2-eliminar-solo-uno-hue---función-de-script"></a>
#### 2. Eliminar solo uno hue - función de script

**Parámetros y flujo de ejecución:**

- Tres argumentos: colores, graphic dorado, específico hue. Todo lo que queda es hue 0. En otros conjuntos, este graphic no se elimina.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-deletefindlist-3-eliminar-todo-el-conjunto-y-crear-un-reemplazo---clase-de-script"></a>
#### 3. Eliminar todo el conjunto y crear un reemplazo - Clase de script

**Parámetros y flujo de ejecución:**

- Un argumento elimina todas las entradas antiguas. Si las reglas fueron especificadas por la línea "0x0190", elimínelas con la misma línea o elimine el conjunto por nombre.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletefindlist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**Parámetros:** `list` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](ES-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**Parámetros:** `list` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](ES-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**Parámetros:** `list` (Any), `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](ES-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteignorelist"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteignorelist) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteignorelist) · [English](EN-UO-Commands-04#entry-api-uo-deleteignorelist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteignorelist) · [Français](FR-UO-Commands-05#entry-api-uo-deleteignorelist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteignorelist) · [Español](ES-UO-Commands-05#entry-api-uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteignorelist) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteignorelist) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteignorelist)

<a name="entry-api-uo-deleteignorelist-uodeleteignorelist"></a>
## UO.DeleteIgnoreList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-deleteignorelist-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.DeleteIgnoreList(object? list);
void UO.DeleteIgnoreList(object? list, object? @type);
void UO.DeleteIgnoreList(object? list, object? @type, object? color);
```

Elimina todo el filtro con nombre o las reglas seleccionadas dentro de él. Utilícelo cuando sea necesario volver a incluir un type o hue en particular en la búsqueda, manteniendo otras excepciones.

<a name="entry-api-uo-deleteignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList.
- `type` - Gráfico/type de un artículo o body mobile. Por ejemplo, 0x0EED es oro, 0x0191 es un cuerpo humano femenino. Número o cadena numérica ("0x0EED", "3821"); -1/otro negativo/0xFFFF - cualquier type. No se permiten valores mayores a 65535. Para múltiples type agregue múltiples reglas. Si no se transfiere, elimine la lista completa; si se aprueba sin color, todas las reglas son exactamente esta type.
- `color` - Tono: 0 - solo sin color, 0x0044 - ejemplo de color exacto; negativo o 0xFFFF - cualquiera. No se permiten valores mayores a 65535. En Agregar, el valor predeterminado es 1. El tipo y hue dentro de una regla están conectados por una condición Y; reglas diferentes - O. Al eliminar, establece la máscara de regla exacta; -1 elimina la regla de "cualquier color" en lugar de todos los colores individuales.

<a name="entry-api-uo-deleteignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="entry-api-uo-deleteignorelist-comportamiento"></a>
### Comportamiento

- El número 3821 y la cadena "0x0EED" representan uno type. Eliminar una regla inexistente no cambia nada. El nombre de la lista seleccionada se conserva incluso si se elimina la lista misma; se vuelve vacío.
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.

<a name="entry-api-uo-deleteignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-deleteignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="entry-api-uo-deleteignorelist-1-eliminar-conjunto-completo---script-directo"></a>
#### 1. Eliminar conjunto completo - script directo

**Parámetros y flujo de ejecución:**

- Sólo se elimina lo temporal. Se conservan otras listas y Ignore(serial).

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="entry-api-uo-deleteignorelist-2-permitir-todos-los-colores-de-uno-type---función-de-script"></a>
#### 2. Permitir todos los colores de uno type - función de script

**Parámetros y flujo de ejecución:**

- Se han eliminado ambas reglas de la túnica, pero la regla del oro permanece. La regla general -1,type-cualquiera de otro tipo, si se agrega, no se elimina.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="entry-api-uo-deleteignorelist-3-eliminar-solo-la-regla-de-color-exacto-clase-de-secuencia-de-comandos"></a>
#### 3. Eliminar solo la regla de color exacto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 68 = 0x0044: las formas numéricas son las mismas. Las túnicas sin teñir quedan excluidas. Si también hay una regla para este type con hue=-1, seguirá excluyendo el color 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteignorelist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist--uodeleteignorelistany"></a>
#### `UO.DeleteIgnoreList(list)` — `UO.DeleteIgnoreList(Any)`

**Parámetros:** `list` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type--uodeleteignorelistanyany"></a>
#### `UO.DeleteIgnoreList(list, type)` — `UO.DeleteIgnoreList(Any,Any)`

**Parámetros:** `list` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type-color--uodeleteignorelistanyanyany"></a>
#### `UO.DeleteIgnoreList(list, type, color)` — `UO.DeleteIgnoreList(Any,Any,Any)`

**Parámetros:** `list` (Any), `type` (Any), `color` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletejournal"></a>

[Українська](UO-Commands-06#entry-api-uo-deletejournal) · [Русский](RU-UO-Commands-06#entry-api-uo-deletejournal) · [English](EN-UO-Commands-04#entry-api-uo-deletejournal) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletejournal) · [Français](FR-UO-Commands-05#entry-api-uo-deletejournal) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletejournal) · [Español](ES-UO-Commands-05#entry-api-uo-deletejournal) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletejournal) · [日本語](JA-UO-Commands-05#entry-api-uo-deletejournal) · [한국어](KO-UO-Commands-05#entry-api-uo-deletejournal)

<a name="entry-api-uo-deletejournal-uodeletejournal"></a>
## UO.DeleteJournal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-deletejournal-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? text);
```

Elimina líneas del registro local compartido.

<a name="entry-api-uo-deletejournal-parámetros"></a>
### Parámetros

- `text`: la subcadena buscada o varias alternativas mediante |, por ejemplo, éxito|falló. Se eliminan los espacios en los bordes de cada alternativa y se omiten las alternativas vacías. Este es texto plano, no una expresión regular. Utilice una plantilla que no esté vacía. Opcional solo para DeleteJournal: al transmitir, las cadenas coincidentes se eliminan sin distinguir entre mayúsculas y minúsculas; sin un argumento, se elimina todo el búfer.

<a name="entry-api-uo-deletejournal-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. No devuelve el número de filas eliminadas. Se restablecen el contador de visitas y la selección de script actual.

<a name="entry-api-uo-deletejournal-comportamiento"></a>
### Comportamiento

- El búfer compartido está disponible para todos los scripts: las líneas eliminadas ya no están presentes. Las instantáneas previamente guardadas por otros scripts pueden permanecer, pero su índice pasará a ser -1.
- Sin un filtro de texto, se borra todo el búfer Classic UO, incluido System. El archivo de registro local y los mensajes del servidor no se eliminan.

<a name="entry-api-uo-deletejournal-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-deletejournal-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.DeleteJournal");
UO.DeleteJournal();
```

<a name="entry-api-uo-deletejournal-1-borrar-área-de-registro-seleccionada---script-directo"></a>
#### 1. Borrar área de registro seleccionada - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos. Se eliminan todas las líneas del búfer compartido.
- El último contador de búsqueda pasa a ser 0; Print puede agregar una nueva fila después de borrarla.

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-deletejournal-2-borrar-antes-de-esperar-función-de-secuencia-de-comandos"></a>
#### 2. Borrar antes de esperar: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La eliminación se produce antes de que se guarde la marca de tiempo. 1000: espera limitada en milisegundos.
- Una marca de tiempo suele ser suficiente para excluir mensajes antiguos; La limpieza también afecta a otros scripts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-deletejournal-3-verificar-restablecer-entrada-seleccionada---clase-de-script"></a>
#### 3. Verificar Restablecer entrada seleccionada - Clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar el script actual index=-1, incluso si solo se eliminó parte del búfer.
- La variable de texto almacena la copia leída anteriormente y GetFoundedText ya se ha borrado.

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
        var text = UO.Journal(0);
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<a name="entry-api-uo-deletejournal-4-eliminar-solo-el-texto-coincidente-secuencia-de-comandos-directa"></a>
#### 4. Eliminar solo el texto coincidente: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El texto contiene dos subcadenas. Las líneas de cualquiera de ellos se eliminan sin tener en cuenta mayúsculas y minúsculas; los mensajes restantes permanecen.
- found=0 si no hay nuevos mensajes coincidentes después de la eliminación. El patrón vacío en esta implementación coincide con todas las cadenas.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletejournal-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-deletejournal-uodeletejournal--uodeletejournal"></a>
#### `UO.DeleteJournal()` — `UO.DeleteJournal()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ES-Runtime-Helpers-9#helper-9e196c36580c027b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`](ES-Runtime-Helpers-F#helper-fda6a446931d9cc3): `bridge.DeleteJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](ES-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```

<a name="entry-api-uo-deletejournal-uodeletejournaltext--uodeletejournalany"></a>
#### `UO.DeleteJournal(text)` — `UO.DeleteJournal(Any)`

**Parámetros:** `text` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ES-Runtime-Helpers-7#helper-71e8848d1c868570).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ES-Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteobject"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteobject) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteobject) · [English](EN-UO-Commands-04#entry-api-uo-deleteobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteobject) · [Français](FR-UO-Commands-05#entry-api-uo-deleteobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteobject) · [Español](ES-UO-Commands-05#entry-api-uo-deleteobject) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteobject) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteobject) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteobject)

<a name="entry-api-uo-deleteobject-uodeleteobject"></a>
## UO.DeleteObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-deleteobject-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.DeleteObject(object? name);
```

Elimina el nombre del objeto almacenado de la tabla de tiempo de ejecución.

<a name="entry-api-uo-deleteobject-parámetros"></a>
### Parámetros

- `name` - nombre string en la tabla Objetos; Sólo se elimina esta entrada.

<a name="entry-api-uo-deleteobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-deleteobject-comportamiento"></a>
### Comportamiento

- Cuando se encuentra un nombre, elimina la entrada e imprime una confirmación; Si no hay nombre imprime el mensaje no encontrado. El objeto del servidor y su contenido no se eliminan.

<a name="entry-api-uo-deleteobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-deleteobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-1-eliminar-nombre-creado---script-directo"></a>
#### 1. Eliminar nombre creado - script directo

**Parámetros y flujo de ejecución:**

- Sólo se elimina la conexión temporal con el carácter serial.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-2-nombre-faltante-función-de-secuencia-de-comandos"></a>
#### 2. Nombre faltante: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un nombre faltante genera un mensaje de diagnóstico.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-deleteobject-3-nombre-de-la-tienda-en-variable---clase-de-script"></a>
#### 3. Nombre de la tienda en variable - clase de script

**Parámetros y flujo de ejecución:**

- La variable string especifica la entrada exacta que se eliminará.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**Parámetros:** `name` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](ES-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](ES-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](ES-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dex"></a>

[Українська](UO-Commands-06#entry-api-uo-dex) · [Русский](RU-UO-Commands-06#entry-api-uo-dex) · [English](EN-UO-Commands-04#entry-api-uo-dex) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dex) · [Français](FR-UO-Commands-05#entry-api-uo-dex) · [Italiano](IT-UO-Commands-05#entry-api-uo-dex) · [Español](ES-UO-Commands-05#entry-api-uo-dex) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dex) · [日本語](JA-UO-Commands-05#entry-api-uo-dex) · [한국어](KO-UO-Commands-05#entry-api-uo-dex)

<a name="entry-api-uo-dex-uodex"></a>
## UO.Dex

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dex-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Dex();
```

Lee la agilidad actual (Dexterity, DEX) del personaje.

<a name="entry-api-uo-dex-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-dex-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-dex-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Dexterity si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="entry-api-uo-dex-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dex-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dex();
    await Delay(1000);
    var after = UO.Dex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dex-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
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

        var value = UO.Dex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dex-uodex--uodex"></a>
#### `UO.Dex()` — `UO.Dex()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-370b10fb1e8f9df6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dexterity"></a>

[Українська](UO-Commands-06#entry-api-uo-dexterity) · [Русский](RU-UO-Commands-06#entry-api-uo-dexterity) · [English](EN-UO-Commands-04#entry-api-uo-dexterity) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dexterity) · [Français](FR-UO-Commands-05#entry-api-uo-dexterity) · [Italiano](IT-UO-Commands-05#entry-api-uo-dexterity) · [Español](ES-UO-Commands-05#entry-api-uo-dexterity) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dexterity) · [日本語](JA-UO-Commands-05#entry-api-uo-dexterity) · [한국어](KO-UO-Commands-05#entry-api-uo-dexterity)

<a name="entry-api-uo-dexterity-uodexterity"></a>
## UO.Dexterity

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dexterity-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Dexterity();
```

Lee la agilidad actual (Dexterity, DEX) del personaje.

<a name="entry-api-uo-dexterity-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-dexterity-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-dexterity-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Dexterity si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dexterity-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dexterity-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="entry-api-uo-dexterity-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dexterity-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dexterity();
    await Delay(1000);
    var after = UO.Dexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dexterity-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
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

        var value = UO.Dexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dexterity-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dexterity-uodexterity--uodexterity"></a>
#### `UO.Dexterity()` — `UO.Dexterity()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`](ES-Runtime-Helpers-1#helper-15de8bcbcf0cc470).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dir"></a>

<a name="entry-api-uo-dir-uodir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="entry-api-uo-dir-uo-dir-firmas-de-c"></a>
<a name="entry-api-uo-dir-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Dir();
```

Lee la dirección del carácter del modelo del cliente.

<a name="entry-api-uo-dir-uo-dir-parámetros"></a>
<a name="entry-api-uo-dir-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-dir-uo-dir-valor-devuelto"></a>
<a name="entry-api-uo-dir-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="entry-api-uo-dir-uo-dir-comportamiento"></a>
<a name="entry-api-uo-dir-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dir-uo-dir-scripts-independientes-de-c"></a>
<a name="entry-api-uo-dir-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dir-uo-dir-ejemplo-sencillo"></a>
<a name="entry-api-uo-dir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="entry-api-uo-dir-uo-dir-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
<a name="entry-api-uo-dir-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="entry-api-uo-dir-uo-dir-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-dir-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dir-uo-dir-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
<a name="entry-api-uo-dir-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- Cambio comparado: dirección del personaje. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dir-uo-dir-implementación-del-comando"></a>
<a name="entry-api-uo-dir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dir-uo-dir-uodir--uodir"></a>
<a name="entry-api-uo-dir-uodir--uodir"></a>
#### `UO.Dir()` — `UO.Dir()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`](ES-Runtime-Helpers-3#helper-313e2091bc968b14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-dir-uo-direction"></a>


<a name="entry-api-uo-direction"></a>

<a name="entry-api-uo-direction-uodirection"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="entry-api-uo-direction-uo-direction-firmas-de-c"></a>
<a name="entry-api-uo-direction-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Direction();
```

Lee la dirección del carácter del modelo del cliente.

<a name="entry-api-uo-direction-uo-direction-parámetros"></a>
<a name="entry-api-uo-direction-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-direction-uo-direction-valor-devuelto"></a>
<a name="entry-api-uo-direction-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="entry-api-uo-direction-uo-direction-comportamiento"></a>
<a name="entry-api-uo-direction-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-direction-uo-direction-scripts-independientes-de-c"></a>
<a name="entry-api-uo-direction-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-direction-uo-direction-ejemplo-sencillo"></a>
<a name="entry-api-uo-direction-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="entry-api-uo-direction-uo-direction-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
<a name="entry-api-uo-direction-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="entry-api-uo-direction-uo-direction-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
<a name="entry-api-uo-direction-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-direction-uo-direction-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
<a name="entry-api-uo-direction-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- Cambio comparado: dirección del personaje. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-direction-uo-direction-implementación-del-comando"></a>
<a name="entry-api-uo-direction-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-direction-uo-direction-uodirection--uodirection"></a>
<a name="entry-api-uo-direction-uodirection--uodirection"></a>
#### `UO.Direction()` — `UO.Direction()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`](ES-Runtime-Helpers-2#helper-28f4310893d7bccc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-disarm"></a>

[Українська](UO-Commands-06#entry-api-uo-disarm) · [Русский](RU-UO-Commands-06#entry-api-uo-disarm) · [English](EN-UO-Commands-05#entry-api-uo-disarm) · [Deutsch](DE-UO-Commands-05#entry-api-uo-disarm) · [Français](FR-UO-Commands-05#entry-api-uo-disarm) · [Italiano](IT-UO-Commands-05#entry-api-uo-disarm) · [Español](ES-UO-Commands-05#entry-api-uo-disarm) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-disarm) · [日本語](JA-UO-Commands-05#entry-api-uo-disarm) · [한국어](KO-UO-Commands-05#entry-api-uo-disarm)

<a name="entry-api-uo-disarm-uodisarm"></a>
## UO.Disarm

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-disarm-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Disarm();
```

Elimina armas y escudos de las manos: capas 1 y 2. No afecta la ropa.

<a name="entry-api-uo-disarm-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-disarm-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida) - operación local aceptada, 0 (condición no cumplida) - negativa. Esto no es una confirmación del servidor, ni ID, ni una cantidad. El servidor puede fallar más tarde; Verifique el equipo real después de responder.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-disarm-comportamiento"></a>
### Comportamiento

- Necesita elementos cargados y arrastre con las manos libres. Cuando se retira, se requiere la mochila self real: la GrabBag de repuesto no se utiliza. Se rechazan los artículos desconocidos, destruidos o inadecuados. Los artículos de otras personas no se pueden eliminar mediante UnequipItems. Un conjunto no es una transacción atómica.
- EquipItems/UnequipItems aplica DressSpeed después de la operación aceptada antes del siguiente elemento; Disarm/Undress - después de cada capa ocupada. El retiro también respeta DropDelay cuando se acepta el acarreo. Las mismas configuraciones de otros tiempos de ejecución no cambian; La aceleración no anula las limitaciones del servidor.
- Un formulario de llamada incorrecto, un nombre de capa desconocido o un valor que no se puede convertir en un número pueden provocar un error de secuencia de comandos en lugar de 0. La instantánea del equipo solo contiene datos que ya se han cargado. En el asistente, ChangeAndConfirm capa=1 es la mano derecha: por otra cosa, pasa su capa real.
- Para una matriz, 1 significa que se aceptan todas las operaciones enumeradas; en caso de rechazo, se devuelve 0. Los elementos restantes aún se procesan, no hay reversión. Una matriz vacía produce 1 sin acción. Disarm/Undress dé 1 también cuando las capas requeridas ya estén vacías; el fallo parcial da 0.
- [UO.EquipItems](ES-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](ES-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ES-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ES-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-disarm-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-disarm-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="entry-api-uo-disarm-1-disarm---un-elemento-o-capa-seleccionado---script-directo"></a>
#### 1. Disarm - Un elemento o capa seleccionado - script directo

**Parámetros y flujo de ejecución:**

- Primero, selecciona el elemento apropiado en el juego: lasttarget - es ID. En el ejemplo Equip/WearItem, la capa 1 requiere un arma de mano izquierda. Unequip(1) quita la mano derecha; Disarm/Undress funcionan con sus propias capas fijas. No hay repeticiones automáticas después de un rechazo.

```csharp
return UO.Disarm();
```

<a name="entry-api-uo-disarm-2-disarm---dos-elementos-y-guardados-id---función-de-script"></a>
#### 2. Disarm - Dos elementos y guardados ID - función de script

**Parámetros y flujo de ejecución:**

- Para equipar, 0x0F5E es un ejemplo de espada, 0x1B76 es un ejemplo de escudo. FindType los busca entre los elementos cargados de la mochila, ASC convierte el hexadecimal devuelto-ID. Para eliminarlas se leen las propias capas actuales. Si el elemento requerido no está disponible, el script finaliza. La matriz almacena dos ID; Cada artículo se transfiere en su totalidad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Disarm();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-disarm-3-disarm---función-completa-con-espera-limitada---clase-de-script"></a>
#### 3. Disarm - Función completa con espera limitada - clase de script

**Parámetros y flujo de ejecución:**

- ChangeAndConfirm ejecuta el comando una vez. Luego verifica el estado real hasta 20 veces con una pausa de 100 ms. 1 - la verificación vio el estado esperado, 0 - falla o espera vencida. Este es el resultado de nuestro asistente, no un nuevo comando integrado. Llamar a la operación en sí también puede llevar tiempo.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Disarm())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(1) + 1)];
        layers[0] = 1;
        layers[1] = 2;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-disarm-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](ES-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dist"></a>

[Українська](UO-Commands-06#entry-api-uo-dist) · [Русский](RU-UO-Commands-06#entry-api-uo-dist) · [English](EN-UO-Commands-05#entry-api-uo-dist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dist) · [Français](FR-UO-Commands-05#entry-api-uo-dist) · [Italiano](IT-UO-Commands-05#entry-api-uo-dist) · [Español](ES-UO-Commands-05#entry-api-uo-dist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dist) · [日本語](JA-UO-Commands-05#entry-api-uo-dist) · [한국어](KO-UO-Commands-05#entry-api-uo-dist)

<a name="entry-api-uo-dist-uodist"></a>
## UO.Dist

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dist-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Dist(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcula la distancia en celdas entre dos puntos del mundo: la mayor de las diferencias absolutas entre X e Y.

<a name="entry-api-uo-dist-parámetros"></a>
### Parámetros

- `xfrom` — Coordenada X del punto de partida.
- `yfrom` — Coordenada Y del punto de partida.
- `xto`: la coordenada de asignación X.
- `yto`: la coordenada de asignación Y.

<a name="entry-api-uo-dist-valor-devuelto"></a>
### Valor devuelto

int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.

<a name="entry-api-uo-dist-comportamiento"></a>
### Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

<a name="entry-api-uo-dist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="entry-api-uo-dist-1-cálculo-directo---guión-directo"></a>
#### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- De (100,100) a (103,104): las diferencias absolutas son 3 y 4, con un máximo de 4. Principal regresa int 4.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="entry-api-uo-dist-2-comprobar-correctamente-el-resultado-es-función-del-script"></a>
#### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- De (100,100) a (101,99) la distancia es 1. Una comparación separada de la distancia<=2 da true=1. Main devuelve "1:1": la primera unidad es la distancia, la segunda es el resultado lógico de la comparación.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="entry-api-uo-dist-3-análisis-completo-del-script-clase-de-script"></a>
#### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- UO.Dist devuelve 4. RebuildTileDistance calcula las diferencias mediante Abs, las compara y devuelve la mayor, al igual que 4. Principal devuelve "4:4". El asistente se muestra completamente en el ejemplo y no es un comando más del motor.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dist-uodistxfrom-yfrom-xto-yto--uodistanyanyanyany"></a>
#### `UO.Dist(xfrom, yfrom, xto, yto)` — `UO.Dist(Any,Any,Any,Any)`

**Parámetros:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-65b6dee44d64cb21).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](ES-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ES-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drag"></a>

[Українська](UO-Commands-06#entry-api-uo-drag) · [Русский](RU-UO-Commands-06#entry-api-uo-drag) · [English](EN-UO-Commands-05#entry-api-uo-drag) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drag) · [Français](FR-UO-Commands-05#entry-api-uo-drag) · [Italiano](IT-UO-Commands-05#entry-api-uo-drag) · [Español](ES-UO-Commands-05#entry-api-uo-drag) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drag) · [日本語](JA-UO-Commands-05#entry-api-uo-drag) · [한국어](KO-UO-Commands-05#entry-api-uo-drag)

<a name="entry-api-uo-drag-uodrag"></a>
## UO.Drag

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-drag-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en una ventana de Windows.

<a name="entry-api-uo-drag-parámetros"></a>
### Parámetros

- `id` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `amount`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. Si está ausente, equivale a 0.
- `timeout` - Tercer argumento opcional: espere el Picking observado hasta el número especificado de milisegundos; el valor predeterminado es 0. Un valor negativo equivale a 0.
- `fromX`: solo formato de cuatro int: la X inicial del mouse en los píxeles de la ventana del cliente.
- `fromY`: Y inicial del mouse en los píxeles de la ventana del cliente.
- `toX` — La X final del mouse en píxeles.
- `toY` — La Y final del mouse en píxeles.

<a name="entry-api-uo-drag-valor-devuelto"></a>
### Valor devuelto

Con 1..3 argumentos int: 1 — la solicitud de elevación fue aceptada por el cliente (con tiempo de espera>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera expiró. Con cuatro argumentos null: sin valor de retorno. Este no es un elemento ID.

<a name="entry-api-uo-drag-comportamiento"></a>
### Comportamiento

- Para la transferencia de juegos, la forma preferida es id[,cantidad[,tiempo de espera]] seguido de DropItem o un solo MoveItem.
- El formulario fromX/fromY/toX/toY utiliza eventos del mouse de Windows: mover, presionar, mover, soltar. No tiene confirmación del servidor y depende del contenido/enfoque real de la ventana.
- Un cursor ocupado no equivale a una transferencia exitosa al destino. La captura y la liberación son acciones separadas.

<a name="entry-api-uo-drag-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-drag-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="entry-api-uo-drag-1-recoge-toda-la-pila-y-ponla-en-tu-mochila---guión-directo"></a>
#### 1. Recoge toda la pila y ponla en tu mochila - guión directo

**Parámetros y flujo de ejecución:**

- botín - serial hasta AddObject. cantidad=0 significa toda la pila; -1/-1 establece el lugar automático en el gump.
- DropItem termina de capturar el mismo tiempo de ejecución. Uno significa que se envió la solicitud, no la confirmación del servidor.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-2-participe-en-la-pila-con-espera-limitada-función-de-script"></a>
#### 2. Participe en la pila con espera limitada: función de script

**Parámetros y flujo de ejecución:**

- cantidad=10 — hasta diez unidades de una pila; tiempo de espera=500 ms.
- 44/55: coordenadas dentro de la mochila, no en el mapa. Si no se puede tomar el artículo, no se llama a DropItem.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-3-verifique-las-manos-ocupadas-antes-del-agarre---clase-de-guión"></a>
#### 3. Verifique las manos ocupadas antes del agarre - clase de guión

**Parámetros y flujo de ejecución:**

- Un argumento Drag significa toda la pila y el tiempo de espera =0.
- Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes al mismo tiempo.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-drag-4-cuatro-coordenadas-del-mouse-guión-directo"></a>
#### 4. Cuatro coordenadas del mouse: guión directo

**Parámetros y flujo de ejecución:**

- Estos son los píxeles de la ventana: inicio (100,120), final (260,180). No hay serial, cantidad ni tiempo de espera.
- Úselo sólo cuando los elementos requeridos se encuentren en estos lugares; Para objetos, direccionarlo mediante serial es más confiable.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drag-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**Parámetros:** `id` (Any), `amount` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**Parámetros:** `id` (Any), `amount` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ES-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](ES-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="entry-api-uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**Parámetros:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ES-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](ES-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dragitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dragitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dragitem) · [English](EN-UO-Commands-05#entry-api-uo-dragitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dragitem) · [Français](FR-UO-Commands-05#entry-api-uo-dragitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dragitem) · [Español](ES-UO-Commands-05#entry-api-uo-dragitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) · [日本語](JA-UO-Commands-05#entry-api-uo-dragitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dragitem)

<a name="entry-api-uo-dragitem-uodragitem"></a>
## UO.DragItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dragitem-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

Selecciona un elemento específico y lo recuerda durante DropItem este tiempo de ejecución.

<a name="entry-api-uo-dragitem-parámetros"></a>
### Parámetros

- `objID` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `count`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove.

<a name="entry-api-uo-dragitem-valor-devuelto"></a>
### Valor devuelto

int 1 — el cliente aceptó el aumento; 0: artículo no encontrado o PickUp rechazado. ¿Metadatos de compatibilidad object? no significa un tipo de resultado arbitrario. Esto no es serial.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-dragitem-comportamiento"></a>
### Comportamiento

- Ambos argumentos son necesarios. No hay una espera de confirmación incorporada; el formulario Drag(id,cantidad,tiempo de espera) agrega una espera para el Picking local.
- Después de una captura exitosa, complete la acción DropItem. Un elemento recogido manualmente con el mouse no configura la memoria DragItem de este tiempo de ejecución.

<a name="entry-api-uo-dragitem-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dragitem-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dragitem-1-levantar-toda-la-pila---script-directo"></a>
#### 1. Levantar toda la pila - script directo

**Parámetros y flujo de ejecución:**

- ObjID=botín a través de AddObject, Count=0 es la pila completa.
- El segundo equipo deja caer el mismo objeto recogido.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-2-levantar-cinco-unidades---función-de-script"></a>
#### 2. Levantar cinco unidades - función de script

**Parámetros y flujo de ejecución:**

- Reemplace ObjID con su serial. Count=5 se refiere a unidades de la misma pila.
- La ubicación 44/55 está dentro de la mochila.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-3-mostrar-captura-fallida-clase-de-secuencia-de-comandos"></a>
#### 3. Mostrar captura fallida: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- picked — int 1/0.
- No llame a DropItem después de una captura fallida: el cursor puede pertenecer a otra actividad.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dragitem-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**Parámetros:** `objID` (Any), `count` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ES-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dress"></a>

[Українська](UO-Commands-06#entry-api-uo-dress) · [Русский](RU-UO-Commands-06#entry-api-uo-dress) · [English](EN-UO-Commands-05#entry-api-uo-dress) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dress) · [Français](FR-UO-Commands-05#entry-api-uo-dress) · [Italiano](IT-UO-Commands-05#entry-api-uo-dress) · [Español](ES-UO-Commands-05#entry-api-uo-dress) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [日本語](JA-UO-Commands-05#entry-api-uo-dress) · [한국어](KO-UO-Commands-05#entry-api-uo-dress)

<a name="entry-api-uo-dress-uodress"></a>
## UO.Dress

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dress-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Dress(object? name);
```

Restaura un conjunto de ropa con nombre previamente guardado.

<a name="entry-api-uo-dress-parámetros"></a>
### Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

<a name="entry-api-uo-dress-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

<a name="entry-api-uo-dress-comportamiento"></a>
### Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- Se omite una coincidencia exacta entre el ID actual y el guardado, sin volver a utilizarlo o generarlo. Un elemento faltante no se reemplaza por un type similar. El fracaso de una operación no anula las exitosas ni interfiere con los intentos de otras; No hay reversión automática. Necesita conexión y cosas cargadas. Cuando se retira, se utiliza una mochila real.
- UO.Set("equipfordress", 0) selecciona la solicitud para utilizar el elemento (modo inicial); valor distinto de cero - recogida/equipamiento. La capa portátil deseada se comprueba en ambos modos. Un artículo ya usado no se puede cambiar mediante un uso repetido. DressSpeed es válido después de la solicitud aceptada, el retiro respeta adicionalmente DropDelay.
- Dress y Arm devuelven void incluso en caso de falla. El mensaje de que las solicitudes han sido aceptadas no significa confirmación por parte del servidor. Para una continuación que depende de la colocación, verifique las capas reales con expectativas limitadas.
- [UO.SetDress](ES-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](ES-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ES-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](ES-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dress-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dress-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="entry-api-uo-dress-1-uso-directo---guión-directo"></a>
#### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- El conjunto requerido debe guardarse anteriormente en el mismo estado de ejecución. No llame a SetDress/SetArm justo antes de cada restauración: esto sobrescribirá el objetivo con los elementos actuales.

```csharp
UO.Dress("travel");
```

<a name="entry-api-uo-dress-2-nombres-y-modo-de-consulta-función-de-secuencia-de-comandos"></a>
#### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un equipo distinto de cero selecciona recoger/equipar; 350 — milisegundos DressSpeed. Estas configuraciones permanecen en tiempo de ejecución después del ejemplo. La retirada y colocación la decide el servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="entry-api-uo-dress-3-script-auxiliar-completo---clase-de-script"></a>
#### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget: ID cosas que deberían incluirse en un conjunto previamente guardado. La capa de control 3 significa zapatos, 1 significa mano derecha. AwaitSlot compensa hasta 20 comprobaciones con una pausa de 100 ms y no repite el comando. Esto confirma sólo el elemento seleccionado, no todo el conjunto.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dress-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**Parámetros:** `name` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](ES-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ES-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dresssavedset"></a>

[Українська](UO-Commands-06#entry-api-uo-dresssavedset) · [Русский](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [English](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [Français](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [Italiano](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [Español](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [日本語](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [한국어](KO-UO-Commands-05#entry-api-uo-dresssavedset)

<a name="entry-api-uo-dresssavedset-uodresssavedset"></a>
## UO.DressSavedSet

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dresssavedset-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DressSavedSet();
```

Restaura un conjunto de ropa guardada llamando a UO.SetDress() sin nombre.

<a name="entry-api-uo-dresssavedset-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-dresssavedset-valor-devuelto"></a>
### Valor devuelto

De hecho, indicador numérico int: 1 (condición cumplida): todas las solicitudes necesarias se aceptan localmente o las capas necesarias ya coinciden; 0 (condición no cumplida): no se realizó marcación, no hubo conexión o al menos una solicitud fue rechazada. ¿Registro object? permite esto int. Esto no es ID, la cantidad de artículos usados ​​o la confirmación del servidor.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-dresssavedset-comportamiento"></a>
### Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- Se omite una coincidencia exacta entre el ID actual y el guardado, sin volver a utilizarlo o generarlo. Un elemento faltante no se reemplaza por un type similar. El fracaso de una operación no anula las exitosas ni interfiere con los intentos de otras; No hay reversión automática. Necesita conexión y cosas cargadas. Cuando se retira, se utiliza una mochila real.
- UO.Set("equipfordress", 0) selecciona la solicitud para utilizar el elemento (modo inicial); valor distinto de cero - recogida/equipamiento. La capa portátil deseada se comprueba en ambos modos. Un artículo ya usado no se puede cambiar mediante un uso repetido. DressSpeed es válido después de la solicitud aceptada, el retiro respeta adicionalmente DropDelay.
- Dress y Arm devuelven null incluso en caso de falla. El mensaje de que las solicitudes han sido aceptadas no significa confirmación por parte del servidor. Para una continuación que depende de la colocación, verifique las capas reales con expectativas limitadas.
- [UO.SetDress](ES-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](ES-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ES-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](ES-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dresssavedset-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dresssavedset-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dresssavedset-1-uso-directo---guión-directo"></a>
#### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- El conjunto requerido debe guardarse anteriormente en el mismo estado de ejecución. No llame a SetDress/SetArm justo antes de cada restauración: esto sobrescribirá el objetivo con los elementos actuales.

```csharp
return UO.DressSavedSet();
```

<a name="entry-api-uo-dresssavedset-2-nombres-y-modo-de-consulta-función-de-secuencia-de-comandos"></a>
#### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un equipo distinto de cero selecciona recoger/equipar; 350 — milisegundos DressSpeed. Estas configuraciones permanecen en tiempo de ejecución después del ejemplo. La retirada y colocación la decide el servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="entry-api-uo-dresssavedset-3-script-auxiliar-completo---clase-de-script"></a>
#### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget: ID cosas que deberían incluirse en un conjunto previamente guardado. La capa de control 3 significa zapatos, 1 significa mano derecha. AwaitSlot compensa hasta 20 comprobaciones con una pausa de 100 ms y no repite el comando. Esto confirma sólo el elemento seleccionado, no todo el conjunto.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dresssavedset-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ES-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dressspeed"></a>

[Українська](UO-Commands-06#entry-api-uo-dressspeed) · [Русский](RU-UO-Commands-06#entry-api-uo-dressspeed) · [English](EN-UO-Commands-05#entry-api-uo-dressspeed) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dressspeed) · [Français](FR-UO-Commands-05#entry-api-uo-dressspeed) · [Italiano](IT-UO-Commands-05#entry-api-uo-dressspeed) · [Español](ES-UO-Commands-05#entry-api-uo-dressspeed) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [日本語](JA-UO-Commands-06#entry-api-uo-dressspeed) · [한국어](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dressspeed-uodressspeed"></a>
## UO.DressSpeed

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dressspeed-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

Lee o establece la pausa entre las operaciones de vestirse/desvestirse en el tiempo de ejecución actual. Ayuda a evitar enviar una serie de acciones demasiado rápido para las reglas del servidor.

<a name="entry-api-uo-dressspeed-parámetros"></a>
### Parámetros

- `value`: milisegundos opcionales. Sin argumento - lectura; con argumento el valor se limita a 10..10000. El valor inicial del tiempo de ejecución puede ser 0 si aún no se ha especificado el retraso; No puedes escribir 0 usando este comando.

<a name="entry-api-uo-dressspeed-valor-devuelto"></a>
### Valor devuelto

Sin argumento: int, milisegundos actuales. Con argumento: null, sin valor de retorno; luego lea UO.DressSpeed() por separado. Esto no es bool.

<a name="entry-api-uo-dressspeed-comportamiento"></a>
### Comportamiento

- EquipItems/UnequipItems aplica DressSpeed después de la operación aceptada antes del siguiente elemento; Disarm/Undress - después de cada capa ocupada. El retiro también respeta DropDelay cuando se acepta el acarreo. Las mismas configuraciones de otros tiempos de ejecución no cambian; La aceleración no anula las limitaciones del servidor.
- [UO.EquipItems](ES-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](ES-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ES-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ES-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-dressspeed-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dressspeed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dressspeed-1-dressspeed---1---guión-directo"></a>
#### 1. DressSpeed - 1 - guión directo

**Parámetros y flujo de ejecución:**

- Lea la pausa actual y seleccione el mínimo para el siguiente conjunto; 0 significa un retraso que aún no se ha establecido.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dressspeed-2-dressspeed--2--función-de-secuencia-de-comandos"></a>
#### 2. DressSpeed — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Configure 350 ms y verifique el valor almacenado por separado. No puede asignar el resultado de un definidor a una variable: el definidor devuelve Unidad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="entry-api-uo-dressspeed-3-dressspeed---3---clase-de-escenario"></a>
#### 3. DressSpeed - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ConfigureDressDelay acepta la configuración del script. 15000 está limitado a 10000 ms; El asistente devuelve los milisegundos guardados reales.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dressspeed-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ES-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="entry-api-uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ES-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drop"></a>

[Українська](UO-Commands-06#entry-api-uo-drop) · [Русский](RU-UO-Commands-06#entry-api-uo-drop) · [English](EN-UO-Commands-05#entry-api-uo-drop) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drop) · [Français](FR-UO-Commands-05#entry-api-uo-drop) · [Italiano](IT-UO-Commands-05#entry-api-uo-drop) · [Español](ES-UO-Commands-05#entry-api-uo-drop) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drop) · [日本語](JA-UO-Commands-06#entry-api-uo-drop) · [한국어](KO-UO-Commands-05#entry-api-uo-drop)

<a name="entry-api-uo-drop-uodrop"></a>
## UO.Drop

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-drop-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del personaje.

<a name="entry-api-uo-drop-parámetros"></a>
### Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `objID` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `count`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. En forma abreviada sin contar es 0.
- `destination` - Sólo en el formulario con tres argumentos: Serie del contenedor o nombre del conjunto AddObject; backpack/self/my elige una mochila, receiving/catchbag - SetCatchBag, y sin ella una mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona explícitamente tierra; -1—el mismo selector de mochila. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `x` - Sólo en forma de cinco argumentos: destino del mundo X en la Tierra.
- `y` — Mundo Y para forma de cinco argumentos.
- `z` — Altura mundial para la forma de cinco argumentos.

<a name="entry-api-uo-drop-valor-devuelto"></a>
### Valor devuelto

int 1—solicitud de transferencia completa aceptada por el cliente; 0 - falló. El formulario compatible con cinco argumentos tiene metadatos de object?, pero en realidad también devuelve int 1/0. Esto no es un reinicio del DragItem tomado anteriormente: use DropItem para ello.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-drop-comportamiento"></a>
### Comportamiento

- Se registran formularios con argumentos 1, 2, 3 y 5. No existe ningún formulario con cuatro argumentos.
- Drop(elemento) mueve toda la pila al suelo debajo de ella; Drop(elemento,recuento) especifica unidades; Drop(artículo,recuento,destino) permite contenedor.
- Drop(item,count,X,Y,Z) siempre significa tierra. Para un contenedor con coordenadas gump, utilice MoveItem.
- Se aplican restricciones de elevación, DropCheckCoord y verificación del servidor. El equipo no espera una confirmación de entrega por separado.

<a name="entry-api-uo-drop-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-drop-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="entry-api-uo-drop-1-toda-la-pila-está-bajo-tus-pies-un-guión-directo"></a>
#### 1. Toda la pila está bajo tus pies: un guión directo

**Parámetros y flujo de ejecución:**

- object=botín a través de AddObject, count=0 de forma predeterminada.
- Destino: el punto actual del personaje en el terreno.

```csharp
var ok = UO.Drop("loot");
```

<a name="entry-api-uo-drop-2-cinco-unidades-en-una-mochila---función-script"></a>
#### 2. Cinco unidades en una mochila - función script

**Parámetros y flujo de ejecución:**

- count=5 unidades de una pila; destino=backpack.
- El tercer argumento aquí es un contenedor, no X.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="entry-api-uo-drop-3-punto-explícito-sobre-el-terreno-clase-de-escenario"></a>
#### 3. Punto explícito sobre el terreno: clase de escenario

**Parámetros y flujo de ejecución:**

- Reemplace ObjID con su serial; Count=0 pila completa; X/Y/Z=1445/1690/0.
- Para este formulario, el tercer valor es X. El Drag preliminar no es necesario.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drop-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ES-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**Parámetros:** `object` (Any), `count` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ES-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**Parámetros:** `object` (Any), `count` (Any), `destination` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ES-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**Parámetros:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](ES-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropcheckcoord"></a>

[Українська](UO-Commands-06#entry-api-uo-dropcheckcoord) · [Русский](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) · [English](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Français](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Español](ES-UO-Commands-05#entry-api-uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) · [日本語](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) · [한국어](KO-UO-Commands-05#entry-api-uo-dropcheckcoord)

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord"></a>
## UO.DropCheckCoord

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dropcheckcoord-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.

<a name="entry-api-uo-dropcheckcoord-parámetros"></a>
### Parámetros

- `value`: valor opcional: 0 deshabilita, int distinto de cero habilita. Sin argumento, el estado sólo se lee.

<a name="entry-api-uo-dropcheckcoord-valor-devuelto"></a>
### Valor devuelto

int 0/1 — estado actual después de una posible grabación; Ambas formas devuelven un número.

<a name="entry-api-uo-dropcheckcoord-comportamiento"></a>
### Comportamiento

- MoveItemChecked cuando se asigna a un terreno y la bandera está encendida, rechaza la distancia Chebyshev X/Y mayor que las celdas 2 del personaje. La verificación no cambia las coordenadas y no verifica el permiso del servidor para transferir. Las asignaciones de contenedores no se limitan a esta bandera.

<a name="entry-api-uo-dropcheckcoord-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dropcheckcoord-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropcheckcoord-1-leer-bandera---guión-directo"></a>
#### 1. Leer bandera - guión directo

**Parámetros y flujo de ejecución:**

- Leer devuelve la configuración normalizada actual.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-dropcheckcoord-2-habilitar-protección-de-rango---función-de-script"></a>
#### 2. Habilitar protección de rango - función de script

**Parámetros y flujo de ejecución:**

- Las transferencias terrestres a través de MoveItemChecked ahora están limitadas a dos casillas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="entry-api-uo-dropcheckcoord-3-restaurar-configuración-clase-de-secuencia-de-comandos"></a>
#### 3. Restaurar configuración: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor original se guarda y se restaura explícitamente.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropcheckcoord-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropdelay"></a>

[Українська](UO-Commands-06#entry-api-uo-dropdelay) · [Русский](RU-UO-Commands-06#entry-api-uo-dropdelay) · [English](EN-UO-Commands-05#entry-api-uo-dropdelay) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropdelay) · [Français](FR-UO-Commands-05#entry-api-uo-dropdelay) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropdelay) · [Español](ES-UO-Commands-05#entry-api-uo-dropdelay) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [日本語](JA-UO-Commands-06#entry-api-uo-dropdelay) · [한국어](KO-UO-Commands-05#entry-api-uo-dropdelay)

<a name="entry-api-uo-dropdelay-uodropdelay"></a>
## UO.DropDelay

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dropdelay-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

Lee o cambia el retraso de tiempo de ejecución GrabDelay utilizado por las transferencias de artículos.

<a name="entry-api-uo-dropdelay-parámetros"></a>
### Parámetros

- `value` — Retraso opcional en milisegundos; límites del puente a 50..10000.

<a name="entry-api-uo-dropdelay-valor-devuelto"></a>
### Valor devuelto

Sin argumento int con GrabDelay actual. El formulario de entrada devuelve null, aunque los metadatos de ambos formularios contienen object?.

<a name="entry-api-uo-dropdelay-comportamiento"></a>
### Comportamiento

- SetDropDelay y GetDropDelay utilizan Estado. GrabDelay. La configuración especifica el retraso de las transferencias por parte del cliente, en lugar de la confirmación de su finalización por parte del servidor.

<a name="entry-api-uo-dropdelay-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dropdelay-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropdelay-1-retraso-de-lectura-guión-directo"></a>
#### 1. Retraso de lectura: guión directo

**Parámetros y flujo de ejecución:**

- La lectura devuelve milisegundos.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="entry-api-uo-dropdelay-2-establecer-retraso-función-de-secuencia-de-comandos"></a>
#### 2. Establecer retraso: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La entrada establece 250 ms.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="entry-api-uo-dropdelay-3-borde-inferior---clase-de-script"></a>
#### 3. Borde inferior - Clase de script

**Parámetros y flujo de ejecución:**

- El cero se limita a 50 ms, después de lo cual se restaura a su valor anterior.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropdelay-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](ES-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](ES-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="entry-api-uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](ES-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](ES-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drophere"></a>

[Українська](UO-Commands-06#entry-api-uo-drophere) · [Русский](RU-UO-Commands-06#entry-api-uo-drophere) · [English](EN-UO-Commands-05#entry-api-uo-drophere) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drophere) · [Français](FR-UO-Commands-05#entry-api-uo-drophere) · [Italiano](IT-UO-Commands-05#entry-api-uo-drophere) · [Español](ES-UO-Commands-05#entry-api-uo-drophere) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drophere) · [日本語](JA-UO-Commands-06#entry-api-uo-drophere) · [한국어](KO-UO-Commands-05#entry-api-uo-drophere)

<a name="entry-api-uo-drophere-uodrophere"></a>
## UO.DropHere

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-drophere-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.DropHere(object? @object);
```

Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.

<a name="entry-api-uo-drophere-parámetros"></a>
### Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.

<a name="entry-api-uo-drophere-valor-devuelto"></a>
### Valor devuelto

int 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto no es serial ni la confirmación del servidor.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-drophere-comportamiento"></a>
### Comportamiento

- Se ha registrado un formulario con exactamente un argumento. Para parte de la pila, use Drop(item,count) o MoveItem.
- X/Y/Z se toman del personaje durante la llamada. No se requiere DragItem previo.

<a name="entry-api-uo-drophere-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-drophere-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="entry-api-uo-drophere-1-lanzar-un-elemento-conocido-guión-directo"></a>
#### 1. Lanzar un elemento conocido: guión directo

**Parámetros y flujo de ejecución:**

- object - serial, reemplazar con real.
- Toda la pila se transfiere al personaje.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="entry-api-uo-drophere-2-usar-nombre-guardado-función-de-secuencia-de-comandos"></a>
#### 2. Usar nombre guardado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El botín se especifica mediante AddObject.
- Exists verifica la disponibilidad en lugar del permiso del servidor para migrar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drophere-3-manejar-fallas-del-cliente-clase-de-secuencia-de-comandos"></a>
#### 3. Manejar fallas del cliente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ok — int 1/0.
- Para confirmar el resultado del servidor, verifique la posición y el contenedor del artículo por separado.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drophere-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ES-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dropitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dropitem) · [English](EN-UO-Commands-05#entry-api-uo-dropitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropitem) · [Français](FR-UO-Commands-05#entry-api-uo-dropitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropitem) · [Español](ES-UO-Commands-05#entry-api-uo-dropitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) · [日本語](JA-UO-Commands-06#entry-api-uo-dropitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dropitem)

<a name="entry-api-uo-dropitem-uodropitem"></a>
## UO.DropItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dropitem-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

Restablece un elemento previamente recogido exitosamente por Drag/DragItem en el mismo tiempo de ejecución.

<a name="entry-api-uo-dropitem-parámetros"></a>
### Parámetros

- `moveIntoID`: destino de serie, backpack o nombre del conjunto AddObject. El número 0 significa tierra. Utilice backpack en lugar de self: este argumento de bajo nivel resuelve self en el serial de un personaje.
- `x` — Para un contenedor, colóquelo dentro del chicle (-1/65535 automáticamente); para la tierra - mundo X.
- `y` — Para un contenedor, colóquelo dentro del chicle (-1/65535 automáticamente); para la tierra - mundo Y.
- `z` — Restablecer altura; en el contenedor normalmente 0, en el suelo el punto Z real.

<a name="entry-api-uo-dropitem-valor-devuelto"></a>
### Valor devuelto

int 1: se ha enviado el reinicio y el cursor está marcado como Caído; 0: no hubo DragItem exitoso, el cursor cambió/no es accesible o la asignación no es válida. ¿Metadatos object? la compatibilidad no cambia este resultado. No es una cantidad o serial.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-dropitem-comportamiento"></a>
### Comportamiento

- Los cuatro argumentos son necesarios. Esta opción no retoma el artículo; Drop y MoveItem realizan un traspaso completo a serial.
- Se comprueba que es el elemento memorizado por este tiempo de ejecución el que se encuentra retenido. Un artículo tomado por otra persona o tomado con la mano no debe caer accidentalmente.
- Después del envío, la memoria de captura se borra. La configuración GrabDelay agrega una pausa al flujo del script. Es posible que el servidor falle después del regreso.

<a name="entry-api-uo-dropitem-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dropitem-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropitem-1-espacio-automático-en-la-mochila---guión-directo"></a>
#### 1. Espacio automático en la mochila - guión directo

**Parámetros y flujo de ejecución:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La captura exitosa se verifica antes del lanzamiento.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-2-espacio-dentro-del-cofre---función-de-script"></a>
#### 2. Espacio dentro del cofre - función de script

**Parámetros y flujo de ejecución:**

- El cofre se especifica mediante AddObject. X=60/Y=70 - coordenadas en su gump.
- cantidad=10 se refiere a Drag, DropItem no tiene su propia cantidad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-3-colóquelo-en-el-suelo-debajo-del-personaje---clase-de-escenario"></a>
#### 3. Colóquelo en el suelo debajo del personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- MoveIntoID=0 selecciona claramente el terreno.
- X/Y/Z es el punto mundial, no las coordenadas del contenedor.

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropitem-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**Parámetros:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](ES-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dump"></a>

[Українська](UO-Commands-06#entry-api-uo-dump) · [Русский](RU-UO-Commands-06#entry-api-uo-dump) · [English](EN-UO-Commands-05#entry-api-uo-dump) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dump) · [Français](FR-UO-Commands-05#entry-api-uo-dump) · [Italiano](IT-UO-Commands-05#entry-api-uo-dump) · [Español](ES-UO-Commands-05#entry-api-uo-dump) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dump) · [日本語](JA-UO-Commands-06#entry-api-uo-dump) · [한국어](KO-UO-Commands-05#entry-api-uo-dump)

<a name="entry-api-uo-dump-uodump"></a>
## UO.Dump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dump-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.

<a name="entry-api-uo-dump-parámetros"></a>
### Parámetros

- `object` - Opcional serial/enlace. Sin argumento, se utiliza bridge.LastTarget.

<a name="entry-api-uo-dump-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-dump-comportamiento"></a>
### Comportamiento

- El mensaje contiene serial como 0xXXXXXXXX, nombre, graphic/type, hue y X/Y/Z. Los campos se leen del modelo local; un objeto faltante da un nombre vacío y campos nulos. El comando no solicita las propiedades más recientes del servidor.

<a name="entry-api-uo-dump-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="entry-api-uo-dump-1-instantánea-del-último-objetivo-guión-directo"></a>
#### 1. Instantánea del último objetivo: guión directo

**Parámetros y flujo de ejecución:**

- Un argumento faltante significa LastTarget.

```csharp
UO.Dump();
```

<a name="entry-api-uo-dump-2-autodisparo-función-de-guión"></a>
#### 2. Autodisparo: función de guión

**Parámetros y flujo de ejecución:**

- Todos los campos son específicos de tu propio personaje.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="entry-api-uo-dump-3-instantánea-del-objeto-inspeccionado-clase-de-secuencia-de-comandos"></a>
#### 3. Instantánea del objeto inspeccionado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La prueba Exists separa un modelo faltante de un objeto con cero campos.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="entry-api-uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Parámetros:** `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dye"></a>

[Українська](UO-Commands-06#entry-api-uo-dye) · [Русский](RU-UO-Commands-06#entry-api-uo-dye) · [English](EN-UO-Commands-05#entry-api-uo-dye) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dye) · [Français](FR-UO-Commands-05#entry-api-uo-dye) · [Italiano](IT-UO-Commands-05#entry-api-uo-dye) · [Español](ES-UO-Commands-05#entry-api-uo-dye) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dye) · [日本語](JA-UO-Commands-06#entry-api-uo-dye) · [한국어](KO-UO-Commands-06#entry-api-uo-dye)

<a name="entry-api-uo-dye-uodye"></a>
## UO.Dye

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-dye-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

Utiliza el elemento colorante transferido; el segundo argumento preestablece el objeto UO.Wait-target.

<a name="entry-api-uo-dye-parámetros"></a>
### Parámetros

- `dyeObject` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.
- `target` - Objeto opcional/serial siguiente objetivo. Sin el segundo argumento, no se fija un nuevo objetivo.

<a name="entry-api-uo-dye-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-dye-comportamiento"></a>
### Comportamiento

- La forma de dos argumentos primero llama a WaitTargetObject(objetivo), luego a UseObject(dyeObject). La forma de un argumento sólo utiliza el sujeto. Esto es enviar acciones; El color, el derecho de coloración y el total los determina el servidor.

<a name="entry-api-uo-dye-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-dye-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="entry-api-uo-dye-1-usar-artículo-de-tinte---guión-directo"></a>
#### 1. Usar artículo de tinte - Guión directo

**Parámetros y flujo de ejecución:**

- Una llamada de un argumento no especifica un objetivo.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-2-objetivo-seleccionado-de-color-función-de-secuencia-de-comandos"></a>
#### 2. Objetivo seleccionado de color: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Target se coloca antes de hacer doble clic en el tinte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-3-nombres-guardados---clase-de-script"></a>
#### 3. Nombres guardados - Clase de script

**Parámetros y flujo de ejecución:**

- El ejemplo utiliza los nombres previamente guardados tinte y tela.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dye-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**Parámetros:** `dyeObject` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ES-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="entry-api-uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**Parámetros:** `dyeObject` (Any), `target` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ES-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2id"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2id) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2id) · [English](EN-UO-Commands-05#entry-api-uo-euo2id) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2id) · [Français](FR-UO-Commands-06#entry-api-uo-euo2id) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2id) · [Español](ES-UO-Commands-05#entry-api-uo-euo2id) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2id) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2id) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2id)

<a name="entry-api-uo-euo2id-uoeuo2id"></a>
## UO.EUO2ID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-euo2id-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.EUO2ID(object? euo);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="entry-api-uo-euo2id-parámetros"></a>
### Parámetros

- `euo` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="entry-api-uo-euo2id-valor-devuelto"></a>
### Valor devuelto

int: el valor numérico de 32-bit resultante; Esta no es una cadena hexadecimal.

<a name="entry-api-uo-euo2id-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="entry-api-uo-euo2id-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-euo2id-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2id-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2id-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2id-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2id-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**Parámetros:** `euo` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2inj"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2inj) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2inj) · [English](EN-UO-Commands-05#entry-api-uo-euo2inj) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2inj) · [Français](FR-UO-Commands-06#entry-api-uo-euo2inj) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2inj) · [Español](ES-UO-Commands-05#entry-api-uo-euo2inj) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2inj) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2inj) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2inj)

<a name="entry-api-uo-euo2inj-uoeuo2inj"></a>
## UO.EUO2Inj

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-euo2inj-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.EUO2Inj(object? easyValue);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="entry-api-uo-euo2inj-parámetros"></a>
### Parámetros

- `easyValue` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="entry-api-uo-euo2inj-valor-devuelto"></a>
### Valor devuelto

string es la cadena hexadecimal de la inyección del serial resultante.

<a name="entry-api-uo-euo2inj-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="entry-api-uo-euo2inj-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-euo2inj-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="entry-api-uo-euo2inj-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2inj-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2inj-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2inj-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**Parámetros:** `easyValue` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](ES-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-euo2type-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.EUO2Type(object? euo);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="entry-api-uo-euo2type-parámetros"></a>
### Parámetros

- `euo` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="entry-api-uo-euo2type-valor-devuelto"></a>
### Valor devuelto

int: el valor numérico de 32-bit resultante; Esta no es una cadena hexadecimal.

<a name="entry-api-uo-euo2type-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="entry-api-uo-euo2type-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-euo2type-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Parámetros:** `euo` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-easyobject-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Almacena el nombre del objeto sin una consulta de destino interactiva.

<a name="entry-api-uo-easyobject-parámetros"></a>
### Parámetros

- `name`: el nombre de la entrada de objetos en tiempo de ejecución, que se resuelve en string.
- `object` - Opcional serial/enlace. Sin él, se conserva GetLastObject.

<a name="entry-api-uo-easyobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-easyobject-comportamiento"></a>
### Comportamiento

- State.Objects.Set reemplaza la entrada del nombre. La forma de un argumento utiliza el último objeto utilizado en lugar de LastTarget. Esta rama no comprueba por separado la presencia de un objeto en el mundo.

<a name="entry-api-uo-easyobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-easyobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1-guardar-el-último-objeto---script-directo"></a>
#### 1. Guardar el último objeto - script directo

**Parámetros y flujo de ejecución:**

- El nombre se le da al LastObject actual.

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2-sálvate-a-ti-mismo---función-de-script"></a>
#### 2. Sálvate a ti mismo - función de script

**Parámetros y flujo de ejecución:**

- El formulario de dos argumentos guarda el serial pasado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3-eliminar-entrada-temporal-clase-de-secuencia-de-comandos"></a>
#### 3. Eliminar entrada temporal: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Forget elimina solo la asociación de nombre guardada.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Parámetros:** `name` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ES-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ES-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Parámetros:** `name` (Any), `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ES-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ES-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


