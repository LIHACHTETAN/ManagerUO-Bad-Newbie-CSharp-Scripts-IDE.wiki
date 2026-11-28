[Українська](UO-Topic-character-Part-2) · [Русский](RU-UO-Topic-character-Part-2) · [English](EN-UO-Topic-character-Part-2) · [Deutsch](DE-UO-Topic-character-Part-2) · [Français](FR-UO-Topic-character-Part-2) · [Italiano](IT-UO-Topic-character-Part-2) · [Español](ES-UO-Topic-character-Part-2) · [繁體中文](ZH-TW-UO-Topic-character-Part-2) · [日本語](JA-UO-Topic-character-Part-2) · [한국어](KO-UO-Topic-character-Part-2)

# Personaje — 2

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Partes de la referencia

[1](ES-UO-Topic-character) · [2](ES-UO-Topic-character-Part-2) · [3](ES-UO-Topic-character-Part-3) · [4](ES-UO-Topic-character-Part-4) · [5](ES-UO-Topic-character-Part-5)

## Referencia completa de comandos

---

<a name="uo-getequipment"></a>
## UO.GetEquipment

[Українська](UO-Topic-character-Part-2#uo-getequipment) · [Русский](RU-UO-Topic-character-Part-2#uo-getequipment) · [English](EN-UO-Topic-character-Part-2#uo-getequipment) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getequipment) · [Français](FR-UO-Topic-character-Part-2#uo-getequipment) · [Italiano](IT-UO-Topic-character-Part-2#uo-getequipment) · [Español](ES-UO-Topic-character-Part-2#uo-getequipment) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getequipment) · [日本語](JA-UO-Topic-character-Part-2#uo-getequipment) · [한국어](KO-UO-Topic-character-Part-2#uo-getequipment)

<a name="uo-getequipment-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetEquipment(object? id);
```

Lee la lista de equipos en capas de objetos distintos de cero.

<a name="uo-getequipment-parámetros"></a>
### Parámetros

- `id` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type. Las líneas my/backpack seleccionan la mochila. Sólo se seleccionan terrenos explícitos 0, "0" o "ground". Un alias desconocido, una mochila perdida, un ID negativo o un tipo de valor inadecuado dan como resultado una matriz vacía.

<a name="uo-getequipment-valor-devuelto"></a>
### Valor devuelto

Matriz<int> - serial de cada elemento cuyo Contenedor es ID y Capa no es igual a Inválido. Para ground/0 se devuelve una matriz vacía. Sin entradas, se devuelve una matriz vacía. La lista contiene ID, no type y ninguna capa.

<a name="uo-getequipment-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- No hay recorrido recursivo de bolsas anidadas, clasificación por distancia, filtro Ignore o FindDistance/FindVertical. La instantánea normal de FindType permanece sin cambios.
- GetEquipment(self) incluye la mochila y otras capas conocidas distintas de cero; El mero hecho de una capa no significa que se esté usando un arma o armadura. GetContent(self) puede incluir equipo porque su padre es un personaje.

<a name="uo-getequipment-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getequipment-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetEquipment("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getequipment-1-obtener-tamaño-de-lista---script-directo"></a>
#### 1. Obtener tamaño de lista - script directo

**Parámetros y flujo de ejecución:**

- ID="self" - el personaje actual, sus elementos directos con una capa distinta de cero están seleccionados.
- Longitud: número de registros/ID. Esta no es la cantidad de Monto en pilas. La lista vacía da 0.

```csharp
var items = UO.GetEquipment("self");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getequipment-2-recorrer-todo-lo-encontrado-id---función-de-script"></a>
#### 2. Recorrer todo lo encontrado ID - función de script

**Parámetros y flujo de ejecución:**

- ID="self" - el personaje actual, sus elementos directos con una capa distinta de cero están seleccionados.
- elementos [i] - numérico serial. Hex se utiliza sólo para salida. El bucle no accede al último índice.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetEquipment("self");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getequipment-3-verifique-el-primer-registro-antes-de-leer-clase-de-guión"></a>
#### 3. Verifique el primer registro antes de leer: clase de guión

**Parámetros y flujo de ejecución:**

- ID="self" - el personaje actual, sus elementos directos con una capa distinta de cero están seleccionados.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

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
        var items = UO.GetEquipment("self");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getequipment-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getequipment-uogetequipmentid--uogetequipmentany"></a>
#### `UO.GetEquipment(id)` — `UO.GetEquipment(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-ad0df7733ac8908e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](ES-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](ES-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfireresist"></a>
## UO.GetFireResist

[Українська](UO-Topic-character-Part-2#uo-getfireresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getfireresist) · [English](EN-UO-Topic-character-Part-2#uo-getfireresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getfireresist) · [Français](FR-UO-Topic-character-Part-2#uo-getfireresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getfireresist) · [Español](ES-UO-Topic-character-Part-2#uo-getfireresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getfireresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getfireresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getfireresist)

<a name="uo-getfireresist-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetFireResist();
```

Lee el campo de resistencia del personaje actual: fuego.

<a name="uo-getfireresist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getfireresist-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getfireresist-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FireResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getfireresist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfireresist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetFireResist();
UO.Print("GetFireResist: " + Convert.ToString(result));
```

<a name="uo-getfireresist-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetFireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getfireresist-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetFireResist();
    await Delay(500);
    var after = UO.GetFireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getfireresist-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetFireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfireresist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getfireresist-uogetfireresist--uogetfireresist"></a>
#### `UO.GetFireResist()` — `UO.GetFireResist()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`](Runtime-Helpers-B.md#helper-bb89b2640c01fb68).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](ES-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getflying"></a>
## UO.GetFlying

[Українська](UO-Topic-character-Part-2#uo-getflying) · [Русский](RU-UO-Topic-character-Part-2#uo-getflying) · [English](EN-UO-Topic-character-Part-2#uo-getflying) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getflying) · [Français](FR-UO-Topic-character-Part-2#uo-getflying) · [Italiano](IT-UO-Topic-character-Part-2#uo-getflying) · [Español](ES-UO-Topic-character-Part-2#uo-getflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getflying) · [日本語](JA-UO-Topic-character-Part-2#uo-getflying) · [한국어](KO-UO-Topic-character-Part-2#uo-getflying)

<a name="uo-getflying-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetFlying();
int UO.GetFlying(object? value);
```

Comprueba si el personaje está volando actualmente. Esto suele ser necesario para Gargoyle: por ejemplo, antes de iniciar una ruta o antes de solicitar habilitar un vuelo. Responde a la pregunta “¿mi personaje está volando ahora?” sin argumento. El comando sólo lee el estado: no permite volar, aterrizar ni mover al personaje.

<a name="uo-getflying-parámetros"></a>
### Parámetros

- `value`: carácter serial opcional: número, cadena hexadecimal, self, lasttarget o nombre almacenado mediante UO.AddObject. Sin argumentos, se utiliza tu personaje. Esto es ID de mobile específico, no graphic/type y no la coordenada de Z. Un nombre desconocido, falta/eliminado mobile o un elemento indica 0.

<a name="uo-getflying-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsFlying, 0 no tiene bandera o mobile falta. La altitud Z por sí sola no significa vuelo.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-getflying-comportamiento"></a>
### Comportamiento

- La principal aplicación del juego es el vuelo de Gargoyle. Sin embargo, el captador no verifica la carrera: en este cliente lee el bit 0x04 de mobile con la versión de protocolo 7.0.0.0 y posterior. En el protocolo anterior, devuelve 0. Pararse sobre un techo, Z alto, animaciones de alas o la carrera de Gárgolas en sí no son pruebas de vuelo habilitadas.
- Hay un UO.ToggleFly() separado para cambiar de estado: envía una solicitud de cambio en lugar de un comando de "encendido". Si ya está volando, una nueva llamada solicita el aterrizaje. El servidor puede fallar; después de que se le indique, lea Flying nuevamente con una espera limitada. false también es posible sin caracteres/datos disponibles, así que marca Connected antes de realizar la acción.
- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="uo-getflying-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getflying-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetFlying();
UO.Print("GetFlying: " + Convert.ToString(result));
```

<a name="uo-getflying-1-modo-de-verificación-antes-del-siguiente-paso-del-guión-guión-directo"></a>
#### 1. Modo de verificación antes del siguiente paso del guión: guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos indican self. true es igual a 1, false es igual a 0; si UO.Flying() {...} es aceptable. Este ejemplo no cambia nada.

```csharp
var active = UO.GetFlying();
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

<a name="uo-getflying-2-verificar-carácter-previamente-seleccionado---función-script"></a>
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

    return UO.GetFlying(obj);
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

<a name="uo-getflying-3-solicite-un-vuelo-una-vez-y-espere-el-resultado---clase-de-escenario"></a>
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

        if (Truth(UO.GetFlying()))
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

            if (Truth(UO.GetFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.GetFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getflying-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getflying-uogetflying--uogetflying"></a>
#### `UO.GetFlying()` — `UO.GetFlying()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](Runtime-Helpers-7.md#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-8#helper-8994a76aa8e65e79).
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

<a name="uo-getflying-uogetflyingvalue--uogetflyingany"></a>
#### `UO.GetFlying(value)` — `UO.GetFlying(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](Runtime-Helpers-7.md#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-A#helper-a38e6e48f17ea8cb).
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

---

<a name="uo-getfrozen"></a>
## UO.GetFrozen

[Українська](UO-Topic-character-Part-2#uo-getfrozen) · [Русский](RU-UO-Topic-character-Part-2#uo-getfrozen) · [English](EN-UO-Topic-character-Part-2#uo-getfrozen) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getfrozen) · [Français](FR-UO-Topic-character-Part-2#uo-getfrozen) · [Italiano](IT-UO-Topic-character-Part-2#uo-getfrozen) · [Español](ES-UO-Topic-character-Part-2#uo-getfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getfrozen) · [日本語](JA-UO-Topic-character-Part-2#uo-getfrozen) · [한국어](KO-UO-Topic-character-Part-2#uo-getfrozen)

<a name="uo-getfrozen-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? value);
```

Comprueba la bandera de parálisis del personaje conocida por el cliente.

<a name="uo-getfrozen-parámetros"></a>
### Parámetros

- `value` - Opcional serial/ID mobile: número, cadena hexadecimal, self, lasttarget u otro nombre de objeto estándar o nombre AddObject. Esto no es graphic/type. Sin argumento, se utiliza self. El nombre desconocido se resuelve en 0; El objetivo no se abre.

<a name="uo-getfrozen-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): cargado mobile tiene el indicador IsParalyzed; 0 (condición no cumplida): sin indicador, mobile desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.

<a name="uo-getfrozen-comportamiento"></a>
### Comportamiento

- Utilice Paralyzed para comprobar la bandera de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.
- El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.
- El resultado de este comando es de tipo int: use if (valor!= 0) o if (valor == 0). No se permiten comparaciones directas con true/false y si (valor) en C#. El valor conserva el significado de la bandera, no la cantidad o ID.

<a name="uo-getfrozen-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfrozen-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="uo-getfrozen-1-ponte-a-prueba-a-través-de-true---script-directo"></a>
#### 1. Ponte a prueba a través de true - script directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos seleccionan self. el estado almacena una instantánea de la bandera; true es la constante numérica 1.
- Un resultado de false no descarta una pared, falta de resistencia u otra razón para detenerse.

```csharp
var state = UO.GetFrozen();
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

<a name="uo-getfrozen-2-marque-seleccionado-mobile---función-de-script"></a>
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
        var state = UO.GetFrozen(target);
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

<a name="uo-getfrozen-3-espera-limitada-para-que-se-elimine-la-parálisis-clase-de-escenario"></a>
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
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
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
<a name="uo-getfrozen-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getfrozen-uogetfrozen--uogetfrozen"></a>
#### `UO.GetFrozen()` — `UO.GetFrozen()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](Runtime-Helpers-9.md#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d35b2334249500dc).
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

<a name="uo-getfrozen-uogetfrozenvalue--uogetfrozenany"></a>
#### `UO.GetFrozen(value)` — `UO.GetFrozen(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](Runtime-Helpers-9.md#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-6#helper-6b3c18c5dc157f6b).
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

---

<a name="uo-getgold"></a>
## UO.GetGold

[Українська](UO-Topic-character-Part-2#uo-getgold) · [Русский](RU-UO-Topic-character-Part-2#uo-getgold) · [English](EN-UO-Topic-character-Part-2#uo-getgold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getgold) · [Français](FR-UO-Topic-character-Part-2#uo-getgold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getgold) · [Español](ES-UO-Topic-character-Part-2#uo-getgold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getgold) · [日本語](JA-UO-Topic-character-Part-2#uo-getgold) · [한국어](KO-UO-Topic-character-Part-2#uo-getgold)

<a name="uo-getgold-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetGold();
```

Lee la cantidad de oro del estado actual del personaje.

<a name="uo-getgold-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getgold-valor-devuelto"></a>
### Valor devuelto

int/double es la suma no negativa 0...4294967295. Hasta 2147483647 inclusive se devuelve int, arriba de double (Double), lo que representa exactamente cualquier entero sin signo de 32. 0 también significa que no hay ningún jugador recuperado actualmente ni ninguna cantidad recibida. No es bool, ID, número de pilas o bypass de mochila/banco.

<a name="uo-getgold-comportamiento"></a>
### Comportamiento

- No hay parámetros. Lee el caché de Player.Gold desde CharacterStatus (0x11). El servidor determina qué oro se incluye en su contador; el equipo no revisa las bolsas ni pide saldos bancarios. Jugador nulo/destruido - 0; un fantasma presente puede mantener una cantidad de estado.
- ReadGoldValue lee el puente una vez.Gold. El antiguo puente C# conserva la firma Int32 y transmite bits UInt32. la conversión no comprobada restaura la suma sin firmar; una pequeña cantidad se convierte en int, una gran cantidad en double. El bit más significativo ya no hace que el saldo sea negativo. La conversión es local, no hay paquetes.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getgold-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getgold-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgold-1-retirar-el-importe-recibido---guión-directo"></a>
#### 1. Retirar el importe recibido - guión directo

**Parámetros y flujo de ejecución:**

- la cantidad almacena un resultado; Convertir.ToString lo formatea para revista. El oro no se busca, ni se lleva ni se gasta.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="uo-getgold-2-función-completa-canafford-a-un-precio-elevado-función-de-script"></a>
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

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgold-3-observar-el-cambio-de-saldo-clase-de-script"></a>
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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgold-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getgold-uogetgold--uogetgold"></a>
#### `UO.GetGold()` — `UO.GetGold()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](ES-Runtime-Helpers-A#helper-a0aed13176f44d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](ES-Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gethp"></a>
## UO.GetHP

[Українська](UO-Topic-character-Part-2#uo-gethp) · [Русский](RU-UO-Topic-character-Part-2#uo-gethp) · [English](EN-UO-Topic-character-Part-2#uo-gethp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gethp) · [Français](FR-UO-Topic-character-Part-2#uo-gethp) · [Italiano](IT-UO-Topic-character-Part-2#uo-gethp) · [Español](ES-UO-Topic-character-Part-2#uo-gethp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gethp) · [日本語](JA-UO-Topic-character-Part-2#uo-gethp) · [한국어](KO-UO-Topic-character-Part-2#uo-gethp)

<a name="uo-gethp-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

Lee el estado actual del modelo local.

<a name="uo-gethp-parámetros"></a>
### Parámetros

- `id`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-gethp-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Hits, no el porcentaje ni bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-gethp-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-gethp-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="uo-gethp-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gethp-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="uo-gethp-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="uo-gethp-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethp-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget — objeto previamente seleccionado; Exists comprueba la disponibilidad. obj es el único parámetro de ReadValue. La función devuelve el número de comando sin cambios y se proporciona en su totalidad.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gethp-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gethidden"></a>
## UO.GetHidden

[Українська](UO-Topic-character-Part-2#uo-gethidden) · [Русский](RU-UO-Topic-character-Part-2#uo-gethidden) · [English](EN-UO-Topic-character-Part-2#uo-gethidden) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gethidden) · [Français](FR-UO-Topic-character-Part-2#uo-gethidden) · [Italiano](IT-UO-Topic-character-Part-2#uo-gethidden) · [Español](ES-UO-Topic-character-Part-2#uo-gethidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gethidden) · [日本語](JA-UO-Topic-character-Part-2#uo-gethidden) · [한국어](KO-UO-Topic-character-Part-2#uo-gethidden)

<a name="uo-gethidden-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

Pone a prueba el sigilo del personaje.

<a name="uo-gethidden-parámetros"></a>
### Parámetros

- `value`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-gethidden-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsHidden, 0 no tiene bandera o mobile falta. Esta es una bandera del servidor, no visibilidad detrás de una pared.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-gethidden-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.

<a name="uo-gethidden-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gethidden-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="uo-gethidden-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.GetHidden();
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

<a name="uo-gethidden-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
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
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethidden-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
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
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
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
<a name="uo-gethidden-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](Runtime-Helpers-F.md#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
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

<a name="uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](Runtime-Helpers-F.md#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ES-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getint"></a>
## UO.GetInt

[Українська](UO-Topic-character-Part-2#uo-getint) · [Русский](RU-UO-Topic-character-Part-2#uo-getint) · [English](EN-UO-Topic-character-Part-2#uo-getint) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getint) · [Français](FR-UO-Topic-character-Part-2#uo-getint) · [Italiano](IT-UO-Topic-character-Part-2#uo-getint) · [Español](ES-UO-Topic-character-Part-2#uo-getint) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getint) · [日本語](JA-UO-Topic-character-Part-2#uo-getint) · [한국어](KO-UO-Topic-character-Part-2#uo-getint)

<a name="uo-getint-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

Lee la inteligencia actual (Intelligence, INT) del personaje.

<a name="uo-getint-parámetros"></a>
### Parámetros

- `objID`: ObjID en el formato que se muestra únicamente, con un argumento: serial número de carácter, cadena decimal/0x hexadecimal, "self", "lasttarget" o nombre AddObject. Selecciona un objeto distinto de graphic/type. Sin argumento, se lee el carácter actual.

<a name="uo-getint-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="uo-getint-comportamiento"></a>
### Comportamiento

- Se admiten () para self y (ObjID) para un objeto explícito. No hay otros argumentos opcionales.
- Lee Player.Intelligence si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg primero resuelve el nombre del objeto y luego convierte el número. Una cadena no numérica desconocida provoca un error de conversión, no un destino. double se reduce a int, Array/void se reduce a 0. Para seleccionar un personaje, use el serial correcto, no tales transformaciones.

<a name="uo-getint-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="uo-getint-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getint-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getint-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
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

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getint-4-seleccione-el-carácter-por-serial-y-el-nombre-del-objeto---script-directo"></a>
#### 4. Seleccione el carácter por serial y el nombre del objeto - script directo

**Parámetros y flujo de ejecución:**

- id es el resultado de UO.Self(), no de type. AddObject almacena ID como statSubject sin alcance porque se especifica el segundo argumento. Ambas llamadas seleccionan el mismo carácter, pero las lecturas no son atómicas.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](Runtime-Helpers-3.md#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](ES-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getintelligence"></a>
## UO.GetIntelligence

[Українська](UO-Topic-character-Part-2#uo-getintelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-getintelligence) · [English](EN-UO-Topic-character-Part-2#uo-getintelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getintelligence) · [Français](FR-UO-Topic-character-Part-2#uo-getintelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-getintelligence) · [Español](ES-UO-Topic-character-Part-2#uo-getintelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getintelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-getintelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-getintelligence)

<a name="uo-getintelligence-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetIntelligence();
```

Lee la inteligencia actual (Intelligence, INT) del personaje.

<a name="uo-getintelligence-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getintelligence-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="uo-getintelligence-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Intelligence si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="uo-getintelligence-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getintelligence-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetIntelligence();
UO.Print("GetIntelligence: " + Convert.ToString(result));
```

<a name="uo-getintelligence-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getintelligence-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getintelligence-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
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

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getintelligence-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getintelligence-uogetintelligence--uogetintelligence"></a>
#### `UO.GetIntelligence()` — `UO.GetIntelligence()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`](Runtime-Helpers-6.md#helper-6b9b014aeeb20658).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlife"></a>
## UO.GetLife

[Українська](UO-Topic-character-Part-2#uo-getlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getlife) · [English](EN-UO-Topic-character-Part-2#uo-getlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getlife) · [Français](FR-UO-Topic-character-Part-2#uo-getlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getlife) · [Español](ES-UO-Topic-character-Part-2#uo-getlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getlife)

<a name="uo-getlife-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetLife();
```

Lee el estado actual del modelo local.

<a name="uo-getlife-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getlife-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Hits, no el porcentaje ni bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getlife-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getlife-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlife-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(result));
```

<a name="uo-getlife-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="uo-getlife-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlife-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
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
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlife-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getlife-uogetlife--uogetlife"></a>
#### `UO.GetLife()` — `UO.GetLife()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`](Runtime-Helpers-1.md#helper-12c2c25ce65e439f).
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

---

<a name="uo-getluck"></a>
## UO.GetLuck

[Українська](UO-Topic-character-Part-2#uo-getluck) · [Русский](RU-UO-Topic-character-Part-2#uo-getluck) · [English](EN-UO-Topic-character-Part-2#uo-getluck) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getluck) · [Français](FR-UO-Topic-character-Part-2#uo-getluck) · [Italiano](IT-UO-Topic-character-Part-2#uo-getluck) · [Español](ES-UO-Topic-character-Part-2#uo-getluck) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getluck) · [日本語](JA-UO-Topic-character-Part-2#uo-getluck) · [한국어](KO-UO-Topic-character-Part-2#uo-getluck)

<a name="uo-getluck-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetLuck();
```

Lee el contador de estado de tu personaje: puntos de suerte.

<a name="uo-getluck-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getluck-valor-devuelto"></a>
### Valor devuelto

int - puntos de suerte, 0...65535 en el modelo de cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getluck-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Luck si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Luck lee los puntos de suerte del servidor almacenados como UInt16 desde el estado type >= 4. Esto no es un porcentaje, un número aleatorio ni una garantía de la calidad del botín. Al leer, el cliente no calcula la tasa de caída y no agrega bonificaciones de equipo.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getluck-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getluck-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetLuck();
UO.Print("GetLuck: " + Convert.ToString(result));
```

<a name="uo-getluck-1-mostrar-contador-guardado---script-directo"></a>
#### 1. Mostrar contador guardado - script directo

**Parámetros y flujo de ejecución:**

- value almacena una llamada sin argumentos a su propio carácter; Convertir.ToString formatea el número del registro sin cambiar su significado.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-getluck-2-observar-cambio-función-de-secuencia-de-comandos"></a>
#### 2. Observar cambio: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait(500) separa el antes y el después en 500 milisegundos. la diferencia puede ser positiva, cero o negativa; Es posible que se omitan las actualizaciones provisionales y los cambios de personajes. La pausa es un ejemplo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getluck-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- LuckAtLeast(mínimo) recibe un requisito numérico; 1000 es un ejemplo, no un límite o porcentaje. Rechaza la ausencia de un Jugador, lee la suerte una vez y devuelve bool: true o false por valor >= mínimo. La suerte en sí no es bool. Los puntos almacenados en caché se comparan y no se predicen las caídas de botín.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getluck-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getluck-uogetluck--uogetluck"></a>
#### `UO.GetLuck()` — `UO.GetLuck()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`](Runtime-Helpers-A.md#helper-ab80724025fec0e7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](ES-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmana"></a>
## UO.GetMana

[Українська](UO-Topic-character-Part-2#uo-getmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmana) · [English](EN-UO-Topic-character-Part-2#uo-getmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmana)

<a name="uo-getmana-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? objID);
```

Lee el maná actual del modelo local.

<a name="uo-getmana-parámetros"></a>
### Parámetros

- `objID`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-getmana-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo Mana, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmana-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmana-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmana-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(result));
```

<a name="uo-getmana-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="uo-getmana-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmana-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget — objeto previamente seleccionado; Exists comprueba la disponibilidad. obj es el único parámetro de ReadValue. La función devuelve el número de comando sin cambios y se proporciona en su totalidad.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmana-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmana-uogetmana--uogetmana"></a>
#### `UO.GetMana()` — `UO.GetMana()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`](Runtime-Helpers-9.md#helper-99588d78f0b610ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmana-uogetmanaobjid--uogetmanaany"></a>
#### `UO.GetMana(objID)` — `UO.GetMana(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-80354b79a52f9eac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](ES-Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxhp"></a>
## UO.GetMaxHP

[Українська](UO-Topic-character-Part-2#uo-getmaxhp) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxhp) · [English](EN-UO-Topic-character-Part-2#uo-getmaxhp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxhp) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxhp) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxhp) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxhp) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxhp)

<a name="uo-getmaxhp-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? id);
```

Lee la salud máxima del modelo local.

<a name="uo-getmaxhp-parámetros"></a>
### Parámetros

- `id`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-getmaxhp-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo HitsMax, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmaxhp-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmaxhp-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxhp-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(result));
```

<a name="uo-getmaxhp-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="uo-getmaxhp-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxhp-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget — objeto previamente seleccionado; Exists comprueba la disponibilidad. obj es el único parámetro de ReadValue. La función devuelve el número de comando sin cambios y se proporciona en su totalidad.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxhp-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxhp-uogetmaxhp--uogetmaxhp"></a>
#### `UO.GetMaxHP()` — `UO.GetMaxHP()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-E#helper-ebc128cac63c03e4).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpany"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Any)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-219b571561e31f7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpinteger"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Integer)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-9#helper-9e920aba57bdf223).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpstring"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(String)`

**Parámetros:** `id` (Any/Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-B#helper-bcc512da59f1e98f).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-9#helper-9e920aba57bdf223): `GetMaxHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxlife"></a>
## UO.GetMaxLife

[Українська](UO-Topic-character-Part-2#uo-getmaxlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxlife) · [English](EN-UO-Topic-character-Part-2#uo-getmaxlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxlife) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxlife) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxlife)

<a name="uo-getmaxlife-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxLife();
```

Lee la salud máxima del modelo local.

<a name="uo-getmaxlife-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getmaxlife-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo HitsMax, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmaxlife-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmaxlife-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxlife-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(result));
```

<a name="uo-getmaxlife-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="uo-getmaxlife-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxlife-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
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
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxlife-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxlife-uogetmaxlife--uogetmaxlife"></a>
#### `UO.GetMaxLife()` — `UO.GetMaxLife()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`](Runtime-Helpers-2.md#helper-2f88967e5a13c513).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxmana"></a>
## UO.GetMaxMana

[Українська](UO-Topic-character-Part-2#uo-getmaxmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxmana) · [English](EN-UO-Topic-character-Part-2#uo-getmaxmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxmana)

<a name="uo-getmaxmana-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? objID);
```

Lee el maná máximo del modelo local.

<a name="uo-getmaxmana-parámetros"></a>
### Parámetros

- `objID`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-getmaxmana-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo ManaMax, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmaxmana-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmaxmana-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxmana-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(result));
```

<a name="uo-getmaxmana-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="uo-getmaxmana-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxmana-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget — objeto previamente seleccionado; Exists comprueba la disponibilidad. obj es el único parámetro de ReadValue. La función devuelve el número de comando sin cambios y se proporciona en su totalidad.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxmana-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxmana-uogetmaxmana--uogetmaxmana"></a>
#### `UO.GetMaxMana()` — `UO.GetMaxMana()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`](Runtime-Helpers-0.md#helper-0d404dcbaea10516).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](ES-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmaxmana-uogetmaxmanaobjid--uogetmaxmanaany"></a>
#### `UO.GetMaxMana(objID)` — `UO.GetMaxMana(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-c35942ad08c6c1e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](ES-Runtime-Helpers-B#helper-bf70d11a7da50361): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxstam"></a>
## UO.GetMaxStam

[Українська](UO-Topic-character-Part-2#uo-getmaxstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstam) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstam) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstam) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstam)

<a name="uo-getmaxstam-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? objID);
```

Lee la resistencia máxima del modelo local.

<a name="uo-getmaxstam-parámetros"></a>
### Parámetros

- `objID`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-getmaxstam-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo StaminaMax, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmaxstam-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmaxstam-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxstam-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(result));
```

<a name="uo-getmaxstam-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="uo-getmaxstam-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstam-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
#### 3. Función auxiliar completa ReadValue - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget — objeto previamente seleccionado; Exists comprueba la disponibilidad. obj es el único parámetro de ReadValue. La función devuelve el número de comando sin cambios y se proporciona en su totalidad.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxstam-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxstam-uogetmaxstam--uogetmaxstam"></a>
#### `UO.GetMaxStam()` — `UO.GetMaxStam()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`](Runtime-Helpers-5.md#helper-58123b27b6ce1d07).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](ES-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmaxstam-uogetmaxstamobjid--uogetmaxstamany"></a>
#### `UO.GetMaxStam(objID)` — `UO.GetMaxStam(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-2#helper-23e6ac3843073b71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](ES-Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxstamina"></a>
## UO.GetMaxStamina

[Українська](UO-Topic-character-Part-2#uo-getmaxstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstamina) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstamina)

<a name="uo-getmaxstamina-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxStamina();
```

Lee la resistencia máxima del modelo local.

<a name="uo-getmaxstamina-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getmaxstamina-valor-devuelto"></a>
### Valor devuelto

int es el valor del campo StaminaMax, no un porcentaje o bool. 0 puede ser un valor real o una indicación de datos faltantes. El máximo cero no se puede utilizar como divisor. Para el mobile de otra persona, es posible que se desconozcan los significados. HP/HitsMax puede contener una escala relativa del servidor en lugar de puntos exactos. HP=0 no prueba la muerte; hay Dead/IsDead para esto.

<a name="uo-getmaxstamina-comportamiento"></a>
### Comportamiento

- El comando no abre el estado y no solicita una actualización del servidor. El cliente sólo lee los datos ya cargados. No cambia características y no envía paquetes.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Al leer un objeto, World.Get rechaza el o IsDestroyed faltante y da como resultado 0. HP/HitsMax se leen de la Entidad, incluidos los elementos con estos campos; Mana/Stamina: solo para dispositivos móviles. Sin argumentos, lea self. La variante del mismo nombre sin parámetros no necesariamente tiene una variante con ID: ver firmas.
- La lectura sin argumentos también devuelve 0 para un jugador perdido o destruido. Esto se aplica a Mana/Stamina directo y sus máximos, no solo a los formularios a través de World.Get. Un personaje muerto presente puede conservar valores.

<a name="uo-getmaxstamina-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxstamina-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(result));
```

<a name="uo-getmaxstamina-1-imprime-el-valor-de-tu-personaje---guión-directo"></a>
#### 1. Imprime el valor de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos dice self. value almacena un número, Convert.ToString lo convierte solo para mensaje.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="uo-getmaxstamina-2-aplicar-valor-en-verificación-o-cálculo---función-de-script"></a>
#### 2. Aplicar valor en verificación o cálculo - función de script

**Parámetros y flujo de ejecución:**

- Se muestra el umbral o cálculo aplicado para este campo. Los números en la condición son configuraciones de ejemplo, no límites del servidor. Antes de dividir por el máximo se comprueba su positividad.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstamina-3-función-auxiliar-completa-readvalue---clase-de-script"></a>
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
        return UO.GetMaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxstamina-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxstamina-uogetmaxstamina--uogetmaxstamina"></a>
#### `UO.GetMaxStamina()` — `UO.GetMaxStamina()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`](Runtime-Helpers-F.md#helper-fee04bd9e5187916).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](ES-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxweight"></a>
## UO.GetMaxWeight

[Українська](UO-Topic-character-Part-2#uo-getmaxweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxweight) · [English](EN-UO-Topic-character-Part-2#uo-getmaxweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxweight) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxweight) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxweight)

<a name="uo-getmaxweight-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetMaxWeight();
```

Lee el contador de estado de tu personaje: peso máximo en piedras.

<a name="uo-getmaxweight-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getmaxweight-valor-devuelto"></a>
### Valor devuelto

int — peso máximo en piedras, 0...65535 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getmaxweight-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.WeightMax si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- MaxWeight lee el caché WeightMax. El estado nativo type >= 5 establece el límite del servidor en UInt16, incluso si es igual a 0. El antiguo estado extendido lo calcula una vez al recibirlo: protocolo UO >= 5.0.0a - 7 * piso(Strength / 2) + 40; el más antiguo es Strength * 4 + 25. El resultado se guarda como UInt16; los valores extremos están envueltos en módulo 65536. Convertir.ToString=101 da 390 o 429 respectivamente. Al cambiar Strength por separado, el captador no vuelve a calcular el límite.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getmaxweight-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmaxweight-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetMaxWeight();
UO.Print("GetMaxWeight: " + Convert.ToString(result));
```

<a name="uo-getmaxweight-1-mostrar-contador-guardado---script-directo"></a>
#### 1. Mostrar contador guardado - script directo

**Parámetros y flujo de ejecución:**

- value almacena una llamada sin argumentos a su propio carácter; Convertir.ToString formatea el número del registro sin cambiar su significado.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-getmaxweight-2-observar-cambio-función-de-secuencia-de-comandos"></a>
#### 2. Observar cambio: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait(500) separa el antes y el después en 500 milisegundos. la diferencia puede ser positiva, cero o negativa; Es posible que se omitan las actualizaciones provisionales y los cambios de personajes. La pausa es un ejemplo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getmaxweight-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- CanCarry(extra) gana peso extra en piedras; 10 es un ejemplo, no el número de pilas. Rechaza extra negativo, sin Jugador, o máximo <= 0, lee el peso y límite actual, luego devuelve bool: true o false por extra <= máximo - actual. La resta evita el desbordamiento actual + adicional. Cuando se sobrecarga, el resultado es false incluso para extra=0. Esta es una evaluación local, no una resolución del servidor; las lecturas no son atómicas y el peso cero puede ser desconocido.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxweight-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getmaxweight-uogetmaxweight--uogetmaxweight"></a>
#### `UO.GetMaxWeight()` — `UO.GetMaxWeight()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`](Runtime-Helpers-7.md#helper-71dd229996974103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](ES-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparalisa"></a>
## UO.GetParalisa

[Українська](UO-Topic-character-Part-2#uo-getparalisa) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalisa) · [English](EN-UO-Topic-character-Part-2#uo-getparalisa) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalisa) · [Français](FR-UO-Topic-character-Part-2#uo-getparalisa) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalisa) · [Español](ES-UO-Topic-character-Part-2#uo-getparalisa) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalisa) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalisa)

<a name="uo-getparalisa-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? value);
```

Comprueba la bandera de parálisis del personaje conocida por el cliente.

<a name="uo-getparalisa-parámetros"></a>
### Parámetros

- `value` - Opcional serial/ID mobile: número, cadena hexadecimal, self, lasttarget u otro nombre de objeto estándar o nombre AddObject. Esto no es graphic/type. Sin argumento, se utiliza self. El nombre desconocido se resuelve en 0; El objetivo no se abre.

<a name="uo-getparalisa-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): cargado mobile tiene el indicador IsParalyzed; 0 (condición no cumplida): sin indicador, mobile desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.

<a name="uo-getparalisa-comportamiento"></a>
### Comportamiento

- Utilice Paralyzed para comprobar la bandera de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.
- El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.
- El resultado de este comando es de tipo int: use if (valor!= 0) o if (valor == 0). No se permiten comparaciones directas con true/false y si (valor) en C#. El valor conserva el significado de la bandera, no la cantidad o ID.

<a name="uo-getparalisa-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getparalisa-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetParalisa();
UO.Print("GetParalisa: " + Convert.ToString(result));
```

<a name="uo-getparalisa-1-ponte-a-prueba-a-través-de-true---script-directo"></a>
#### 1. Ponte a prueba a través de true - script directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos seleccionan self. el estado almacena una instantánea de la bandera; true es la constante numérica 1.
- Un resultado de false no descarta una pared, falta de resistencia u otra razón para detenerse.

```csharp
var state = UO.GetParalisa();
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

<a name="uo-getparalisa-2-marque-seleccionado-mobile---función-de-script"></a>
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
        var state = UO.GetParalisa(target);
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

<a name="uo-getparalisa-3-espera-limitada-para-que-se-elimine-la-parálisis-clase-de-escenario"></a>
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
        while (Truth(Truth(UO.GetParalisa()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalisa()) == false))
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
<a name="uo-getparalisa-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getparalisa-uogetparalisa--uogetparalisa"></a>
#### `UO.GetParalisa()` — `UO.GetParalisa()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](Runtime-Helpers-5.md#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-D#helper-d7ecc654c635a9e4).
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

<a name="uo-getparalisa-uogetparalisavalue--uogetparalisaany"></a>
#### `UO.GetParalisa(value)` — `UO.GetParalisa(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](Runtime-Helpers-5.md#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-3#helper-38bcdd043d862343).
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

---

<a name="uo-getparalysed"></a>
## UO.GetParalysed

[Українська](UO-Topic-character-Part-2#uo-getparalysed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalysed) · [English](EN-UO-Topic-character-Part-2#uo-getparalysed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalysed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalysed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalysed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalysed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalysed)

<a name="uo-getparalysed-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? value);
```

Comprueba la bandera de parálisis del personaje conocida por el cliente.

<a name="uo-getparalysed-parámetros"></a>
### Parámetros

- `value` - Opcional serial/ID mobile: número, cadena hexadecimal, self, lasttarget u otro nombre de objeto estándar o nombre AddObject. Esto no es graphic/type. Sin argumento, se utiliza self. El nombre desconocido se resuelve en 0; El objetivo no se abre.

<a name="uo-getparalysed-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): cargado mobile tiene el indicador IsParalyzed; 0 (condición no cumplida): sin indicador, mobile desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.

<a name="uo-getparalysed-comportamiento"></a>
### Comportamiento

- Utilice Paralyzed para comprobar la bandera de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.
- El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.
- El resultado de este comando es de tipo int: use if (valor!= 0) o if (valor == 0). No se permiten comparaciones directas con true/false y si (valor) en C#. El valor conserva el significado de la bandera, no la cantidad o ID.

<a name="uo-getparalysed-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getparalysed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetParalysed();
UO.Print("GetParalysed: " + Convert.ToString(result));
```

<a name="uo-getparalysed-1-ponte-a-prueba-a-través-de-true---script-directo"></a>
#### 1. Ponte a prueba a través de true - script directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos seleccionan self. el estado almacena una instantánea de la bandera; true es la constante numérica 1.
- Un resultado de false no descarta una pared, falta de resistencia u otra razón para detenerse.

```csharp
var state = UO.GetParalysed();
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

<a name="uo-getparalysed-2-marque-seleccionado-mobile---función-de-script"></a>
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
        var state = UO.GetParalysed(target);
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

<a name="uo-getparalysed-3-espera-limitada-para-que-se-elimine-la-parálisis-clase-de-escenario"></a>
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
        while (Truth(Truth(UO.GetParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalysed()) == false))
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
<a name="uo-getparalysed-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getparalysed-uogetparalysed--uogetparalysed"></a>
#### `UO.GetParalysed()` — `UO.GetParalysed()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](Runtime-Helpers-3.md#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-F#helper-f64d4e0e7c936176).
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

<a name="uo-getparalysed-uogetparalysedvalue--uogetparalysedany"></a>
#### `UO.GetParalysed(value)` — `UO.GetParalysed(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](Runtime-Helpers-3.md#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-C#helper-c7460e4e98ab99f7).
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

---

<a name="uo-getparalyzed"></a>
## UO.GetParalyzed

[Українська](UO-Topic-character-Part-2#uo-getparalyzed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalyzed) · [English](EN-UO-Topic-character-Part-2#uo-getparalyzed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalyzed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalyzed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalyzed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalyzed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalyzed)

<a name="uo-getparalyzed-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? value);
```

Comprueba la bandera de parálisis del personaje conocida por el cliente.

<a name="uo-getparalyzed-parámetros"></a>
### Parámetros

- `value` - Opcional serial/ID mobile: número, cadena hexadecimal, self, lasttarget u otro nombre de objeto estándar o nombre AddObject. Esto no es graphic/type. Sin argumento, se utiliza self. El nombre desconocido se resuelve en 0; El objetivo no se abre.

<a name="uo-getparalyzed-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1 (condición cumplida): cargado mobile tiene el indicador IsParalyzed; 0 (condición no cumplida): sin indicador, mobile desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.

<a name="uo-getparalyzed-comportamiento"></a>
### Comportamiento

- Utilice Paralyzed para comprobar la bandera de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.
- El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.
- El resultado de este comando es de tipo int: use if (valor!= 0) o if (valor == 0). No se permiten comparaciones directas con true/false y si (valor) en C#. El valor conserva el significado de la bandera, no la cantidad o ID.

<a name="uo-getparalyzed-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getparalyzed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetParalyzed();
UO.Print("GetParalyzed: " + Convert.ToString(result));
```

<a name="uo-getparalyzed-1-ponte-a-prueba-a-través-de-true---script-directo"></a>
#### 1. Ponte a prueba a través de true - script directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos seleccionan self. el estado almacena una instantánea de la bandera; true es la constante numérica 1.
- Un resultado de false no descarta una pared, falta de resistencia u otra razón para detenerse.

```csharp
var state = UO.GetParalyzed();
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

<a name="uo-getparalyzed-2-marque-seleccionado-mobile---función-de-script"></a>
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
        var state = UO.GetParalyzed(target);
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

<a name="uo-getparalyzed-3-espera-limitada-para-que-se-elimine-la-parálisis-clase-de-escenario"></a>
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
        while (Truth(Truth(UO.GetParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalyzed()) == false))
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
<a name="uo-getparalyzed-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getparalyzed-uogetparalyzed--uogetparalyzed"></a>
#### `UO.GetParalyzed()` — `UO.GetParalyzed()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](Runtime-Helpers-4.md#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-A#helper-aa28816391286f39).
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

<a name="uo-getparalyzed-uogetparalyzedvalue--uogetparalyzedany"></a>
#### `UO.GetParalyzed(value)` — `UO.GetParalyzed(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](Runtime-Helpers-4.md#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-5#helper-5f691f2bc8284b4e).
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

---

<a name="uo-getphysicalresist"></a>
## UO.GetPhysicalResist

[Українська](UO-Topic-character-Part-2#uo-getphysicalresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [English](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getphysicalresist) · [Français](FR-UO-Topic-character-Part-2#uo-getphysicalresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [Español](ES-UO-Topic-character-Part-2#uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getphysicalresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getphysicalresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getphysicalresist)

<a name="uo-getphysicalresist-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPhysicalResist();
```

Lee el campo de resistencia del personaje actual: armadura física/resistencia.

<a name="uo-getphysicalresist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getphysicalresist-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getphysicalresist-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.PhysicalResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PhysicalResistance - campo de armadura/estado del servidor: el servidor clásico puede transmitir la clasificación de armadura y las reglas con resistencias pueden transmitir resistencia física. API no convierte de uno a otro y no calcula el porcentaje de reducción de daño. Armor y los alias físicos leen el mismo campo.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getphysicalresist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getphysicalresist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPhysicalResist();
UO.Print("GetPhysicalResist: " + Convert.ToString(result));
```

<a name="uo-getphysicalresist-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getphysicalresist-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getphysicalresist-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getphysicalresist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getphysicalresist-uogetphysicalresist--uogetphysicalresist"></a>
#### `UO.GetPhysicalResist()` — `UO.GetPhysicalResist()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`](Runtime-Helpers-B.md#helper-be8376b48fd93853).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getplayerstatustext"></a>
## UO.GetPlayerStatusText

[Українська](UO-Topic-character-Part-2#uo-getplayerstatustext) · [Русский](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) · [English](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Français](FR-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Italiano](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Español](ES-UO-Topic-character-Part-2#uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext) · [日本語](JA-UO-Topic-character-Part-2#uo-getplayerstatustext) · [한국어](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

<a name="uo-getplayerstatustext-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetPlayerStatusText(object? objID);
```

Genera un texto breve del nombre y la salud del objeto.

<a name="uo-getplayerstatustext-parámetros"></a>
### Parámetros

- `objID` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type.

<a name="uo-getplayerstatustext-valor-devuelto"></a>
### Valor devuelto

string en el formato "nombre HP/MaxHP". Por ejemplo "Cuervo 75/100". Para un objeto desconocido, normalmente "0/0" con un espacio inicial. Esto es texto, no estructura, bool o un mensaje de estado abierto.

<a name="uo-getplayerstatustext-comportamiento"></a>
### Comportamiento

- GetName/GetHP/GetMaxHP se leen sin solicitar una actualización. No analice el texto por espacios para obtener ID o HP: el nombre puede contener espacios, use comandos getter separados para los números.

<a name="uo-getplayerstatustext-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getplayerstatustext-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetPlayerStatusText("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getplayerstatustext-1-muestra-tu-salud---guión-directo"></a>
#### 1. Muestra tu salud - guión directo

**Parámetros y flujo de ejecución:**

- ObjID=self - carácter actual.
- Print muestra el texto terminado en el diario.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="uo-getplayerstatustext-2-verifique-el-objetivo-antes-de-mostrarlo-función-de-secuencia-de-comandos"></a>
#### 2. Verifique el objetivo antes de mostrarlo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ObjID=serial del último objetivo.
- Exists evita la salida de un objeto desconocido como 0/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getplayerstatustext-3-guardar-dos-instantáneas-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar dos instantáneas: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 500 - milisegundos entre lecturas.
- Se compara el texto del nombre/HP, no todas las características del personaje.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getplayerstatustext-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getplayerstatustext-uogetplayerstatustextobjid--uogetplayerstatustextany"></a>
#### `UO.GetPlayerStatusText(objID)` — `UO.GetPlayerStatusText(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-423bfec096c42647).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpoisonresist"></a>
## UO.GetPoisonResist

[Українська](UO-Topic-character-Part-2#uo-getpoisonresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [English](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisonresist) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisonresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisonresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisonresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisonresist)

<a name="uo-getpoisonresist-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPoisonResist();
```

Lee el campo de resistencia del personaje actual: veneno.

<a name="uo-getpoisonresist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getpoisonresist-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getpoisonresist-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.PoisonResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getpoisonresist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpoisonresist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPoisonResist();
UO.Print("GetPoisonResist: " + Convert.ToString(result));
```

<a name="uo-getpoisonresist-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getpoisonresist-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getpoisonresist-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpoisonresist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getpoisonresist-uogetpoisonresist--uogetpoisonresist"></a>
#### `UO.GetPoisonResist()` — `UO.GetPoisonResist()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`](Runtime-Helpers-4.md#helper-4d4178d005117dde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ES-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpoisoned"></a>
## UO.GetPoisoned

[Українська](UO-Topic-character-Part-2#uo-getpoisoned) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisoned) · [English](EN-UO-Topic-character-Part-2#uo-getpoisoned) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisoned) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisoned) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisoned) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisoned) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisoned) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisoned)

<a name="uo-getpoisoned-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? value);
```

Comprueba el envenenamiento del personaje.

<a name="uo-getpoisoned-parámetros"></a>
### Parámetros

- `value`: objeto opcional en los formularios que se muestran: serial por número/cadena hexadecimal, self, lasttarget o nombre registrado AddObject. Esto no es type. Sin argumentos, lea self. El texto desconocido en algunos formularios provoca un error de conversión; Verifique el nombre antes de llamar.

<a name="uo-getpoisoned-valor-devuelto"></a>
### Valor devuelto

Bandera numérica int: 1 (condición cumplida), 0 (condición no cumplida). Esta es una bandera numérica: en C# verifique el resultado! = 0 o resultado == 0. Comparación directa de int con true/false y si (resultado) no está permitido. 1 - mobile tiene IsPoisoned, 0 no tiene bandera o mobile falta. No se devuelve el grado de veneno ni el tiempo restante.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-getpoisoned-comportamiento"></a>
### Comportamiento

- Lee el modelo local: no abre el destino, no solicita el estado, no cambia la bandera y no envía el paquete. Un objeto destruido se considera perdido incluso antes de que la entrada se elimine del diccionario.
- El resultado es una lectura separada. El mundo puede cambiar entre Exists y el próximo desafío; varias consultas no forman una instantánea atómica.
- Para Poisoned/Flying se tiene en cuenta la versión del protocolo: hasta 7.0.0.0 el bit 0x04 significa veneno; comenzando con 7.0.0.0 significa vuelo y el veneno se almacena por separado. El vuelo no se calcula a partir de Z.

<a name="uo-getpoisoned-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpoisoned-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPoisoned();
UO.Print("GetPoisoned: " + Convert.ToString(result));
```

<a name="uo-getpoisoned-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo guarda el resultado una vez; true y false definen dos ramas. Print solo muestra un mensaje de ejemplo.

```csharp
var active = UO.GetPoisoned();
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

<a name="uo-getpoisoned-2-objeto-seleccionado-y-función-completa-readstate---función-de-script"></a>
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
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-3-observe-un-cambio-en-medio-segundo---clase-de-script"></a>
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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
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
<a name="uo-getpoisoned-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getpoisoned-uogetpoisoned--uogetpoisoned"></a>
#### `UO.GetPoisoned()` — `UO.GetPoisoned()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](Runtime-Helpers-D.md#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-5#helper-5da24316ddecfc1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](ES-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getpoisoned-uogetpoisonedvalue--uogetpoisonedany"></a>
#### `UO.GetPoisoned(value)` — `UO.GetPoisoned(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](Runtime-Helpers-D.md#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](ES-Runtime-Helpers-2#helper-2d0fa617d0df9666).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](ES-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](ES-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrace"></a>
## UO.GetRace

[Українська](UO-Topic-character-Part-2#uo-getrace) · [Русский](RU-UO-Topic-character-Part-2#uo-getrace) · [English](EN-UO-Topic-character-Part-2#uo-getrace) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getrace) · [Français](FR-UO-Topic-character-Part-2#uo-getrace) · [Italiano](IT-UO-Topic-character-Part-2#uo-getrace) · [Español](ES-UO-Topic-character-Part-2#uo-getrace) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getrace) · [日本語](JA-UO-Topic-character-Part-2#uo-getrace) · [한국어](KO-UO-Topic-character-Part-2#uo-getrace)

<a name="uo-getrace-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetRace();
```

Lee la raza del personaje del modelo del cliente.

<a name="uo-getrace-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getrace-valor-devuelto"></a>
### Valor devuelto

int — 1=humano, 2=elfo, 3=gárgola según el modelo del cliente. 0 significa que no hay ningún carácter cargado. No es body/graphic ni serial.

<a name="uo-getrace-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getrace-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getrace-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(result));
```

<a name="uo-getrace-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La raza del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="uo-getrace-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La raza del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrace-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- Cambio comparado: carrera de personajes. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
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
<a name="uo-getrace-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getrace-uogetrace--uogetrace"></a>
#### `UO.GetRace()` — `UO.GetRace()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`](Runtime-Helpers-0.md#helper-022aa6993b293706).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](ES-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresist"></a>
## UO.GetResist

[Українська](UO-Topic-character-Part-2#uo-getresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getresist) · [English](EN-UO-Topic-character-Part-2#uo-getresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresist) · [Français](FR-UO-Topic-character-Part-2#uo-getresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresist) · [Español](ES-UO-Topic-character-Part-2#uo-getresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getresist)

<a name="uo-getresist-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResist(object? resistance);
```

Lee una de las resistencias de tu personaje usando un selector numérico o de cadena.

<a name="uo-getresist-parámetros"></a>
### Parámetros

- `resistance`: se requiere resistencia. Números: 0=físico, 1=fuego, 2=frío, 3=veneno, 4=energía. Líneas: física/física/armadura, fuego, frío, veneno, energía. Se ignoran las mayúsculas y minúsculas y los espacios finales. No hay serial, type, hue, vista o segundo argumento.

<a name="uo-getresist-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresist-comportamiento"></a>
### Comportamiento

- GetResistance primero distingue el tipo de valor: las cadenas "1" y "0" son nombres desconocidos, dan 0 y no son selectores numéricos. Un double que no es una cadena descarta la fracción a cero: 1.9 -> fuego, -0.9 -> físico. true=1 selecciona fuego, false=0 selecciona físico; Array/null también se convierte a 0. Utilice un número entero explícito o un nombre válido. Los nombres AddObject no están permitidos.
- GetResistance selecciona exactamente un campo de puente. Los números/nombres desconocidos dan int 0 sin leer el campo. El comando no elimina cinco valores de forma atómica y no cambia la resistencia.
- PhysicalResistance - campo de armadura/estado del servidor: el servidor clásico puede transmitir la clasificación de armadura y las reglas con resistencias pueden transmitir resistencia física. API no convierte de uno a otro y no calcula el porcentaje de reducción de daño. Armor y los alias físicos leen el mismo campo.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getresist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResist("fire");
UO.Print("GetResist: " + Convert.ToString(result));
```

<a name="uo-getresist-1-seleccionar-por-nombre-con-mayúsculas-y-minúsculas-diferentes-guión-directo"></a>
#### 1. Seleccionar por nombre con mayúsculas y minúsculas diferentes: guión directo

**Parámetros y flujo de ejecución:**

- Resistance=" FiRe " selecciona fuego después de eliminar los espacios finales y no distingue entre mayúsculas y minúsculas. el valor sigue siendo un número con signo; la vista no aparece.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="uo-getresist-2-comparar-selectores-numéricos-y-de-cadena-función-de-script"></a>
#### 2. Comparar selectores numéricos y de cadena: función de script

**Parámetros y flujo de ejecución:**

- 2 selecciona frío; "veneno" - veneno. Estos son selectores, no serial. Al comparar dos instantáneas se obtiene bool; La resistencia al veneno no indica si un personaje está envenenado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getresist-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.
- el selector se pasa de la función a GetResist sin cambios; el ejemplo usa "fuego". La función comprueba la presencia del jugador, pero no valida el selector arbitrario y no confirma la actualidad del estado. Utilice el selector de la lista anterior.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresist-uogetresistresistance--uogetresistany"></a>
#### `UO.GetResist(resistance)` — `UO.GetResist(Any)`

**Parámetros:** `resistance` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetResistance`](ES-Runtime-Helpers-5#helper-500232323ccbf448).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](ES-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ES-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ES-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ES-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistcold"></a>
## UO.GetResistCold

[Українська](UO-Topic-character-Part-2#uo-getresistcold) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistcold) · [English](EN-UO-Topic-character-Part-2#uo-getresistcold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistcold) · [Français](FR-UO-Topic-character-Part-2#uo-getresistcold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistcold) · [Español](ES-UO-Topic-character-Part-2#uo-getresistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistcold) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistcold) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistcold)

<a name="uo-getresistcold-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResistCold();
```

Lee el campo de resistencia del personaje actual: frío.

<a name="uo-getresistcold-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getresistcold-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresistcold-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.ColdResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistcold-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresistcold-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResistCold();
UO.Print("GetResistCold: " + Convert.ToString(result));
```

<a name="uo-getresistcold-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getresistcold-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistcold-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistcold-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistcold-uogetresistcold--uogetresistcold"></a>
#### `UO.GetResistCold()` — `UO.GetResistCold()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`](Runtime-Helpers-5.md#helper-58f32763fb5d5e3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ES-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistenergy"></a>
## UO.GetResistEnergy

[Українська](UO-Topic-character-Part-2#uo-getresistenergy) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [English](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistenergy) · [Français](FR-UO-Topic-character-Part-2#uo-getresistenergy) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [Español](ES-UO-Topic-character-Part-2#uo-getresistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistenergy) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistenergy) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistenergy)

<a name="uo-getresistenergy-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResistEnergy();
```

Lee el campo de resistencia del personaje actual: energía.

<a name="uo-getresistenergy-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getresistenergy-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresistenergy-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.EnergyResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistenergy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresistenergy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResistEnergy();
UO.Print("GetResistEnergy: " + Convert.ToString(result));
```

<a name="uo-getresistenergy-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getresistenergy-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistenergy-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistenergy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistenergy-uogetresistenergy--uogetresistenergy"></a>
#### `UO.GetResistEnergy()` — `UO.GetResistEnergy()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`](Runtime-Helpers-C.md#helper-cf70a7a4f293c135).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ES-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistfire"></a>
## UO.GetResistFire

[Українська](UO-Topic-character-Part-2#uo-getresistfire) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistfire) · [English](EN-UO-Topic-character-Part-2#uo-getresistfire) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistfire) · [Français](FR-UO-Topic-character-Part-2#uo-getresistfire) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistfire) · [Español](ES-UO-Topic-character-Part-2#uo-getresistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistfire) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistfire) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistfire)

<a name="uo-getresistfire-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResistFire();
```

Lee el campo de resistencia del personaje actual: fuego.

<a name="uo-getresistfire-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getresistfire-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresistfire-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FireResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistfire-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresistfire-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResistFire();
UO.Print("GetResistFire: " + Convert.ToString(result));
```

<a name="uo-getresistfire-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getresistfire-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistfire-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistfire-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistfire-uogetresistfire--uogetresistfire"></a>
#### `UO.GetResistFire()` — `UO.GetResistFire()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`](Runtime-Helpers-E.md#helper-ee45721d127728a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](ES-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistphysical"></a>
## UO.GetResistPhysical

[Українська](UO-Topic-character-Part-2#uo-getresistphysical) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [English](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistphysical) · [Français](FR-UO-Topic-character-Part-2#uo-getresistphysical) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [Español](ES-UO-Topic-character-Part-2#uo-getresistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistphysical) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistphysical) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistphysical)

<a name="uo-getresistphysical-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResistPhysical();
```

Lee el campo de resistencia del personaje actual: armadura física/resistencia.

<a name="uo-getresistphysical-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getresistphysical-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresistphysical-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.PhysicalResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PhysicalResistance - campo de armadura/estado del servidor: el servidor clásico puede transmitir la clasificación de armadura y las reglas con resistencias pueden transmitir resistencia física. API no convierte de uno a otro y no calcula el porcentaje de reducción de daño. Armor y los alias físicos leen el mismo campo.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistphysical-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresistphysical-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResistPhysical();
UO.Print("GetResistPhysical: " + Convert.ToString(result));
```

<a name="uo-getresistphysical-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getresistphysical-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistphysical-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistphysical-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistphysical-uogetresistphysical--uogetresistphysical"></a>
#### `UO.GetResistPhysical()` — `UO.GetResistPhysical()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`](Runtime-Helpers-2.md#helper-251466beab753bf2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistpoison"></a>
## UO.GetResistPoison

[Українська](UO-Topic-character-Part-2#uo-getresistpoison) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [English](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistpoison) · [Français](FR-UO-Topic-character-Part-2#uo-getresistpoison) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [Español](ES-UO-Topic-character-Part-2#uo-getresistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistpoison) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistpoison) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistpoison)

<a name="uo-getresistpoison-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetResistPoison();
```

Lee el campo de resistencia del personaje actual: veneno.

<a name="uo-getresistpoison-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getresistpoison-valor-devuelto"></a>
### Valor devuelto

int: valor de estado firmado, -32768..32767 en el modelo de cliente. El valor negativo se mantiene. 0 puede ser una resistencia real, falta de datos o un jugador perdido/destruido; GetResist también da 0 para un selector desconocido. Esto no es un límite bool, ID, de habilidad o resistencia. 1 significa un punto, no éxito.

<a name="uo-getresistpoison-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.PoisonResistance si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Los campos elementales vienen en formato extendido CharacterStatus (0x11), type >= 4. El comando en sí no verifica la época del servidor. El estado compacto/antiguo sin estos campos deja el caché anterior; El nuevo jugador es inicialmente 0. La resistencia al veneno no es una bandera Poisoned; Tampoco es una habilidad de resistencia a hechizos.
- CharacterStatus verifica el cuerpo requerido antes de cambiar el nombre, la salud y las características propias, luego traduce cada palabra de resistencia a un Int16 firmado. Un cuerpo obligatorio recortado no modifica los datos anteriores. La cola opcional type 6 conserva las mismas reglas; Los comandos de resistencia no leen los límites máximos.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistpoison-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getresistpoison-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetResistPoison();
UO.Print("GetResistPoison: " + Convert.ToString(result));
```

<a name="uo-getresistpoison-1-imprimir-valor-guardado---script-directo"></a>
#### 1. Imprimir valor guardado - script directo

**Parámetros y flujo de ejecución:**

- El valor almacena el resultado de una llamada. Convertir.ToString formatea el número del registro. No hay argumentos: puedes leer tu propio personaje.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getresistpoison-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- Entre antes y después hay UO.Wait(500) milisegundos; la diferencia puede ser negativa. Es posible que se pierdan actualizaciones provisionales. La pausa se refiere al ejemplo, no al retraso API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistpoison-3-función-de-prueba-de-resistencia-mínima-completa-clase-de-script"></a>
#### 3. Función de prueba de resistencia mínima completa: clase de script

**Parámetros y flujo de ejecución:**

- mínimo=50 es un ejemplo de requisito, no de límite de clientes. ResistanceAtLeast rechaza al jugador que falta, lee un valor y devuelve bool: true o false si el valor >= mínimo. La resistencia en sí no es bool. La función se declara completamente a continuación.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistpoison-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getresistpoison-uogetresistpoison--uogetresistpoison"></a>
#### `UO.GetResistPoison()` — `UO.GetResistPoison()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`](Runtime-Helpers-E.md#helper-ea5977adf2a186ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ES-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
