[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Personajes y criaturas

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Personajes, NPC, monstruos y mascotas ya conocidos por el cliente. Serial define una criatura específica, body/type sus gráficos; estos son significados diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Players | [UO.GetMobiles](ES-UO-Topic-mobiles#uo-getmobiles) · [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) |
| NPC | [UO.IsNpc](ES-UO-Topic-mobiles#uo-isnpc) · [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) |
| Monsters | [UO.FindType](ES-UO-Topic-search#uo-findtype) · [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) |
| Pets | [UO.GetPetsCurrent](ES-UO-Topic-mobiles#uo-getpetscurrent) · [UO.GetPetsMax](ES-UO-Topic-mobiles#uo-getpetsmax) |
| Followers | [UO.GetFollowers](ES-UO-Topic-mobiles#uo-getfollowers) · [UO.GetFollowersMax](ES-UO-Topic-mobiles#uo-getfollowersmax) |
| Name / Serial / Body | [UO.GetName](ES-UO-Topic-items#uo-getname) · [UO.GetSerial](ES-UO-Topic-items#uo-getserial) · [UO.GetType](ES-UO-Topic-items#uo-gettype) |
| Coordenadas | [UO.GetX](ES-UO-Topic-world-geometry#uo-getx) · [UO.GetY](ES-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](ES-UO-Topic-world-geometry#uo-getz) |
| Distance | [UO.GetDistance](ES-UO-Topic-world-geometry#uo-getdistance) |
| Notoriety | [UO.Notoriety](ES-UO-Topic-mobiles#uo-notoriety) |
| Status | [UO.GetStatus](ES-UO-Topic-character-Part-2#uo-getstatus) · [UO.Alive](ES-UO-Topic-character#uo-alive) · [UO.Dead](ES-UO-Topic-character#uo-dead) · [UO.Hidden](ES-UO-Topic-character-Part-2#uo-hidden) · [UO.Poisoned](ES-UO-Topic-character-Part-3#uo-poisoned) · [UO.Paralyzed](ES-UO-Topic-character-Part-3#uo-paralyzed) |
| Rename | [UO.Rename](ES-UO-Topic-mobiles#uo-rename) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Jugadores / NPC / Monstruos

[UO.GetMobile](ES-UO-Topic-mobiles#uo-getmobile) · [UO.GetMobiles](ES-UO-Topic-mobiles#uo-getmobiles) · [UO.IsNpc](ES-UO-Topic-mobiles#uo-isnpc)

### Mascotas / Followers

[UO.Followers](ES-UO-Topic-mobiles#uo-followers) · [UO.GetFollowers](ES-UO-Topic-mobiles#uo-getfollowers) · [UO.FollowersMax](ES-UO-Topic-mobiles#uo-followersmax) · [UO.GetFollowersMax](ES-UO-Topic-mobiles#uo-getfollowersmax) · [UO.PetsCurrent](ES-UO-Topic-mobiles#uo-petscurrent) · [UO.GetPetsCurrent](ES-UO-Topic-mobiles#uo-getpetscurrent) · [UO.PetsMax](ES-UO-Topic-mobiles#uo-petsmax) · [UO.GetPetsMax](ES-UO-Topic-mobiles#uo-getpetsmax)

### Notoriety

[UO.Notoriety](ES-UO-Topic-mobiles#uo-notoriety) · [UO.GetNotoriety](ES-UO-Topic-mobiles#uo-getnotoriety)

### Rename

[UO.CanChangeName](ES-UO-Topic-mobiles#uo-canchangename) · [UO.MobileCanBeRenamed](ES-UO-Topic-mobiles#uo-mobilecanberenamed) · [UO.Rename](ES-UO-Topic-mobiles#uo-rename) · [UO.RenameMobile](ES-UO-Topic-mobiles#uo-renamemobile)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetMobiles

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-mobiles#uo-getmobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-mobiles#uo-getnotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

## Referencia completa de comandos

---

<a name="uo-canchangename"></a>
## UO.CanChangeName

[Українська](UO-Topic-mobiles#uo-canchangename) · [Русский](RU-UO-Topic-mobiles#uo-canchangename) · [English](EN-UO-Topic-mobiles#uo-canchangename) · [Deutsch](DE-UO-Topic-mobiles#uo-canchangename) · [Français](FR-UO-Topic-mobiles#uo-canchangename) · [Italiano](IT-UO-Topic-mobiles#uo-canchangename) · [Español](ES-UO-Topic-mobiles#uo-canchangename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-canchangename) · [日本語](JA-UO-Topic-mobiles#uo-canchangename) · [한국어](KO-UO-Topic-mobiles#uo-canchangename)

<a name="uo-canchangename-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.CanChangeName(object? arg0);
```

Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.

<a name="uo-canchangename-parámetros"></a>
### Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="uo-canchangename-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo IsRenamable. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-canchangename-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

<a name="uo-canchangename-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-canchangename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="uo-canchangename-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canchangename-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo IsRenamable. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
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

<a name="uo-canchangename-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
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
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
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

---

<a name="uo-followers"></a>
## UO.Followers

[Українська](UO-Topic-mobiles#uo-followers) · [Русский](RU-UO-Topic-mobiles#uo-followers) · [English](EN-UO-Topic-mobiles#uo-followers) · [Deutsch](DE-UO-Topic-mobiles#uo-followers) · [Français](FR-UO-Topic-mobiles#uo-followers) · [Italiano](IT-UO-Topic-mobiles#uo-followers) · [Español](ES-UO-Topic-mobiles#uo-followers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followers) · [日本語](JA-UO-Topic-mobiles#uo-followers) · [한국어](KO-UO-Topic-mobiles#uo-followers)

<a name="uo-followers-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Followers();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios de control de mascotas ocupados.

<a name="uo-followers-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-followers-valor-devuelto"></a>
### Valor devuelto

int - espacios de control de mascotas ocupados, 0...255 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-followers-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Followers si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsCurrent/Followers informa espacios de control ocupados desde su estado type >= 3. Una mascota puede ocupar varios espacios; Las reglas para las criaturas convocadas y domesticadas las establece el servidor. Este no es el número de mobile visibles, ni la lista de mascotas ID, ni el número de animales cercanos.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-followers-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-followers-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="uo-followers-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Followers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-followersmax"></a>
## UO.FollowersMax

[Українська](UO-Topic-mobiles#uo-followersmax) · [Русский](RU-UO-Topic-mobiles#uo-followersmax) · [English](EN-UO-Topic-mobiles#uo-followersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-followersmax) · [Français](FR-UO-Topic-mobiles#uo-followersmax) · [Italiano](IT-UO-Topic-mobiles#uo-followersmax) · [Español](ES-UO-Topic-mobiles#uo-followersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followersmax) · [日本語](JA-UO-Topic-mobiles#uo-followersmax) · [한국어](KO-UO-Topic-mobiles#uo-followersmax)

<a name="uo-followersmax-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FollowersMax();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios máximos de control de mascotas.

<a name="uo-followersmax-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-followersmax-valor-devuelto"></a>
### Valor devuelto

int - espacios máximos de control de mascotas, 0...255 en el modelo cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-followersmax-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FollowersMax si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsMax/FollowersMax informa el límite total de espacios permitidos por el servidor desde el estado type >= 3, no espacios libres. Puede haber más espacios ocupados que el límite. Considere la capacidad libre como máxima - corriente, reemplazando el resultado negativo por 0. El equipo no suelta nada, no domestica ni invoca nada.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-followersmax-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-followersmax-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="uo-followersmax-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfollowers"></a>
## UO.GetFollowers

[Українська](UO-Topic-mobiles#uo-getfollowers) · [Русский](RU-UO-Topic-mobiles#uo-getfollowers) · [English](EN-UO-Topic-mobiles#uo-getfollowers) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowers) · [Français](FR-UO-Topic-mobiles#uo-getfollowers) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowers) · [Español](ES-UO-Topic-mobiles#uo-getfollowers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowers) · [日本語](JA-UO-Topic-mobiles#uo-getfollowers) · [한국어](KO-UO-Topic-mobiles#uo-getfollowers)

<a name="uo-getfollowers-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetFollowers();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios de control de mascotas ocupados.

<a name="uo-getfollowers-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getfollowers-valor-devuelto"></a>
### Valor devuelto

int - espacios de control de mascotas ocupados, 0...255 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getfollowers-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Followers si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsCurrent/Followers informa espacios de control ocupados desde su estado type >= 3. Una mascota puede ocupar varios espacios; Las reglas para las criaturas convocadas y domesticadas las establece el servidor. Este no es el número de mobile visibles, ni la lista de mascotas ID, ni el número de animales cercanos.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getfollowers-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfollowers-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetFollowers();
UO.Print("GetFollowers: " + Convert.ToString(result));
```

<a name="uo-getfollowers-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.GetFollowers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.GetFollowers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetFollowers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfollowersmax"></a>
## UO.GetFollowersMax

[Українська](UO-Topic-mobiles#uo-getfollowersmax) · [Русский](RU-UO-Topic-mobiles#uo-getfollowersmax) · [English](EN-UO-Topic-mobiles#uo-getfollowersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowersmax) · [Français](FR-UO-Topic-mobiles#uo-getfollowersmax) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowersmax) · [Español](ES-UO-Topic-mobiles#uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowersmax) · [日本語](JA-UO-Topic-mobiles#uo-getfollowersmax) · [한국어](KO-UO-Topic-mobiles#uo-getfollowersmax)

<a name="uo-getfollowersmax-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetFollowersMax();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios máximos de control de mascotas.

<a name="uo-getfollowersmax-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getfollowersmax-valor-devuelto"></a>
### Valor devuelto

int - espacios máximos de control de mascotas, 0...255 en el modelo cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getfollowersmax-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FollowersMax si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsMax/FollowersMax informa el límite total de espacios permitidos por el servidor desde el estado type >= 3, no espacios libres. Puede haber más espacios ocupados que el límite. Considere la capacidad libre como máxima - corriente, reemplazando el resultado negativo por 0. El equipo no suelta nada, no domestica ni invoca nada.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getfollowersmax-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfollowersmax-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="uo-getfollowersmax-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmobile"></a>
## UO.GetMobile

[Українська](UO-Topic-mobiles#uo-getmobile) · [Русский](RU-UO-Topic-mobiles#uo-getmobile) · [English](EN-UO-Topic-mobiles#uo-getmobile) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobile) · [Français](FR-UO-Topic-mobiles#uo-getmobile) · [Italiano](IT-UO-Topic-mobiles#uo-getmobile) · [Español](ES-UO-Topic-mobiles#uo-getmobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobile) · [日本語](JA-UO-Topic-mobiles#uo-getmobile) · [한국어](KO-UO-Topic-mobiles#uo-getmobile)

<a name="uo-getmobile-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetMobile(object? arg0);
```

Recopila un registro compacto de propiedades una por una ID.

<a name="uo-getmobile-parámetros"></a>
### Parámetros

- `ID` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type.

<a name="uo-getmobile-valor-devuelto"></a>
### Valor devuelto

Matriz de campos 9: [0] int serial, [1] string nombre, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriedad, [8] int dirección 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se almacena, el nombre está vacío, las propiedades numéricas no disponibles son 0. Este no es un registro Pascal completo de TMobile.

<a name="uo-getmobile-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- Tener nueve campos no confirma la existencia del personaje; utilice Exists. El comando en sí no verifica que ID pertenezca a Mobile. Se pueden devolver el nombre/coordenadas del elemento y las propiedades de cero caracteres.
- HP/MaxHP de otro carácter depende de la escala enviada por el servidor. Z es la altura, no la capa de equipo.

<a name="uo-getmobile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmobile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobile-1-lee-el-nombre-y-la-salud-de-tu-personaje---guión-directo"></a>
#### 1. Lee el nombre y la salud de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- ID=self. [1] es el nombre, [5]/[6] son ​​el HP actual y máximo, no Mana.
- La matriz ha arreglado nueve campos. El nombre vacío y 0/0 son posibles antes de ingresar al mundo.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="uo-getmobile-2-leer-las-coordenadas-del-personaje-seleccionado---función-de-script"></a>
#### 2. Leer las coordenadas del personaje seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje. [2]/[3]/[4] - X/Y/Z del mundo.
- Primero se comprueba la presencia del objeto. Si el objetivo es un objeto de la bolsa, las coordenadas se refieren a su goma.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobile-3-verifique-el-estado-del-móvil-seleccionado---clase-de-script"></a>
#### 3. Verifique el estado del Móvil seleccionado - clase de script

**Parámetros y flujo de ejecución:**

- [7] - que significa notoriedad, [8] - dirección 0..7. Ningún campo es type.
- El comando lee datos conocidos, no dirige al personaje ni cambia el modo de combate.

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
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmobiles"></a>
## UO.GetMobiles

[Українська](UO-Topic-mobiles#uo-getmobiles) · [Русский](RU-UO-Topic-mobiles#uo-getmobiles) · [English](EN-UO-Topic-mobiles#uo-getmobiles) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobiles) · [Français](FR-UO-Topic-mobiles#uo-getmobiles) · [Italiano](IT-UO-Topic-mobiles#uo-getmobiles) · [Español](ES-UO-Topic-mobiles#uo-getmobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobiles) · [日本語](JA-UO-Topic-mobiles#uo-getmobiles) · [한국어](KO-UO-Topic-mobiles#uo-getmobiles)

<a name="uo-getmobiles-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? arg0);
dynamic UO.GetMobiles(object? arg0, object? arg1);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Obtiene una matriz ID de caracteres cargados coincidentes/NPC. Es necesario cuando el script necesita verificar varios objetivos, seleccionar el suyo propio, calcular el entorno o agregar su propia condición antes de una acción.

<a name="uo-getmobiles-parámetros"></a>
### Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `notoriety` — Estado de relación con el personaje recibido del servidor: 0 — desconocido, 1 — Inocente, 2 — Aliado, 3 — Gris, 4 — Criminal, 5 — Enemigo, 6 — Asesino, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemigo en lugar de seleccionar automáticamente cualquier NPC/monstruo; Los valores reales dependen del servidor.
- `body` - Gráfico del cuerpo del personaje/NPC, no ID de un personaje específico y no type de la armadura usada. Un número, una cadena hexadecimal, la cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; tabla de tipos de cuerpos gráficos estándar. Un número negativo (-1 por defecto), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía sola: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `maxZ` — Abs máximos (Z del objetivo - Z del propio personaje), inclusive, en unidades Z del mundo. Este no es el número de pisos o celdas X/Y. maxZ=4 con el jugador Z 10 permite el objetivo Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, una Z igual puede eliminar el objetivo deseado. Incluso una pequeña diferencia en Z no demuestra la accesibilidad del suelo.
- `nearest` - true/1 ordena la matriz de cerca a lejos, luego por serial si es igual. false/0 conserva el orden del cliente de forma predeterminada. Este no es un radio adicional ni una selección de un objeto.
- `includeSelf` - true/1 le permite habilitar self si todos los demás filtros y Ignore lo permiten. false/0 excluye self de forma predeterminada. La inclusión no garantiza la presencia de self en el resultado.
- `aliveOnly` - true/1 excluye móviles con IsDead != 0; false/0 no agrega esta condición de forma predeterminada. No comparar HP con cero, no buscar elementos del cadáver y no garantizar que el objetivo permanecerá vivo después de ser convocado.
- `visibleOnly` - true/1 requiere IsVisible=1 según el estado actual ClassicUO; false/0 no agrega una condición de forma predeterminada. Esta es la visibilidad del objeto cargado para el cliente, no una verificación de la pared/línea de visión. Para la verificación geométrica hay un UO.CheckLOS separado con coordenadas; el servidor aún puede rechazar la acción.

<a name="uo-getmobiles-valor-devuelto"></a>
### Valor devuelto

Matriz<int> - serial móviles. Una matriz vacía significa que no hay coincidencias; marque ArrayLength antes de los objetivos[0]. No body/type, no total HP, no 1/0. La forma sin argumentos todavía se aplica FindDistance/FindVertical/Ignore y excluye self.

<a name="uo-getmobiles-comportamiento"></a>
### Comportamiento

- Búsqueda local: sólo móviles ya descargados. se tiene en cuenta Ignore; self está excluido, excepto el includeSelf=true explícito en los comandos que lo admiten. Los contenedores y artículos no son móviles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriedad se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriedad, la máscara con números válidos usa estos: "cualquier|5" todavía la limita a 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin restricciones, pase -1 por separado. No lleve esta regla a classMask: el nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para las banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; use claro true/false.
- 0..8 se admiten argumentos posicionales. classMask y el color no están presentes en este comando; no transfiera el orden de los argumentos AttackNearest aquí.
- Matriz - instantánea ID. El objetivo puede desaparecer más tarde; Vuelva a verificar Exists si hubo una espera entre la búsqueda y la acción. Nada ataca por sí solo.

<a name="uo-getmobiles-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmobiles-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetMobiles(5, 2, -1, 8, true, false, true, true);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobiles-1-seleccione-el-aliado-más-cercano-y-habilite-el-seguimiento-secuencia-de-comandos-directa"></a>
#### 1. Seleccione el aliado más cercano y habilite el seguimiento: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- nearestFirst=true convierte a los aliados[0] en los aliados más cercanos. Follow incluye caminar en segundo plano; detiene UO.Follow(0). El nombre/clase del aliado no está determinado por este comando.

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-2-cuente-objetivos-peligrosos-y-seleccione-una-acción-según-su-número-función-de-script"></a>
#### 2. Cuente objetivos peligrosos y seleccione una acción según su número: función de script

**Parámetros y flujo de ejecución:**

- Aquí el más cercano=false es apropiado: el contador es importante. ArrayLength es la cantidad de móviles, no la cantidad de elementos en la pila. Alarm imprime un aviso en el registro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-3-lista-en-la-misma-celda-y-altura-incluyéndose-a-sí-misma---clase-de-script"></a>
#### 3. Lista en la misma celda y altura, incluyéndose a sí misma - clase de script

**Parámetros y flujo de ejecución:**

- distancia=0 - idéntico X/Y, maxZ=0 - idéntico Z. body está limitado a dos graphic. includeSelf=true permite self, pero aún debe coincidir con body y aliveOnly. El ejemplo muestra otros personajes en el mismo cuadrado.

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getnotoriety"></a>
## UO.GetNotoriety

[Українська](UO-Topic-mobiles#uo-getnotoriety) · [Русский](RU-UO-Topic-mobiles#uo-getnotoriety) · [English](EN-UO-Topic-mobiles#uo-getnotoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-getnotoriety) · [Français](FR-UO-Topic-mobiles#uo-getnotoriety) · [Italiano](IT-UO-Topic-mobiles#uo-getnotoriety) · [Español](ES-UO-Topic-mobiles#uo-getnotoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getnotoriety) · [日本語](JA-UO-Topic-mobiles#uo-getnotoriety) · [한국어](KO-UO-Topic-mobiles#uo-getnotoriety)

<a name="uo-getnotoriety-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? arg0);
```

Lee la reputación del personaje desde el modelo del cliente.

<a name="uo-getnotoriety-parámetros"></a>
### Parámetros

- `id`: objeto opcional solo en los formatos de parámetro único especificados: serial número/cadena hexadecimal, "self", "lasttarget" o nombre AddObject. Esto no es graphic/type. Sin argumentos, se lee el propio carácter. Antes de leer otro objeto, marque UO.Exists; un nombre desconocido no abre el alcance.
- `ObjID`: objeto opcional solo en los formatos de parámetro único especificados: serial número/cadena hexadecimal, "self", "lasttarget" o nombre AddObject. Esto no es graphic/type. Sin argumentos, se lee el propio carácter. Antes de leer otro objeto, marque UO.Exists; un nombre desconocido no abre el alcance.

<a name="uo-getnotoriety-valor-devuelto"></a>
### Valor devuelto

int — 0=desconocido, 1=inocente, 2=aliado, 3=gris, 4=criminal, 5=enemigo, 6=asesino, 7=invulnerable. Este es un código de estado, no hue, karma o fama. Desconocido mobile da 0.

<a name="uo-getnotoriety-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

<a name="uo-getnotoriety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getnotoriety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="uo-getnotoriety-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La reputación del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="uo-getnotoriety-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el cálculo o condición mostrada.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnotoriety-3-leer-propiedad-del-objeto-seleccionado---clase-de-script"></a>
#### 3. Leer propiedad del objeto seleccionado - clase de script

**Parámetros y flujo de ejecución:**

- El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. El gráfico/type no se transfiere aquí.
- Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto mundial.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpetscurrent"></a>
## UO.GetPetsCurrent

[Українська](UO-Topic-mobiles#uo-getpetscurrent) · [Русский](RU-UO-Topic-mobiles#uo-getpetscurrent) · [English](EN-UO-Topic-mobiles#uo-getpetscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetscurrent) · [Français](FR-UO-Topic-mobiles#uo-getpetscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-getpetscurrent) · [Español](ES-UO-Topic-mobiles#uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetscurrent) · [日本語](JA-UO-Topic-mobiles#uo-getpetscurrent) · [한국어](KO-UO-Topic-mobiles#uo-getpetscurrent)

<a name="uo-getpetscurrent-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPetsCurrent();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios de control de mascotas ocupados.

<a name="uo-getpetscurrent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getpetscurrent-valor-devuelto"></a>
### Valor devuelto

int - espacios de control de mascotas ocupados, 0...255 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getpetscurrent-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Followers si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsCurrent/Followers informa espacios de control ocupados desde su estado type >= 3. Una mascota puede ocupar varios espacios; Las reglas para las criaturas convocadas y domesticadas las establece el servidor. Este no es el número de mobile visibles, ni la lista de mascotas ID, ni el número de animales cercanos.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getpetscurrent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpetscurrent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="uo-getpetscurrent-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpetsmax"></a>
## UO.GetPetsMax

[Українська](UO-Topic-mobiles#uo-getpetsmax) · [Русский](RU-UO-Topic-mobiles#uo-getpetsmax) · [English](EN-UO-Topic-mobiles#uo-getpetsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetsmax) · [Français](FR-UO-Topic-mobiles#uo-getpetsmax) · [Italiano](IT-UO-Topic-mobiles#uo-getpetsmax) · [Español](ES-UO-Topic-mobiles#uo-getpetsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetsmax) · [日本語](JA-UO-Topic-mobiles#uo-getpetsmax) · [한국어](KO-UO-Topic-mobiles#uo-getpetsmax)

<a name="uo-getpetsmax-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetPetsMax();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios máximos de control de mascotas.

<a name="uo-getpetsmax-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getpetsmax-valor-devuelto"></a>
### Valor devuelto

int - espacios máximos de control de mascotas, 0...255 en el modelo cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-getpetsmax-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FollowersMax si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsMax/FollowersMax informa el límite total de espacios permitidos por el servidor desde el estado type >= 3, no espacios libres. Puede haber más espacios ocupados que el límite. Considere la capacidad libre como máxima - corriente, reemplazando el resultado negativo por 0. El equipo no suelta nada, no domestica ni invoca nada.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-getpetsmax-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpetsmax-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="uo-getpetsmax-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetPetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isnpc-explicit"></a>
## UO.IsNPC

[Українська](UO-Topic-mobiles#uo-isnpc-explicit) · [Русский](RU-UO-Topic-mobiles#uo-isnpc-explicit) · [English](EN-UO-Topic-mobiles#uo-isnpc-explicit) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc-explicit) · [Français](FR-UO-Topic-mobiles#uo-isnpc-explicit) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc-explicit) · [Español](ES-UO-Topic-mobiles#uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc-explicit) · [日本語](JA-UO-Topic-mobiles#uo-isnpc-explicit) · [한국어](KO-UO-Topic-mobiles#uo-isnpc-explicit)

<a name="uo-isnpc-explicit-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsNPC(object? arg0);
```

Comprueba el mobile cargado con el serial pasado explícitamente.

<a name="uo-isnpc-explicit-parámetros"></a>
### Parámetros

- `id` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.
- `ObjID` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.

<a name="uo-isnpc-explicit-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado, no eliminado mobile. int 0: un objeto desconocido serial o un objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": tu propio personaje y otros jugadores también dan 1.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-isnpc-explicit-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- El administrador del juego trata a IsNpc e IsNPC como variantes del mismo nombre; en el código fuente C#, utilice la ortografía exacta del formulario público. Este resultado no puede distinguir de manera confiable al jugador de NPC; Las reglas para esta distinción dependen del servidor.

En C# los caracteres del nombre distinguen entre mayúsculas y minúsculas: UO.IsNPC requiere un argumento; el formulario UO.IsNpc() sin argumentos selecciona self. Ambos nombres buscan mobile, incluidos los jugadores, en lugar de exclusivamente NPC.

<a name="uo-isnpc-explicit-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isnpc-explicit-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="uo-isnpc-explicit-1-comprueba-serial-de-tu-propio-personaje---guión-directo"></a>
#### 1. Comprueba serial de tu propio personaje - guión directo

**Parámetros y flujo de ejecución:**

- Esta forma C# requiere un argumento. El propio personaje también da 1; esta es una prueba de mobile y no exclusivamente de NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="uo-isnpc-explicit-2-seleccione-el-objetivo-cargado-antes-de-leer-las-coordenadas-función-de-script"></a>
#### 2. Seleccione el objetivo cargado antes de leer las coordenadas: función de script

**Parámetros y flujo de ejecución:**

- La serie se toma de lasttarget. Las coordenadas se leen solo si el cliente conoce mobile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="uo-isnpc-explicit-3-comparar-personaje-y-mochila---clase-de-escenario"></a>
#### 3. Comparar personaje y mochila - Clase de escenario

**Parámetros y flujo de ejecución:**

- El personaje que entra al mundo es mobile y la mochila es un objeto. El resultado se refiere al momento de la lectura local.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

---

<a name="uo-isnpc"></a>
## UO.IsNpc

[Українська](UO-Topic-mobiles#uo-isnpc) · [Русский](RU-UO-Topic-mobiles#uo-isnpc) · [English](EN-UO-Topic-mobiles#uo-isnpc) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc) · [Français](FR-UO-Topic-mobiles#uo-isnpc) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc) · [Español](ES-UO-Topic-mobiles#uo-isnpc) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc) · [日本語](JA-UO-Topic-mobiles#uo-isnpc) · [한국어](KO-UO-Topic-mobiles#uo-isnpc)

<a name="uo-isnpc-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

<a name="uo-isnpc-parámetros"></a>
### Parámetros

- `id` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.
- `ObjID` - Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. Sólo IsNpc también tiene un formulario sin argumentos registrado: se utiliza self.

<a name="uo-isnpc-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado, no eliminado mobile. int 0: un objeto desconocido serial o un objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": tu propio personaje y otros jugadores también dan 1.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-isnpc-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- El administrador del juego trata a IsNpc e IsNPC como variantes del mismo nombre; en el código fuente C#, utilice la ortografía exacta del formulario público. Este resultado no puede distinguir de manera confiable al jugador de NPC; Las reglas para esta distinción dependen del servidor.

<a name="uo-isnpc-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isnpc-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="uo-isnpc-1-pon-a-prueba-tu-propio-personaje---guión-directo"></a>
#### 1. Pon a prueba tu propio personaje - guión directo

**Parámetros y flujo de ejecución:**

- La forma sin argumentos selecciona self. El resultado 1/0 no es serial y no distingue a NPC del jugador.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="uo-isnpc-2-distinguir-entre-mobile-objeto-y-objetivo-desconocido-es-una-función-del-script"></a>
#### 2. Distinguir entre mobile, objeto y objetivo desconocido es una función del script

**Parámetros y flujo de ejecución:**

- Preseleccione lasttarget. Primero se comprueba la carga del objeto; la clasificación mobile no define su hostilidad.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="uo-isnpc-3-leer-visitas-conocidas-por-el-cliente-solo-desde-mobile---clase-de-script"></a>
#### 3. Leer visitas conocidas por el cliente solo desde mobile - clase de script

**Parámetros y flujo de ejecución:**

- El servidor puede normalizar los accesos de otras personas. El cheque no solicita el estado completo.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

---

<a name="uo-mobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Українська](UO-Topic-mobiles#uo-mobilecanberenamed) · [Русский](RU-UO-Topic-mobiles#uo-mobilecanberenamed) · [English](EN-UO-Topic-mobiles#uo-mobilecanberenamed) · [Deutsch](DE-UO-Topic-mobiles#uo-mobilecanberenamed) · [Français](FR-UO-Topic-mobiles#uo-mobilecanberenamed) · [Italiano](IT-UO-Topic-mobiles#uo-mobilecanberenamed) · [Español](ES-UO-Topic-mobiles#uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed) · [日本語](JA-UO-Topic-mobiles#uo-mobilecanberenamed) · [한국어](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

<a name="uo-mobilecanberenamed-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.MobileCanBeRenamed(object? arg0);
```

Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.

<a name="uo-mobilecanberenamed-parámetros"></a>
### Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="uo-mobilecanberenamed-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo IsRenamable. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-mobilecanberenamed-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

<a name="uo-mobilecanberenamed-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-mobilecanberenamed-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="uo-mobilecanberenamed-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- Este es el último permiso del servidor, por ejemplo para una mascota. El comando no cambia el nombre del objeto y no garantiza que el servidor acepte una solicitud posterior.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mobilecanberenamed-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo IsRenamable. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="uo-mobilecanberenamed-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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

---

<a name="uo-notoriety"></a>
## UO.Notoriety

[Українська](UO-Topic-mobiles#uo-notoriety) · [Русский](RU-UO-Topic-mobiles#uo-notoriety) · [English](EN-UO-Topic-mobiles#uo-notoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-notoriety) · [Français](FR-UO-Topic-mobiles#uo-notoriety) · [Italiano](IT-UO-Topic-mobiles#uo-notoriety) · [Español](ES-UO-Topic-mobiles#uo-notoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-notoriety) · [日本語](JA-UO-Topic-mobiles#uo-notoriety) · [한국어](KO-UO-Topic-mobiles#uo-notoriety)

<a name="uo-notoriety-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Notoriety();
```

Lee la reputación del personaje desde el modelo del cliente.

<a name="uo-notoriety-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-notoriety-valor-devuelto"></a>
### Valor devuelto

int — 0=desconocido, 1=inocente, 2=aliado, 3=gris, 4=criminal, 5=enemigo, 6=asesino, 7=invulnerable. Este es un código de estado, no hue, karma o fama. Desconocido mobile da 0.

<a name="uo-notoriety-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

<a name="uo-notoriety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-notoriety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="uo-notoriety-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La reputación del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="uo-notoriety-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el cálculo o condición mostrada.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-notoriety-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- El cambio que se compara es la reputación del personaje. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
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

---

<a name="uo-petscurrent"></a>
## UO.PetsCurrent

[Українська](UO-Topic-mobiles#uo-petscurrent) · [Русский](RU-UO-Topic-mobiles#uo-petscurrent) · [English](EN-UO-Topic-mobiles#uo-petscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-petscurrent) · [Français](FR-UO-Topic-mobiles#uo-petscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-petscurrent) · [Español](ES-UO-Topic-mobiles#uo-petscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petscurrent) · [日本語](JA-UO-Topic-mobiles#uo-petscurrent) · [한국어](KO-UO-Topic-mobiles#uo-petscurrent)

<a name="uo-petscurrent-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PetsCurrent();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios de control de mascotas ocupados.

<a name="uo-petscurrent-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-petscurrent-valor-devuelto"></a>
### Valor devuelto

int - espacios de control de mascotas ocupados, 0...255 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-petscurrent-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Followers si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsCurrent/Followers informa espacios de control ocupados desde su estado type >= 3. Una mascota puede ocupar varios espacios; Las reglas para las criaturas convocadas y domesticadas las establece el servidor. Este no es el número de mobile visibles, ni la lista de mascotas ID, ni el número de animales cercanos.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-petscurrent-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-petscurrent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="uo-petscurrent-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-petsmax"></a>
## UO.PetsMax

[Українська](UO-Topic-mobiles#uo-petsmax) · [Русский](RU-UO-Topic-mobiles#uo-petsmax) · [English](EN-UO-Topic-mobiles#uo-petsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-petsmax) · [Français](FR-UO-Topic-mobiles#uo-petsmax) · [Italiano](IT-UO-Topic-mobiles#uo-petsmax) · [Español](ES-UO-Topic-mobiles#uo-petsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petsmax) · [日本語](JA-UO-Topic-mobiles#uo-petsmax) · [한국어](KO-UO-Topic-mobiles#uo-petsmax)

<a name="uo-petsmax-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.PetsMax();
```

Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada. Followers muestra las ranuras de control ocupadas, FollowersMax es su límite total. Este no es el número de animales cercanos ni el comando de movimiento Follow.
Lee el contador de estado de tu personaje: espacios máximos de control de mascotas.

<a name="uo-petsmax-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-petsmax-valor-devuelto"></a>
### Valor devuelto

int - espacios máximos de control de mascotas, 0...255 en el modelo cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="uo-petsmax-comportamiento"></a>
### Comportamiento

- Por ejemplo, 3 de 5 está ocupado; el espacio 2 está libre. El valor 4 puede significar cuatro criaturas para un espacio, una para cuatro o alguna otra combinación. Para una criatura en 2, el espacio de verificación “ocupado <máximo” no es suficiente: necesitas máximo - actual >= 2. El costo de una criatura específica y el límite los determina el servidor; no sustituya la constante 5 por FollowersMax.
- 0 no prueba que la mascota esté perdida, fallecida o liberada: puede estar vacía o el estado aún no ha sido actualizado. Un aumento en el contador es sólo una señal adicional de un cambio de control; no determina qué criatura es domesticada. Consulta también los mensajes del servidor y de la propia mascota. Estos espacios no son iguales a los lugares en el establo.
- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.FollowersMax si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- PetsMax/FollowersMax informa el límite total de espacios permitidos por el servidor desde el estado type >= 3, no espacios libres. Puede haber más espacios ocupados que el límite. Considere la capacidad libre como máxima - corriente, reemplazando el resultado negativo por 0. El equipo no suelta nada, no domestica ni invoca nada.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- RegisterCharacterGetterAliases agrega funciones faltantes sin argumentos y nombres en línea para el campo. Las ramas de compatibilidad existentes leen el mismo campo puente. El caso del nombre no es importante; intrínseco sin paréntesis se lee nuevamente si no es anulado por una variable.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="uo-petsmax-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-petsmax-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="uo-petsmax-1-calcule-los-espacios-disponibles-antes-de-salir-guión-directo"></a>
#### 1. Calcule los espacios disponibles antes de salir: guión directo

**Parámetros y flujo de ejecución:**

- actual - ocupado, máximo - límite, freeSlots - diferencia. Con un límite desconocido/cero o datos inconsistentes, el ejemplo termina sin afirmar que el espacio está libre. El comando solo lee el estado más reciente, no solicita una nueva actualización.

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-2-verificar-la-capacidad-antes-de-domesticar-animales-función-de-secuencia-de-comandos"></a>
#### 2. Verificar la capacidad antes de domesticar animales: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Primero seleccione el animal deseado para que su ID esté en lasttarget. requiredSlots=2 - configuración de ejemplo, reemplázala con el costo real de esta criatura en tu servidor. Si no hay suficiente espacio, no se establece el objetivo y no se solicita la habilidad. De lo contrario, la cola del objetivo se prepara ANTES del argumento único UseSkill("Domesticación de animales"). Iniciar un intento no garantiza el éxito: la habilidad, el alcance, la domesticación y la respuesta del servidor son importantes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-3-comprobación-de-reutilización-para-criaturas-de-diferentes-costos---clase-de-escenario"></a>
#### 3. Comprobación de reutilización para criaturas de diferentes costos - clase de escenario

**Parámetros y flujo de ejecución:**

- CanAddFollower es un ayudante de usuario completamente declarado, no un nuevo comando UO. Devuelve 1/true si hay un límite de caché suficiente; en caso contrario, 0/false. El parámetro extraSlots es el costo de la criatura que se AGREGA, no su type/ID. 2 - ejemplo; La función no domestica ni convoca. La verificación debe repetirse inmediatamente antes de actuar.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-rename"></a>
## UO.Rename

[Українська](UO-Topic-mobiles#uo-rename) · [Русский](RU-UO-Topic-mobiles#uo-rename) · [English](EN-UO-Topic-mobiles#uo-rename) · [Deutsch](DE-UO-Topic-mobiles#uo-rename) · [Français](FR-UO-Topic-mobiles#uo-rename) · [Italiano](IT-UO-Topic-mobiles#uo-rename) · [Español](ES-UO-Topic-mobiles#uo-rename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-rename) · [日本語](JA-UO-Topic-mobiles#uo-rename) · [한국어](KO-UO-Topic-mobiles#uo-rename)

<a name="uo-rename-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Rename(object? arg0, object? arg1);
```

Solicita un cambio de nombre de personaje/mascota.

<a name="uo-rename-parámetros"></a>
### Parámetros

- `mobile` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `MobID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `newName` — Texto a través de ToString; guardado como transmitido.
- `NewName` — Texto a través de ToString; guardado como transmitido.

<a name="uo-rename-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-rename-comportamiento"></a>
### Comportamiento

- El orden es serial, luego el nuevo nombre. Puente.RenameMobile llama a GameActions.Rename(serial, nombre). API no verifica CanChangeName ni cambia el Name local.
- El servidor verifica el permiso para cambiar el nombre. Para mascota, primero marque MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

<a name="uo-rename-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-rename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-rename-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita un cambio de nombre de personaje/mascota.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- El orden es serial, luego el nuevo nombre. Puente.RenameMobile llama a GameActions.Rename(serial, nombre). API no verifica CanChangeName ni cambia el Name local.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El servidor verifica el permiso para cambiar el nombre. Para mascota, primero marque MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-renamemobile"></a>
## UO.RenameMobile

[Українська](UO-Topic-mobiles#uo-renamemobile) · [Русский](RU-UO-Topic-mobiles#uo-renamemobile) · [English](EN-UO-Topic-mobiles#uo-renamemobile) · [Deutsch](DE-UO-Topic-mobiles#uo-renamemobile) · [Français](FR-UO-Topic-mobiles#uo-renamemobile) · [Italiano](IT-UO-Topic-mobiles#uo-renamemobile) · [Español](ES-UO-Topic-mobiles#uo-renamemobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-renamemobile) · [日本語](JA-UO-Topic-mobiles#uo-renamemobile) · [한국어](KO-UO-Topic-mobiles#uo-renamemobile)

<a name="uo-renamemobile-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.RenameMobile(object? arg0, object? arg1);
```

Solicita un cambio de nombre de personaje/mascota.

<a name="uo-renamemobile-parámetros"></a>
### Parámetros

- `mobile` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `MobID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `newName` — Texto a través de ToString; guardado como transmitido.
- `NewName` — Texto a través de ToString; guardado como transmitido.

<a name="uo-renamemobile-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-renamemobile-comportamiento"></a>
### Comportamiento

- El orden es serial, luego el nuevo nombre. Puente.RenameMobile llama a GameActions.Rename(serial, nombre). API no verifica CanChangeName ni cambia el Name local.
- El servidor verifica el permiso para cambiar el nombre. Para mascota, primero marque MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

<a name="uo-renamemobile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-renamemobile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-renamemobile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita un cambio de nombre de personaje/mascota.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- El orden es serial, luego el nuevo nombre. Puente.RenameMobile llama a GameActions.Rename(serial, nombre). API no verifica CanChangeName ni cambia el Name local.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El servidor verifica el permiso para cambiar el nombre. Para mascota, primero marque MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
