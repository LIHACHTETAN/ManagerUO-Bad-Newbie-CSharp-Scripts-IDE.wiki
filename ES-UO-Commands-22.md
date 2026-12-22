# Comandos UO 22

<a name="entry-api-uo-self"></a>

[Українська](UO-Commands-26#entry-api-uo-self) · [Русский](RU-UO-Commands-26#entry-api-uo-self) · [English](EN-UO-Commands-20#entry-api-uo-self) · [Deutsch](DE-UO-Commands-22#entry-api-uo-self) · [Français](FR-UO-Commands-22#entry-api-uo-self) · [Italiano](IT-UO-Commands-21#entry-api-uo-self) · [Español](ES-UO-Commands-22#entry-api-uo-self) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-self) · [日本語](JA-UO-Commands-24#entry-api-uo-self) · [한국어](KO-UO-Commands-22#entry-api-uo-self)

<a name="entry-api-uo-self-uoself"></a>
## UO.Self

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-self-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.Self();
```

Devuelve ID del carácter actual.

<a name="entry-api-uo-self-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-self-valor-devuelto"></a>
### Valor devuelto

int - serial/ID, no graphic/type, capa, número de elementos o bool. 0: no hay ningún objeto actual. Se guardan todos los bits 32 serial; marque != 0, no == true o > 0. El resultado guardado no se actualiza por sí solo. Lee World.Player.Serial; un jugador perdido o destruido da 0. La muerte es diferente de la eliminación: el fantasma presente conserva el ID del personaje.

<a name="entry-api-uo-self-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee datos locales a través de Invoke en la transmisión del juego; cancelar el script interrumpe la espera de ese hilo. No envía el paquete, no abre el contenedor/destino y no transfiere el artículo.
- El self/backpack integrado sin paréntesis se lee nuevamente a menos que lo anule una variable de script. Los nombres de cadenas son procesados ​​por el comando de recepción. En el destino de transporte, "self" significa la mochila y UO.Self() devuelve el serial del personaje. Para el contenedor ID, utilice UO.Backpack() explícitamente.
- World.Clear elimina al jugador; las lecturas posteriores arrojan 0. Entrar al mundo o cambiar la bolsa equipada puede cambiar ID. Las lecturas individuales no son atómicas. Un ID distinto de cero no prueba la conexión, la resolución del servidor ni la carga de contenido.

<a name="entry-api-uo-self-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-self-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Self();
UO.Print("Self: " + Convert.ToString(result));
```

<a name="entry-api-uo-self-1-lectura-y-salida-id---script-directo"></a>
#### 1. Lectura y salida ID - script directo

**Parámetros y flujo de ejecución:**

- id almacena el resultado de una llamada; HEX formatea serial para el registro. El ejemplo no selecciona ni usa nada.

```csharp
var id = UO.Self();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-self-2-detectar-cambio-id---función-de-secuencia-de-comandos"></a>
#### 2. Detectar cambio ID - Función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- antes/después se leen a intervalos de 250 ms. UO.Wait agregado solo por ejemplo. Igualdad significa idéntica final ID; Es posible que se pasen por alto los cambios intermedios.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Self();
    await Delay(250);
    var after = UO.Self();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-self-3-función-completa-isownserial---clase-de-script"></a>
#### 3. Función completa IsOwnSerial - clase de script

**Parámetros y flujo de ejecución:**

- candidato - guardado ID LastTarget. IsOwnSerial(candidato) toma uno serial y devuelve bool: true para el actual ID distinto de cero; de lo contrario, false. La definición de la función se proporciona en su totalidad; El objetivo no cambia.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Self();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-self-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-self-uoself--uoself"></a>
#### `UO.Self()` — `UO.Self()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-ac9022e71a13c767).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "self": return new InjectionValue(bridge.Self);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sell"></a>

<a name="entry-api-uo-sell-uo-sell"></a>
<a name="entry-api-uo-sell-uosell"></a>
## UO.Sell

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-sell)

[Українська](UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

<a name="entry-api-uo-sell-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

<a name="entry-api-uo-sell-finalidad"></a>
### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="entry-api-uo-sell-parámetros"></a>
### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

Valor inicial: `color=-1`, `quantity=1`.

<a name="entry-api-uo-sell-valor-devuelto"></a>
### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

<a name="entry-api-uo-sell-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-sell-comportamiento-real"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-sell-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

<a name="entry-api-uo-sell-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,Sell 0x0F51 -1 3
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)


<a name="entry-api-uo-sendgumpselect"></a>

[Українська](UO-Commands-26#entry-api-uo-sendgumpselect) · [Русский](RU-UO-Commands-26#entry-api-uo-sendgumpselect) · [English](EN-UO-Commands-20#entry-api-uo-sendgumpselect) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendgumpselect) · [Français](FR-UO-Commands-22#entry-api-uo-sendgumpselect) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendgumpselect) · [Español](ES-UO-Commands-22#entry-api-uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendgumpselect) · [日本語](JA-UO-Commands-24#entry-api-uo-sendgumpselect) · [한국어](KO-UO-Commands-22#entry-api-uo-sendgumpselect)

<a name="entry-api-uo-sendgumpselect-uosendgumpselect"></a>
## UO.SendGumpSelect

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-sendgumpselect-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.SendGumpSelect(object? triggerId);
int UO.SendGumpSelect(object? gumpIndex, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId, object? timeout);
```

Envía el ID del botón para el servidor seleccionado.

<a name="entry-api-uo-sendgumpselect-parámetros"></a>
### Parámetros

- `triggerId` - cadena int o numérica - ID del botón del servidor. 0 normalmente significa cerrar/fallar, pero la acción exacta la determina el servidor. No se requiere un ID de botón visible en el árbol.
- `gumpIndex` — Obligatorio int — índice del servidor activo gump, de 0 a GetGumpsCount()-1. Este no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; marque GetGumpID/GetGumpSerial antes de actuar. Se utiliza únicamente en forma de dos argumentos (gumpIndex, triggerId).
- `serial`: en las formas de argumento 3/4, el bit numérico 32 serial. 0 o -1 desactiva el filtro serial; los números restantes, incluidos los negativos con el bit más significativo, se comparan exactamente.
- `gumpId`: en las formas de argumento 3/4, el GumpID numérico de 32 bits. 0 o -1 desactiva el filtro GumpID. Se permiten cadenas hexagonales; Los nombres AddObject no están permitidos aquí.
- `timeout`: cuarto argumento opcional, int milisegundos para esperar un par ID coincidente. Por defecto, 0 es un intento inmediato; el negativo se limita a 0. Vuelva a comprobar el intervalo 20 ms.

<a name="entry-api-uo-sendgumpselect-valor-devuelto"></a>
### Valor devuelto

int — 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana antes de que expire el tiempo de espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

<a name="entry-api-uo-sendgumpselect-comportamiento"></a>
### Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Un argumento selecciona el gump previamente seleccionado por este script; si está cerrado/no seleccionado, el último elemento de la lista actual. Dos argumentos especifican un índice estricto. Tres/cuatro: un par de ID con filtros.
- La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda la respuesta directa del servidor con el cambio de página: el botón SwitchPage requiere NumGumpButton.

<a name="entry-api-uo-sendgumpselect-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-sendgumpselect-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="entry-api-uo-sendgumpselect-1-responder-a-la-ventana-seleccionada---script-directo"></a>
#### 1. Responder a la ventana seleccionada - script directo

**Parámetros y flujo de ejecución:**

- SelectGump selecciona tipo/serial 0x12345678 o reporta ausencia; 100 - ID de botón.
- Si ya no hay una ventana seleccionada, el formulario de un argumento utiliza la última ventana disponible. Para una identidad estricta, utilice un formulario con dos ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="entry-api-uo-sendgumpselect-2-responder-al-primer-elemento-de-la-lista-función-de-script"></a>
#### 2. Responder al primer elemento de la lista: función de script

**Parámetros y flujo de ejecución:**

- 0 — índice, 100 — ID de botón. Esto no es serial=0 ni GumpID=100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-sendgumpselect-3-responder-específicamente-a-la-ventana-desde-la-instantánea---clase-de-script"></a>
#### 3. Responder específicamente a la ventana desde la instantánea - clase de script

**Parámetros y flujo de ejecución:**

- información[0] - serial, información[1] - GumpID, 100 - BotónID. Cambiar el índice no redirigirá la respuesta a un tipo/propietario diferente.
- Los valores Serial/GumpID 0/-1 son filtros sin restricciones; los pares idénticos no distinguen las instancias reabiertas.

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
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-sendgumpselect-4-espere-un-tipo-específico-guión-directo"></a>
#### 4. Espere un tipo específico: guión directo

**Parámetros y flujo de ejecución:**

- 0 desactiva el filtro serial; 0x87654321 — exacto ID con el bit más significativo; 100 — botón; 2000 — espera máxima en ms. No se utiliza como comodín incondicional.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendgumpselect-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectinteger"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(Integer)`

**Parámetros:** `triggerId` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-9#helper-9c12b0ec9806a1ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ES-Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectstring"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(String)`

**Parámetros:** `triggerId` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-E#helper-ec27a642e69c34a0).
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectgumpindex-triggerid--uosendgumpselectanyany"></a>
#### `UO.SendGumpSelect(gumpIndex, triggerId)` — `UO.SendGumpSelect(Any,Any)`

**Parámetros:** `gumpIndex` (Any), `triggerId` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-8#helper-8f96978554de3410).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ES-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid--uosendgumpselectanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId)` — `UO.SendGumpSelect(Any,Any,Any)`

**Parámetros:** `serial` (Any), `gumpId` (Any), `triggerId` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-0#helper-0a794b39fdce483e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ES-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid-timeout--uosendgumpselectanyanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId, timeout)` — `UO.SendGumpSelect(Any,Any,Any,Any)`

**Parámetros:** `serial` (Any), `gumpId` (Any), `triggerId` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ES-Runtime-Helpers-3#helper-31e45ff9f13dd58b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ES-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sendshopreply"></a>

[Українська](UO-Commands-26#entry-api-uo-sendshopreply) · [Русский](RU-UO-Commands-26#entry-api-uo-sendshopreply) · [English](EN-UO-Commands-20#entry-api-uo-sendshopreply) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendshopreply) · [Français](FR-UO-Commands-22#entry-api-uo-sendshopreply) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendshopreply) · [Español](ES-UO-Commands-22#entry-api-uo-sendshopreply) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendshopreply) · [日本語](JA-UO-Commands-24#entry-api-uo-sendshopreply) · [한국어](KO-UO-Commands-22#entry-api-uo-sendshopreply)

<a name="entry-api-uo-sendshopreply-uosendshopreply"></a>
## UO.SendShopReply

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-sendshopreply-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SendShopReply(object? reply);
```

Envía la selección de productos a la última oferta activa del vendedor NPC. La dirección de la transacción está determinada por la oferta: comprarle a NPC o venderle.

<a name="entry-api-uo-sendshopreply-parámetros"></a>
### Parámetros

- `reply` — Cadena: "serial:cantidad"; varias posiciones están separadas por |, ; o coma. En lugar de : digamos =. Serie: posiciones ID de GetShopList, decimal o 0x, no graphic ni ID vendedor. La cantidad es un número entero positivo de unos, no el número de pilas; sin él, se toma 1. "aceptar" no distingue entre mayúsculas y minúsculas o "1" confirma la ventana de borrador; una línea vacía cancela la transacción con una respuesta vacía.

<a name="entry-api-uo-sendshopreply-valor-devuelto"></a>
### Valor devuelto

void - No hay valor de devolución: ni true/false, ni el importe, ni la confirmación de compra. El servidor decide si la transacción es válida. Después de enviar, verifique si hay elementos actualizados, oro o mensajes del servidor.

<a name="entry-api-uo-sendshopreply-comportamiento"></a>
### Comportamiento

- Primero, como acción normal del juego, abra una compra o venta desde el NPC deseado y espere a que el servidor ofrezca. Estos equipos en sí no buscan un vendedor, no abren comercio, no fijan un precio para un vendedor personal y no transfieren artículos entre cofres. ID del vendedor no se pasa como parámetro: en caso de varias ofertas se utiliza la última.
- En el administrador, la oferta se almacena en la sesión de juego. Al cerrar el cliente gráfico se guarda la propuesta y el borrador, al abrirlo se restaura la ventana. Cerrar la tienda, responder, cerrar el servidor o desconectar la conexión elimina la oferta. Autocompra/autoventa BadNewbie puede procesarlo antes del script.
- La lectura no envía solicitudes al servidor. Esta es una instantánea del suministro ya recibido, no una garantía del stock actual de NPC. El campo de cantidad refleja las unidades, no el número de filas/pilas. ArrayLength(filas) cuenta las posiciones. Los precios aquí leen GetShopList; SendShopReply no acepta el precio.
- La lista explícita reemplaza el borrador y no se agrega al mismo. Repitiendo uno serial suma la cantidad; el total está limitado por la cantidad total del artículo en la oferta. Desconocido serial, cantidad incorrecta o no positiva rechaza la respuesta completa antes de enviarla, guardando la oferta. Si no hay frase, SendShopReply informa un error. La línea "0" no es un comando de deshacer; usar "".

<a name="entry-api-uo-sendshopreply-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-sendshopreply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="entry-api-uo-sendshopreply-1-selecciona-hasta-tres-unidades-de-la-primera-posición---guión-directo"></a>
#### 1. Selecciona hasta tres unidades de la primera posición - guión directo

**Parámetros y flujo de ejecución:**

- Se seleccionan hasta 3 unidades de primera posición; serial no tiene piel dura. Para una oferta de compra es una compra, para una oferta de venta es una venta. Comprueba qué oferta tienes abierta.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-sendshopreply-2-seleccione-un-artículo-a-la-vez-dentro-del-presupuesto---función-de-script"></a>
#### 2. Seleccione un artículo a la vez dentro del presupuesto - función de script

**Parámetros y flujo de ejecución:**

- Sólo para oferta de COMPRA: presupuesto 30, tipo 0x0E21. Se selecciona una unidad de cada artículo elegible si el precio es positivo y está dentro del presupuesto restante. La cadena se concatena usando |; uno SendShopReply envía la selección completa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-sendshopreply-3-confirmar-borrador-de-ventana---clase-de-script"></a>
#### 3. Confirmar borrador de ventana - Clase de script

**Parámetros y flujo de ejecución:**

- Preselecciona cantidades en el escaparate de la tienda. "aceptar" envía exactamente este borrador; Después de cerrar la ventana del juego, se guarda. Si no se selecciona nada, se enviará una respuesta vacía. "1" es sinónimo de confirmación, no de serial asunto.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="entry-api-uo-sendshopreply-4-cancelar-oferta---guión-directo"></a>
#### 4. Cancelar oferta - guión directo

**Parámetros y flujo de ejecución:**

- Una línea vacía envía una respuesta vacía y cierra la oferta activa. El cheque GetShopList evita ser llamado cuando no hay bienes, pero no distingue entre una oración vacía y una ausente.

<a name="entry-api-uo-sendshopreply-listas-shop--listas-de-compra-y-venta"></a>
### Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendshopreply-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Parámetros:** `reply` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](ES-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](ES-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-serverprint"></a>

[Українська](UO-Commands-26#entry-api-uo-serverprint) · [Русский](RU-UO-Commands-26#entry-api-uo-serverprint) · [English](EN-UO-Commands-20#entry-api-uo-serverprint) · [Deutsch](DE-UO-Commands-22#entry-api-uo-serverprint) · [Français](FR-UO-Commands-22#entry-api-uo-serverprint) · [Italiano](IT-UO-Commands-22#entry-api-uo-serverprint) · [Español](ES-UO-Commands-22#entry-api-uo-serverprint) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-serverprint) · [日本語](JA-UO-Commands-24#entry-api-uo-serverprint) · [한국어](KO-UO-Commands-22#entry-api-uo-serverprint)

<a name="entry-api-uo-serverprint-uoserverprint"></a>
## UO.ServerPrint

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-serverprint-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.ServerPrint(object? message);
```

Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.

<a name="entry-api-uo-serverprint-parámetros"></a>
### Parámetros

<a name="entry-api-uo-serverprint-valor-devuelto"></a>
### Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

<a name="entry-api-uo-serverprint-comportamiento"></a>
### Comportamiento

- El mensaje va al área inferior izquierda de la ventana del juego y al registro local. Hay una copia disponible en la salida IDE. En el registro general del manager, habilita el filtro de mensajes de script: la entrada está disponible sin la ventana del juego. El filtro de mensajes del sistema del servidor no selecciona dichos registros. El paquete de voz de la red no se envía. Para la inscripción sobre la cabeza hay UO.CharPrint.
- `UO.Print` agrega una nueva entrada al registro de mensajes del juego: primero lea o guarde la cadena/resultado de búsqueda deseado, luego registre el mensaje de diagnóstico. En un bucle rápido, registre mensajes cuando se produzcan cambios en lugar de cada iteración.
- Sin color, se utiliza hue 0x03B2. UO.Print(text, color) acepta texto primero; UO.ColorPrint(color, text) – color primero.
- A pesar del nombre del Servidor o de la similitud con un mensaje de red, el comando sólo imprime texto local. Para hablar con el mundo, use UO.Say.
- [UO.Print](ES-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](ES-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ES-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](ES-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-serverprint-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-serverprint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente sin valor de retorno (`void`). El texto del mensaje aparece directamente en la llamada.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="entry-api-uo-serverprint-1-breve-reportaje---guión-directo"></a>
#### 1. Breve reportaje - guión directo

**Parámetros y flujo de ejecución:**

- procesado=12: número de demostración de elementos ya procesados. Convert.ToString lo convierte en una cadena. Este ejemplo sólo informa un número; no transfiere los objetos en sí.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-serverprint-2-advertencia-de-sobrecarga-función-de-secuencia-de-comandos"></a>
#### 2. Advertencia de sobrecarga: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se leen el peso y el máximo del personaje. Un máximo cero/desconocido no se considera una sobrecarga. Si el peso >= máximo, se imprime una línea y termina Principal; Los artículos no se desechan.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-serverprint-3-informar-únicamente-de-cambios-de-peso-clase-de-secuencia-de-comandos"></a>
#### 3. Informar únicamente de cambios de peso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Main recuerda el peso, espera 1000 milisegundos y llama al ReportWeight completamente declarado. El asistente imprime solo si el peso ha cambiado y devuelve el nuevo peso para la siguiente verificación. No crea por sí solo un bucle infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-serverprint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**Parámetros:** `message` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](ES-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](ES-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-set"></a>

[Українська](UO-Commands-26#entry-api-uo-set) · [Русский](RU-UO-Commands-26#entry-api-uo-set) · [English](EN-UO-Commands-20#entry-api-uo-set) · [Deutsch](DE-UO-Commands-22#entry-api-uo-set) · [Français](FR-UO-Commands-22#entry-api-uo-set) · [Italiano](IT-UO-Commands-22#entry-api-uo-set) · [Español](ES-UO-Commands-22#entry-api-uo-set) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-set) · [日本語](JA-UO-Commands-24#entry-api-uo-set) · [한국어](KO-UO-Commands-22#entry-api-uo-set)

<a name="entry-api-uo-set-uoset"></a>
## UO.Set

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-set-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.Set(object? name, object? value);
```

Cambia una de las tres configuraciones heredadas.

<a name="entry-api-uo-set-parámetros"></a>
### Parámetros

- `name` — Cadena que no distingue entre mayúsculas y minúsculas: "finddistance", "grabdelay" o "equipfordress". El nombre desconocido se ignora silenciosamente.
- `value` — int o double/0x-text. Para la forma de cadena TryStr2Int; El texto incorrecto se convierte en 0, no en un error.

<a name="entry-api-uo-set-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-set-comportamiento"></a>
### Comportamiento

- puente de llamadas de distancia.SetFindDistance, puente de llamadas de retardo.SetGrabDelay, equipofordress asigna estado.UseEquipForDress. Estas son tres configuraciones separadas; No existe un fijador universal para propiedades arbitrarias.
- El valor de la cadena se convierte primero a TryStr2Int con fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. Set no busca objetos y no se cambia de ropa.

<a name="entry-api-uo-set-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-set-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia una de las tres configuraciones heredadas.

```csharp
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- puente de llamadas de distancia.SetFindDistance, puente de llamadas de retardo.SetGrabDelay, equipofordress asigna estado.UseEquipForDress. Estas son tres configuraciones separadas; No existe un fijador universal para propiedades arbitrarias.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="entry-api-uo-set-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El valor de la cadena se convierte primero a TryStr2Int con fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. Set no busca objetos y no se cambia de ropa.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-set-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**Parámetros:** `name` (String), `value` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ES-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](ES-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](ES-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="entry-api-uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**Parámetros:** `name` (String), `value` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ES-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ES-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarextparams"></a>

[Українська](UO-Commands-26#entry-api-uo-setarextparams) · [Русский](RU-UO-Commands-27#entry-api-uo-setarextparams) · [English](EN-UO-Commands-21#entry-api-uo-setarextparams) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarextparams) · [Français](FR-UO-Commands-22#entry-api-uo-setarextparams) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarextparams) · [Español](ES-UO-Commands-22#entry-api-uo-setarextparams) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarextparams) · [日本語](JA-UO-Commands-24#entry-api-uo-setarextparams) · [한국어](KO-UO-Commands-23#entry-api-uo-setarextparams)

<a name="entry-api-uo-setarextparams-uosetarextparams"></a>
## UO.SetARExtParams

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setarextparams-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? shardName);
void UO.SetARExtParams(object? shardName, object? charName);
void UO.SetARExtParams(object? shardName, object? charName, object? useAtEveryConnect);
```

Especifica un servidor de la lista de fragmentos y un carácter para el inicio de sesión posterior. Útil cuando un determinado personaje de la misma cuenta necesita volver a conectar el script.

<a name="entry-api-uo-setarextparams-parámetros"></a>
### Parámetros

- `shardName`: nombre para mostrar opcional del servidor de la lista de inicio de sesión, no IP ni puerto. El ShardName actual toma un valor vacío o faltante. Se eliminan los espacios en blanco alrededor de los bordes.
- `charName`: nombre opcional de un personaje de cuenta existente. Un valor vacío o faltante toma el nombre self si se conoce. Este es el nombre, no el número de ranura o serial; un nombre que no esté vacío tiene prioridad sobre un espacio de perfil.
- `useAtEveryConnect` - Bandera opcional: false/0 por defecto - selección única; true/1 u otro número entero distinto de cero: guarde la selección para futuros inicios de sesión en esta sesión.

<a name="entry-api-uo-setarextparams-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Esto configura la siguiente entrada, no confirma la conexión o existencia del personaje.

<a name="entry-api-uo-setarextparams-comportamiento"></a>
### Comportamiento

- En el administrador, los nonces se guardan en intentos fallidos de red y solo se consumen después de ingresar al mundo. La siguiente conexión vuelve a la configuración del perfil. Una elección persistente dura hasta que finaliza una nueva configuración o el propietario de la sesión; El archivo de perfil del administrador no se sobrescribe. La nueva configuración durante el inicio de sesión se aplica al siguiente inicio de sesión y no se pierde cuando se completa el actual.
- En un cliente gráfico independiente, el servidor se guarda como LastServerName, el carácter se guarda como LastCharacterManager. Después de un inicio de sesión exitoso, el personaje también se convierte en el último utilizado: la desechabilidad no significa un retorno automático al personaje anterior. La anulación permanente vive en el proceso actual.
- El comando en sí no habilita la reconexión automática y no interrumpe la conexión. Para hacer esto, use SetARStatus, Connect y Disconnect por separado. Los nombres deben estar presentes en las listas de servidores; la comparación no distingue entre mayúsculas y minúsculas. Si la entrada automática de caracteres está desactivada en el administrador, la selección manual permanece. Es posible que no se conozca el nombre sin conexión self: especifique los nombres explícitamente. El comando no cambia la cuenta, contraseña, IP, puerto y cifrado; Los valores vacíos sin un nombre actual disponible no borran la selección establecida previamente.

<a name="entry-api-uo-setarextparams-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setarextparams-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetARExtParams");
UO.SetARExtParams("", "", true);
```

<a name="entry-api-uo-setarextparams-1-setarextparams---1---guión-directo"></a>
#### 1. SetARExtParams - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo sólo funciona en línea. Las dos líneas vacías toman los nombres actuales; true los guarda para inicios de sesión repetidos, SetARStatus(true) habilita la política de reconexión automática. No hay reconexión inmediata.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setarextparams-2-setarextparams--2--función-de-secuencia-de-comandos"></a>
#### 2. SetARExtParams — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El segundo ejemplo selecciona Carácter de ejemplo solo si este nombre está en el GetCharsListForShard real. La matriz está indexada con 0; ToLowerInvariant compara nombres sin distinguir entre mayúsculas y minúsculas. false significa una entrada exitosa; después de la configuración, se habilita la reconexión automática y se llama a Disconnect. Reemplaza el nombre por el tuyo. Si no hay ningún nombre, la conexión se conserva. La pausa automática puede retrasar el regreso hasta que se restablezca la conexión.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setarextparams-3-setarextparams---3---clase-de-escenario"></a>
#### 3. SetARExtParams - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El tercer ejemplo se inicia desde un script en ejecución sin conexión. El fragmento de ejemplo y el carácter de ejemplo se especifican explícitamente; reemplácelos con nombres reales. true guarda la selección, false en SetARStatus desactiva las repeticiones automáticas, Connect solicita una entrada. Necesita los detalles de su cuenta guardada. Connect no espera a que el mundo esté preparado; Un script pausado automáticamente no llegará a estas líneas sin continuar.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarextparams-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setarextparams-uosetarextparams--uosetarextparams"></a>
#### `UO.SetARExtParams()` — `UO.SetARExtParams()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ES-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname--uosetarextparamsany"></a>
#### `UO.SetARExtParams(shardName)` — `UO.SetARExtParams(Any)`

**Parámetros:** `shardName` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ES-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname--uosetarextparamsanyany"></a>
#### `UO.SetARExtParams(shardName, charName)` — `UO.SetARExtParams(Any,Any)`

**Parámetros:** `shardName` (Any), `charName` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ES-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname-useateveryconnect--uosetarextparamsanyanyany"></a>
#### `UO.SetARExtParams(shardName, charName, useAtEveryConnect)` — `UO.SetARExtParams(Any,Any,Any)`

**Parámetros:** `shardName` (Any), `charName` (Any), `useAtEveryConnect` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ES-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarstatus"></a>

[Українська](UO-Commands-26#entry-api-uo-setarstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setarstatus) · [English](EN-UO-Commands-21#entry-api-uo-setarstatus) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarstatus) · [Français](FR-UO-Commands-22#entry-api-uo-setarstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setarstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarstatus) · [日本語](JA-UO-Commands-24#entry-api-uo-setarstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setarstatus)

<a name="entry-api-uo-setarstatus-uosetarstatus"></a>
## UO.SetARStatus

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setarstatus-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetARStatus(object? value);
```

Activa o desactiva la reconexión automática.

<a name="entry-api-uo-setarstatus-parámetros"></a>
### Parámetros

- `value` - 0 se apaga; cualquier número entero distinto de cero incluye.

<a name="entry-api-uo-setarstatus-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setarstatus-comportamiento"></a>
### Comportamiento

- Puente.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como habilitado != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.
- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

<a name="entry-api-uo-setarstatus-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setarstatus-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetARStatus");
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Activa o desactiva la reconexión automática.

```csharp
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como habilitado != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="entry-api-uo-setarstatus-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarstatus-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setarstatus-uosetarstatusvalue--uosetarstatusany"></a>
#### `UO.SetARStatus(value)` — `UO.SetARStatus(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c6ffe5e0aa185b36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](ES-Runtime-Helpers-C#helper-ccaa8e29ddc5215f): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarm"></a>

[Українська](UO-Commands-26#entry-api-uo-setarm) · [Русский](RU-UO-Commands-27#entry-api-uo-setarm) · [English](EN-UO-Commands-21#entry-api-uo-setarm) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarm) · [Français](FR-UO-Commands-23#entry-api-uo-setarm) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarm) · [Español](ES-UO-Commands-22#entry-api-uo-setarm) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [日本語](JA-UO-Commands-24#entry-api-uo-setarm) · [한국어](KO-UO-Commands-23#entry-api-uo-setarm)

<a name="entry-api-uo-setarm-uosetarm"></a>
## UO.SetArm

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setarm-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetArm(object? name);
```

Recuerda el arma y el escudo actuales en un conjunto con nombre.

<a name="entry-api-uo-setarm-parámetros"></a>
### Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

<a name="entry-api-uo-setarm-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

<a name="entry-api-uo-setarm-comportamiento"></a>
### Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- [UO.SetDress](ES-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](ES-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ES-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](ES-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed)
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setarm-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setarm-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetArm");
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-1-uso-directo---guión-directo"></a>
#### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- La foto está tomada ahora, cuando ya se han puesto las cosas necesarias. El desafío no equipa elementos de la mochila.

```csharp
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-2-nombres-y-modo-de-consulta-función-de-secuencia-de-comandos"></a>
#### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El mismo nombre se utiliza en diferentes repositorios. SetDress() también almacena el conjunto sin nombre por separado; no es una selección de un nombre previamente grabado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="entry-api-uo-setarm-3-script-auxiliar-completo---clase-de-script"></a>
#### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- SaveIfReady comprueba la capa de control: 3 - zapatos para ropa, 1 - mano derecha para armas. Si está vacío, la instantánea no se sobrescribe. El 1/0 devuelto pertenece al ayudante, no a SetDress/SetArm.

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
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarm-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setarm-uosetarmname--uosetarmstring"></a>
#### `UO.SetArm(name)` — `UO.SetArm(String)`

**Parámetros:** `name` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetArm`](ES-Runtime-Helpers-6#helper-6bf1c344a711cfab).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](ES-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, armSets, weaponLayers, "Arm set.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setautobuydelay"></a>

<a name="entry-api-uo-setautobuydelay-uo-setautobuydelay"></a>
<a name="entry-api-uo-setautobuydelay-uosetautobuydelay"></a>
## UO.SetAutoBuyDelay

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-setautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="entry-api-uo-setautobuydelay-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetAutoBuyDelay(object? value);
```

<a name="entry-api-uo-setautobuydelay-finalidad"></a>
### Finalidad

retraso de las compras automáticas.

<a name="entry-api-uo-setautobuydelay-parámetros"></a>
### Parámetros

`value` — retraso de las compras automáticas. milisegundos. `0…65535`.

<a name="entry-api-uo-setautobuydelay-valor-devuelto"></a>
### Valor devuelto

`void`.

Valor inicial: `3`.

<a name="entry-api-uo-setautobuydelay-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setautobuydelay-comportamiento-real"></a>
### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-setautobuydelay-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-setautobuydelay-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SetAutoBuyDelay 0
```


<a name="entry-api-uo-setautoselldelay"></a>

<a name="entry-api-uo-setautoselldelay-uo-setautoselldelay"></a>
<a name="entry-api-uo-setautoselldelay-uosetautoselldelay"></a>
## UO.SetAutoSellDelay

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-setautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="entry-api-uo-setautoselldelay-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetAutoSellDelay(object? value);
```

<a name="entry-api-uo-setautoselldelay-finalidad"></a>
### Finalidad

retraso de las ventas automáticas.

<a name="entry-api-uo-setautoselldelay-parámetros"></a>
### Parámetros

`value` — retraso de las ventas automáticas. milisegundos. `0…65535`.

<a name="entry-api-uo-setautoselldelay-valor-devuelto"></a>
### Valor devuelto

`void`.

Valor inicial: `3`.

<a name="entry-api-uo-setautoselldelay-ámbito"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setautoselldelay-comportamiento-real"></a>
### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="entry-api-uo-setautoselldelay-ejemplos-independientes"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-setautoselldelay-en-el-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SetAutoSellDelay 0
```


<a name="entry-api-uo-setbadlocation"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadlocation) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadlocation) · [English](EN-UO-Commands-21#entry-api-uo-setbadlocation) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadlocation) · [Français](FR-UO-Commands-23#entry-api-uo-setbadlocation) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadlocation) · [Español](ES-UO-Commands-22#entry-api-uo-setbadlocation) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadlocation) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadlocation) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadlocation)

<a name="entry-api-uo-setbadlocation-uosetbadlocation"></a>
## UO.SetBadLocation

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setbadlocation-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetBadLocation(object? x, object? y);
```

Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, MoveXYZ y solicita GetPathArray/GetPathArray3D.

<a name="entry-api-uo-setbadlocation-parámetros"></a>
### Parámetros

- `x` — Mundo X de celda excluida.
- `y` — Mundo Y de celda excluida.

<a name="entry-api-uo-setbadlocation-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="entry-api-uo-setbadlocation-comportamiento"></a>
### Comportamiento

- La clave consta de X/Y, sin mapa y Z. Las coordenadas deben ser números enteros dentro de 0..65535; salirse del rango provoca un error de secuencia de comandos.
- Las prohibiciones se aplican al tiempo de ejecución del script de llamada. La nueva ruta o solicitud recibe una instantánea de la misma. Una ruta que ya se está ejecutando guarda su instantánea, incluido el recálculo interno. Después de cambiar la lista, comience una nueva ruta.
- Esto no es un cambio de mapa: el movimiento manual normal y otras rutas en tiempo de ejecución no reciben esta prohibición. Puedes abandonar el cuadrado original, incluso si está marcado como prohibido.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setbadlocation-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setbadlocation-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="entry-api-uo-setbadlocation-1-excluir-la-celda-vecina-del-cálculo-secuencia-de-comandos-directa"></a>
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

<a name="entry-api-uo-setbadlocation-2-agregar-dos-celdas---función-de-script"></a>
#### 2. Agregar dos celdas - función de script

**Parámetros y flujo de ejecución:**

- Cada llamada agrega un par X/Y.
- La repetición de un par no crea una segunda prohibición separada; Z no es un parámetro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="entry-api-uo-setbadlocation-3-establecer-un-obstáculo-conocido-en-una-celda-adyacente---clase-de-escenario"></a>
#### 3. Establecer un obstáculo conocido en una celda adyacente - clase de escenario

**Parámetros y flujo de ejecución:**

- Reemplace las coordenadas con una celda realmente intransitable. El comando configura datos de ruta local y no crea un objeto en el mundo.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadlocation-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**Parámetros:** `x` (Any), `y` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1f983c64867d67ed).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setbadobject"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadobject) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadobject) · [English](EN-UO-Commands-21#entry-api-uo-setbadobject) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadobject) · [Français](FR-UO-Commands-23#entry-api-uo-setbadobject) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadobject) · [Español](ES-UO-Commands-22#entry-api-uo-setbadobject) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadobject) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadobject) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadobject)

<a name="entry-api-uo-setbadobject-uosetbadobject"></a>
## UO.SetBadObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setbadobject-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.

<a name="entry-api-uo-setbadobject-parámetros"></a>
### Parámetros

- `objType` - Gráfico/type del artículo, 0...65535. 0xFFFF o -1 permite cualquier tipo. Este no es un caso específico de serial.
- `color` — Tono del elemento, 0...65535. 0xFFFF o -1 permite cualquier color; 0 significa exactamente hue 0.
- `radius` — Radio en celdas, 0...255 inclusive. 0 excluye una celda de elemento. R excluye el cuadrado max(abs(dx),abs(dy)) <= R a su alrededor, incluidas las celdas diagonales.

<a name="entry-api-uo-setbadobject-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="entry-api-uo-setbadobject-comportamiento"></a>
### Comportamiento

- Se requieren parámetros. Un rango inadecuado provoca un error de secuencia de comandos en lugar de un truncamiento silencioso del número.
- Las reglas se acumulan en el tiempo de ejecución actual. Las reglas de coincidencia se combinan: el radio más grande se aplica a un elemento. ClearBadObjectList elimina todas estas reglas.
- Se tienen en cuenta los elementos dinámicos cargados con Container=0, incluidas las puertas accesibles al cliente. Este filtro no selecciona los elementos dentro de contenedores, NPC y la estática del mapa. Para caracteres use avoidMobiles, para celdas individuales use SetBadLocation.
- Cuando inicia MoveXY/MoveXYZ o GetPathArray/GetPathArray3D, se crea una instantánea de las reglas y posiciones de los elementos. Otros cambios en el mundo y la lista no cambian esta instantánea; un nuevo lanzamiento recibe nuevos datos.
- El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen un límite Z separado.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setbadobject-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setbadobject-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="entry-api-uo-setbadobject-2-verificar-ruta-con-color-exacto-sin-movimiento---función-de-script"></a>
#### 2. Verificar ruta con color exacto sin movimiento - función de script

**Parámetros y flujo de ejecución:**

- Color=0x0044 selecciona solo ese hue, y Radius=0 excluye solo la celda ocupada por el elemento. ClearBadObjectList elimina las reglas de tipo y color anteriores.
- GetPathArray devuelve las entradas [x,y,z], incluido el origen. Una matriz vacía significa que no existe una ruta completa dadas las restricciones actuales. El personaje permanece en su lugar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadobject-3-excluir-temporalmente-celdas-de-cualquier-objeto-del-mundo---clase-de-script"></a>
#### 3. Excluir temporalmente celdas de cualquier objeto del mundo - clase de script

**Parámetros y flujo de ejecución:**

- ObjType=-1 y Color=-1 son comodines. Radius=0 excluye las celdas de todos los elementos del mundo cargados, pero no NPC ni el contenido de las bolsas.
- La limpieza se aplica a solicitudes futuras. La ruta ya recibida se guarda; Este es un conjunto de coordenadas, no la ruta activa.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadobject-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**Parámetros:** `objType` (Any), `color` (Any), `radius` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c95131d0d6e60f0d).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcatchbag"></a>

[Українська](UO-Commands-27#entry-api-uo-setcatchbag) · [Русский](RU-UO-Commands-27#entry-api-uo-setcatchbag) · [English](EN-UO-Commands-21#entry-api-uo-setcatchbag) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcatchbag) · [Français](FR-UO-Commands-23#entry-api-uo-setcatchbag) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcatchbag) · [Español](ES-UO-Commands-22#entry-api-uo-setcatchbag) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcatchbag) · [日本語](JA-UO-Commands-24#entry-api-uo-setcatchbag) · [한국어](KO-UO-Commands-23#entry-api-uo-setcatchbag)

<a name="entry-api-uo-setcatchbag-uosetcatchbag"></a>
## UO.SetCatchBag

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setcatchbag-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="entry-api-uo-setcatchbag-parámetros"></a>
### Parámetros

- `container` — Serie del contenedor, su nombre guardado, "backpack" o "my". 0 desasigna. Sin argumentos, se utiliza lastobject: el último objeto aplicado, no restablecido. Si el nombre no resulta positivo serial, se elimina la asignación. La instalación en sí no verifica la disponibilidad del servidor ni la idoneidad del objeto para la migración.

<a name="entry-api-uo-setcatchbag-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No puede usar var resultado = UO.SetCatchBag(...), si UO.SetCatchBag(...), ni esperar el número 1 como confirmación. El movimiento real se realiza mediante un comando independiente, por ejemplo Grab.

<a name="entry-api-uo-setcatchbag-comportamiento"></a>
### Comportamiento

- UO.SetCatchBag() y UO.SetReceivingContainer() tienen valores de forma diferentes sin argumentos: el primero toma lastobject, el segundo restablece el contenedor.
- Restablecimiento explícito: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() o UO.SetCatchBag(0). Después del reinicio, Grab usa su mochila sin una tarea separada.
- Tener instalado el serial no significa que el servidor permitirá colocar el artículo allí. La distancia, la existencia y la disponibilidad se comprueban durante el propio traslado.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setcatchbag-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setcatchbag-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="entry-api-uo-setcatchbag-1-asigna-explícitamente-tu-mochila---guión-directo"></a>
#### 1. Asigna explícitamente tu mochila - guión directo

**Parámetros y flujo de ejecución:**

- El parámetro de contenedor único recibe la cadena "backpack". El tiempo de ejecución lo permite en serial de tu mochila.
- La llamada se escribe en una línea separada sin resultado var porque devuelve Unidad. El mensaje Print describe la configuración y no confirma la transferencia del artículo.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="entry-api-uo-setcatchbag-2-seleccionar-el-último-contenedor-usado---función-de-script"></a>
#### 2. Seleccionar el último contenedor usado - función de script

**Parámetros y flujo de ejecución:**

- Esta sobrecarga no tiene parámetros: internamente se utiliza el nombre lastobject.
- Los paréntesis vacíos no significan restablecer. Preseleccione el contenedor apropiado simplemente haciendo doble clic. La disponibilidad de bolsas para su transporte real depende del estado actual del juego.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="entry-api-uo-setcatchbag-3-establezca-un-serial-específico-y-luego-devuelva-el-destino-predeterminado-clase-de-script"></a>
#### 3. Establezca un serial específico y luego devuelva el destino predeterminado: clase de script

**Parámetros y flujo de ejecución:**

- En la primera llamada, contenedor=bolsa contiene la cadena hexadecimal serial. 0x40001234 es un ejemplo, debes reemplazarlo con tu propio valor.
- En la segunda llamada, contenedor=0 lo desasigna. Los siguientes Grab sin un contenedor explícito usan una mochila.
- El reinicio se encuentra después del bloque de acarreo previsto. Configurar y restablecer no devuelven ningún resultado y no mueven elementos por sí solos.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcatchbag-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="entry-api-uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**Parámetros:** `container` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setclassmask"></a>

[Українська](UO-Commands-27#entry-api-uo-setclassmask) · [Русский](RU-UO-Commands-27#entry-api-uo-setclassmask) · [English](EN-UO-Commands-21#entry-api-uo-setclassmask) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setclassmask) · [Français](FR-UO-Commands-23#entry-api-uo-setclassmask) · [Italiano](IT-UO-Commands-22#entry-api-uo-setclassmask) · [Español](ES-UO-Commands-22#entry-api-uo-setclassmask) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setclassmask) · [日本語](JA-UO-Commands-24#entry-api-uo-setclassmask) · [한국어](KO-UO-Commands-23#entry-api-uo-setclassmask)

<a name="entry-api-uo-setclassmask-uosetclassmask"></a>
## UO.SetClassMask

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setclassmask-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

Crea o reemplaza una clase de equipo personalizada para classMask en UO.AttackNearest. Eliges un nombre y graphic/type cosas; No se requieren títulos de trabajo incorporados.

<a name="entry-api-uo-setclassmask-parámetros"></a>
### Parámetros

- `name`: una cadena no vacía con su nombre, por ejemplo "DTMH", "my_group", "archer_with_shield". El caso no es importante, se eliminan los espacios alrededor de los bordes. | , ; prohibido: estos son separadores de prioridad. any/all/-1 están reservados para deshabilitar el filtro.
- `required` — Un type, una serie plana de alternativas o una serie de grupos obligatorios. Cada grupo es type o una matriz plana. Necesitas al menos una cosa de cada grupo; No se permiten grupos requeridos vacíos. Cada type es una int/numérica/cadena hexadecimal 1..65534. No se acepta anidar a mayor profundidad que una serie de grupos. Estas son cosas graphic, no caracteres serial ni body.
- `forbidden`: type opcional o matriz plana de tipos ilegales. Por defecto, no hay artículos prohibidos; También se permite una matriz vacía. Si se usa alguno de estos artículos, la regla no coincide. Los mismos límites 1..65534; -1/cualquiera no se aceptan aquí. Es imposible prohibir por completo todas las alternativas a un grupo obligatorio.

<a name="entry-api-uo-setclassmask-valor-devuelto"></a>
### Valor devuelto

int 1: la regla ha sido verificada y registrada. Un tipo/nombre/grupo requerido vacío/inconsistencia no válido provoca un error de secuencia de comandos, que puede detectarse mediante try/CATCH; se mantiene la regla anterior. No devuelve serial ni caracteres encontrados, y no inicia un ataque.

<a name="entry-api-uo-setclassmask-comportamiento"></a>
### Comportamiento

- El nombre es una etiqueta personalizada, no una profesión de servidor. Puedes llamar a la regla DTMH, my_group o cualquier otra palabra. El motor no determina las habilidades/clase en el servidor por el nombre del personaje.
- En caso necesario, un type o una matriz plana significa al menos una cosa de la lista. Una variedad de grupos significa: necesitas al menos una cosa de CADA grupo. Por ejemplo, [cuero, duelas] requiere cuero Y un bastón. Este es un conjunto de alternativas y no un requisito para usar todo el guardarropa enumerado.
- Cualquier artículo usado de prohibido excluye al personaje de esta regla, incluso si se cumplen las requeridas. El cuero más una cadena prohibida no pasa la regla del cuero. Se siguen poniendo a prueba otras reglas.
- Solo se cuentan los artículos cargados que se usan en las capas 1..24, excepto la mochila 21. El contenido de la mochila/cofre, la montura 25, el cargador 26...28 y el banco 29 no se consideran ropa. Compara graphic/type; Las cosas serial, nombre y hue no se utilizan aquí.
- La lista no coincide sin el equipo adecuado cargado. La ausencia de un artículo prohibido en los datos locales no prueba su ausencia en el servidor si el servidor aún no ha enviado el equipo. El cliente no adivina datos ocultos.
- Las reglas pertenecen a un script en tiempo de ejecución, incluidas sus funciones e Incluye; no se transfieren a otros lanzamientos independientes y no se guardan en el perfil. Al comenzar de nuevo, defínalos nuevamente, por ejemplo mediante el procedimiento de configuración general. Un SetClassMask repetido reemplaza la regla con el mismo nombre, solo después de que los nuevos datos se hayan verificado por completo.
- Las matrices se copian durante el registro. Cambiar la matriz original no cambia la regla: repita SetClassMask. Varias reglas de coincidencia se resuelven según el orden de los nombres en classMask. No hay mesas de ropa para servidores estándar.

<a name="entry-api-uo-setclassmask-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setclassmask-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-setclassmask-1-dtmh-tu-propia-piel-sin-cadena---guión-directo"></a>
#### 1. DTMH: tu propia piel sin cadena - guión directo

**Parámetros y flujo de ejecución:**

- DTMH - solo tu nombre. Los valores en myLeather/forbiddenChain son ejemplos: reemplace/complemente con el graphic real de su servidor. Una lista plana significa OR, no un conjunto completo.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-2-tus-nombres-tus-cosas-y-el-orden-de-ataque-una-función-del-guión"></a>
#### 2. Tus nombres, tus cosas y el orden de ataque: una función del guión

**Parámetros y flujo de ejecución:**

- DTMH se selecciona primero; solo si no hay DTMH adecuados - pesado, entonces cazador. DTMH en las celdas 10 tiene prioridad sobre el pesado en las celdas 2. Para invertir el orden, cambie la línea classMask. De los dos DTMH, se selecciona el más cercano.
- Gear es una función de usuario completamente reducida C#, no un comando separado UO. Las dos matrices en Gear (cuero, duelas) forman dos grupos requeridos. Agregar un tipo al cuero amplía las alternativas; No requiere usar dos prendas de cuero.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var notoriety = "5|6";
    var distance = 12;
    var body = -1;
    var maxZ = 8;
    dynamic nearest = true;
    var color = -1;
    var classMask = "DTMH|тяжёлый|охотник";
    dynamic aliveOnly = true;
    dynamic visibleOnly = true;
    var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
    if (Truth(enemy == 0))
    {
        UO.Print("No matching enemy; no attack sent");
        return null;
    }

    UO.AddObject("selected_enemy", enemy);
    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-3-conjunto-completo-de-tipos-requeridos-mediante-declaración-de-variables-clase-de-script"></a>
#### 3. Conjunto completo de tipos requeridos mediante declaración de variables: clase de script

**Parámetros y flujo de ejecución:**

- declarar la variable requerida[1] crea dos elementos con índices 0 y 1. Los dos grupos anidados requieren torso Y arma; plano [torsoType,weaponType] significaría torso O arma.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-setclassmask-4-cambiarse-de-ropa-por-regla-antes-del-próximo-ataque---guión-directo"></a>
#### 4. Cambiarse de ropa por regla antes del próximo ataque - guión directo

**Parámetros y flujo de ejecución:**

- La reinscripción reemplaza una copia de la regla. El nombre anterior sigue siendo el mismo, por lo que no es necesario volver a escribir la línea de prioridad.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setclassmask-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**Parámetros:** `name` (Any), `required` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ES-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ES-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**Parámetros:** `name` (Any), `required` (Any), `forbidden` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ES-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ES-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcontextmenuhook"></a>

[Українська](UO-Commands-27#entry-api-uo-setcontextmenuhook) · [Русский](RU-UO-Commands-27#entry-api-uo-setcontextmenuhook) · [English](EN-UO-Commands-21#entry-api-uo-setcontextmenuhook) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Français](FR-UO-Commands-23#entry-api-uo-setcontextmenuhook) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Español](ES-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcontextmenuhook) · [日本語](JA-UO-Commands-24#entry-api-uo-setcontextmenuhook) · [한국어](KO-UO-Commands-23#entry-api-uo-setcontextmenuhook)

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhook"></a>
## UO.SetContextMenuHook

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setcontextmenuhook-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

Registra una selección única de un elemento del menú contextual.

<a name="entry-api-uo-setcontextmenuhook-parámetros"></a>
### Parámetros

- `menuID` — Serie del objeto de menú, reducida a uint; 0 se adapta a cualquier serial. Esto no es un servidor gump ID.
- `entryNumber` — Índice de punto cero; un valor negativo desactiva el enlace de contexto pendiente. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="entry-api-uo-setcontextmenuhook-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setcontextmenuhook-comportamiento"></a>
### Comportamiento

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.
- Si SelectBadNewbieItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

<a name="entry-api-uo-setcontextmenuhook-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setcontextmenuhook-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Registra una selección única de un elemento del menú contextual.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="entry-api-uo-setcontextmenuhook-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si SelectBadNewbieItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcontextmenuhook-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**Parámetros:** `menuID` (Any), `entryNumber` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-74c7c5f8331e76b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](ES-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdefault"></a>

[Українська](UO-Commands-27#entry-api-uo-setdefault) · [Русский](RU-UO-Commands-27#entry-api-uo-setdefault) · [English](EN-UO-Commands-21#entry-api-uo-setdefault) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdefault) · [Français](FR-UO-Commands-23#entry-api-uo-setdefault) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdefault) · [Español](ES-UO-Commands-22#entry-api-uo-setdefault) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdefault) · [日本語](JA-UO-Commands-24#entry-api-uo-setdefault) · [한국어](KO-UO-Commands-23#entry-api-uo-setdefault)

<a name="entry-api-uo-setdefault-uosetdefault"></a>
## UO.SetDefault

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setdefault-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetDefault(object? name, object? @object);
```

Guarda el alias serial nombrado en el estado de tiempo de ejecución.

<a name="entry-api-uo-setdefault-parámetros"></a>
### Parámetros

- `name`: alias del nombre como texto, el caso maneja el diccionario de objetos.
- `object` — Serie/alias vía Arg/GetObject. El nombre y el serial vienen en ese orden.

<a name="entry-api-uo-setdefault-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setdefault-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; No se comprueba la existencia de serial.
- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones a los valores predeterminados. En llamadas posteriores, el alias se resuelve nuevamente.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setdefault-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setdefault-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda el alias serial nombrado en el estado de tiempo de ejecución.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; No se comprueba la existencia de serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="entry-api-uo-setdefault-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones a los valores predeterminados. En llamadas posteriores, el alias se resuelve nuevamente.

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
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdefault-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Parámetros:** `name` (Any), `object` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ES-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdress"></a>

[Українська](UO-Commands-27#entry-api-uo-setdress) · [Русский](RU-UO-Commands-27#entry-api-uo-setdress) · [English](EN-UO-Commands-21#entry-api-uo-setdress) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdress) · [Français](FR-UO-Commands-23#entry-api-uo-setdress) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdress) · [Español](ES-UO-Commands-22#entry-api-uo-setdress) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [日本語](JA-UO-Commands-24#entry-api-uo-setdress) · [한국어](KO-UO-Commands-23#entry-api-uo-setdress)

<a name="entry-api-uo-setdress-uosetdress"></a>
## UO.SetDress

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setdress-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetDress();
void UO.SetDress(object? name);
```

Recuerda ropa y armaduras actualmente usadas para su posterior restauración.

<a name="entry-api-uo-setdress-parámetros"></a>
### Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

<a name="entry-api-uo-setdress-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

<a name="entry-api-uo-setdress-comportamiento"></a>
### Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- [UO.SetDress](ES-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](ES-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ES-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](ES-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ES-UO-Commands-05#entry-api-uo-dressspeed)
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setdress-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setdress-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetDress");
UO.SetDress();
```

<a name="entry-api-uo-setdress-1-uso-directo---guión-directo"></a>
#### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- La foto está tomada ahora, cuando ya se han puesto las cosas necesarias. El desafío no equipa elementos de la mochila.

```csharp
UO.SetDress("travel");
```

<a name="entry-api-uo-setdress-2-nombres-y-modo-de-consulta-función-de-secuencia-de-comandos"></a>
#### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El mismo nombre se utiliza en diferentes repositorios. SetDress() también almacena el conjunto sin nombre por separado; no es una selección de un nombre previamente grabado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="entry-api-uo-setdress-3-script-auxiliar-completo---clase-de-script"></a>
#### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- SaveIfReady comprueba la capa de control: 3 - zapatos para ropa, 1 - mano derecha para armas. Si está vacío, la instantánea no se sobrescribe. El 1/0 devuelto pertenece al ayudante, no a SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdress-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setdress-uosetdress--uosetdress"></a>
#### `UO.SetDress()` — `UO.SetDress()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-14d3025f2415c2b5).
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](ES-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a name="entry-api-uo-setdress-uosetdressname--uosetdressstring"></a>
#### `UO.SetDress(name)` — `UO.SetDress(String)`

**Parámetros:** `name` (String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](ES-Runtime-Helpers-C#helper-c9f216be81e799dd).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](ES-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, dressSets, dressLayers, "Clothing set.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdressspeed"></a>

[Українська](UO-Commands-27#entry-api-uo-setdressspeed) · [Русский](RU-UO-Commands-27#entry-api-uo-setdressspeed) · [English](EN-UO-Commands-21#entry-api-uo-setdressspeed) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdressspeed) · [Français](FR-UO-Commands-23#entry-api-uo-setdressspeed) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdressspeed) · [Español](ES-UO-Commands-22#entry-api-uo-setdressspeed) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdressspeed) · [日本語](JA-UO-Commands-24#entry-api-uo-setdressspeed) · [한국어](KO-UO-Commands-23#entry-api-uo-setdressspeed)

<a name="entry-api-uo-setdressspeed-uosetdressspeed"></a>
## UO.SetDressSpeed

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setdressspeed-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetDressSpeed(object? delayms);
```

Establece una pausa entre las solicitudes de cambio de ropa.

<a name="entry-api-uo-setdressspeed-parámetros"></a>
### Parámetros

- `delayms` — int, milisegundos. El valor está limitado a 10..10000 inclusive.

<a name="entry-api-uo-setdressspeed-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setdressspeed-comportamiento"></a>
### Comportamiento

- SetDressSpeed guarda el estado.DressSpeed = max(10, min(10000, delayms)). Las operaciones de conjuntos guardados aprovechan esto; la velocidad de las acciones permitidas por el servidor no cambia.
- Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-setdressspeed-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setdressspeed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetDressSpeed");
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece una pausa entre las solicitudes de cambio de ropa.

```csharp
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- SetDressSpeed guarda el estado.DressSpeed = max(10, min(10000, delayms)). Las operaciones de conjuntos guardados aprovechan esto; la velocidad de las acciones permitidas por el servidor no cambia.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="entry-api-uo-setdressspeed-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdressspeed-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setdressspeed-uosetdressspeeddelayms--uosetdressspeedinteger"></a>
#### `UO.SetDressSpeed(delayms)` — `UO.SetDressSpeed(Integer)`

**Parámetros:** `delayms` (Integer)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ES-Runtime-Helpers-C#helper-c1620738aec3f638).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteasyuo"></a>

[Українська](UO-Commands-27#entry-api-uo-seteasyuo) · [Русский](RU-UO-Commands-27#entry-api-uo-seteasyuo) · [English](EN-UO-Commands-21#entry-api-uo-seteasyuo) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteasyuo) · [Français](FR-UO-Commands-23#entry-api-uo-seteasyuo) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteasyuo) · [Español](ES-UO-Commands-22#entry-api-uo-seteasyuo) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteasyuo) · [日本語](JA-UO-Commands-24#entry-api-uo-seteasyuo) · [한국어](KO-UO-Commands-23#entry-api-uo-seteasyuo)

<a name="entry-api-uo-seteasyuo-uoseteasyuo"></a>
## UO.SetEasyUO

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-seteasyuo-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Escribe un valor de cadena en el registro de Windows EasyUO.

<a name="entry-api-uo-seteasyuo-parámetros"></a>
### Parámetros

- `number`: número de valor int, formato double sin prefijo *.
- `value` — Texto a través de ToString; guardado como transmitido.

<a name="entry-api-uo-seteasyuo-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-seteasyuo-comportamiento"></a>
### Comportamiento

- En Windows, abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,valor,RegistryValueKind.string). En otros sistemas operativos muestra un mensaje y no lo graba.
- Esta es una entrada externa permanente en el registro del usuario actual, sin alcance del tiempo de ejecución global ni del serial del juego. Esta función no oculta los errores de acceso al registro.

<a name="entry-api-uo-seteasyuo-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-seteasyuo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Escribe un valor de cadena en el registro de Windows EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En Windows, abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,valor,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="entry-api-uo-seteasyuo-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esta es una entrada externa permanente en el registro del usuario actual, sin alcance del tiempo de ejecución global ni del serial del juego. Esta función no oculta los errores de acceso al registro.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteasyuo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Parámetros:** `number` (Any), `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](ES-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](ES-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setevent"></a>

[Українська](UO-Commands-27#entry-api-uo-setevent) · [Русский](RU-UO-Commands-27#entry-api-uo-setevent) · [English](EN-UO-Commands-21#entry-api-uo-setevent) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setevent) · [Français](FR-UO-Commands-23#entry-api-uo-setevent) · [Italiano](IT-UO-Commands-22#entry-api-uo-setevent) · [Español](ES-UO-Commands-22#entry-api-uo-setevent) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setevent) · [日本語](JA-UO-Commands-25#entry-api-uo-setevent) · [한국어](KO-UO-Commands-23#entry-api-uo-setevent)

<a name="entry-api-uo-setevent-uosetevent"></a>
## UO.SetEvent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setevent-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetEvent(object? name, object? stateValue);
void UO.SetEvent(object? name, object? stateValue, object? repeatOrHandler);
void UO.SetEvent(object? nameValue, object? stateValue, object? repeatValue, object? subNameValue);
```

Activa o desactiva el seguimiento de los cambios en el estado del personaje y te permite seleccionar una reacción única o repetida. Por ejemplo, puedes cancelar el objetivo restante una vez después de la muerte o recibir advertencias sobre baja resistencia. El controlador se especifica por separado de la condición; el script principal debería continuar ejecutándose UO.Wait.

<a name="entry-api-uo-setevent-parámetros"></a>
### Parámetros

- `name`: una cadena con uno de cinco nombres: ChangeHitPoints, ChangeMana, ChangeStamina, Muerte, SeeNewPlayer. El caso no es importante; el prefijo ev es aceptable, por ejemplo evChangeMana. Se eliminan los espacios en blanco alrededor de los bordes. No existe un catálogo numérico de eventos; un nombre arbitrario no crea un nuevo evento.
- `nameValue` — Mismo nombre de evento que el nombre; este es el nombre del primer parámetro en formato de cuatro argumentos, no un valor opcional.
- `stateValue` - true/1 activa la vigilancia, false/0 se da de baja. Pase valores booleanos sin comillas. En una conversión numérica, cualquier número entero distinto de cero incluye una observación. La desactivación no espera ni detiene un controlador que ya se está ejecutando.
- `repeatOrHandler` — El tercer argumento tiene dos propósitos. Una cadena no numérica y no vacía, como "OnManaChanged", especifica un controlador de repetición automática. Número/bool conjuntos se repiten únicamente: false/0 — una operación, true/1 — repetición; no se asigna ningún controlador en este formulario. La cadena "1" también es numérica y no es un nombre de procedimiento. Para un controlador único, utilice cuatro argumentos.
- `repeatValue` - En el formulario con cuatro argumentos: false/0 - elimina la suscripción después de la primera transición detectada, true/1 - déjala para los próximos cambios. Una suscripción única también se cancela cuando no se encuentra el controlador o el administrador rechaza su lanzamiento; No confunda la detección de un evento con la finalización exitosa de un procedimiento.

<a name="entry-api-uo-setevent-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada, sin resultado var = y sin comparación con true/1. Completar el registro no confirma que se haya encontrado, iniciado o que el servidor haya realizado alguna acción. Si el nombre del procedimiento no se encuentra en el evento, la llamada no se produce.

<a name="entry-api-uo-setevent-comportamiento"></a>
### Comportamiento

- Dos argumentos: false desactiva el evento; true implica observación repetida sin un guía. Cualquier procedimiento con un nombre coincidente no se sustituye automáticamente. Este formulario no arroja ningún resultado y no reemplaza la prueba HP/Mana/Dead.
- Los cuatro argumentos especifican explícitamente el nombre del evento, la habilitación, la repetición y el controlador. Ambos parámetros booleanos se escriben sin comillas. false/0 = one-shot: la suscripción se cancela después de la primera transición detectada, no después del final del controlador.
- El nuevo registro de un evento reemplaza su configuración anterior y recuerda el estado actual como un nuevo punto de referencia. Las suscripciones SetEvent y SetEventProc a un nombre normalizado dentro de un script utilizan un registro y no se acumulan.
- ChangeHitPoints compara el HP self actual con la instantánea anterior; desencadena tanto al perder como al recuperar la salud. ChangeMana y ChangeStamina reaccionan de manera similar en ambas direcciones. No se trata sólo de daño, consumo de maná o fatiga.
- La muerte se activa cuando se hace la transición vivo → muerto. Registrar un personaje ya muerto no llama inmediatamente al controlador; morir de nuevo después de la resurrección puede desencadenarlo nuevamente.
- SeeNewPlayer compara el conjunto de móviles descargados excluyendo 0 y self. El nombre no significa probar al jugador real: esto incluye a NPC y las criaturas. Uno o más serial nuevos por verificación provocan un intento de inicio. El regreso del mobile fallecido del conjunto cargado también puede considerarse una nueva aparición. ID no se pasa al controlador; los objetos necesarios deben encontrarse por separado.
- UO.Wait y WaitAsync dividen la espera en intervalos de hasta 25 ms y verifican si hay eventos después de cada uno; UO.Wait(0) también realiza la verificación. Se trata de sondear el estado disponible en lugar de interceptar cada paquete de red: es posible que se pierdan los cambios rápidos y las devoluciones entre comprobaciones. No hay un monitoreo constante en un ciclo de cálculo sin UO.Wait o después de que se haya completado el script principal.
- El nombre del controlador está preasociado con el delegado C# a través de RegisterRoutine. La devolución de llamada se ejecuta de forma asincrónica en esta sesión; una tarea no se superpone a sí misma. Una vez finalizado el guión principal, sus acciones adicionales están prohibidas.
- Una suscripción hace referencia a una instancia de un script en ejecución. Elimínelo en Main, que lo creó: el comando del mismo nombre dentro de un controlador iniciado por separado cambiará sus propias suscripciones. Dar de baja el registro no detiene un controlador que ya se está ejecutando. Utilice try/`finally` para una salida normal o un error manejable; Force Stop también detiene más sondeos de este script.
- Un nombre de evento desconocido que no esté vacío se rechaza con un mensaje del sistema al registrarse. Un nombre vacío no hace nada. La presencia de un controlador se comprueba sólo cuando se activa; Es mejor detectar un error en su nombre de antemano a través de SubExists y verificar el script en IDE.

En C# el controlador debe estar registrado explícitamente: RegisterRoutine("Handler", Handler). Los cambios en HP, maná y resistencia llegan a través de la cola de eventos nativa; Muerte y SeeNewPlayer se comparan con instantáneas del mundo local. Las suscripciones directas con argumentos están disponibles a través de SubscribeEvent("UO.JournalEntry", controlador) y nombres nativos similares. Todas las suscripciones se liberan cuando se completa o cancela esta ejecución.

<a name="entry-api-uo-setevent-archivos-c-cargados"></a>
### Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

<a name="entry-api-uo-setevent-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setevent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEvent("ChangeHitPoints", true, false, "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-setevent-1-cancelar-un-objetivo-incompleto-una-vez-después-de-la-muerte---guión-directo"></a>
#### 1. Cancelar un objetivo incompleto una vez después de la muerte - guión directo

**Parámetros y flujo de ejecución:**

- La observación dura ocho segundos. La muerte de un personaje ya muerto no llama al cuidador inmediatamente. En este ejemplo ya no se procesa el segundo evento de muerte después de la resurrección.
- El controlador verifica el cursor activo del objetivo en el momento de la ejecución y solo entonces llama a CancelTarget. En este ejemplo, una cola preparada sin un cursor activo no se cancela. El guión no resucita al personaje, no detiene todos los guiones y no finaliza Main. No ejecute el ejemplo si desea mantener el objetivo activo.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-2-advertencia-de-resistencia-repetida-formato-breve-función-de-secuencia-de-comandos"></a>
#### 2. Advertencia de resistencia repetida: formato breve: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 24 × 250 ms – seis segundos. 10 es nuestro umbral en el controlador, no el argumento adicional SetEvent. El aumento de resistencia también lo provoca el manejador, pero con un valor de 10 no se muestra el mensaje.
- true, "OnFatigue" es diferente de true, true: esta última opción especifica la repetición sin procedimiento. El script no aumenta la resistencia ni cambia la velocidad del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-3-alternar-controlador-de-maná-sin-acumular-suscripciones---clase-de-script"></a>
#### 3. Alternar controlador de maná sin acumular suscripciones - clase de script

**Parámetros y flujo de ejecución:**

- Durante los primeros dos segundos, cada cambio detectado activa OnManaLog. Durante los siguientes tres segundos, se utiliza OnLowMana. El registro de un segundo controlador no lo activa.
- La sustitución no interrumpe el antiguo procedimiento que ya está en marcha. Estos controladores cortos no utilizan variables locales principales. Si se prohíbe la imposición de procedimientos, el administrador puede rechazar el lanzamiento; para este modo, verifique Mana directamente en Principal.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setevent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setevent-uoseteventname-statevalue--uoseteventanyany"></a>
#### `UO.SetEvent(name, stateValue)` — `UO.SetEvent(Any,Any)`

**Parámetros:** `name` (Any), `stateValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```

<a name="entry-api-uo-setevent-uoseteventname-statevalue-repeatorhandler--uoseteventanyanyany"></a>
#### `UO.SetEvent(name, stateValue, repeatOrHandler)` — `UO.SetEvent(Any,Any,Any)`

**Parámetros:** `name` (Any), `stateValue` (Any), `repeatOrHandler` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-6#helper-6e981e93342a160d).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `repeatOrHandler.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(raw, out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)

        {

            string raw = repeatOrHandler.ToString() ?? string.Empty;

            if (!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _))

                SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler);

            else

                SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty));

        }
```

<a name="entry-api-uo-setevent-uoseteventnamevalue-statevalue-repeatvalue-subnamevalue--uoseteventanyanyanyany"></a>
#### `UO.SetEvent(nameValue, stateValue, repeatValue, subNameValue)` — `UO.SetEvent(Any,Any,Any,Any)`

**Parámetros:** `nameValue` (Any), `stateValue` (Any), `repeatValue` (Any), `subNameValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-B#helper-bdda263848663aa6).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`](ES-Runtime-Helpers-9#helper-9a7f589b32243acf): `NormalizeLegacyEventName(nameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`](ES-Runtime-Helpers-F#helper-faeff96fcf78e8f0): `IsSupportedLegacyEventName(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.")`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`](ES-Runtime-Helpers-3#helper-32a7e0e316faee7b): `NormalizeLegacyEventHandler(subNameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`](ES-Runtime-Helpers-D#helper-ddfeb819996655c4): `CaptureLegacyEventSnapshot(subscription)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)

        {

            string name = NormalizeLegacyEventName(nameValue.ToString());

            if (string.IsNullOrEmpty(name))

                return;



            bool enabled = NumberConversions.ToInt(stateValue) != 0;

            eventStates[name] = enabled ? 1 : 0;

            if (!enabled)

            {

                legacyEvents.Remove(name);

                return;

            }



            if (!IsSupportedLegacyEventName(name))

            {

                eventStates[name] = 0;

                legacyEvents.Remove(name);

                SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.");

                return;

            }



            var subscription = new LegacyEventSubscription

            {

                Name = name,

                Repeat = NumberConversions.ToInt(repeatValue) != 0,

                Handler = NormalizeLegacyEventHandler(subNameValue.ToString())

            };

            CaptureLegacyEventSnapshot(subscription);

            legacyEvents[name] = subscription;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteventproc"></a>

[Українська](UO-Commands-27#entry-api-uo-seteventproc) · [Русский](RU-UO-Commands-27#entry-api-uo-seteventproc) · [English](EN-UO-Commands-21#entry-api-uo-seteventproc) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteventproc) · [Français](FR-UO-Commands-23#entry-api-uo-seteventproc) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteventproc) · [Español](ES-UO-Commands-22#entry-api-uo-seteventproc) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteventproc) · [日本語](JA-UO-Commands-25#entry-api-uo-seteventproc) · [한국어](KO-UO-Commands-23#entry-api-uo-seteventproc)

<a name="entry-api-uo-seteventproc-uoseteventproc"></a>
## UO.SetEventProc

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-seteventproc-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetEventProc(object? eventname, object? procname);
```

Designa un procedimiento que el cliente ejecutará cuando cambie un estado observado: por ejemplo, cuando se pierde salud, cambia maná o aparece un nuevo mobile. Le permite separar la reacción del ciclo principal. El registro en sí no ejecuta nada: el script principal debe permanecer activo; C#: puntos de control, WaitAsync y UO.Wait manejan eventos.

<a name="entry-api-uo-seteventproc-parámetros"></a>
### Parámetros

- `eventname`: una cadena con uno de cinco nombres: ChangeHitPoints, ChangeMana, ChangeStamina, Muerte, SeeNewPlayer. El caso no es importante; el prefijo ev es aceptable, por ejemplo evChangeMana. Se eliminan los espacios en blanco alrededor de los bordes. No existe un catálogo numérico de eventos; un nombre arbitrario no crea un nuevo evento.

<a name="entry-api-uo-seteventproc-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada, sin resultado var = y sin comparación con true/1. Completar el registro no confirma que se haya encontrado, iniciado o que el servidor haya realizado alguna acción. Si el nombre del procedimiento no se encuentra en el evento, la llamada no se produce.

<a name="entry-api-uo-seteventproc-comportamiento"></a>
### Comportamiento

- Ambos argumentos son necesarios. La suscripción es recurrente: los nuevos cambios detectados provocan nuevos intentos de lanzamiento. En un script en ejecución, se asigna un controlador a un nombre de evento normalizado; el nuevo registro lo reemplaza y actualiza la instantánea inicial. SetEventProc(evento, "") se da de baja en el mismo script. Para una reacción única, utilice SetEvent(evento, true, false, "Handler").
- ChangeHitPoints compara el HP self actual con la instantánea anterior; desencadena tanto al perder como al recuperar la salud. ChangeMana y ChangeStamina reaccionan de manera similar en ambas direcciones. No se trata sólo de daño, consumo de maná o fatiga.
- La muerte se activa cuando se hace la transición vivo → muerto. Registrar un personaje ya muerto no llama inmediatamente al controlador; morir de nuevo después de la resurrección puede desencadenarlo nuevamente.
- SeeNewPlayer compara el conjunto de móviles descargados excluyendo 0 y self. El nombre no significa probar al jugador real: esto incluye a NPC y las criaturas. Uno o más serial nuevos por verificación provocan un intento de inicio. El regreso del mobile fallecido del conjunto cargado también puede considerarse una nueva aparición. ID no se pasa al controlador; los objetos necesarios deben encontrarse por separado.
- UO.Wait y WaitAsync dividen la espera en intervalos de hasta 25 ms y verifican si hay eventos después de cada uno; UO.Wait(0) también realiza la verificación. Se trata de sondear el estado disponible en lugar de interceptar cada paquete de red: es posible que se pierdan los cambios rápidos y las devoluciones entre comprobaciones. No hay un monitoreo constante en un ciclo de cálculo sin UO.Wait o después de que se haya completado el script principal.
- El nombre del controlador está preasociado con el delegado C# a través de RegisterRoutine. La devolución de llamada se ejecuta de forma asincrónica en esta sesión; una tarea no se superpone a sí misma. Una vez finalizado el guión principal, sus acciones adicionales están prohibidas.
- Una suscripción hace referencia a una instancia de un script en ejecución. Elimínelo en Main, que lo creó: el comando del mismo nombre dentro de un controlador iniciado por separado cambiará sus propias suscripciones. Dar de baja el registro no detiene un controlador que ya se está ejecutando. Utilice try/`finally` para una salida normal o un error manejable; Force Stop también detiene más sondeos de este script.
- Un nombre de evento desconocido que no esté vacío se rechaza con un mensaje del sistema al registrarse. Un nombre vacío no hace nada. La presencia de un controlador se comprueba sólo cuando se activa; Es mejor detectar un error en su nombre de antemano a través de SubExists y verificar el script en IDE.

En C# el controlador debe estar registrado explícitamente: RegisterRoutine("Handler", Handler). Los cambios en HP, maná y resistencia llegan a través de la cola de eventos nativa; Muerte y SeeNewPlayer se comparan con instantáneas del mundo local. Las suscripciones directas con argumentos están disponibles a través de SubscribeEvent("UO.JournalEntry", controlador) y nombres nativos similares. Todas las suscripciones se liberan cuando se completa o cancela esta ejecución.

<a name="entry-api-uo-seteventproc-archivos-c-cargados"></a>
### Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

<a name="entry-api-uo-seteventproc-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-seteventproc-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEventProc("ChangeHitPoints", "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-seteventproc-1-supervise-los-cambios-de-estado-durante-10-segundos-secuencia-de-comandos-directa"></a>
#### 1. Supervise los cambios de estado durante 10 segundos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- ChangeHitPoints observa HP de su personaje. OnHealthChanged: nombre del método debajo/arriba de Principal en el mismo archivo cargado. UO.Wait maneja eventos; un segundo argumento vacío desactiva la repetición.
- El cuidador sólo avisa y no selecciona automáticamente el tratamiento. Al cambiar HP 60 → 50 → 70 se realizan dos reacciones; Este no es un contador de visitas.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-2-monitorear-el-maná-y-la-resistencia-durante-la-preparación-es-una-función-del-script"></a>
#### 2. Monitorear el maná y la resistencia durante la preparación es una función del script.

**Parámetros y flujo de ejecución:**

- evChangeMana y ChangeMana son un evento. Hay dos suscripciones independientes y dos manejadores diferentes, no dos manejadores con el mismo nombre. Los umbrales 20 y 10 se pueden cambiar.
- La espera dura 5 segundos. También se detecta la recuperación de recursos, pero no emite una advertencia cuando el valor ya está por encima del umbral.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-3-observe-nuevos-móviles-luego-deshabilite-el-monitoreo---clase-de-script"></a>
#### 3. Observe nuevos móviles, luego deshabilite el monitoreo - clase de script

**Parámetros y flujo de ejecución:**

- SeeNewPlayer detecta la aparición de serial en el conjunto de móviles cargados, incluido NPC. Cargar cinco criaturas a la vez no garantiza cinco invocaciones.
- GetMobiles(): lectura separada del conjunto real, no ID del evento. Seleccionar un enemigo requiere condiciones explícitas; el ejemplo no ataca intencionalmente a nadie.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteventproc-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-seteventproc-uoseteventproceventname-procname--uoseteventprocanyany"></a>
#### `UO.SetEventProc(eventname, procname)` — `UO.SetEventProc(Any,Any)`

**Parámetros:** `eventname` (Any), `procname` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ES-Runtime-Helpers-2#helper-224030bee2c1a030).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-4467855f6896290e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setgump"></a>

[Українська](UO-Commands-27#entry-api-uo-setgump) · [Русский](RU-UO-Commands-27#entry-api-uo-setgump) · [English](EN-UO-Commands-21#entry-api-uo-setgump) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setgump) · [Français](FR-UO-Commands-23#entry-api-uo-setgump) · [Italiano](IT-UO-Commands-22#entry-api-uo-setgump) · [Español](ES-UO-Commands-22#entry-api-uo-setgump) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setgump) · [日本語](JA-UO-Commands-25#entry-api-uo-setgump) · [한국어](KO-UO-Commands-23#entry-api-uo-setgump)

<a name="entry-api-uo-setgump-uosetgump"></a>
## UO.SetGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setgump-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

Cambia el campo de un servidor existente.

<a name="entry-api-uo-setgump-parámetros"></a>
### Parámetros

- `gumpId`: solo formato de cuatro argumentos: serial/id o índice de gump cero. El formulario con tres usos -1 - el último gump seleccionado/.
- `identifier` — Cadena "casilla de verificación", "radio" o "entrada de texto", las mayúsculas y minúsculas no son importantes. Un nombre no admitido no cambia el campo.
- `key` - int: primer elemento LocalSerial/ID, luego índice cero entre elementos del tipo especificado. Ningún elemento: mensaje de error.
- `stateValue` — Para casilla de verificación/radio: "marcado", "true" no distingue entre mayúsculas y minúsculas o se reconoce distinto de cero int incluye; el otro se apaga. Para entrada de texto: todo el texto hasta ToString.

<a name="entry-api-uo-setgump-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setgump-comportamiento"></a>
### Comportamiento

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.
- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

<a name="entry-api-uo-setgump-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setgump-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="entry-api-uo-setgump-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia el campo de un servidor existente.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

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
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setgump-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**Parámetros:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](ES-Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ES-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="entry-api-uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**Parámetros:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](ES-Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ES-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setjournalline"></a>

[Українська](UO-Commands-27#entry-api-uo-setjournalline) · [Русский](RU-UO-Commands-27#entry-api-uo-setjournalline) · [English](EN-UO-Commands-21#entry-api-uo-setjournalline) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setjournalline) · [Français](FR-UO-Commands-23#entry-api-uo-setjournalline) · [Italiano](IT-UO-Commands-22#entry-api-uo-setjournalline) · [Español](ES-UO-Commands-22#entry-api-uo-setjournalline) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setjournalline) · [日本語](JA-UO-Commands-25#entry-api-uo-setjournalline) · [한국어](KO-UO-Commands-23#entry-api-uo-setjournalline)

<a name="entry-api-uo-setjournalline-uosetjournalline"></a>
## UO.SetJournalLine

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setjournalline-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetJournalLine(object? index);
void UO.SetJournalLine(object? stringIndex, object? text);
```

Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.

<a name="entry-api-uo-setjournalline-parámetros"></a>
### Parámetros

- `index`: para formulario (índice, texto): índice actual de 0, donde 0 es una nueva línea. Para formulario (índice): número de líneas antiguas omitidas desde el principio del búfer interno, no índice Journal; 0 elimina la restricción. El límite negativo de un argumento se limita a 0.
- `stringIndex`: el nombre del índice en el registro de dos argumentos compatible: el índice actual Journal de 0.
- `text`: texto nuevo de una línea existente, incluida una línea en blanco. Requerido en forma de reemplazo de texto.

<a name="entry-api-uo-setjournalline-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Si el índice no es válido, la forma de dos argumentos no cambia nada. La forma de un argumento no cambia el texto.

<a name="entry-api-uo-setjournalline-comportamiento"></a>
### Comportamiento

- El reemplazo es local, no se envía nada al servidor. Los campos de autor/hora se conservan. Una instantánea de texto ya seleccionada permanece igual hasta que se repita Journal o la búsqueda.
- El límite de un argumento es una extensión obsoleta: el número de líneas antiguas en el búfer actual; cuando los registros se eliminan/eliminan, su significado cambia. Para establecer un límite confiable entre acciones, use InJournalBetweenTimes con Now().

<a name="entry-api-uo-setjournalline-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setjournalline-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetJournalLine");
UO.SetJournalLine(0);
```

<a name="entry-api-uo-setjournalline-1-marcar-la-última-línea---guión-directo"></a>
#### 1. Marcar la última línea - guión directo

**Parámetros y flujo de ejecución:**

- 0 — nueva línea; el segundo argumento es su nuevo texto completo.
- Esto cambia el búfer local. Entre lectura y escritura pueden llegar nuevos mensajes; el índice no es constante ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setjournalline-2-reemplazar-texto-con-una-cadena-vacía---función-de-script"></a>
#### 2. Reemplazar texto con una cadena vacía - función de script

**Parámetros y flujo de ejecución:**

- Una línea vacía reemplaza el texto, pero no elimina la entrada ni su autor.
- Se omite el índice no válido. existe puede ser true incluso con text="".

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

<a name="entry-api-uo-setjournalline-3-eliminar-restricción-de-búsqueda-clase-de-secuencia-de-comandos"></a>
#### 3. Eliminar restricción de búsqueda: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un argumento 0 significa no omitir líneas antiguas; esta es otra forma de mando.
- Busque sin restricciones y sin distinguir entre mayúsculas y minúsculas. Ningún texto es reemplazado por este formulario.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setjournalline-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setjournalline-uosetjournallineindex--uosetjournallineinteger"></a>
#### `UO.SetJournalLine(index)` — `UO.SetJournalLine(Integer)`

**Parámetros:** `index` (Integer)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](ES-Runtime-Helpers-6#helper-6699aaed56b144e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ES-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(index)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineanyany"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Any,Any)`

**Parámetros:** `stringIndex` (Any/Integer), `text` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e42d8462f81b4443).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ES-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ES-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineintegerstring"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Integer,String)`

**Parámetros:** `stringIndex` (Any/Integer), `text` (Any/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](ES-Runtime-Helpers-E#helper-e68190c3f3ad0b29).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ES-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setmulpath"></a>

[Українська](UO-Commands-27#entry-api-uo-setmulpath) · [Русский](RU-UO-Commands-27#entry-api-uo-setmulpath) · [English](EN-UO-Commands-21#entry-api-uo-setmulpath) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setmulpath) · [Français](FR-UO-Commands-23#entry-api-uo-setmulpath) · [Italiano](IT-UO-Commands-22#entry-api-uo-setmulpath) · [Español](ES-UO-Commands-22#entry-api-uo-setmulpath) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setmulpath) · [日本語](JA-UO-Commands-25#entry-api-uo-setmulpath) · [한국어](KO-UO-Commands-23#entry-api-uo-setmulpath)

<a name="entry-api-uo-setmulpath-uosetmulpath"></a>
## UO.SetMulPath

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setmulpath-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetMulPath(object? pathValue);
```

Guarda la cadena de ruta mulPath en tiempo de ejecución.

<a name="entry-api-uo-setmulpath-parámetros"></a>
### Parámetros

- `pathValue` — Texto a través de ToString; guardado como transmitido.

<a name="entry-api-uo-setmulpath-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setmulpath-comportamiento"></a>
### Comportamiento

- Asigna mulPath = ToString o la cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.
- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

<a name="entry-api-uo-setmulpath-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setmulpath-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda la cadena de ruta mulPath en tiempo de ejecución.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Asigna mulPath = ToString o la cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="entry-api-uo-setmulpath-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setmulpath-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Parámetros:** `pathValue` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](ES-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [English](EN-UO-Commands-21#entry-api-uo-setpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Français](FR-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-25#entry-api-uo-setpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus)

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatus"></a>
## UO.SetPauseScriptOnDisconnectStatus

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-setpausescriptondisconnectstatus-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? value);
```

Cambia la política de pausa al desconectarse del propietario de la ejecución C# actual.

<a name="entry-api-uo-setpausescriptondisconnectstatus-parámetros"></a>
### Parámetros

- `value` - 0 se apaga; cualquier número entero distinto de cero incluye.

<a name="entry-api-uo-setpausescriptondisconnectstatus-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="entry-api-uo-setpausescriptondisconnectstatus-comportamiento"></a>
### Comportamiento


- Alias numérico compatible de UO.PauseScriptsOnDisconnect: 0 desactiva la política y un entero distinto de cero la activa para esta ejecución. Las preferencias de la interfaz, los valores predeterminados de otras ejecuciones y los demás propietarios no cambian.
- Esta política controla la pérdida de conexión; no es un comando manual de Pausa/Reanudar. Consulte por separado la conexión y el estado de pausa actual.

<a name="entry-api-uo-setpausescriptondisconnectstatus-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-setpausescriptondisconnectstatus-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SetPauseScriptOnDisconnectStatus");
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia la política de pausa al desconectarse del propietario de la ejecución C# actual.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Alias numérico compatible de UO.PauseScriptsOnDisconnect: 0 desactiva la política y un entero distinto de cero la activa para esta ejecución. Las preferencias de la interfaz, los valores predeterminados de otras ejecuciones y los demás propietarios no cambian.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esta política controla la pérdida de conexión; no es un comando manual de Pausa/Reanudar. Consulte por separado la conexión y el estado de pausa actual.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setpausescriptondisconnectstatus-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatusvalue--uosetpausescriptondisconnectstatusany"></a>
#### `UO.SetPauseScriptOnDisconnectStatus(value)` — `UO.SetPauseScriptOnDisconnectStatus(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5934c6f6cf0a52f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](ES-Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


