# Comandos UO 15

<a name="entry-api-uo-getworlditems"></a>

[Українська](UO-Commands-18#entry-api-uo-getworlditems) · [Русский](RU-UO-Commands-18#entry-api-uo-getworlditems) · [English](EN-UO-Commands-14#entry-api-uo-getworlditems) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworlditems) · [Français](FR-UO-Commands-15#entry-api-uo-getworlditems) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworlditems) · [Español](ES-UO-Commands-15#entry-api-uo-getworlditems) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworlditems) · [日本語](JA-UO-Commands-16#entry-api-uo-getworlditems) · [한국어](KO-UO-Commands-15#entry-api-uo-getworlditems)

<a name="entry-api-uo-getworlditems-uogetworlditems"></a>
## UO.GetWorldItems

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getworlditems-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? @type);
dynamic UO.GetWorldItems(object? @type, object? color);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest, object? maxZ);
```

Devuelve una matriz ID de elementos del mundo o el contenedor seleccionado.

<a name="entry-api-uo-getworlditems-parámetros"></a>
### Parámetros

- `type` - Primer argumento de la forma filtrada: graphic/type, -1 o 0xFFFF - cualquiera. Esto no es serial. Sin todos los argumentos, se utiliza un formulario separado sin filtrado.
- `color` - Tono; predeterminado - 1, cualquier color. 0xFFFF también acepta cualquier hue.
- `distance` — Radio en celdas a lo largo de X/Y. Valor negativo o ausencia de uso FindDistance; 0 significa la misma celda. Para un contenedor, se verifica la distancia al contenedor, no su X/Y interno.
- `container`: predeterminado a tierra. ground, numérico 0/1 y sus cuerdas están rectificadas. backpack, my y numérico -1 son el contenido directo de la mochila. Serie/cadena hexadecimal/alias del contenedor: su contenido directo; self selecciona elementos cuyo padre es un carácter. Un nombre desconocido y una mochila perdida dan un conjunto vacío, no un terreno.
- `nearest` — Predeterminado false. true ordena por distancia y luego por número serial. Para un contenedor, la distancia para todos los resultados es la misma.
- `maxZ` — Diferencia de altura permitida con respecto a self. Valor negativo o ausencia de uso FindVertical; 0 requiere la misma altura. En un contenedor, se toma la altura del propio contenedor.

<a name="entry-api-uo-getworlditems-valor-devuelto"></a>
### Valor devuelto

Matriz<int> - serial/ID elementos, no type, coordenadas o Cantidad. Una matriz vacía sin coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin Ignore/range/height; GetWorldItems(type,...) usa los filtros enumerados y Ignore. NPC/jugadores no están incluidos de ninguna forma.

<a name="entry-api-uo-getworlditems-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- La foto FindItem/FindCount/GetFoundItems no cambia. El equipo no abre el contenedor ni revisa las bolsas cerradas.
- Para desactivar las restricciones, -1 no es suficiente: esta es la selección de la configuración actual, no el radio infinito. Especifique la distancia no negativa deseada/maxZ o utilice el formulario sin argumentos para todos los elementos terrestres cargados.

<a name="entry-api-uo-getworlditems-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getworlditems-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworlditems-1-cuente-todos-los-elementos-terrestres-cargados-guión-directo"></a>
#### 1. Cuente todos los elementos terrestres cargados: guión directo

**Parámetros y flujo de ejecución:**

- Sin parámetros: formulario especial sin filtros.
- El resultado no significa todos los elementos del mapa o del servidor. Ignore no se aplica aquí.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworlditems-2-encuentre-la-pila-más-cercana-del-tipo-y-color-deseado-función-de-script"></a>
#### 2. Encuentre la pila más cercana del tipo y color deseado: función de script

**Parámetros y flujo de ejecución:**

- type=0x0EED — dorado, color=-1 — cualquiera; distancia=5, contenedor=ground, más cercano=true, maxZ=3.
- La primera entrada es el elemento no ignorable que más se acerca; la distancia no controla las paredes ni conlleva accesibilidad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworlditems-3-contar-el-contenido-directo-de-la-mochila---clase-de-guión"></a>
#### 3. Contar el contenido directo de la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Cualquier type/color; my selecciona una mochila. La distancia 20 y la diferencia Z 255 se refieren al contenedor. false conserva el orden original.
- Se cuentan los artículos directos, no las unidades apiladas ni el contenido de las bolsas encajadas. Sin mochila, se devuelve un Array vacío.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<a name="entry-api-uo-getworlditems-uo-getworlditems-execution"></a>
<a name="entry-api-uo-getworlditems-ejecución-en-el-motor"></a>
### Ejecución en el motor

- [`CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342). Recopila los ID de los objetos cargados y aplica filtros y exclusiones. Lee una sola vez la distancia de cada objeto en el suelo. Comprueba la distancia y altura del contenedor una vez para todo su contenido.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworlditems-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getworlditems-uogetworlditems--uogetworlditems"></a>
#### `UO.GetWorldItems()` — `UO.GetWorldItems()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-3ee46aa96884a1b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ES-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype--uogetworlditemsany"></a>
#### `UO.GetWorldItems(type)` — `UO.GetWorldItems(Any)`

**Parámetros:** `type` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color--uogetworlditemsanyany"></a>
#### `UO.GetWorldItems(type, color)` — `UO.GetWorldItems(Any,Any)`

**Parámetros:** `type` (Any), `color` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance--uogetworlditemsanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance)` — `UO.GetWorldItems(Any,Any,Any)`

**Parámetros:** `type` (Any), `color` (Any), `distance` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container--uogetworlditemsanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container)` — `UO.GetWorldItems(Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest--uogetworlditemsanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest)` — `UO.GetWorldItems(Any,Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest-maxz--uogetworlditemsanyanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest, maxZ)` — `UO.GetWorldItems(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any), `maxZ` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](ES-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](ES-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldnum"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldnum) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldnum) · [English](EN-UO-Commands-14#entry-api-uo-getworldnum) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldnum) · [Français](FR-UO-Commands-15#entry-api-uo-getworldnum) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworldnum) · [Español](ES-UO-Commands-15#entry-api-uo-getworldnum) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldnum) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldnum) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldnum)

<a name="entry-api-uo-getworldnum-uogetworldnum"></a>
## UO.GetWorldNum

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getworldnum-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetWorldNum();
```

Lee el número de tarjeta actual del modelo del cliente.

<a name="entry-api-uo-getworldnum-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getworldnum-valor-devuelto"></a>
### Valor devuelto

int — índice de la tarjeta actual del cliente, normalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0 es un mapa completo, no una señal de error.

<a name="entry-api-uo-getworldnum-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getworldnum-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getworldnum-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="entry-api-uo-getworldnum-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. El número de tarjeta actual se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="entry-api-uo-getworldnum-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. El número de tarjeta actual se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworldnum-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- El cambio comparado es el número de la tarjeta actual. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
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
<a name="entry-api-uo-getworldnum-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getworldnum-uogetworldnum--uogetworldnum"></a>
#### `UO.GetWorldNum()` — `UO.GetWorldNum()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`](ES-Runtime-Helpers-3#helper-3e83ff8d4824923d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldtilesarray"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldtilesarray) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldtilesarray) · [English](EN-UO-Commands-14#entry-api-uo-getworldtilesarray) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Français](FR-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Italiano](IT-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Español](ES-UO-Commands-15#entry-api-uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldtilesarray) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldtilesarray) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldtilesarray)

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarray"></a>
## UO.GetWorldTilesArray

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getworldtilesarray-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWorldTilesArray(object? minX, object? minY, object? maxX, object? maxY, object? map);
```

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

<a name="entry-api-uo-getworldtilesarray-parámetros"></a>
### Parámetros

- `minX` — El primer borde X del rectángulo, incluido; 0…65535.
- `minY` — El primer borde Y del rectángulo, incluido; 0…65535.
- `maxX` — Segundo límite incluido X; la menor/mayor de las dos X se selecciona automáticamente.
- `maxY` — Segundo límite incluido Y; la menor/mayor de las dos Y se selecciona automáticamente.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="entry-api-uo-getworldtilesarray-valor-devuelto"></a>
### Valor devuelto

Conjunto de registros. Cada elemento result[i] tiene el siguiente formato:

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

ArrayLength(resultado): la cantidad de registros, no la cantidad de celdas ni la cantidad de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferente Z. La entrada "object" tiene serial; la entrada "estática" no tiene un serial utilizable.

<a name="entry-api-uo-getworldtilesarray-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- La parte estática usa GetStaticTiles: su selección actual también incluye Multi/Item. Un elemento mundial también puede aparecer como "object" con serial; No trate cada entrada como un elemento único.
- GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder las coordenadas fuera de 0…65535/mapa fuera de 0…255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

<a name="entry-api-uo-getworldtilesarray-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getworldtilesarray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworldtilesarray-1-contar-y-enumerar-registros-guión-directo"></a>
#### 1. Contar y enumerar registros: guión directo

**Parámetros y flujo de ejecución:**

- GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con los bordes habilitados.
- celdas [i] es una matriz anidada. mosaico[0] - categoría, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-2-mostrar-solo-entradas-con-el-elemento-serial---función-de-script"></a>
#### 2. Mostrar solo entradas con el elemento serial - función de script

**Parámetros y flujo de ejecución:**

- El área se selecciona por coordenadas, no por contenedor.
- La verificación kind="object" separa los artículos en serie de tierra/estático; [1] contiene serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-3-seleccionar-registros-a-la-altura-de-los-caracteres-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccionar registros a la altura de los caracteres: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
- Igualdad Z filtra la base, pero no significa transitabilidad ni coincidencia de todo el suelo.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldtilesarray-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarrayminx-miny-maxx-maxy-map--uogetworldtilesarrayanyanyanyanyany"></a>
#### `UO.GetWorldTilesArray(minX, minY, maxX, maxY, map)` — `UO.GetWorldTilesArray(Any,Any,Any,Any,Any)`

**Parámetros:** `minX` (Any), `minY` (Any), `maxX` (Any), `maxY` (Any), `map` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`](ES-Runtime-Helpers-5#helper-57e10f21715db6b6).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](ES-Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ES-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](ES-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)

        {

            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int world = NumberConversions.ToInt(map);

            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue)

                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");

            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)

                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");

            // Live world items have no per-result map field. Never combine the

            // current world's items with a request for a different map, or scan

            // every cell only to report the same unloaded-map failure repeatedly.

            if (world != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());



            var result = new List<InjectionValue>();

            for (int cellX = firstX; cellX <= lastX; cellX++)

            for (int cellY = firstY; cellY <= lastY; cellY++)

            {

                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);

                if (cell.Kind == InjectionValueKind.Array)

                    result.AddRange(cell.Array);

            }



            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

            {

                int objectX = bridge.GetX(serial);

                int objectY = bridge.GetY(serial);

                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)

                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,

                        bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getx"></a>

[Українська](UO-Commands-18#entry-api-uo-getx) · [Русский](RU-UO-Commands-18#entry-api-uo-getx) · [English](EN-UO-Commands-14#entry-api-uo-getx) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getx) · [Français](FR-UO-Commands-15#entry-api-uo-getx) · [Italiano](IT-UO-Commands-15#entry-api-uo-getx) · [Español](ES-UO-Commands-15#entry-api-uo-getx) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getx) · [日本語](JA-UO-Commands-16#entry-api-uo-getx) · [한국어](KO-UO-Commands-15#entry-api-uo-getx)

<a name="entry-api-uo-getx-uogetx"></a>
## UO.GetX

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getx-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetX();
int UO.GetX(object? id);
```

Lee el campo X del objeto cargado o carácter actual.

<a name="entry-api-uo-getx-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="entry-api-uo-getx-valor-devuelto"></a>
### Valor devuelto

int es la coordenada X. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

<a name="entry-api-uo-getx-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="entry-api-uo-getx-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="entry-api-uo-getx-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-getx-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la coordenada X, no serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="entry-api-uo-getx-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getx-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje X. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getx-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getx-uogetx--uogetx"></a>
#### `UO.GetX()` — `UO.GetX()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-2#helper-27cc446e7a443f4f): `GetX("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```

<a name="entry-api-uo-getx-uogetxid--uogetxany"></a>
#### `UO.GetX(id)` — `UO.GetX(Any)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a1c6fff6233af7f7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getx-uogetxid--uogetxinteger"></a>
#### `UO.GetX(id)` — `UO.GetX(Integer)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-D#helper-d2824ca78fc824ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a name="entry-api-uo-getx-uogetxid--uogetxstring"></a>
#### `UO.GetX(id)` — `UO.GetX(String)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-2#helper-27cc446e7a443f4f).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gety"></a>

[Українська](UO-Commands-18#entry-api-uo-gety) · [Русский](RU-UO-Commands-18#entry-api-uo-gety) · [English](EN-UO-Commands-14#entry-api-uo-gety) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gety) · [Français](FR-UO-Commands-15#entry-api-uo-gety) · [Italiano](IT-UO-Commands-15#entry-api-uo-gety) · [Español](ES-UO-Commands-15#entry-api-uo-gety) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gety) · [日本語](JA-UO-Commands-16#entry-api-uo-gety) · [한국어](KO-UO-Commands-15#entry-api-uo-gety)

<a name="entry-api-uo-gety-uogety"></a>
## UO.GetY

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gety-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetY();
int UO.GetY(object? id);
```

Lee el campo Y del objeto cargado o carácter actual.

<a name="entry-api-uo-gety-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="entry-api-uo-gety-valor-devuelto"></a>
### Valor devuelto

int es la coordenada Y. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

<a name="entry-api-uo-gety-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="entry-api-uo-gety-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="entry-api-uo-gety-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-gety-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la coordenada Y, no serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="entry-api-uo-gety-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gety-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Y. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gety-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gety-uogety--uogety"></a>
#### `UO.GetY()` — `UO.GetY()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a name="entry-api-uo-gety-uogetyid--uogetyany"></a>
#### `UO.GetY(id)` — `UO.GetY(Any)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b926ee20c50367db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gety-uogetyid--uogetyinteger"></a>
#### `UO.GetY(id)` — `UO.GetY(Integer)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-E#helper-ec5432aa9ed31e8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a name="entry-api-uo-gety-uogetyid--uogetystring"></a>
#### `UO.GetY(id)` — `UO.GetY(String)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-6#helper-69f7ecfa59f9715b).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-E#helper-ec5432aa9ed31e8a): `GetY(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getyellowbar"></a>

[Українська](UO-Commands-18#entry-api-uo-getyellowbar) · [Русский](RU-UO-Commands-18#entry-api-uo-getyellowbar) · [English](EN-UO-Commands-14#entry-api-uo-getyellowbar) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getyellowbar) · [Français](FR-UO-Commands-15#entry-api-uo-getyellowbar) · [Italiano](IT-UO-Commands-15#entry-api-uo-getyellowbar) · [Español](ES-UO-Commands-15#entry-api-uo-getyellowbar) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getyellowbar) · [日本語](JA-UO-Commands-16#entry-api-uo-getyellowbar) · [한국어](KO-UO-Commands-15#entry-api-uo-getyellowbar)

<a name="entry-api-uo-getyellowbar-uogetyellowbar"></a>
## UO.GetYellowBar

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getyellowbar-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetYellowBar(object? id);
```

Comprueba la bandera amarilla de la barra de salud mobile.

<a name="entry-api-uo-getyellowbar-parámetros"></a>
### Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="entry-api-uo-getyellowbar-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo IsYellowHits. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. Esta es una bandera compatible/servidor, no un color de tema IDE o una cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="entry-api-uo-getyellowbar-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Esta es una bandera compatible/servidor, no el color del tema IDE o la cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

<a name="entry-api-uo-getyellowbar-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getyellowbar-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetYellowBar("self");
UO.Print("GetYellowBar: " + Convert.ToString(result));
```

<a name="entry-api-uo-getyellowbar-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- Esta es una bandera compatible/servidor, no el color del tema IDE o la cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

```csharp
var state = UO.GetYellowBar("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-getyellowbar-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo IsYellowHits. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetYellowBar(target);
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

<a name="entry-api-uo-getyellowbar-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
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
            var before = UO.GetYellowBar(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetYellowBar(target);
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
<a name="entry-api-uo-getyellowbar-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getyellowbar-uogetyellowbarid--uogetyellowbarany"></a>
#### `UO.GetYellowBar(id)` — `UO.GetYellowBar(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetYellowBar`](ES-Runtime-Helpers-A#helper-a959b48bda6cece1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](ES-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getz"></a>

[Українська](UO-Commands-18#entry-api-uo-getz) · [Русский](RU-UO-Commands-18#entry-api-uo-getz) · [English](EN-UO-Commands-14#entry-api-uo-getz) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getz) · [Français](FR-UO-Commands-15#entry-api-uo-getz) · [Italiano](IT-UO-Commands-15#entry-api-uo-getz) · [Español](ES-UO-Commands-15#entry-api-uo-getz) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getz) · [日本語](JA-UO-Commands-16#entry-api-uo-getz) · [한국어](KO-UO-Commands-15#entry-api-uo-getz)

<a name="entry-api-uo-getz-uogetz"></a>
## UO.GetZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getz-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

Lee el campo Z del objeto cargado o carácter actual.

<a name="entry-api-uo-getz-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="entry-api-uo-getz-valor-devuelto"></a>
### Valor devuelto

int es la altura de Z. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Height can be negative; Esta no es una capa de equipo ni un índice estático.

<a name="entry-api-uo-getz-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="entry-api-uo-getz-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="entry-api-uo-getz-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-getz-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la altura de Z, no serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="entry-api-uo-getz-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getz-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Z. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-7#helper-7c2c437d03dd3523).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="entry-api-uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-7d4fbd6a2829aca8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-7#helper-752272810a7d883a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="entry-api-uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-F#helper-fec2024fe8a09d3d).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-7#helper-752272810a7d883a): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatactivechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatactivechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatactivechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatactivechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatactivechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatactivechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatactivechannel)

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-globalchatactivechannel-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Lee ChatManager.CurrentChannelName.

<a name="entry-api-uo-globalchatactivechannel-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-globalchatactivechannel-valor-devuelto"></a>
### Valor devuelto

string - CurrentChannelName o una línea vacía si el canal no está seleccionado.

<a name="entry-api-uo-globalchatactivechannel-comportamiento"></a>
### Comportamiento

- Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="entry-api-uo-globalchatactivechannel-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-globalchatactivechannel-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatactivechannel-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="entry-api-uo-globalchatactivechannel-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatactivechannel-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatactivechannel-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](ES-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatchannelslist"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatchannelslist) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatchannelslist) · [English](EN-UO-Commands-14#entry-api-uo-globalchatchannelslist) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatchannelslist) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatchannelslist) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatchannelslist)

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-globalchatchannelslist-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge devuelve ChatManager.Channels.Keys.OrderBy(nombre => nombre).

<a name="entry-api-uo-globalchatchannelslist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-globalchatchannelslist-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas de nombres de canales, ordenadas por nombre. Una tabla local vacía produce una matriz vacía.

<a name="entry-api-uo-globalchatchannelslist-comportamiento"></a>
### Comportamiento

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(nombre => nombre). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="entry-api-uo-globalchatchannelslist-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-globalchatchannelslist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatchannelslist-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(nombre => nombre).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="entry-api-uo-globalchatchannelslist-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(nombre => nombre). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatchannelslist-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatchannelslist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](ES-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatjoinchannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatjoinchannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatjoinchannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatjoinchannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatjoinchannel)

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-globalchatjoinchannel-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

Solicita la entrada al canal de chat global.

<a name="entry-api-uo-globalchatjoinchannel-parámetros"></a>
### Parámetros

- `chName` — Texto a través de ToString; guardado como transmitido.

<a name="entry-api-uo-globalchatjoinchannel-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-globalchatjoinchannel-comportamiento"></a>
### Comportamiento

- Envía un Send_ChatJoinCommand con el nombre del canal proporcionado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="entry-api-uo-globalchatjoinchannel-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-globalchatjoinchannel-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la entrada al canal de chat global.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Envía un Send_ChatJoinCommand con el nombre del canal proporcionado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatjoinchannel-3-función-auxiliar-completa-clase-de-script"></a>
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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatjoinchannel-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**Parámetros:** `chName` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](ES-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatleavechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatleavechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatleavechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatleavechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatleavechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatleavechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatleavechannel)

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-globalchatleavechannel-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GlobalChatLeaveChannel();
```

Solicitudes para abandonar el canal de chat global.

<a name="entry-api-uo-globalchatleavechannel-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-globalchatleavechannel-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-globalchatleavechannel-comportamiento"></a>
### Comportamiento

- GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="entry-api-uo-globalchatleavechannel-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-globalchatleavechannel-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicitudes para abandonar el canal de chat global.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="entry-api-uo-globalchatleavechannel-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatleavechannel-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](ES-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatsendmsg"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatsendmsg) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatsendmsg) · [English](EN-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatsendmsg) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatsendmsg)

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-globalchatsendmsg-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

Envía un mensaje al chat global.

<a name="entry-api-uo-globalchatsendmsg-parámetros"></a>
### Parámetros

- `msgText` — Texto a través de ToString; guardado como transmitido.

<a name="entry-api-uo-globalchatsendmsg-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-globalchatsendmsg-comportamiento"></a>
### Comportamiento

- Envía un Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

<a name="entry-api-uo-globalchatsendmsg-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-globalchatsendmsg-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Envía un mensaje al chat global.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Envía un Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatsendmsg-3-función-auxiliar-completa-clase-de-script"></a>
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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatsendmsg-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**Parámetros:** `msgText` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](ES-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gold"></a>

[Українська](UO-Commands-18#entry-api-uo-gold) · [Русский](RU-UO-Commands-18#entry-api-uo-gold) · [English](EN-UO-Commands-14#entry-api-uo-gold) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gold) · [Français](FR-UO-Commands-15#entry-api-uo-gold) · [Italiano](IT-UO-Commands-15#entry-api-uo-gold) · [Español](ES-UO-Commands-15#entry-api-uo-gold) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gold) · [日本語](JA-UO-Commands-16#entry-api-uo-gold) · [한국어](KO-UO-Commands-15#entry-api-uo-gold)

<a name="entry-api-uo-gold-uogold"></a>
## UO.Gold

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gold-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.Gold();
```

Lee la cantidad de oro del estado actual del personaje.

<a name="entry-api-uo-gold-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-gold-valor-devuelto"></a>
### Valor devuelto

int/double es la suma no negativa 0...4294967295. Hasta 2147483647 inclusive se devuelve int, arriba de double (Double), lo que representa exactamente cualquier entero sin signo de 32. 0 también significa que no hay ningún jugador recuperado actualmente ni ninguna cantidad recibida. No es bool, ID, número de pilas o bypass de mochila/banco.

<a name="entry-api-uo-gold-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee el caché de Player.Gold desde CharacterStatus (0x11). El servidor determina qué oro se incluye en su contador; el equipo no revisa las bolsas ni pide saldos bancarios. Jugador nulo/destruido - 0; un fantasma presente puede mantener una cantidad de estado.
- ReadGoldValue lee el puente una vez.Gold. El antiguo puente C# conserva la firma Int32 y transmite bits UInt32. la conversión no comprobada restaura la suma sin firmar; una pequeña cantidad se convierte en int, una gran cantidad en double. El bit más significativo ya no hace que el saldo sea negativo. La conversión es local, no hay paquetes.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="entry-api-uo-gold-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gold-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.Gold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gold-1-retirar-el-importe-recibido---guión-directo"></a>
#### 1. Retirar el importe recibido - guión directo

**Parámetros y flujo de ejecución:**

- la cantidad almacena un resultado; Convertir.ToString lo formatea para revista. El oro no se busca, ni se lleva ni se gasta.

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-gold-2-función-completa-canafford-a-un-precio-elevado-función-de-script"></a>
#### 2. Función completa CanAfford a un precio elevado: función de script

**Parámetros y flujo de ejecución:**

- price=3000000000.0 es un ejemplo de precio, no del límite. CanAfford(precio) rechaza un precio negativo o ningún jugador, lee el monto una vez y devuelve bool: true o false si monto >= precio. La cantidad en sí no es bool. La función está completamente definida a continuación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gold-3-observar-el-cambio-de-saldo-clase-de-script"></a>
#### 3. Observar el cambio de saldo: clase de script

**Parámetros y flujo de ejecución:**

- antes/después separa UO.Wait(500) milisegundos. diferencia = después-antes puede ser negativo cuando el saldo disminuye; Este no es un desbordamiento de contador fijo y sin firmar. Es posible que se pierdan actualizaciones provisionales y cambios de personajes.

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gold-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gold-uogold--uogold"></a>
#### `UO.Gold()` — `UO.Gold()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-054b00a5265161b6).
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](ES-Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-grab"></a>

[Українська](UO-Commands-18#entry-api-uo-grab) · [Русский](RU-UO-Commands-18#entry-api-uo-grab) · [English](EN-UO-Commands-14#entry-api-uo-grab) · [Deutsch](DE-UO-Commands-15#entry-api-uo-grab) · [Français](FR-UO-Commands-16#entry-api-uo-grab) · [Italiano](IT-UO-Commands-15#entry-api-uo-grab) · [Español](ES-UO-Commands-15#entry-api-uo-grab) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-grab) · [日本語](JA-UO-Commands-16#entry-api-uo-grab) · [한국어](KO-UO-Commands-16#entry-api-uo-grab)

<a name="entry-api-uo-grab-uograb"></a>
## UO.Grab

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-grab-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

<a name="entry-api-uo-grab-parámetros"></a>
### Parámetros

- `id` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `item` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `id / item` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `amount` - En las formas 2..4 - cantidad como primer argumento, luego artículo. 0 significa toda la pila según las reglas MoveItem; no cambie el pedido con el formulario Grab(item).
- `container` - Formularios 3/4 únicamente: asignación explícita. Sin él, indique .ReceivingContainer, si >0, en caso contrario backpack. Las líneas self/my/backpack en el destino significan mochila; ground - tierra.
- `timeout` - 4 solo forma, milisegundos. Enviado a CompactMoveItem en espera de confirmación; las coordenadas ground se toman de self, contenedor - 0xFFFF/0xFFFF/0.

<a name="entry-api-uo-grab-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 — selección interactiva aceptada o transferencia aceptada/confirmada según el formulario seleccionado; 0 - falla/artículo no adecuado. Un resultado sin argumentos no significa que el artículo ya haya sido transferido.

<a name="entry-api-uo-grab-comportamiento"></a>
### Comportamiento

- CompactGrab conserva la forma histórica Grab(elemento)=1 unidad. Los formularios sin tiempo de espera usan CompactMoveItem sin forzar una espera de confirmación; el formulario con tiempo de espera especifica UO.Wait=true.
- La serie 0 da inmediatamente 0. Los objetos no resueltos/inapropiados se revisan más a fondo mediante MoveItem. Las reglas del servidor, la cantidad de pila y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas de colocación.
- cantidad<=0 solicita toda la pila. En un formulario con tiempo de espera, una pausa negativa se convierte en 0, pero se realiza al menos una verificación local; entre controles UO.Wait(10). La transferencia parcial se confirma mediante una disminución de la cantidad inicial, la transferencia completa se confirma mediante la asignación y para ground X/Y/Z. Esta es una observación del estado del mundo, no una nueva respuesta protocolaria de la solicitud ID; un estado ya adecuado puede dar 1 inmediatamente. El tiempo de espera indica 0 aunque es posible que la solicitud ya se haya enviado.

<a name="entry-api-uo-grab-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-grab-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="entry-api-uo-grab-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="entry-api-uo-grab-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- CompactGrab conserva la forma histórica Grab(elemento)=1 unidad. Los formularios sin tiempo de espera usan CompactMoveItem sin forzar una espera de confirmación; el formulario con tiempo de espera especifica UO.Wait=true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-grab-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La serie 0 da inmediatamente 0. Los objetos no resueltos/inapropiados se revisan más a fondo mediante MoveItem. Las reglas del servidor, la cantidad de pila y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas de colocación.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-grab-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](ES-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="entry-api-uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**Parámetros:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**Parámetros:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**Parámetros:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**Parámetros:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**Parámetros:** `amount` (Any), `item` (Any), `container` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](ES-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="entry-api-uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**Parámetros:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](ES-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ground"></a>

[Українська](UO-Commands-18#entry-api-uo-ground) · [Русский](RU-UO-Commands-18#entry-api-uo-ground) · [English](EN-UO-Commands-14#entry-api-uo-ground) · [Deutsch](DE-UO-Commands-15#entry-api-uo-ground) · [Français](FR-UO-Commands-16#entry-api-uo-ground) · [Italiano](IT-UO-Commands-15#entry-api-uo-ground) · [Español](ES-UO-Commands-15#entry-api-uo-ground) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ground) · [日本語](JA-UO-Commands-16#entry-api-uo-ground) · [한국어](KO-UO-Commands-16#entry-api-uo-ground)

<a name="entry-api-uo-ground-uoground"></a>
## UO.Ground

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-ground-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Ground();
```

Devuelve un designador de terreno especial para el parámetro de búsqueda del contenedor o el destino de transferencia.

<a name="entry-api-uo-ground-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-ground-valor-devuelto"></a>
### Valor devuelto

int, siempre 0. Este cero es un designador de terreno válido, no false, ni un error de búsqueda, ni un elemento ID, graphic, un número de mapa o una coordenada. No marque Ground() como señal de éxito; verifique el resultado de búsqueda o transferencia al que se le pasó este valor.

<a name="entry-api-uo-ground-comportamiento"></a>
### Comportamiento

- No hay parámetros. La llamada Ground() en sí no busca nada, no mueve nada, no abre el objetivo, no envía paquetes y no cambia los resultados de la búsqueda anterior. Antes de entrar al juego, también devuelve 0.
- Envíe los comandos FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx o MoveItem a la posición del contenedor/destino. La búsqueda ve objetos del mundo cargados, pero no carga celdas distantes. Para la transferencia al suelo, X/Y/Z son las coordenadas mundiales, no los píxeles de la ventana del contenedor.
- FindType(type, color) todavía aparece en el inventario: el segundo parámetro es el color. Para tierra, escriba FindType(type, color, UO.Ground()). En el antiguo compacto FindType/MoveItem el número -1 indica inventario; en compatible FindTypeEx/FindTypesArrayEx/CountEx - 1 también se permite como tierra. Utilice UO.Ground() o el nombre explícito ground, no transfiera designaciones numéricas entre diferentes comandos sin verificar.
- Las diferencias de notación entre los comandos y los ejemplos anteriores describen este cliente.

<a name="entry-api-uo-ground-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-ground-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="entry-api-uo-ground-1-leer-símbolo-de-tierra---guión-directo"></a>
#### 1. Leer símbolo de tierra - guión directo

**Parámetros y flujo de ejecución:**

- el destino recibe int 0, Print genera este número. La llamada en sí no descarta nada.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="entry-api-uo-ground-2-encuentra-una-pila-de-oro-en-el-suelo---función-de-script"></a>
#### 2. Encuentra una pila de oro en el suelo - función de script

**Parámetros y flujo de ejecución:**

- 0x0EED - gráficos dorados; el segundo -1 significa cualquier hue. Ground() establece una búsqueda en el mundo, false desactiva la recursividad del contenedor. FindTypeEx devuelve uno serial o 0 si no hay resultado. != 0 comprueba esto serial. Se utilizan el FindDistance/FindVertical actual y la lista Ignore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ground-3-función-completa-para-encontrar-dos-gráficos-en-la-tierra---clase-de-script"></a>
#### 3. Función completa para encontrar dos gráficos en la Tierra - clase de script

**Parámetros y flujo de ejecución:**

- FindGroundTypes(firstType, secondType, radio, altura) busca oro 0x0EED y perla negra 0x0F7A con radio=5 y altura=10. declarar los tipos de variables [1] crea dos celdas; colores[0] y contenedores[0] - uno cada uno. Toda la pila cuenta como un resultado; los tipos/colores son alternativos, los contenedores que se cruzan no se duplican ID. La función devuelve la matriz guardada serial; Finalmente restablece ambos límites. Salidas principales cada ID. El código de función se proporciona completo.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="entry-api-uo-ground-4-mover-un-elemento-conocido-a-la-celda-de-un-personaje-guión-directo"></a>
#### 4. Mover un elemento conocido a la celda de un personaje: guión directo

**Parámetros y flujo de ejecución:**

- Reemplace 0x40001001 con serial de un artículo disponible. IsObjectExists primero verifica el objeto cargado. MoveItem(artículo, cantidad, destino, X, Y, Z): cantidad=0 - toda la pila, Ground() - tierra, GetX/GetY/GetZ - la celda mundial del personaje. El resultado es 1 si el cliente aceptó la solicitud de transferencia, en caso contrario 0. Este es el resultado de MoveItem, no de Ground(), y no de una confirmación de entrega del servidor.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ground-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1da3669ea6f4da62).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautocheckbox"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautocheckbox) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) · [English](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [日本語](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox)

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gumpautocheckbox-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="entry-api-uo-gumpautocheckbox-parámetros"></a>
### Parámetros

- `checkBoxID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `value` - int - 1 habilitar, 0 deshabilitar. Los valores numéricos distintos de cero también incluyen; Se recomiendan 0/1. Al seleccionar un botón de opción se anula la selección de los botones de opción vecinos de su grupo.

<a name="entry-api-uo-gumpautocheckbox-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="entry-api-uo-gumpautocheckbox-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

<a name="entry-api-uo-gumpautocheckbox-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gumpautocheckbox-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautocheckbox-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautocheckbox-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**Parámetros:** `checkBoxID` (Any), `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ES-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautoradiobutton"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [English](EN-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautoradiobutton) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautoradiobutton) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautoradiobutton)

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gumpautoradiobutton-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="entry-api-uo-gumpautoradiobutton-parámetros"></a>
### Parámetros

- `radiobuttonID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `value` - int - 1 habilitar, 0 deshabilitar. Los valores numéricos distintos de cero también incluyen; Se recomiendan 0/1. Al seleccionar un botón de opción se anula la selección de los botones de opción vecinos de su grupo.

<a name="entry-api-uo-gumpautoradiobutton-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="entry-api-uo-gumpautoradiobutton-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

<a name="entry-api-uo-gumpautoradiobutton-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gumpautoradiobutton-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautoradiobutton-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautoradiobutton-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**Parámetros:** `radiobuttonID` (Any), `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ES-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautotextentry"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautotextentry) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautotextentry) · [English](EN-UO-Commands-14#entry-api-uo-gumpautotextentry) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautotextentry) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautotextentry) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautotextentry) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautotextentry)

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gumpautotextentry-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

<a name="entry-api-uo-gumpautotextentry-parámetros"></a>
### Parámetros

- `textEntryID` - int - exacto ID del elemento del tipo correspondiente. Esto no es un índice, ni un GumpID, ni una ventana serial; 0 es el ID habitual, sin sustitución del primer elemento.
- `value` - string: texto del campo, incluida una línea vacía para borrar. Se conservan las restricciones sobre la longitud y los caracteres permitidos del propio campo.

<a name="entry-api-uo-gumpautotextentry-valor-devuelto"></a>
### Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

<a name="entry-api-uo-gumpautotextentry-comportamiento"></a>
### Comportamiento

- Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, use NumGump* con un índice.
- Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. Repetición del mismo tipo y ID en un script reemplaza un valor que aún no se ha ejecutado. Límite: 1024 campos de cliente pendientes; exceder causa un error de secuencia de comandos.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.
- El texto delimitado por un campo se puede acortar o rechazar; el elemento encontrado todavía consume una acción única. El comando no envía una respuesta de botón y no espera al servidor. Para verificar, use GetGumpInfo/NumGumpTextEntry.

<a name="entry-api-uo-gumpautotextentry-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gumpautotextentry-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-1-llenado-inmediato---guión-directo"></a>
#### 1. Llenado inmediato - guión directo

**Parámetros y flujo de ejecución:**

- El primer parámetro 33 es un ejemplo ID del elemento deseado; reemplácelo con el ID real de InfoGump. El segundo es el valor a establecer. Si no hay elemento, la acción queda pendiente.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-2-rellenar-antes-de-abrir-función-de-secuencia-de-comandos"></a>
#### 2. Rellenar antes de abrir: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 33 es ID del elemento, 100 es un ejemplo de ID de botón de confirmación, 0x40001234 es serial del objeto que abre el formulario. Reemplace los tres valores por los suyos. El campo se completará antes de la respuesta, incluso si la ventana llegó más tarde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautotextentry-3-reemplazo-de-un-valor-pendiente-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazo de un valor pendiente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Ambas llamadas usan ID 33. Si el elemento aún no ha aparecido, se aplica el último valor. Si la ventana ya está abierta, ambos cambios se realizan inmediatamente en orden.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautotextentry-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**Parámetros:** `textEntryID` (Any), `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ES-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpexists"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpexists) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpexists) · [English](EN-UO-Commands-14#entry-api-uo-gumpexists) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpexists) · [Français](FR-UO-Commands-16#entry-api-uo-gumpexists) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpexists) · [Español](ES-UO-Commands-15#entry-api-uo-gumpexists) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpexists) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpexists) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpexists)

<a name="entry-api-uo-gumpexists-uogumpexists"></a>
## UO.GumpExists

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gumpexists-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

Comprueba la presencia de un servidor gump utilizando un selector o el par exacto serial/GumpID.

<a name="entry-api-uo-gumpexists-parámetros"></a>
### Parámetros

- `id`: formato de un argumento: numérico serial, GumpID o índice con 0. -1 no selecciona el último gump aquí.
- `firstId`: forma de dos argumentos: 32 numérico-bit serial, incluido el int negativo con el bit más significativo.
- `secondId` — Forma de dos argumentos: GumpID exacto de 32 bits. 0 es un número exacto, no un comodín. Solo -1 vuelve a la verificación de un argumento de firstId como serial/GumpID/index.

<a name="entry-api-uo-gumpexists-valor-devuelto"></a>
### Valor devuelto

int - 1, si la ventana correspondiente existe ahora; 0 en caso contrario. No devuelve índice, serial ni número de coincidencias.

<a name="entry-api-uo-gumpexists-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El cheque no selecciona una ventana y no la reserva. El par ID se comprueba en su conjunto; ID con el bit más significativo no desactiva el filtro.

<a name="entry-api-uo-gumpexists-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gumpexists-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-gumpexists-1-comprobación-conocida-id---guión-directo"></a>
#### 1. Comprobación conocida ID - guión directo

**Parámetros y flujo de ejecución:**

- 0x87654321: el GumpID o serial deseado. Un argumento no distingue entre estos espacios ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="entry-api-uo-gumpexists-2-verificar-par-exacto---función-de-script"></a>
#### 2. Verificar par exacto - función de script

**Parámetros y flujo de ejecución:**

- El primer número es serial, el segundo es GumpID. Ambos son negativos en el int con signo, pero la comparación conserva todos los bits 32.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpexists-3-verificar-identificadores-guardados-clase-de-secuencia-de-comandos"></a>
#### 3. Verificar identificadores guardados: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- info[0]/info[1] pertenecen a la misma imagen. existe=1 significa que el par existe ahora; una ventana reabierta con el mismo par no es diferente de la anterior.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpexists-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](ES-Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](ES-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="entry-api-uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**Parámetros:** `firstId` (Any), `secondId` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](ES-Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](ES-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpobject"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpobject) · [Русский](RU-UO-Commands-19#entry-api-uo-gumpobject) · [English](EN-UO-Commands-14#entry-api-uo-gumpobject) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpobject) · [Français](FR-UO-Commands-16#entry-api-uo-gumpobject) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpobject) · [Español](ES-UO-Commands-15#entry-api-uo-gumpobject) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpobject) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpobject) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpobject)

<a name="entry-api-uo-gumpobject-uogumpobject"></a>
## UO.GumpObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gumpobject-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GumpObject(object? gumpId);
```

Selecciona un servidor existente para llamadas posteriores.

<a name="entry-api-uo-gumpobject-parámetros"></a>
### Parámetros

- `gumpId` - int: Coincide con LocalSerial o ServerSerial primero, luego indexa cero en la lista actual de gumps. Estos no son botones ID.

<a name="entry-api-uo-gumpobject-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-gumpobject-comportamiento"></a>
### Comportamiento

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.
- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

<a name="entry-api-uo-gumpobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gumpobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="entry-api-uo-gumpobject-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Selecciona un servidor existente para llamadas posteriores.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para seleccionar estable, use el serial/id actual.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**Parámetros:** `gumpId` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](ES-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hp"></a>

[Українська](UO-Commands-18#entry-api-uo-hp) · [Русский](RU-UO-Commands-19#entry-api-uo-hp) · [English](EN-UO-Commands-14#entry-api-uo-hp) · [Deutsch](DE-UO-Commands-15#entry-api-uo-hp) · [Français](FR-UO-Commands-16#entry-api-uo-hp) · [Italiano](IT-UO-Commands-15#entry-api-uo-hp) · [Español](ES-UO-Commands-15#entry-api-uo-hp) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hp) · [日本語](JA-UO-Commands-17#entry-api-uo-hp) · [한국어](KO-UO-Commands-16#entry-api-uo-hp)

<a name="entry-api-uo-hp-uohp"></a>
## UO.HP

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-hp-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.HP();
```

Lee el estado actual del modelo local.

<a name="entry-api-uo-hp-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-hp-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Hits, no el porcentaje ni bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="entry-api-uo-hp-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="entry-api-uo-hp-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-hp-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.HP();
UO.Print("HP: " + Convert.ToString(result));
```

<a name="entry-api-uo-hp-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="entry-api-uo-hp-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hp-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- Este nombre no tiene forma con ID. ReadValue sin parámetros lee self; las dos llamadas están separadas por UO.Wait(1000). La comparación de dos instantáneas puede pasar por alto cambios intermedios.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hp-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-hp-uohp--uohp"></a>
#### `UO.HP()` — `UO.HP()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`](ES-Runtime-Helpers-C#helper-c761fc769fa9a1d3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_body"></a>

[Українська](UO-Commands-18#entry-api-uo-http_body) · [Русский](RU-UO-Commands-19#entry-api-uo-http_body) · [English](EN-UO-Commands-14#entry-api-uo-http_body) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_body) · [Français](FR-UO-Commands-16#entry-api-uo-http_body) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_body) · [Español](ES-UO-Commands-15#entry-api-uo-http_body) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_body) · [日本語](JA-UO-Commands-17#entry-api-uo-http_body) · [한국어](KO-UO-Commands-16#entry-api-uo-http_body)

<a name="entry-api-uo-http_body-uohttp_body"></a>
## UO.HTTP_Body

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-http_body-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.HTTP_Body();
```

Lee el texto de la última respuesta HTTP de este script. Por ejemplo, después de HTTP_Get puedes analizar JSON con la configuración o comparar la respuesta de tu servicio con la cadena esperada. La lectura en sí no va a la red.

<a name="entry-api-uo-http_body-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-http_body-valor-devuelto"></a>
### Valor devuelto

string — texto guardado. Antes de la primera solicitud en este tiempo de ejecución, después de GET en la secuencia y después del error de red: una línea vacía. Una respuesta normal también tiene un cuerpo vacío, por ejemplo HTTP 204. No compare el resultado con true/false como indicación de entrega.

<a name="entry-api-uo-http_body-comportamiento"></a>
### Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- HTTP_Body solo lee el último búfer: no repite la solicitud, no borra la respuesta y no devuelve datos de otro script. Después del binario GET, use MemoryStream.ToArray() o un archivo almacenado, no este búfer de texto.

<a name="entry-api-uo-http_body-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-http_body-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_body-1-permitir-acción-solo-con-el-texto-esperado-guión-directo"></a>
#### 1. Permitir acción solo con el texto esperado: guión directo

**Parámetros y flujo de ejecución:**

- El servicio debe volver a permitir. Otra respuesta, incluida una vacía, da false. El ejemplo simplemente calcula la resolución; no desencadena movimiento ni combate.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_body-2-recopile-una-descripción-de-dos-respuestas-función-de-script"></a>
#### 2. Recopile una descripción de dos respuestas: función de script

**Parámetros y flujo de ejecución:**

- Primero, se almacena el nombre de la ruta y luego se solicita una descripción. Sin routeName, el segundo GET reemplazaría la primera respuesta.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

<a name="entry-api-uo-http_body-3-separar-flujo-binario-del-búfer-de-texto---clase-de-script"></a>
#### 3. Separar flujo binario del búfer de texto - clase de script

**Parámetros y flujo de ejecución:**

- Después de GET con System.IO.MemoryStream, los bytes están en la secuencia y HTTP_Body está vacío. Esta regla también se aplica a una respuesta binaria correcta; El texto vacío no significa que no haya bytes.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_body-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-http_body-uohttp_body--uohttp_body"></a>
#### `UO.HTTP_Body()` — `UO.HTTP_Body()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-2ea1efdd7dc33b9b).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_get"></a>

[Українська](UO-Commands-19#entry-api-uo-http_get) · [Русский](RU-UO-Commands-19#entry-api-uo-http_get) · [English](EN-UO-Commands-14#entry-api-uo-http_get) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_get) · [Français](FR-UO-Commands-16#entry-api-uo-http_get) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_get) · [Español](ES-UO-Commands-15#entry-api-uo-http_get) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_get) · [日本語](JA-UO-Commands-17#entry-api-uo-http_get) · [한국어](KO-UO-Commands-16#entry-api-uo-http_get)

<a name="entry-api-uo-http_get-uohttp_get"></a>
## UO.HTTP_Get

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-http_get-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.HTTP_Get(object? url);
void UO.HTTP_Get(object? url, object? lStream);
```

Carga datos en HTTP/HTTPS. Adecuado para leer configuraciones de su servicio o recibir un archivo; no gestiona la conexión del juego ni ejecuta el código descargado.

<a name="entry-api-uo-http_get-parámetros"></a>
### Parámetros

- `url` - Requerido string: dirección completa http:// o https://. Reemplace ejemplo.com con la dirección de su servicio. El juego y el servidor del juego no son necesarios para esta solicitud; Se utiliza la conexión de red normal del proceso y no el perfil de proxy del juego.
- `lStream` es un estándar opcional .NET System.IO.Stream, grabable: por ejemplo, nuevo System.IO.MemoryStream() o System.IO.File.Create(ruta). Sin él o con 0/null el texto dice HTTP_Body(). El hilo recibe los bytes originales. Para una secuencia buscable, el contenido anterior se restablece a cero y la posición antes y después de la escritura se convierte en 0; El hilo no buscable recibe una escritura en la posición actual. Crear FileStream a través de File.Create anula el archivo inmediatamente; el directorio principal debe existir. Un argumento inapropiado o una secuencia de solo lectura se rechaza antes de la solicitud.

<a name="entry-api-uo-http_get-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; el resultado no se puede utilizar como bool, ID o número de bytes. HTTP_Body() lee el texto después de una solicitud normal, los datos binarios se leen del flujo transmitido.

<a name="entry-api-uo-http_get-comportamiento"></a>
### Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- GET sin hilo actualiza texto y encabezados. GET con flujo escribe bytes, borra HTTP_Body y guarda encabezados. Incluso una respuesta vacía/error de red reemplaza el contenido de la transmisión con datos vacíos: para guardar el archivo antiguo, primero descárguelo a MemoryStream y verifique los datos.

<a name="entry-api-uo-http_get-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-http_get-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.HTTP_Get");
UO.HTTP_Get("https://example.com/");
```

<a name="entry-api-uo-http_get-1-leer-json-configuración-con-verificación-de-rango---script-directo"></a>
#### 1. Leer JSON-configuración con verificación de rango - script directo

**Parámetros y flujo de ejecución:**

- ejemplo.com - dirección de demostración; reemplázalo por el tuyo. System.Text.Json lee el cuerpo de la respuesta y solo acepta el número entero minMana de 0 a 100. Un JSON vacío/no válido proporciona el valor predeterminado 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

<a name="entry-api-uo-http_get-2-verifique-los-bytes-binarios-antes-de-guardar-el-archivo-función-de-secuencia-de-comandos"></a>
#### 2. Verifique los bytes binarios antes de guardar el archivo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se transmite el sistema estándar.IO.MemoryStream. Recibe los bytes originales de la respuesta; HTTP_Body queda vacío. El download.bin existente se reemplaza solo después de recibir datos que no estén vacíos. Verificar la longitud no prueba que el contenido sea correcto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

<a name="entry-api-uo-http_get-3-descargue-la-respuesta-binaria-directamente-en-filestream---clase-de-script"></a>
#### 3. Descargue la respuesta binaria directamente en FileStream - clase de script

**Parámetros y flujo de ejecución:**

- System.IO.File.Create crea o anula inmediatamente un archivo; GET escribe los bytes originales. Si la respuesta está vacía, el archivo permanecerá vacío. Para guardar la versión anterior, primero use MemoryStream como en el script anterior. El uso cierra la transmisión.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_get-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-http_get-uohttp_geturl--uohttp_getany"></a>
#### `UO.HTTP_Get(url)` — `UO.HTTP_Get(Any)`

**Parámetros:** `url` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ES-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](ES-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-http_get-uohttp_geturl-lstream--uohttp_getanyany"></a>
#### `UO.HTTP_Get(url, lStream)` — `UO.HTTP_Get(Any,Any)`

**Parámetros:** `url` (Any), `lStream` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`](ES-Runtime-Helpers-A#helper-a70b7441b189e55a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ES-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](ES-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
if (name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream)
            {
                if (!stream.CanWrite) throw new ArgumentException("HTTP_Get requires a writable .NET stream.");
                // Adapt the existing binary response path without fetching the
                // response twice or converting its bytes through text encoding.
                var type = typeof(InjectionValue).Assembly.GetType("InjectionScript.Runtime.ObjectTypes.MemoryStreamObject", throwOnError: true)!;
                using var native = (IDisposable)Activator.CreateInstance(type, nonPublic: true)!;
                value = Invoke(name, [arguments[0], native]);
                var bytes = (InjectionValue)type.GetMethod("ToArray")!.Invoke(native, null)!;
                byte[] payload = bytes.Array.Select(item => checked((byte)item.Integer)).ToArray();
                if (stream.CanSeek) { stream.SetLength(0); stream.Position = 0; }
                stream.Write(payload);
                if (stream.CanSeek) stream.Position = 0;
            }
            else value = Invoke(name, arguments);
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_header"></a>

[Українська](UO-Commands-19#entry-api-uo-http_header) · [Русский](RU-UO-Commands-19#entry-api-uo-http_header) · [English](EN-UO-Commands-14#entry-api-uo-http_header) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_header) · [Français](FR-UO-Commands-16#entry-api-uo-http_header) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_header) · [Español](ES-UO-Commands-15#entry-api-uo-http_header) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_header) · [日本語](JA-UO-Commands-17#entry-api-uo-http_header) · [한국어](KO-UO-Commands-16#entry-api-uo-http_header)

<a name="entry-api-uo-http_header-uohttp_header"></a>
## UO.HTTP_Header

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-http_header-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.HTTP_Header();
```

Lee los encabezados de la última respuesta HTTP de este script: por ejemplo, Content-Type, para conocer el formato de datos declarado. Este no es el cuerpo de la respuesta, los encabezados de la solicitud ni el código numérico HTTP.

<a name="entry-api-uo-http_header-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-http_header-valor-devuelto"></a>
### Valor devuelto

string — líneas del formulario Nombre: valor, separadas por CRLF. Antes de la primera solicitud y después del error de red: una línea vacía. Las líneas HTTP/1.1 200 OK no están aquí; El código de estado no está representado por un comando separado. El orden y caso de los nombres no está garantizado.

<a name="entry-api-uo-http_header-comportamiento"></a>
### Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- HTTP_Header combina los encabezados de la respuesta y su contenido. Después del binario GET también están disponibles. El nombre debe comprobarse sin distinguir entre mayúsculas y minúsculas. Content-Type es una declaración del servidor, no una verificación de contenido; No ejecute el texto descargado como código.

<a name="entry-api-uo-http_header-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-http_header-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Header();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_header-1-leer-el-encabezado-de-respuesta-sin-distinguir-entre-mayúsculas-y-minúsculas-script-directo"></a>
#### 1. Leer el encabezado de respuesta sin distinguir entre mayúsculas y minúsculas: script directo

**Parámetros y flujo de ejecución:**

- Los títulos se analizan línea por línea. El nombre del tipo de contenido se compara sin distinguir entre mayúsculas y minúsculas; si no hay ninguna cadena, se devuelve una cadena vacía.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

<a name="entry-api-uo-http_header-2-verificación-declarada-json-tipo-de-contenido---función-de-script"></a>
#### 2. Verificación declarada JSON Tipo de contenido - función de script

**Parámetros y flujo de ejecución:**

- Se comprueba el texto del encabezado guardado localmente. El tipo de contenido en sí no garantiza la exactitud de JSON; verifique el contenido por separado System.Text.Json.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

<a name="entry-api-uo-http_header-3-guardar-encabezados-de-respuesta-binaria-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar encabezados de respuesta binaria: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- GET reenvía los bytes de origen a System.IO.MemoryStream. Los encabezados de las últimas respuestas todavía dicen HTTP_Header; El texto HTTP_Body para este formulario está vacío. Sólo los encabezados se guardan en el archivo.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_header-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-http_header-uohttp_header--uohttp_header"></a>
#### `UO.HTTP_Header()` — `UO.HTTP_Header()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-17577a5a2b5bfda3).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_post"></a>

[Українська](UO-Commands-19#entry-api-uo-http_post) · [Русский](RU-UO-Commands-19#entry-api-uo-http_post) · [English](EN-UO-Commands-15#entry-api-uo-http_post) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_post) · [Français](FR-UO-Commands-16#entry-api-uo-http_post) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_post) · [Español](ES-UO-Commands-15#entry-api-uo-http_post) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_post) · [日本語](JA-UO-Commands-17#entry-api-uo-http_post) · [한국어](KO-UO-Commands-16#entry-api-uo-http_post)

<a name="entry-api-uo-http_post-uohttp_post"></a>
## UO.HTTP_Post

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-http_post-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.HTTP_Post(object? url, object? postData);
```

Envía un texto a su servicio HTTP utilizando el método POST y devuelve el texto de respuesta. Por ejemplo, un script puede informar una parada de ruta. Este no es un comando de Telegram/Discord ya preparado: su protocolo, autorización y formato de solicitud requieren soporte por separado.

<a name="entry-api-uo-http_post-parámetros"></a>
### Parámetros

- `url` - Requerido string: dirección completa http:// o https://. Reemplace ejemplo.com con la dirección de su servicio. El juego y el servidor del juego no son necesarios para esta solicitud; Se utiliza la conexión de red normal del proceso y no el perfil de proxy del juego.
- `postData` — Obligatorio string con cuerpo de solicitud. Enviado por UTF-8 con tipo de contenido: texto/sin formato; conjunto de caracteres=utf-8. No hay codificación de formulario automática ni cambio a aplicación/json. System.Text.Json.JsonSerializer.Serialize solo genera texto: el servidor de ejemplo debería aceptar JSON exactamente como texto/sin formato. No puede configurar encabezados personalizados usando estos comandos.

<a name="entry-api-uo-http_post-valor-devuelto"></a>
### Valor devuelto

string — texto de respuesta; también es accesible a través de HTTP_Body(). Esto no es bool ni el código HTTP. Una cadena vacía no indica un error, pero una cadena no vacía no indica éxito de la operación en el servidor.

<a name="entry-api-uo-http_post-comportamiento"></a>
### Comportamiento

- La última respuesta se almacena sólo en el tiempo de ejecución actual del script. El siguiente GET/POST de este tiempo de ejecución lo reemplaza; otros scripts que se ejecutan simultáneamente no lo cambian. La respuesta no se guarda en el perfil. Si lo necesita después de la siguiente solicitud, copie el cuerpo y los encabezados en variables con anticipación.
- GET/POST espere una respuesta en el hilo del script en ejecución. El tiempo total para solicitar y leer el cuerpo es 20 segundos. Detener el guión cancela la espera; HTTP_Body/HTTP_Header no esperes nada. Todo el cuerpo se carga en la memoria incluso cuando se transfiere FileStream; Esta no es una descarga en streaming de archivos grandes.
- El texto se decodifica según el juego de caracteres de la respuesta, en ausencia/codificación desconocida: UTF-8. También se leen las respuestas HTTP 4xx/5xx. Cuando hay un error de red o un tiempo de espera, el cliente escribe un error, el cuerpo y los encabezados quedan vacíos; Try/Catch no reemplaza la comprobación de la respuesta esperada. La cancelación de guion se extiende más allá. Try/Catch puede detectar un error de escritura en un archivo local o de un argumento no válido.
- POST actualiza el cuerpo y los encabezados y devuelve el mismo cuerpo como una cadena. No repita POST automáticamente solo porque la respuesta esté vacía: es posible que el servidor ya haya realizado la acción. La verificación de estado/aceptado en los ejemplos es un acuerdo con su servicio, no una señal incorporada de éxito HTTP.

<a name="entry-api-uo-http_post-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-http_post-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.HTTP_Post("https://example.com/", "Hello from C#");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_post-1-consulta-la-respuesta-acordada-del-servicio---guión-directo"></a>
#### 1. Consulta la respuesta acordada del servicio - guión directo

**Parámetros y flujo de ejecución:**

- El servicio acepta el texto Ruta detenida y, de acuerdo, responde con aceptado. Main regresa true solo con este texto; Esta es una verificación del protocolo de su servicio, no una verificación del código HTTP.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_post-2-enviar-serializado-json-y-analizar-la-respuesta-json---función-de-script"></a>
#### 2. Enviar serializado JSON y analizar la respuesta JSON - función de script

**Parámetros y flujo de ejecución:**

- System.Text.Json.JsonSerializer escapa de las cadenas del diccionario. El valor de estado se lee después de verificar JSON; Reemplace la dirección de demostración por la suya.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

<a name="entry-api-uo-http_post-3-guardar-respuesta-hasta-la-próxima-solicitud---clase-de-script"></a>
#### 3. Guardar respuesta hasta la próxima solicitud - clase de script

**Parámetros y flujo de ejecución:**

- firstReply y firstHeaders almacenan la respuesta POST. El GET posterior reemplaza los buffers internos, pero las variables locales aún contienen la primera respuesta.
- Las direcciones de ejemplo.com son ilustrativas y no proporcionan dicho servicio. Reemplácelos por los suyos propios; ejecutar el ejemplo genera una consulta HTTP real. El ejemplo no realiza acciones del juego.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_post-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-http_post-uohttp_posturl-postdata--uohttp_postanyany"></a>
#### `UO.HTTP_Post(url, postData)` — `UO.HTTP_Post(Any,Any)`

**Parámetros:** `url` (Any), `postData` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a7652629a4d66010).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ES-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_post":

                {

                    string[] response = bridge.HttpRequest("POST", Text(0), Text(1));

                    httpBody = response.Length > 0 ? response[0] : string.Empty;

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    return new InjectionValue(httpBody);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-help"></a>

[Українська](UO-Commands-19#entry-api-uo-help) · [Русский](RU-UO-Commands-19#entry-api-uo-help) · [English](EN-UO-Commands-15#entry-api-uo-help) · [Deutsch](DE-UO-Commands-16#entry-api-uo-help) · [Français](FR-UO-Commands-16#entry-api-uo-help) · [Italiano](IT-UO-Commands-15#entry-api-uo-help) · [Español](ES-UO-Commands-15#entry-api-uo-help) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-help) · [日本語](JA-UO-Commands-17#entry-api-uo-help) · [한국어](KO-UO-Commands-16#entry-api-uo-help)

<a name="entry-api-uo-help-uohelp"></a>
## UO.Help

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-help-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Help();
```

<a name="entry-api-uo-help-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-help-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-help-comportamiento"></a>
### Comportamiento

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="entry-api-uo-help-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-help-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="entry-api-uo-help-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Muestra una pista local sobre C# IDE.

```csharp
UO.Help();
```

<a name="entry-api-uo-help-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias muestra una línea sobre UO.*, el prefijo de chat configurado y Opciones > C# IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="entry-api-uo-help-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-help-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-helprequest"></a>

[Українська](UO-Commands-19#entry-api-uo-helprequest) · [Русский](RU-UO-Commands-19#entry-api-uo-helprequest) · [English](EN-UO-Commands-15#entry-api-uo-helprequest) · [Deutsch](DE-UO-Commands-16#entry-api-uo-helprequest) · [Français](FR-UO-Commands-16#entry-api-uo-helprequest) · [Italiano](IT-UO-Commands-15#entry-api-uo-helprequest) · [Español](ES-UO-Commands-15#entry-api-uo-helprequest) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-helprequest) · [日本語](JA-UO-Commands-17#entry-api-uo-helprequest) · [한국어](KO-UO-Commands-16#entry-api-uo-helprequest)

<a name="entry-api-uo-helprequest-uohelprequest"></a>
## UO.HelpRequest

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-helprequest-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.HelpRequest();
```

Solicita el menú de ayuda del servidor.

<a name="entry-api-uo-helprequest-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-helprequest-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-helprequest-comportamiento"></a>
### Comportamiento

- ExecuteClientApiCompatibility llama a HelpRequest, que envía GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

<a name="entry-api-uo-helprequest-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-helprequest-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita el menú de ayuda del servidor.

```csharp
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility llama a HelpRequest, que envía GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-helprequest-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-helprequest-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](ES-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


