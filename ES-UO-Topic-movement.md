[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Movimiento

[UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento.


[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Movimiento de personajes, construcción de caminos, puertas, obstáculos y retrasos de pasos. Los comandos para mover cosas se encuentran en Elementos → Moving Elementos.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Follow | [UO.Follow](ES-UO-Topic-movement#uo-follow) - seguimiento en segundo plano, distancia y parada. |
| Move | [UO.Move](ES-UO-Topic-movement#uo-move) |
| MoveXY | [UO.MoveXY](ES-UO-Topic-movement#uo-movexy) |
| MoveXYZ | [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz) |
| NewMoveXY | [UO.NewMoveXY](ES-UO-Topic-movement-Part-2#uo-newmovexy) |
| Step | [UO.Step](ES-UO-Topic-movement-Part-2#uo-step) |
| StepQ | [UO.StepQ](ES-UO-Topic-movement-Part-2#uo-stepq) |
| PMove | [UO.PMove](ES-UO-Topic-movement-Part-2#uo-pmove) |
| Direction | [UO.Direction](ES-UO-Topic-movement#uo-direction) |
| CalcDir | [UO.CalcDir](ES-UO-Topic-movement#uo-calcdir) |
| AlwaysRun | [UO.AlwaysRun](ES-UO-Topic-movement#uo-alwaysrun) |
| Búsqueda de caminos | [UO.GetPathArray](ES-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](ES-UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](ES-UO-Topic-movement-Part-2#uo-newmovexy) |
| GetPathArray | [UO.GetPathArray](ES-UO-Topic-movement#uo-getpatharray) |
| GetPathArray3D | [UO.GetPathArray3D](ES-UO-Topic-movement#uo-getpatharray3d) |
| ClientPath | [UO.ClientPath](ES-UO-Topic-profiles-configuration#uo-clientpath) - ruta a la carpeta del cliente, no la ruta del juego; consulte Perfiles y configuración. |
| Doors | [UO.OpenDoor](ES-UO-Topic-movement-Part-2#uo-opendoor) · [UO.LastStepQUsedDoor](ES-UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](ES-UO-Topic-movement-Part-2#uo-moveopendoor) |
| Obstacles | [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) · [UO.SetBadLocation](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Configuración de movimiento | [UO.moveCheckStamina](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Predicted X / Y / Z | [UO.PredictedX](ES-UO-Topic-movement-Part-2#uo-predictedx) · [UO.PredictedY](ES-UO-Topic-movement-Part-2#uo-predictedy) · [UO.PredictedZ](ES-UO-Topic-movement-Part-2#uo-predictedz) |
| Temporizadores de movimiento | [UO.GetRunMountTimer](ES-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](ES-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](ES-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Movimiento

[UO.Move](ES-UO-Topic-movement#uo-move) · [UO.MoveXY](ES-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](ES-UO-Topic-movement-Part-2#uo-newmovexy) · [UO.Step](ES-UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](ES-UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](ES-UO-Topic-movement-Part-2#uo-pmove) · [UO.MoveOn](ES-UO-Topic-movement#uo-moveon) · [UO.MoveOff](ES-UO-Topic-movement#uo-moveoff) · [UO.MoverStop](ES-UO-Topic-movement#uo-moverstop) · [UO.CancelMove](ES-UO-Topic-movement#uo-cancelmove) · [UO.Moving](ES-UO-Topic-movement#uo-moving) · [UO.IsMoving](ES-UO-Topic-movement#uo-ismoving) · [UO.GetRun](ES-UO-Topic-movement#uo-getrun) · [UO.IsRunning](ES-UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](ES-UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](ES-UO-Topic-movement#uo-fixwalk)

### Direction

[UO.Dir](ES-UO-Topic-movement#uo-dir) · [UO.Direction](ES-UO-Topic-movement#uo-direction) · [UO.GetDir](ES-UO-Topic-movement#uo-getdir) · [UO.GetDirection](ES-UO-Topic-movement#uo-getdirection) · [UO.CalcDir](ES-UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](ES-UO-Topic-movement-Part-2#uo-predicteddirection)

### Encontrar caminos

[UO.GetPathArray](ES-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](ES-UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](ES-UO-Topic-movement#uo-addstep) · [UO.AddDir](ES-UO-Topic-movement#uo-adddir)

### puertas

[UO.OpenDoor](ES-UO-Topic-movement-Part-2#uo-opendoor) · [UO.LastStepQUsedDoor](ES-UO-Topic-movement#uo-laststepquseddoor)

### Configuración de movimiento

[UO.moveBetweenTwoCorners](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](ES-UO-Topic-movement-Part-2#uo-moveturncost)

### Predicho X / Y / Z

[UO.PredictedX](ES-UO-Topic-movement-Part-2#uo-predictedx) · [UO.PredictedY](ES-UO-Topic-movement-Part-2#uo-predictedy) · [UO.PredictedZ](ES-UO-Topic-movement-Part-2#uo-predictedz)

### Temporizadores de movimiento

[UO.GetRunMountTimer](ES-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](ES-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](ES-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.NewMoveXY

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-movement-Part-2#uo-newmovexy)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-movement#uo-getpatharray3d)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Partes de la referencia

[1](ES-UO-Topic-movement) · [2](ES-UO-Topic-movement-Part-2)

## Referencia completa de comandos

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddDir(object? directions);
```

<a name="uo-adddir-parámetros"></a>
### Parámetros

- `directions` es una cadena guardada en la lista heredada. El significado y el formato del valor dependen del script compatible que lo utilice.

<a name="uo-adddir-valor-devuelto"></a>
### Valor devuelto

`void`. El asiento añadido no es confirmación del movimiento.

<a name="uo-adddir-comportamiento"></a>
### Comportamiento

- El valor se agrega a la lista `AddDir` del estado de ejecución actual. La llamada en sí no pasa un paquete de movimiento, no mueve el personaje y no tiene un captador público documentado para leer esta lista.

<a name="uo-adddir-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-adddir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-guarde-la-dirección-como-una-entrada-compatible-con-legado-sin-mover-el-personaje---guión-directo"></a>
#### 1. Guarde la dirección como una entrada compatible con legado sin mover el personaje. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde la dirección como una entrada compatible con legado sin mover el personaje.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-pase-el-valor-de-la-variable-a-la-lista-heredada-adddir---función-de-guión"></a>
#### 2. Pase el valor de la variable a la lista heredada AddDir. - función de guión

**Parámetros y flujo de ejecución:**

- Pase el valor de la variable a la lista heredada AddDir.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-cada-llamada-agrega-otra-entrada-de-cadena-al-estado-de-ejecución---clase-de-guión"></a>
#### 3. Cada llamada agrega otra entrada de cadena al estado de ejecución. - clase de guión

**Parámetros y flujo de ejecución:**

- Cada llamada agrega otra entrada de cadena al estado de ejecución.
- El procedimiento auxiliar tampoco envía un comando de movimiento.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-adddir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**Parámetros:** `directions` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="uo-addstep-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddStep(object? directions);
```

<a name="uo-addstep-parámetros"></a>
### Parámetros

- `directions` es el valor que el tiempo de ejecución convierte en texto y agrega a la lista de compatibilidad `AddStep`. La dirección en sí no es interpretable.

<a name="uo-addstep-valor-devuelto"></a>
### Valor devuelto

`void`. La llamada no devuelve un valor y no confirma el movimiento.

<a name="uo-addstep-comportamiento"></a>
### Comportamiento

- Cada llamada agrega una representación de cadena del argumento a la lista `AddStep` del estado de ejecución actual. Esta entrada heredada no envía un comando de movimiento y no tiene un captador público en la implementación actual.

<a name="uo-addstep-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-addstep-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-escriba-el-valor-en-la-lista-heredada-el-personaje-no-se-mueve---guión-directo"></a>
#### 1. Escriba el valor en la lista heredada; el personaje no se mueve. - guión directo

**Parámetros y flujo de ejecución:**

- Escriba el valor en la lista heredada; el personaje no se mueve.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-pasar-valor-de-texto-se-almacena-como-un-registro-en-lugar-de-ejecutarse-como-una-dirección---función-de-guión"></a>
#### 2. Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección. - función de guión

**Parámetros y flujo de ejecución:**

- Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-cada-llamada-agrega-una-entrada-separada-a-addstep-del-tiempo-de-ejecución-actual---clase-de-guión"></a>
#### 3. Cada llamada agrega una entrada separada a AddStep del tiempo de ejecución actual. - clase de guión

**Parámetros y flujo de ejecución:**

- Cada llamada agrega una entrada separada a AddStep del tiempo de ejecución actual.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addstep-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**Parámetros:** `directions` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-alwaysrun"></a>
## UO.AlwaysRun

[Українська](UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="uo-alwaysrun-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

Lee o cambia la configuración de ejecución constante del perfil ClassicUO actual.

<a name="uo-alwaysrun-parámetros"></a>
### Parámetros

- `enabled` - `0` desactiva la ejecución constante; cualquier valor distinto de cero lo activa.

<a name="uo-alwaysrun-valor-devuelto"></a>
### Valor devuelto

El formulario sin argumentos devuelve `1` si la configuración está habilitada, `0` en caso contrario. La forma del argumento devuelve `null`.

<a name="uo-alwaysrun-comportamiento"></a>
### Comportamiento

- El valor se lee del perfil actual. La configuración cambia `AlwaysRun` y guarda el perfil actual. Sin un perfil activo, el captador devuelve `0` y el configurador informa un error en el registro del cliente y no cambia la configuración.

<a name="uo-alwaysrun-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-alwaysrun-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-lea-la-configuración-1-significa-que-la-ejecución-constante-está-habilitada---guión-directo"></a>
#### 1. Lea la configuración; 1 significa que la ejecución constante está habilitada. - guión directo

**Parámetros y flujo de ejecución:**

- Lea la configuración; 1 significa que la ejecución constante está habilitada.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-habilite-la-ejecución-constante-y-guarde-la-configuración-del-perfil-actual---función-de-guión"></a>
#### 2. Habilite la ejecución constante y guarde la configuración del perfil actual. - función de guión

**Parámetros y flujo de ejecución:**

- Habilite la ejecución constante y guarde la configuración del perfil actual.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-deshabilite-la-ejecución-constante-solo-si-está-actualmente-habilitada---clase-de-guión"></a>
#### 3. Deshabilite la ejecución constante solo si está actualmente habilitada. - clase de guión

**Parámetros y flujo de ejecución:**

- Deshabilite la ejecución constante solo si está actualmente habilitada.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alwaysrun-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-alwaysrun-uoalwaysrun--uoalwaysrun"></a>
#### `UO.AlwaysRun()` — `UO.AlwaysRun()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.AlwaysRun`](ES-Runtime-Helpers-A#helper-ac455260eed42009).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](ES-Runtime-Helpers-A#helper-a4c9a7424f4cc4c4): `bridge.AlwaysRun()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => bridge.AlwaysRun();
```

<a name="uo-alwaysrun-uoalwaysrunenabled--uoalwaysruninteger"></a>
#### `UO.AlwaysRun(enabled)` — `UO.AlwaysRun(Integer)`

**Parámetros:** `enabled` (Integer)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.AlwaysRun`](ES-Runtime-Helpers-B#helper-be2e98974c040621).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](ES-Runtime-Helpers-4#helper-47521b8be5519992): `bridge.AlwaysRun(enabled)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-calcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="uo-calcdir-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcula la dirección de un punto del mundo a otro. El personaje no se mueve.

<a name="uo-calcdir-parámetros"></a>
### Parámetros

- `xfrom` — Coordenada X del punto de partida.
- `yfrom` — Coordenada Y del punto de partida.
- `xto`: la coordenada de asignación X.
- `yto`: la coordenada de asignación Y.

<a name="uo-calcdir-valor-devuelto"></a>
### Valor devuelto

int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.

<a name="uo-calcdir-comportamiento"></a>
### Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

<a name="uo-calcdir-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-calcdir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-cálculo-directo---guión-directo"></a>
#### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- Origen (100,100), destino (101,100): X aumenta, Y no cambia. Retornos principales int 2 - este. El comando de movimiento no se llama.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-comprobar-correctamente-el-resultado-es-función-del-script"></a>
#### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- Ambos puntos son iguales (100,100). dirección=100 significa una coincidencia, por lo que Main devuelve string "ya está allí". En diferentes puntos funcionará otra sucursal. Es 100 el que está marcado, no true.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-calcdir-3-análisis-completo-del-script-clase-de-script"></a>
#### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- Al pasar de (20,20) a (19,21), X disminuye, Y aumenta: UO.CalcDir devuelve 5. RebuildDirection muestra todas las ramas de este algoritmo y también proporciona 5. Principal devuelve "5:5". Los cuatro parámetros del asistente tienen el mismo significado de coordenadas.
- int - código de dirección: 0=norte, 1=noreste, 2=este, 3=sureste, 4=sur, 5=suroeste, 6=oeste, 7=noroeste. Los puntos coincidentes dan 100. Esto no es un bool: 0 significa norte, no fracaso; 1 significa noreste, no éxito. No pase 100 al comando de paso como dirección.
- Las coordenadas originales se restan de las coordenadas de destino y luego se verifican los signos de las diferencias. Y decreciente es el norte, X creciente es el este. Si ambas coordenadas cambian, se elige la diagonal independientemente de la magnitud de las diferencias. Si ambas diferencias son cero - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-calcdir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Parámetros:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](ES-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="uo-cancelmove-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.CancelMove();
```

Desactiva permitir un mayor movimiento por parte del script a través de MoveOff.

<a name="uo-cancelmove-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-cancelmove-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-cancelmove-comportamiento"></a>
### Comportamiento

- Llama a MoveOff, lo que coloca el tiempo de ejecución/administrador en el estado MoveEnabled=false. Para permitir el movimiento nuevamente, se necesita MoveOn. El comando no revierte los pasos que ya se han enviado.

<a name="uo-cancelmove-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-cancelmove-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-denegar-movimiento---guión-directo"></a>
#### 1. Denegar movimiento - guión directo

**Parámetros y flujo de ejecución:**

- Los siguientes comandos de movimiento respetan la resolución que se desactiva.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-permitir-movimiento-nuevamente---función-de-script"></a>
#### 2. Permitir movimiento nuevamente - función de script

**Parámetros y flujo de ejecución:**

- MoveOn restaura explícitamente la resolución.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-parada-de-protección-si-no-hay-conexión-clase-de-script"></a>
#### 3. Parada de protección si no hay conexión: clase de script

**Parámetros y flujo de ejecución:**

- Una conexión desconectada se utiliza como condición para prohibir pasos posteriores.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmove-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](ES-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="uo-dir-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Dir();
```

Lee la dirección del carácter del modelo del cliente.

<a name="uo-dir-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-dir-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="uo-dir-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-dir-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-dir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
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

<a name="uo-dir-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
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
<a name="uo-dir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-dir-uodir--uodir"></a>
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

<a name="uo-direction"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="uo-direction-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Direction();
```

Lee la dirección del carácter del modelo del cliente.

<a name="uo-direction-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-direction-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="uo-direction-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-direction-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-direction-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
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

<a name="uo-direction-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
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
<a name="uo-direction-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-direction-uodirection--uodirection"></a>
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

<a name="uo-fixwalk"></a>
## UO.FixWalk

[Українська](UO-Topic-movement#uo-fixwalk) · [Русский](RU-UO-Topic-movement#uo-fixwalk) · [English](EN-UO-Topic-movement#uo-fixwalk) · [Deutsch](DE-UO-Topic-movement#uo-fixwalk) · [Français](FR-UO-Topic-movement#uo-fixwalk) · [Italiano](IT-UO-Topic-movement#uo-fixwalk) · [Español](ES-UO-Topic-movement#uo-fixwalk) · [繁體中文](ZH-TW-UO-Topic-movement#uo-fixwalk) · [日本語](JA-UO-Topic-movement#uo-fixwalk) · [한국어](KO-UO-Topic-movement#uo-fixwalk)

<a name="uo-fixwalk-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.FixWalk();
```

Imprime un aviso de que ClassicUO no requiere el parche de cliente nativo heredado FixWalk.

<a name="uo-fixwalk-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-fixwalk-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-fixwalk-comportamiento"></a>
### Comportamiento

- La rama ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

<a name="uo-fixwalk-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-fixwalk-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-aviso-de-compatibilidad-secuencia-de-comandos-directa"></a>
#### 1. Aviso de compatibilidad: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El mensaje describe la falta de necesidad del parche antiguo.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-procedimiento-de-llamada-función-de-script"></a>
#### 2. Procedimiento de llamada: función de script

**Parámetros y flujo de ejecución:**

- El procedimiento de compatibilidad no cambia el mundo del juego.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

<a name="uo-fixwalk-3-continuación-de-guión---clase-de-guión"></a>
#### 3. Continuación de guión - Clase de guión

**Parámetros y flujo de ejecución:**

- Después del mensaje de diagnóstico, la ejecución continúa.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixwalk-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-fixwalk-uofixwalk--uofixwalk"></a>
#### `UO.FixWalk()` — `UO.FixWalk()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-0#helper-06d9ae6e2892a47c).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-follow"></a>
## UO.Follow

Follow aplica UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners y una instantánea de SetBadLocation/SetBadObject. La distancia de aproximación 0 también es válida para personajes y es independiente de UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Habilita el seguimiento en segundo plano del carácter cargado/NPC o el movimiento al punto X, Y, Z. Durante el movimiento, el cliente verifica las condiciones de parada transmitidas; el script continúa su ejecución inmediatamente después de la llamada.

<a name="uo-follow-parámetros"></a>
### Parámetros

- `target` — Serie de caracteres/NPC: int, cadena hexadecimal/decimal, lasttarget o nombre guardado previamente mediante AddObject. Estos no son graphic/type ni coordenadas. No puedes seguirte a ti mismo ni a un objeto. 0 deja de seguir. Sin argumentos, Follow() también lo detiene; la vista no aparece.
- `distance` — Tolerancia X/Y en celdas: máxima |dx| y |dy|. Para el carácter int 0..18, el valor predeterminado es 1; La diferencia Z hasta 16 es aceptable. Para el punto int 0..18, se requiere el argumento: 0 requiere X/Y exacto, 2 permite detenerse dentro de dos celdas; Z debe coincidir exactamente. Un valor no válido no reemplaza el comportamiento anterior.
- `running` - valor compatible con bool: true/1 - correr, false/0 - caminar; el valor predeterminado es true. Los límites de velocidad del servidor, la resistencia, la parálisis y los obstáculos persisten. La bandera no acelera los pasos del servidor.
- `stopConditions` — Matriz opcional de condiciones de detención: cuarto argumento para carácter, sexto para coordenadas. Cada elemento es una matriz de exactamente tres valores [campo, comparación, umbral]. el campo y la comparación son cadenas, el umbral es int/double; para banderas true/false (1/0) son adecuadas. La activación de CUALQUIER condición finaliza Follow (OR). Una matriz vacía no agrega condiciones. El número de elementos no se limita a elementos fijos 3/5/10, sino que está limitado por la memoria; Las listas grandes se revisan en partes. Los campos y unidades permitidos se enumeran a continuación; un campo desconocido, un operador o un formulario de matriz no válido provoca un error antes de que se reemplace el antiguo Follow.
- `x`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `y`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `z`: solo formularios con argumentos 5/6: altura mundial entera -128..127. Esta altura es necesaria para la finalización, así que especifique la Z de la superficie disponible del piso deseado. No hay valores separados de "cualquier Z" ni selección automática de altura.

<a name="uo-follow-valor-devuelto"></a>
### Valor devuelto

int 1 (true): el cliente ha aceptado el siguiente modo o se ha completado una solicitud de detención; int 0 (false): no hay ningún personaje adecuado cargado, el jugador no está disponible/muerto, el objetivo está fuera de la vista, la distancia es incorrecta o el cliente no apoya al equipo. Este no es el resultado de la llegada, ni serial, ni el número de pasos. En C# use if (resultado!= 0) o if (resultado == 1); El resultado es del tipo int, no bool. Los errores de tipo/nombre de objeto desconocido pueden provocar un error de secuencia de comandos. Para las coordenadas, 0 también significa X/Y/Z o tolerancia no válida. 1 significa aceptar solo la tarea en segundo plano; La llegada y la ocupación futura aún no se han confirmado.

<a name="uo-follow-comportamiento"></a>
### Comportamiento

- Exactamente un modo Follow por cliente: carácter o coordenadas. Una llamada exitosa reemplaza nuevamente el objetivo y los parámetros. Un desafío fallido no anula el objetivo anterior. Para seguir a un personaje, este ya debe estar en la lista de Móviles cargados dentro de ClientViewRange; el punto de coordenadas puede estar más lejos que la vista.
- Al alcanzar una distancia cercana al personaje, la marcha se detiene, pero el modo permanece activado y reanuda el movimiento cuando el objetivo se aleja. Cerca del punto de referencia, la tarea se completa si se cumplen la tolerancia X/Y y la Z exacta. El comando no informa una accesibilidad garantizada de la ruta cuando se inicia.
- Follow(), Follow(0), MoverStop(), el movimiento manual del mouse/flecha, una nueva ruta de script o el seguimiento de un cliente estándar detendrán este modo. TerminateAll/Terminate("all") también lo detiene. Cancelar un script de propietario que aún se está ejecutando lo detiene Follow.
- Ambos modos terminan cuando el mapa o el personaje cambian, el jugador muere o la conexión se desconecta. Seguir al personaje también se detiene cuando el objetivo desaparece de la memoria/vista. La aparición posterior de un objetivo no activa automáticamente el modo: se necesita un nuevo Follow.
- Cerrar IDE no detiene el modo. La terminación normal de un script en ejecución deja Follow habilitado. Una pausa de script no es en sí misma una pausa para ese modo de cliente; antes de hacer una pausa, use Follow(0) cuando el movimiento necesite detenerse.
- Pathfinder calcula la ruta en fragmentos en la transmisión del juego; una búsqueda incompleta no se reinicia. Para mobile la actualización de ruta normal se limita a 500 ms. Después de un fallo o terminación de una ruta sin aproximación, los primeros tres retrasos de reintento son 1000 ms, luego 2000, 4000 y un máximo de 5000 ms. El contador de rebotes se reinicia cuando cambia el jugador o el objetivo X/Y/Z; cambiar el objetivo puede reducir la espera hasta 500 ms. No hay un límite general en el número de repeticiones para un objetivo mobile disponible: el modo puede permanecer activo sin moverse, así que configúrelo en transcurrido o deténgalo explícitamente. La tarea de coordenadas finaliza cuando la ruta falla por completo.
- Campos de distancia/tiempo: distancia: distancia actual al objetivo en celdas max(abs(dx),abs(dy)); altura — diferencia absoluta Z en unidades mundiales; transcurrido: milisegundos desde que se aceptó este Follow. distancia > 12 se detiene cuando se mueve más de 12 celdas, transcurrida >= 30000 - después de 30 segundos. Un éxito repetido Follow inicia la cuenta regresiva nuevamente.
- El estado de tu personaje: self.hp / self.mana / self.stam - valores actuales; self.hppercent / self.manapercent / self.stampercent - porcentajes 0..100 del máximo correspondiente. Máximo desconocido (<=0) significa valor desconocido: la condición para esta característica no se activa, en lugar de recibir el 0 ficticio.
- Campos lógicos para tu personaje: self.poisoned (envenenado), self.paralyzed (paralizado), self.hidden (oculto). Valores 1/0. En la matriz de condiciones Follow, la regla para el campo "self.paralyzed" con el operador "=" y el valor true deja de seguirse cuando se paraliza. Este es el nombre de cadena del campo de regla, no la variable C# self.
- Campos de destino: target.dead - muerto mobile, target.hidden - oculto, target.visible - visible para el cliente (no CheckLOS), target.hp / target.hppercent - cargado HP/percent. Si se desconoce HP max, la condición HP falla. El servidor puede enviar la escala relativa HP del personaje de otra persona, por lo que hppercent le resulta más conveniente.
- Campos de destino adicionales: target.notoriety - estado 0..7 (0 desconocido, 1 Inocente, 2 Aliado, 3 Gris, 4 Criminal, 5 Enemigo, 6 Asesino, 7 Invulnerable); objetivo.body - numérico graphic del cuerpo. Ésta no es ropa type. Por ejemplo, target.notoriety != 2 deja de rastrear cuando se pierde el estado de Aliado.
- Cuando se llama, se captura una copia de las condiciones, incluidos los umbrales numéricos. Cambiar la matriz/variable de origen no actualiza el modo; repita Follow con la nueva matriz. El modo cancelado no se reanuda cuando ya no se cumple la condición.
- Las condiciones se verifican tanto durante el movimiento como cuando el personaje ya está cerca del objetivo. Se verifica una lista regular de hasta elementos 64 en un cuadro de juego, la siguiente verificación no es antes que después de 250 ms. Una lista más grande: 64 elementos por cuadro, luego una pausa 250 ms. El campo transcurrido puede detenerse más tarde del umbral durante la duración de la verificación/cuadro: no es un cronómetro preciso.
- Hasta que no se complete la primera comprobación de toda la lista no se inicia una nueva ruta. Si la condición ya se cumple, Follow devolverá 1 para la solicitud aceptada y luego se detendrá en la actualización sin el primer paso. Es posible que ya se hayan enviado paquetes de pasos del movimiento anterior.
- Las nuevas condiciones no desactivan los motivos de detención obligatoria: pérdida de objetivo/jugador/tarjeta/enlace, muerte del jugador, cancelación del propietario, Terminate todos y movimientos manuales/de otro tipo. El código de script no se ejecuta en el hilo del juego; Solo se verifican los valores locales enumerados.
- Formas de coordenadas: Follow(x,y,z,distancia,corriendo) y Follow(x,y,z,distancia,corriendo,stopConditions). Los primeros cinco argumentos son obligatorios. Follow(x,y,z) no es una notación abreviada para coordenadas: los tres argumentos todavía significan objetivo, distancia, carrera.
- En el modo de coordenadas, la distancia en la condición significa la distancia restante a lo largo de X/Y hasta el punto, la altura es la diferencia absoluta con respecto a su Z; transcurrido y todo self.* funciona como de costumbre. Los campos target.* no son válidos: el punto no tiene HP, cuerpo ni estado. Intentar pasarlos provoca un error de secuencia de comandos hasta que se reemplaza el modo anterior.
- Las condiciones se comprueban antes de la primera ruta, durante su cálculo y mientras el personaje se mueve. La activación de cualquier condición elimina la tarea y cancela la ruta que le pertenece. La frecuencia y el procesamiento de listas grandes es el mismo que seguir a un personaje; Es posible que se completen los pasos ya enviados al servidor.
- La tarea de coordenadas finaliza cuando se alcanza el punto o la búsqueda y movimiento falla/finaliza sin llegar a él. No se activan infinitos reintentos a un punto inalcanzable. Se conservan los recálculos internos normales de Pathfinder para obstáculos. Una vez completado, abandonar la ubicación no reanuda la tarea.
- Si Pathfinder ya envió los últimos pasos y completó la ruta, pero esos pasos aún se están ejecutando/esperando confirmación, la tarea continúa verificando las condiciones. La cola de pasos enviados en sí no se borra: debe ser procesada mediante el mecanismo normal de movimiento y confirmación del servidor.
- La lista se puede ensamblar a través de List.Add al DO... final del ciclo o FOR y luego pasar una vez a checks.ToArray() como último argumento del formulario apropiado. No es necesario volver a llamar a Follow en cada iteración: esto reemplaza el modo y restablece el tiempo transcurrido. El número de filas no se limita a un número pequeño, sino que el conjunto de campos admitidos se limita a los campos enumerados anteriormente.
- Después de 2000 ms sin cambiar el X/Y/Z del jugador, mobile-Follow puede volver a solicitar la ruta al objetivo estacionario. La verificación se realiza solo cuando llega la próxima fecha límite, fuera de la búsqueda, después de que se liberan Player.Steps y la cola de Walker, y cuando se permite el siguiente paso. No tiene ningún coste moverse a un ritmo lento y esperar confirmaciones; Los pasos enviados no se borran. Coordinate Follow no desencadena una repetición externa interminable: la restauración de su ruta está a cargo del Pathfinder limitado.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.
- El controlador compara el número de su propia solicitud de movimiento, no el hecho AutoWalking: el final natural del camino no se considera un comando extraño. StopOwnedPath transfiere el número almacenado a StopAutoWalkIfRequestGeneration. La nueva solicitud externa finaliza la antigua Follow; detenerlo no cancela la nueva ruta de otra persona.

<a name="uo-follow-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-follow-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-ejecutar-después-del-último-objetivo-script-directo"></a>
#### 1. Ejecutar después del último objetivo: script directo

**Parámetros y flujo de ejecución:**

- líder - serial del último objetivo. La unidad confirma la aceptación del régimen, no la llegada. Una vez finalizado el método, el modo continúa funcionando hasta que el objetivo se detiene/pierde.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-camine-tres-casillas-y-luego-deténgase-función-de-script"></a>
#### 2. Camine tres casillas y luego deténgase: función de script

**Parámetros y flujo de ejecución:**

- UO.Wait se mide en milisegundos. Follow(0) desactiva el siguiente modo general; Los movimientos posteriores del objetivo ya no causan movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-limite-el-tiempo-de-viaje-y-garantice-apagarlo---clase-de-escenario"></a>
#### 3. Limite el tiempo de viaje y garantice apagarlo - clase de escenario

**Parámetros y flujo de ejecución:**

- distancia=2, corriendo=true; expectativas máximas de 20 sobre 500 ms. Exists comprueba la presencia de un objeto, pero no la accesibilidad del camino. `finally` detiene el modo durante la salida/error normal; La cancelación de emergencia del propietario también corre a cargo del cliente.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-deténgase-por-distancia-su-hp-o-tiempo---guión-directo"></a>
#### 4. Deténgase por distancia, su HP o tiempo - guión directo

**Parámetros y flujo de ejecución:**

- Detenerse por CUALQUIER condición: el objetivo está más lejos de las celdas 12 O nuestro HP no han pasado más de 40% O 30 segundos. Este no es AND. StopWhen se proporciona en su totalidad, se puede incluir en Incluir. Uno significa aceptación, no llegada.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-agregar-condiciones-a-través-de-una-lista-sin-un-tamaño-predefinido---función-de-script"></a>
#### 5. Agregar condiciones a través de una lista sin un tamaño predefinido - función de script

**Parámetros y flujo de ejecución:**

- Nos detenemos si el objetivo ha desaparecido/muerto/ya no es un Aliado, no queda más de 5 de resistencia o la diferencia en Z ha excedido 16. false significa caminar. ToArray pasa una lista de líneas de condición; El tamaño no se especifica de antemano. Si el objetivo ya no es un aliado, el movimiento no comenzará.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-siga-hasta-acercarse-luego-apague-el-modo-por-completo---clase-de-escenario"></a>
#### 6. Siga hasta acercarse, luego apague el modo por completo - clase de escenario

**Parámetros y flujo de ejecución:**

- Distancia mantenida 1, condición de parada <=3; comprobar cada 250 ms puede notar un logro retrasado. El tiempo de espera de 15000 ms no permite el seguimiento indefinidamente. Devolver Follow sigue significando aceptación, sin llegar a tres casillas.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-recopilar-condiciones-en-do-fin-de-ciclo-detenerse-en-el-estado-5-o-6---script-directo"></a>
#### 7. Recopilar condiciones en DO... fin de ciclo: detenerse en el estado 5 o 6 - script directo

**Parámetros y flujo de ejecución:**

- while recopila una condición separada para cada elemento de estado. Deténgase en el estado 5 O 6, propio HP <=40% O después de 30000 ms. Los estados vacíos omitirán el ciclo, pero las dos condiciones siguientes permanecerán. Agregue nuevas líneas hasta Follow; un cambio posterior a Lista no cambia la copia ya instalada. Para verificaciones de antecedentes, no es necesario repetir el cuerpo del bucle.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-expresiones-propias-al-final-del-bucle-until-y-una-parada-obligatoria-en-finalmente---función-de-script"></a>
#### 8. Expresiones propias al final del bucle UNTIL y una parada obligatoria en Finalmente - función de script

**Parámetros y flujo de ejecución:**

- StopEscort(líder, startedAt) devuelve bool compatible con 1/0: objetivo más allá de las celdas 12 O propio HP <=30 O 30 han pasado segundos. Añadir || (otra_condición); Para una combinación obligatoria de dos controles, utilice (condiciónA && condiciónB). El HP desconocido se puede leer como 0; el ejemplo luego se niega a comenzar. Mientras se ejecuta el script, verifica las expresiones aproximadamente cada 250 ms; pausar el script detiene estas comprobaciones. Finalmente envía una parada en caso de salida/error normal; La cancelación del propietario también es rastreada por el cliente. Si el objetivo ha desaparecido y el cliente ya se ha detenido Follow, este ciclo finalizará según sus propios términos, a más tardar en la verificación del tiempo de espera. Para trabajar después del final del método, utilice el cuarto argumento, como en los ejemplos anteriores.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-ejecutar-exactamente-x-y-z---clase-de-script"></a>
#### 9. Ejecutar exactamente X, Y, Z - Clase de script

**Parámetros y flujo de ejecución:**

- Cinco argumentos: X=1445, Y=1690, Z=0, tolerancia X/Y=0, ejecutar. La devolución 1 significa aceptación, no llegada ya completada. Una vez allí, la tarea se apagará por completo. Para detenerse anticipadamente manualmente, llame al UO.Follow(0).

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-hasta-un-punto-con-parada-según-tu-hp-parálisis-o-tiempo---un-guión-directo"></a>
#### 10. Hasta un punto con parada según tu HP, parálisis o tiempo - un guión directo

**Parámetros y flujo de ejecución:**

- En HP <=40%, parálisis, o después de 30 segundos, el cliente detiene su ruta actual. De lo contrario, la tarea finalizará dentro de dos celdas X/Y de (1445,1690), estrictamente en Z=0. Las comprobaciones continúan tanto durante la búsqueda de caminos como durante el movimiento; Esta no es una verificación única antes del inicio. target.* no se aplica aquí.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-ir-al-grano-pero-acabar-con-la-escolta-tres-celdas-antes-es-función-del-guion"></a>
#### 11. Ir al grano, pero acabar con la escolta tres celdas antes es función del guion

**Parámetros y flujo de ejecución:**

- distancia=0 en la llamada especifica una llegada exacta, pero la condición distancia<=3 finaliza la tarea antes, cuando la siguiente verificación detecta dicha distancia. false significa caminar. La diferencia Z>16 o 20000 ms también detiene la tarea. La dirección no garantiza la transitabilidad; reemplace el desplazamiento con su punto de ruta.

<a name="uo-follow-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-follow-uofollow--uofollow"></a>
#### `UO.Follow()` — `UO.Follow()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
#### `UO.Follow(target)` — `UO.Follow(Any)`

**Parámetros:** `target` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
#### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Parámetros:** `target` (Any), `distance` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
#### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Parámetros:** `target` (Any), `distance` (Any), `running` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
#### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Parámetros:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ES-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
#### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ES-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
#### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ES-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ES-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="uo-getdir-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetDir();
int UO.GetDir(object? id);
```

Lee la dirección del carácter del modelo del cliente.

<a name="uo-getdir-parámetros"></a>
### Parámetros

- `id`: objeto opcional solo en los formatos de parámetro único especificados: serial número/cadena hexadecimal, "self", "lasttarget" o nombre AddObject. Esto no es graphic/type. Sin argumentos, se lee el propio carácter. Antes de leer otro objeto, marque UO.Exists; un nombre desconocido no abre el alcance.

<a name="uo-getdir-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="uo-getdir-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getdir-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getdir-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdir-3-leer-propiedad-del-objeto-seleccionado---clase-de-script"></a>
#### 3. Leer propiedad del objeto seleccionado - clase de script

**Parámetros y flujo de ejecución:**

- El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. El gráfico/type no se transfiere aquí.
- Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto mundial.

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
            var targetValue = UO.GetDir("lasttarget");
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdir-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getdir-uogetdir--uogetdir"></a>
#### `UO.GetDir()` — `UO.GetDir()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](ES-Runtime-Helpers-F#helper-f980607d06f5862f).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](ES-Runtime-Helpers-F#helper-fd1142a34d004147): `GetDir("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```

<a name="uo-getdir-uogetdirid--uogetdirinteger"></a>
#### `UO.GetDir(id)` — `UO.GetDir(Integer)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](ES-Runtime-Helpers-5#helper-524e6476c4489f1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a name="uo-getdir-uogetdirid--uogetdirstring"></a>
#### `UO.GetDir(id)` — `UO.GetDir(String)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](ES-Runtime-Helpers-F#helper-fd1142a34d004147).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](ES-Runtime-Helpers-5#helper-524e6476c4489f1e): `GetDir(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="uo-getdirection-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? objID);
```

Lee la dirección del carácter del modelo del cliente.

<a name="uo-getdirection-parámetros"></a>
### Parámetros

- `objID`: objeto opcional solo en los formatos de parámetro único especificados: serial número/cadena hexadecimal, "self", "lasttarget" o nombre AddObject. Esto no es graphic/type. Sin argumentos, se lee el propio carácter. Antes de leer otro objeto, marque UO.Exists; un nombre desconocido no abre el alcance.

<a name="uo-getdirection-valor-devuelto"></a>
### Valor devuelto

int — dirección mobile sin bit en marcha: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para desconocido, mobile devuelve 0, que también significa norte.

<a name="uo-getdirection-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getdirection-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getdirection-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La dirección del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdirection-3-leer-propiedad-del-objeto-seleccionado---clase-de-script"></a>
#### 3. Leer propiedad del objeto seleccionado - clase de script

**Parámetros y flujo de ejecución:**

- El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. El gráfico/type no se transfiere aquí.
- Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto mundial.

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
            var targetValue = UO.GetDirection("lasttarget");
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdirection-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getdirection-uogetdirection--uogetdirection"></a>
#### `UO.GetDirection()` — `UO.GetDirection()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`](ES-Runtime-Helpers-E#helper-e83f04da6df95964).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getdirection-uogetdirectionobjid--uogetdirectionany"></a>
#### `UO.GetDirection(objID)` — `UO.GetDirection(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d349da02eec52ab6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="uo-getpatharray-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetPathArray(object? xdst, object? ydst, object? optimized, object? accuracy);
```

Devuelve la ruta desde la posición actual del personaje a X/Y sin realizar ningún movimiento.

<a name="uo-getpatharray-parámetros"></a>
### Parámetros

- `xdst` — Coordenada mundial X del destino, 0...65535. Esto no es serial ni una posición dentro de una encía.
- `ydst` — Coordenada mundial Y de destino, 0...65535.
- `optimized` - true permite transiciones diagonales; false deja cuatro direcciones rectas en esta forma compatible. Esto es diferente del significado Optimizado de MoveXY.
- `accuracy` — Tolerancia para X e Y en las celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.

<a name="uo-getpatharray-valor-devuelto"></a>
### Valor devuelto

Matriz de registros `[x,y,z]`, cada campo es un int. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es ArrayLength(ruta)-1 solo para una matriz que no esté vacía. Una matriz vacía `[]` significa que no se obtiene la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

<a name="uo-getpatharray-comportamiento"></a>
### Comportamiento

- El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para ejecutar, use NewMoveXY/MoveXYZ y verifique su propio resultado.
- La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- En el cliente, el cálculo se divide en porciones de hasta 32 nodos con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo.
- El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor.
- SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas de tiempo de ejecución en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar una Z arbitraria dentro de una pared como posición inicial válida.
- El mapa y las X/Y/Z iniciales proceden del personaje; tolerancia Z: 255. moveThroughNPC establece el umbral de resistencia; moveOpenDoor permite planificar a través de puertas. GetPathArray no abre puertas ni mueve al personaje.

<a name="uo-getpatharray-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpatharray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-descubra-el-número-de-pasos-guión-directo"></a>
#### 1. Descubra el número de pasos: guión directo

**Parámetros y flujo de ejecución:**

- Xdst: cinco celdas al este; Ydst ex; Optimizado=true; Precisión=0.
- El recuento incluye el punto de partida. La resta 1 se realiza solo después de verificar si hay una matriz que no esté vacía.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-2-enumerar-coordenadas-de-ruta-función-de-script"></a>
#### 2. Enumerar coordenadas de ruta: función de script

**Parámetros y flujo de ejecución:**

- Objetivo 1445/1690; Optimizado=false excluye diagonales; Precisión=1 resuelve la celda más cercana en el cuadrado de tolerancia.
- punto[0]/[1]/[2] - X/Y/Z. No es graphic, serial ni tipo de superficie.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-3-comprobar-ruta-antes-del-comando-de-movimiento-individual-clase-de-secuencia-de-comandos"></a>
#### 3. Comprobar ruta antes del comando de movimiento individual: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El primer equipo sólo cuenta el camino. El segundo verifica/ejecuta el movimiento nuevamente, callback=0, timeout=5000.
- Si solo necesitas ir, el GetPathArray preliminar es opcional y agrega trabajo.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpatharray-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
#### `UO.GetPathArray(xdst, ydst, optimized, accuracy)` — `UO.GetPathArray(Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-084436625bc54921).
- El mapa y las X/Y/Z iniciales proceden del personaje; tolerancia Z: 255. moveThroughNPC establece el umbral de resistencia; moveOpenDoor permite planificar a través de puertas. GetPathArray no abre puertas ni mueve al personaje.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="uo-getpatharray3d-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal);
```

Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y filtros adicionales.

<a name="uo-getpatharray3d-parámetros"></a>
### Parámetros

- `startX` — Mundo inicial X, 0...65535.
- `startY` — Mundo inicial Y, 0...65535.
- `startZ` — Altura inicial -128...127.
- `finishX` — Mundo objetivo X, 0...65535.
- `finishY` — Mundo objetivo Y, 0...65535.
- `finishZ` — Altura del objetivo -128...127.
- `map`: número de la tarjeta actualmente cargada, por ejemplo UO.WorldNum(). El otro mapa proporciona una matriz vacía que incluye X/Y/Z coincidente.
- `accuracyXY` — Tolerancia para X e Y en las celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.
- `accuracyZ` — Tolerancia de altura: abs (Z real - Z requerida), limitada por 0...255. El cero requiere una altitud precisa; 255 prácticamente desactiva el límite Z.
- `run`: indicador de ejecución compatible requerido. La solicitud no mueve nada; En este formulario, Optimizado siempre es true, por lo que ejecutar no cambia la secuencia de celdas ni el número de pasos.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- `maxSteps` — Número opcional de aristas de la ruta, sin el punto inicial. maxSteps > 0 impone un límite; cero, negativo u omitido no limita el número de pasos. UO.LimitMove comprueba por separado la distancia al destino.
- `maxDistance`: límite opcional en la distancia inicial máxima (abs(dx),abs(dy)) al objetivo. 0/ausencia lo desactiva. Esta no es la desviación permitida durante el recorrido ni la longitud del camino encontrado.
- `avoidMobiles` - true excluye los caracteres cargados X/Y, excepto self, por instantánea al comienzo de la llamada; La altura de este filtro no se tiene en cuenta. El valor predeterminado es false. Se sigue aplicando la verificación normal de autorización del cliente.
- `avoidStatics` - true excluye una celda con cualquier entrada estática, incluso transitable o a diferente altura. El valor predeterminado es false. Se trata de un filtro estricto y no sólo de una prohibición de muros infranqueables.
- `allowDoors` - true permite un camino tentativo a través de un mosaico de puerta encontrado, incluso si la puerta cerrada no pasa la verificación normal. El valor predeterminado es false. La puerta no se abre; El acceso, Z y la permeabilidad deberán comprobarse nuevamente durante la ejecución.
- `allowDiagonal` - true/ausente permite ocho direcciones con verificación de ángulo; false: solo cuatro direcciones hacia adelante.

<a name="uo-getpatharray3d-valor-devuelto"></a>
### Valor devuelto

Matriz de registros `[x,y,z]`, cada campo es un int. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es ArrayLength(ruta)-1 solo para una matriz que no esté vacía. Una matriz vacía `[]` significa que no se obtiene la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

<a name="uo-getpatharray3d-comportamiento"></a>
### Comportamiento

- El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para ejecutar, use NewMoveXY/MoveXYZ y verifique su propio resultado.
- La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- En el cliente, el cálculo se divide en porciones de hasta 32 nodos con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo.
- El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor.
- SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas de tiempo de ejecución en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar una Z arbitraria dentro de una pared como posición inicial válida.

<a name="uo-getpatharray3d-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getpatharray3d-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-camino-a-la-misma-altura-con-tolerancia-precisa---guión-directo"></a>
#### 1. Camino a la misma altura con tolerancia precisa - guión directo

**Parámetros y flujo de ejecución:**

- Los primeros tres valores son los X/Y/Z originales; los siguientes tres son el propósito.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 requieren una posición precisa. run=false no provoca caminar.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray3d-2-todos-los-parámetros-con-filtros-son-una-función-de-script"></a>
#### 2. Todos los parámetros con filtros son una función de script.

**Parámetros y flujo de ejecución:**

- Objetivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true sigue siendo un indicador de compatibilidad.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. La matriz puede estar vacía.
- El espacio libre de las puertas es una suposición de planificación; no hay garantía de apertura y paso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getpatharray3d-3-leer-el-último-punto-alcanzado---clase-de-guión"></a>
#### 3. Leer el último punto alcanzado - Clase de guión

**Parámetros y flujo de ejecución:**

- accuracyXY=2/accuracyZ=5 resuelve el punto adecuado más cercano; maxSteps=100.
- last es la última entrada en el plan, no la posición actual del personaje. El equipo no lo mueve.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpatharray3d-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](ES-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="uo-getrun-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetRun();
int UO.GetRun(object? id);
```

Comprueba la bandera de ejecución en la última dirección conocida mobile.

<a name="uo-getrun-parámetros"></a>
### Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o the nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. GetRun también tiene la forma GetRun() para self.

<a name="uo-getrun-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo Direction.Running. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self use Moving() también.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-getrun-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

<a name="uo-getrun-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getrun-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo Direction.Running. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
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

<a name="uo-getrun-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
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
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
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
<a name="uo-getrun-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getrun-uogetrun--uogetrun"></a>
#### `UO.GetRun()` — `UO.GetRun()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](ES-Runtime-Helpers-7#helper-7a1dc780695f5b7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](ES-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a name="uo-getrun-uogetrunid--uogetrunany"></a>
#### `UO.GetRun(id)` — `UO.GetRun(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](ES-Runtime-Helpers-B#helper-b08929da7711b8ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](ES-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="uo-getrunmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetRunMountTimer();
```

Muestra el intervalo configurado de un paso de carrera de un caballo en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="uo-getrunmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getrunmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 100 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 100. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="uo-getrunmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 100 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.

<a name="uo-getrunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getrunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetRunMountTimer() se llama sin argumentos. delayMs — intervalo de carrera a caballo; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrunmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 100 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
#### `UO.GetRunMountTimer()` — `UO.GetRunMountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-30b91a6684eafd46).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="uo-getrununmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetRunUnMountTimer();
```

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="uo-getrununmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getrununmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 200 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 200. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="uo-getrununmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.

<a name="uo-getrununmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getrununmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetRunUnmountTimer() se llama sin argumentos. delayMs - intervalo de carrera a pie; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrununmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 200 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrununmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
#### `UO.GetRunUnMountTimer()` — `UO.GetRunUnMountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-d1ff5c2d53324701).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="uo-getwalkmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetWalkMountTimer();
```

Muestra el intervalo configurado de un paso de marcha a caballo en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="uo-getwalkmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getwalkmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 200 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 200. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="uo-getwalkmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-getwalkmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getwalkmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetWalkMountTimer() se llama sin argumentos. delayMs — intervalo de caminata a caballo; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 200 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getwalkmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-94b3a30973f11448).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="uo-getwalkunmounttimer-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="uo-getwalkunmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getwalkunmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 400 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 400. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="uo-getwalkunmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 400 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-getwalkunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getwalkunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetWalkUnmountTimer() se llama sin argumentos. delayMs — intervalo de caminata; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkunmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 400 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getwalkunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="uo-ismoving-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsMoving();
```

Comprueba el movimiento de tu personaje.

<a name="uo-ismoving-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-ismoving-valor-devuelto"></a>
### Valor devuelto

int bool (1/0): 1 - el Buscatrazos automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-ismoving-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-ismoving-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-ismoving-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo — número 1 o 0; El texto del mensaje sirve como ejemplo de procesamiento de sucursales.
- 1: el Buscatrazos automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-2-comprobar-la-presencia-de-un-personaje-es-una-función-del-guión"></a>
#### 2. Comprobar la presencia de un personaje es una función del guión.

**Parámetros y flujo de ejecución:**

- El comando no tiene argumento de objeto: incluso después de Exists(self), solo lee su propio estado.
- Exists(self) verifica la carga de trabajo del jugador por separado del indicador solicitado. El mundo puede cambiar entre cheques.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-3-observe-el-cambio-de-estado-sin-esperar-indefinidamente---clase-de-script"></a>
#### 3. Observe el cambio de estado sin esperar indefinidamente - clase de script

**Parámetros y flujo de ejecución:**

- Las dos llamadas sin argumentos dicen self; UO.Wait(500) - pausa de medio segundo.
- Se comparan dos instantáneas de banderas. Se pueden omitir las transiciones entre planos; no es una suscripción a todos los eventos del servidor.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ismoving-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](ES-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](ES-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="uo-isrunning-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsRunning(object? objID);
```

Comprueba la bandera de ejecución en la última dirección conocida mobile.

<a name="uo-isrunning-parámetros"></a>
### Parámetros

- `objID` — Obligatorio serial/ID de un objeto específico: int, cadena hexadecimal o alias self, backpack, lasttarget, lastobject, lastcontainer, último estado, elemento de búsqueda, último cadáver o nombre AddObject. Esto no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún objetivo nuevo. El argumento es necesario; para usted, pase self.

<a name="uo-isrunning-valor-devuelto"></a>
### Valor devuelto

int 1 - cargado mobile tiene el atributo Direction.Running. int 0: falta el atributo, el objeto no es mobile, desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self use Moving() también.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-isrunning-comportamiento"></a>
### Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de UO.Wait u otra acción, el objeto y sus indicadores pueden cambiar.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

<a name="uo-isrunning-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isrunning-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- El argumento self selecciona explícitamente su carácter. estado: 1/0 únicamente.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-marque-seleccionado-mobile---función-de-script"></a>
#### 2. Marque seleccionado mobile - función de script

**Parámetros y flujo de ejecución:**

- IsNpc excluye sujeto y objeto desconocido. El objetivo almacena un único serial en lugar de una referencia activa a un lasttarget cambiante.
- El resultado se refiere al campo Direction.Running. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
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

<a name="uo-isrunning-3-comparar-el-estado-antes-y-después-de-la-pausa---clase-de-script"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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
<a name="uo-isrunning-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](ES-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-laststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="uo-laststepquseddoor-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Lee o cambia manualmente el indicador de intento de apertura de puerta del último comando StepQ.

<a name="uo-laststepquseddoor-parámetros"></a>
### Parámetros

- `value` — Entero opcional. Exactamente este número se almacena con el argumento; sin argumento, se realiza la lectura.

<a name="uo-laststepquseddoor-valor-devuelto"></a>
### Valor devuelto

int: marca guardada. El StepQ habitual lo restablece a 0 y, con moveOpenDoor habilitado, escribe el resultado TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. El formulario manual permite otros números. Esto no es un serial de puerta ni una confirmación de su apertura.

<a name="uo-laststepquseddoor-comportamiento"></a>
### Comportamiento

- El cheque no lee el estado de la puerta del servidor. La llamada alternativa OpenDoor no cambia la marca cero.
- Si StepQ falla antes de tiempo debido a la conexión/resistencia, el restablecimiento aún no se realiza, por lo que el valor anterior puede permanecer.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-laststepquseddoor-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-laststepquseddoor-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-marca-de-lectura---guión-directo"></a>
#### 1. Marca de lectura - guión directo

**Parámetros y flujo de ejecución:**

- Sin argumentos, se lee el número almacenado.
- No lo use como ID para UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-restablecer-antes-de-intentar-un-paso-función-de-script"></a>
#### 2. Restablecer antes de intentar un paso: función de script

**Parámetros y flujo de ejecución:**

- value=0 borra la marca anterior. dirección=2 — E; ejecutar=false.
- El resultado de StepQ y la marca de la puerta tienen significados diferentes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="uo-laststepquseddoor-3-guardar-y-restaurar-marca-clase-de-secuencia-de-comandos"></a>
#### 3. Guardar y restaurar marca: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- anterior: valor guardado.
- La recuperación manual no realiza ninguna acción en la puerta.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-laststepquseddoor-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-move"></a>
## UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Move();
```

Lee si hay una ruta automática o pasos de personajes que aún no se han completado.

<a name="uo-move-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-move-valor-devuelto"></a>
### Valor devuelto

int 1: Pathfinder está activo o los pasos permanecen en la cola de animación del personaje; 0: faltan ambos o el personaje no está cargado. Este no es el número de pasos, el resultado de alcanzar un objetivo anterior o una señal de mantener presionado el mouse.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-move-comportamiento"></a>
### Comportamiento

- El comando solo lee el estado. Si el resultado es distinto de cero, se actualiza el temporizador compatible TicksAnim. Los pasos solicitados por el mouse/teclas también se cuentan mientras permanecen en la cola.
- Para detener la ruta automática, utilice MoverStop. MoveOff controla otros pasos del teclado.

<a name="uo-move-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-move-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-mostrar-estado---guión-directo"></a>
#### 1. Mostrar estado - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- 0 no prueba que se haya logrado el objetivo: la ruta podría haberse cancelado.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-esperar-limitadamente-hasta-que-se-detenga-función-de-script"></a>
#### 2. Esperar limitadamente hasta que se detenga: función de script

**Parámetros y flujo de ejecución:**

- 100 espera más de 50 ms y establece el límite aproximado de 5 segundos.
- La realización de esta verificación no inicia ni detiene el movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-detener-ruta-activa---clase-de-script"></a>
#### 3. Detener ruta activa - Clase de script

**Parámetros y flujo de ejecución:**

- Move() comprueba la actividad, MoverStop() elimina la ruta.
- El servidor aún puede confirmar los paquetes ya enviados.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-move-uomove--uomove"></a>
#### `UO.Move()` — `UO.Move()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](ES-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](ES-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="uo-moveoff-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.MoveOff();
```

Desactiva los pasos clave compatibles con PMove.

<a name="uo-moveoff-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-moveoff-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-moveoff-comportamiento"></a>
### Comportamiento

- Cambia el indicador MoveEnabled en el estado de tiempo de ejecución. Este no es un bloqueo de caracteres universal: NewMoveXY, MoveXYZ, Step y el mouse no están controlados por esta bandera.
- MoveOff no detiene un Pathfinder que ya se está ejecutando; requiere MoverStop.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-moveoff-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveoff-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-cambiar-resolución-de-paso-clave-secuencia-de-comandos-directa"></a>
#### 1. Cambiar resolución de paso clave: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- La bandera PMove se cambia, sin valor de retorno.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-permitir-explícitamente-el-siguiente-pmove---función-de-script"></a>
#### 2. Permitir explícitamente el siguiente PMove - función de script

**Parámetros y flujo de ejecución:**

- MoveOn habilita pasos clave antes de PMove; MoveOff se apaga después de su finalización normal.
- Estos son comandos secuenciales; una bandera desactivada no significa una parada de emergencia para todos los procedimientos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveoff-3-desactive-los-pasos-y-elimine-la-ruta-automática-por-separado-clase-de-script"></a>
#### 3. Desactive los pasos y elimine la ruta automática por separado: clase de script

**Parámetros y flujo de ejecución:**

- Los dos equipos controlan diferentes mecanismos de movimiento.
- Move() lee la ruta automática; no lo considere una prueba de MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveoff-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](ES-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](ES-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="uo-moveon-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.MoveOn();
```

Habilita pasos clave PMove compatibles.

<a name="uo-moveon-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-moveon-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-moveon-comportamiento"></a>
### Comportamiento

- Cambia el indicador MoveEnabled en el estado de tiempo de ejecución. Este no es un bloqueo de caracteres universal: NewMoveXY, MoveXYZ, Step y el mouse no están controlados por esta bandera.
- MoveOff no detiene un Pathfinder que ya se está ejecutando; requiere MoverStop.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-moveon-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moveon-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-cambiar-resolución-de-paso-clave-secuencia-de-comandos-directa"></a>
#### 1. Cambiar resolución de paso clave: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- La bandera PMove se cambia, sin valor de retorno.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-permitir-explícitamente-el-siguiente-pmove---función-de-script"></a>
#### 2. Permitir explícitamente el siguiente PMove - función de script

**Parámetros y flujo de ejecución:**

- MoveOn habilita pasos clave antes de PMove; MoveOff se apaga después de su finalización normal.
- Estos son comandos secuenciales; una bandera desactivada no significa una parada de emergencia para todos los procedimientos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveon-3-restaurar-movimiento-clave-antes-de-pmove-clase-de-secuencia-de-comandos"></a>
#### 3. Restaurar movimiento clave antes de PMove: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- MoveOn habilita pasos clave de PMove compatibles y no devuelve un valor. El resultado del movimiento se comprueba mediante coordenadas; MoveOn no controla todos los modos de movimiento.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveon-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](ES-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](ES-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movexy"></a>
## UO.MoveXY

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
```

Mueve el personaje a X/Y con cinco parámetros requeridos y espera el resultado.

<a name="uo-movexy-parámetros"></a>
### Parámetros

- `xdst` — Coordenada mundial X del destino, 0...65535. Esto no es serial ni una posición dentro de una encía.
- `ydst` — Coordenada mundial Y de destino, 0...65535.
- `optimized` - true - modo normal de buscar y comprobar el camino a seguir; false: heurística reducida y verificación del paso más cercano. false no desactiva la evitación de obstáculos.
- `accuracy` — Tolerancia para X e Y en las celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.
- `running` - true/1 - ejecutar solicitud, false/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.

<a name="uo-movexy-valor-devuelto"></a>
### Valor devuelto

int 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. int 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. No es la cantidad de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de volver a la normalidad 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-movexy-comportamiento"></a>
### Comportamiento

- La ruta A* completa se construye antes del primer paso, en porciones cortas entre actualizaciones del cliente. Cuando Optimizado=true se marcan las siguientes celdas 4 de la ruta; cuando false es el paso más cercano. Se trata de una comprobación de la ruta ya calculada, y no de la distancia de toda la ruta ni de los controles deslizantes de desvío al mover el ratón.
- La falla del servidor DenyWalk o un nuevo obstáculo solicita un nuevo cálculo desde la posición actual después de completar la cola de pasos. El número de repeticiones y la frecuencia de recálculo son limitados; ningún camino puede finalizar el movimiento con 0.
- El recorrido pertenece al procedimiento que lo inició: su parada de emergencia anula el recorrido automático restante. Si otra carrera o usuario ya ha reemplazado la ruta, cancelar el propietario anterior no afecta la nueva ruta. Los pasos ya enviados no se recuperan.
- SetBadLocation y SetBadObject se utilizan como una instantánea de las prohibiciones del tiempo de ejecución actual cuando se inicia la ruta. Se guardan durante su recálculo interno. Cambiar o borrar listas afecta a la siguiente ruta, en lugar de sobrescribir una que ya está en progreso.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- El tiempo de espera se cuenta después de que se acepta la solicitud e incluye partes posteriores de búsqueda y recálculo. stopOnStuck no considera que una búsqueda en ejecución sea un carácter atascado; Una vez finalizada la planificación, no se vuelven a tener en cuenta cambios de posición. El 1/0 final verifica las coordenadas reales, no solo la preparación del camino.
- El resultado tiene en cuenta la posición local del cliente; La corrección posterior del servidor aún es posible. Ejecutar comandos de movimiento competitivos de diferentes rutinas cambia la ruta general del personaje.
- Las configuraciones moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost y moveBetweenTwoCorners afectan el rendimiento. avoidMobiles/openDoors explícito anula los valores correspondientes para esta llamada.
- El resultado 0 no indica la causa exacta. Verifique las coordenadas, la conexión, la resistencia y el registro; No repitas el movimiento infinitamente sin UO.Wait y un límite de intentos.
- El objetivo Z se toma cuando se llama, tolerancia Z=255. Para restricciones adicionales, utilice NewMoveXY; para seleccionar la altura - MoveXYZ.
- El puente principal registra el número de solicitud, las instancias de jugador/Pathfinder/mapa y el índice del mapa. Una nueva solicitud, cambio de contexto o rechazo final da 0; la verificación se repite después de leer las coordenadas y la última devolución de llamada. El tiempo de espera, maxSteps y callback=0 solo detienen la solicitud guardada, no una nueva ruta externa. El Bloqueado Temporal, mientras la recuperación sigue activa, no pierde la posesión: la espera continúa. Para el puente heredado externo sin IApiMovementOwnershipBridge, se conserva el mecanismo compatible anterior.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.

<a name="uo-movexy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movexy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-punto-exacto-a-pie---guión-directo"></a>
#### 1. Punto exacto a pie - guión directo

**Parámetros y flujo de ejecución:**

- Xdst: dos celdas al este; Ydst no cambia.
- Optimizado=true, Precisión=0, En ejecución=false. La llamada devuelve el resultado cuando se completa.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-objeto-de-aproximación---función-script"></a>
#### 2. Objeto de aproximación - función script

**Parámetros y flujo de ejecución:**

- Xdst/Ydst se leen del objeto seleccionado; debe ser un objeto del mundo, no un objeto dentro del contenedor.
- Precisión=1 te permite acercarte; Corriendo=true. Las alturas no se limitan a este desafío.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-resistencia-mínima-establecida-temporalmente---clase-de-escenario"></a>
#### 3. Resistencia mínima establecida temporalmente - clase de escenario

**Parámetros y flujo de ejecución:**

- Reemplace el objetivo 1445/1690 por el suyo propio. El umbral de resistencia se establece mediante una configuración separada, no el sexto parámetro MoveXY.
- Después de una devolución normal, se restaura el valor original. Si se produce una interrupción, no se ejecutan más líneas.

<a name="uo-movexy-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexy-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movexy-uomovexyxdst-ydst-optimized-accuracy-running--uomovexyanyanyanyanyany"></a>
#### `UO.MoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.MoveXY(Any,Any,Any,Any,Any)`

**Parámetros:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-1#helper-1d551c3e6f81d380).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](ES-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movexyz"></a>
## UO.MoveXYZ

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.

<a name="uo-movexyz-parámetros"></a>
### Parámetros

- `x` - Requerido int: coordenada mundial del destino X, 0..65535, en el mapa actual. No la coordenada gump.
- `y` - Requerido int: coordenada mundial del destino Y, 0..65535, en el mapa actual.
- `z` - Obligatorio int: altitud mundial objetivo -128..127. Ésta es la altura de la superficie, no el número del piso.
- `accuracyXY` - Obligatorio int. Tolerancia para X y Y en celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y preciso.
- `accuracyZ` - Obligatorio int. Tolerancia de altura: abs(real Z - requerido Z), limitado a 0..255. El cero requiere una altitud precisa; 255 prácticamente desactiva la limitación de Z.
- `running`: indicador booleano obligatorio. true/1: ejecutar solicitud, false/0: paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout` — Límite de espera opcional en milisegundos; un argumento faltante, 0 y un valor negativo indican la ausencia de este límite adicional. La cuenta regresiva comienza después de que se acepta la ruta para su ejecución; Este no es un límite estricto en la duración de toda la llamada junto con la preparación de la ruta.
- `maxSteps`: límite opcional de cambios de posición observados, no de paquetes de red. 0/negativo/ausente - sin este límite. Puede haber varios pasos entre encuestas, por lo que este no es un contador de celdas preciso.
- `avoidMobiles` — Bandera opcional: true prohíbe pasar por los caracteres que se tienen en cuenta; false permite el intento. Sin argumento, se utiliza moveThroughNPC. El servidor aún puede denegar el acceso.
- `openDoors` — Bandera opcional para abrir puertas en el camino. Sin argumento, se utiliza moveOpenDoor; true no proporciona acceso a puertas cerradas.

<a name="uo-movexyz-valor-devuelto"></a>
### Valor devuelto

int 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. int 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. No es la cantidad de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de volver a la normalidad 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-movexyz-comportamiento"></a>
### Comportamiento

- Cómo funciona, paso 1: verifica coordenadas, conexión configurada y condiciones de resistencia. Si el personaje ya está dentro de accuracyXY y accuracyZ, regresa inmediatamente a 1 sin una nueva ruta.
- Paso 2: construye una ruta en el mapa actual teniendo en cuenta la altura de la superficie, los obstáculos y las condiciones de paso seleccionadas. El modo optimizado está habilitado dentro del comando aquí; No es necesario pasar dicho parámetro a MoveXYZ.
- Paso 3: comienza a caminar o correr por la ruta y espera el resultado en el procedimiento actual. La línea después de la llamada se ejecuta una vez completada; la interfaz del cliente continúa funcionando.
- Paso 4: Si un paso falla o aparece un nuevo obstáculo, el cliente puede recalcular la ruta desde la posición actual. Los intentos son limitados. Cuando ocurre un tiempo de espera o se alcanza el límite de movimientos observables más allá del objetivo, el movimiento se detiene con 0.
- Paso 5: Una vez finalizado el movimiento, compara el X/Y/Z real del cliente con el objetivo. Se requieren ambos abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY y abs(Z-z)<=accuracyZ. Por ejemplo, para el objetivo 1279/540/20 con tolerancias 1 y 2 X=1278..1280, Y=539..541 son adecuados, Z=18..22.
- La forma mínima contiene seis argumentos: UO.MoveXYZ(1279,540,20,1,2,true). Se agregan argumentos adicionales a la derecha del tiempo de espera del orden, maxSteps, avoidMobiles, openDoors. Para concretar openDoors también se deben pasar las posiciones anteriores; No se admiten espacios en blanco entre comas.
- Diferencia con NewMoveXY: MoveXYZ toma la altura del objetivo como tercer argumento. NewMoveXY tiene un tercer argumento de Optimizado; No puedes transferir altitud allí. MoveXYZ no tiene devolución de llamada en este tiempo de ejecución.
- El recorrido pertenece al procedimiento que lo inició: su parada de emergencia anula el recorrido automático restante. Si otra carrera o usuario ya ha reemplazado la ruta, cancelar el propietario anterior no afecta la nueva ruta. Los pasos ya enviados no se recuperan.
- SetBadLocation y SetBadObject se utilizan como una instantánea de las prohibiciones del tiempo de ejecución actual cuando se inicia la ruta. Se guardan durante su recálculo interno. Cambiar o borrar listas afecta a la siguiente ruta, en lugar de sobrescribir una que ya está en progreso.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- El tiempo de espera se cuenta después de que se acepta la solicitud e incluye partes posteriores de búsqueda y recálculo. stopOnStuck no considera que una búsqueda en ejecución sea un carácter atascado; Una vez finalizada la planificación, no se vuelven a tener en cuenta cambios de posición. El 1/0 final verifica las coordenadas reales, no solo la preparación del camino.
- El resultado tiene en cuenta la posición local del cliente; La corrección posterior del servidor aún es posible. Ejecutar comandos de movimiento competitivos de diferentes rutinas cambia la ruta general del personaje.
- Las configuraciones moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost y moveBetweenTwoCorners afectan el rendimiento. avoidMobiles/openDoors explícito anula los valores correspondientes para esta llamada.
- El resultado 0 no indica la causa exacta. Verifique las coordenadas, la conexión, la resistencia y el registro; No repitas el movimiento infinitamente sin UO.Wait y un límite de intentos.
- El puente principal registra el número de solicitud, las instancias de jugador/Pathfinder/mapa y el índice del mapa. Una nueva solicitud, cambio de contexto o rechazo final da 0; la verificación se repite después de leer las coordenadas y la última devolución de llamada. El tiempo de espera, maxSteps y callback=0 solo detienen la solicitud guardada, no una nueva ruta externa. El Bloqueado Temporal, mientras la recuperación sigue activa, no pierde la posesión: la espera continúa. Para el puente heredado externo sin IApiMovementOwnershipBridge, se conserva el mecanismo compatible anterior.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.

<a name="uo-movexyz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movexyz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-celda-vecina-a-la-misma-altura---guión-directo"></a>
#### 1. Celda vecina a la misma altura - guión directo

**Parámetros y flujo de ejecución:**

- x/y/z es el punto objetivo. accuracyXY=0 y accuracyZ=0 requieren una posición precisa.
- corriendo=false - caminando. Si la superficie adyacente tiene una altura diferente, el resultado puede ser 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-acérquese-a-un-punto-a-la-altura-requerida-y-compruebe-el-resultado---función-de-script"></a>
#### 2. Acérquese a un punto a la altura requerida y compruebe el resultado - función de script

**Parámetros y flujo de ejecución:**

- Preparación: el personaje debe estar en el juego y el punto debe existir en el mapa actual. 1279/540/20 son coordenadas de entrenamiento: reemplácelas con su punto disponible, incluida la altura real de la superficie.
- 1. destinationX=1279 es el primer argumento, la coordenada mundial X del objetivo.
- 2. destinationY=540 es el segundo argumento, la coordenada mundial Y del objetivo.
- 3. destinationZ=20 - tercer argumento, altura. El equipo debe encontrar un pasaje o escalera; el valor 20 por sí solo no se transfiere al suelo.
- 4. accuracyXY=1 le permite terminar dentro de una celda a lo largo de cada coordenada horizontal. También es adecuada la celda contigua en diagonal.
- 5. accuracyZ=2 permite alturas desde 18 hasta 22 inclusive. Una coincidencia X/Y en otra planta no es suficiente para tener éxito.
- 6. running=true solicitudes en ejecución. Para caminar, reemplace true con false.
- 7. timeout=8000 limita la espera después de que comienza la ruta a ocho segundos. Pasado este tiempo, mientras el movimiento aún está en curso, el comando lo detiene y retorna 0.
- 8. maxSteps=100 limita el número de cambios de posición observados. Este no es el número exacto de cuadrados atravesados; Pueden ocurrir múltiples pasos entre sondeos.
- 9. avoidMobiles=true prohíbe pasar por los caracteres tenidos en cuenta al calcular la ruta.
- 10. openDoors=true permite intentos de abrir puertas en el camino. Esta bandera no evita una puerta cerrada ni las restricciones del servidor.
- alcanzado recibe int 1 o 0 después de que finaliza la llamada. si se alcanza == 1 ejecuta la rama exitosa; otra cosa maneja el fracaso para lograr el objetivo sin repetir interminablemente la orden.
- La última línea imprime el X/Y/Z actual para su verificación. Si el procedimiento se cancela, no se ejecutan más líneas, incluida esta salida.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-correr-con-límites-y-prohibición-de-abrir-puertas---clase-de-escenario"></a>
#### 3. Correr con límites y prohibición de abrir puertas - clase de escenario

**Parámetros y flujo de ejecución:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 de desplazamientos observados, avoidMobiles=true y openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-función-lista-para-usar-con-comentarios-dentro-del-script-script-directo"></a>
#### 4. Función lista para usar con comentarios dentro del script: script directo

**Parámetros y flujo de ejecución:**

- Las líneas con # son comentarios C#: se guardan durante la copia y no se ejecutan. El ejemplo contiene las dos partes necesarias: la función GoToPoint y el procedimiento ejecutable Main.
- Los seis parámetros GoToPoint se pasan a MoveXYZ sin modificaciones. Se especifican cuatro parámetros adicionales dentro de la función: 8000 ms, 100 cambios de posición observados, recorrido de caracteres y apertura de puerta.
- Para este propósito son adecuados 1279/540/20 con tolerancias 1/2 X=1278..1280, Y=539..541, Z=18..22. Un punto a otra altitud más allá de 18...22 no se considera alcanzado.
- Esta es una envoltura del comando real, y no una segunda implementación de búsqueda de rutas en el script. No llama a un GetPathArray adicional y no activa reintentos interminables. Si no se logra, el procedimiento de llamada recibe 0 y elige acciones adicionales.

<a name="uo-movexyz-velocidad-de-conducción-estándar"></a>
### Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ES-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ES-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ES-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ES-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ES-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="uo-moverstop-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.MoverStop();
```

Detiene la ruta automática de Pathfinder.

<a name="uo-moverstop-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-moverstop-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-moverstop-comportamiento"></a>
### Comportamiento

- Elimina el movimiento automático local. Los pasos ya enviados y las confirmaciones del servidor no se recuperan.
- Esto no es TerminateAll: la ejecución de las líneas de script restantes y otros procedimientos continúa.

<a name="uo-moverstop-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moverstop-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-eliminar-ruta---script-directo"></a>
#### 1. Eliminar ruta - script directo

**Parámetros y flujo de ejecución:**

- No hay argumentos.
- El comando no devuelve un código de éxito.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-detener-sólo-cuando-la-ruta-esté-activa---función-de-script"></a>
#### 2. Detener sólo cuando la ruta esté activa - función de script

**Parámetros y flujo de ejecución:**

- Move() lee el movimiento automático.
- Print — mensaje de script local; No es una confirmación del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moverstop-3-deje-de-moverse-y-verifique-la-posición---clase-de-script"></a>
#### 3. Deje de moverse y verifique la posición - clase de script

**Parámetros y flujo de ejecución:**

- UO.Wait=100 ms permite al cliente procesar los siguientes eventos.
- Después de detenerse, las coordenadas se leen por separado; el retraso no garantiza la recepción de todos los acuses de recibo de la red.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moverstop-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](ES-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="uo-moving-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Moving();
```

Comprueba el movimiento de tu personaje.

<a name="uo-moving-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-moving-valor-devuelto"></a>
### Valor devuelto

int bool (1/0): 1 - el Buscatrazos automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-moving-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moving-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-moving-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-comprueba-tu-propio-estado---guión-directo"></a>
#### 1. Comprueba tu propio estado - guión directo

**Parámetros y flujo de ejecución:**

- Los paréntesis vacíos dicen self. activo — número 1 o 0; El texto del mensaje sirve como ejemplo de procesamiento de sucursales.
- 1: el Buscatrazos automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-2-comprobar-la-presencia-de-un-personaje-es-una-función-del-guión"></a>
#### 2. Comprobar la presencia de un personaje es una función del guión.

**Parámetros y flujo de ejecución:**

- El comando no tiene argumento de objeto: incluso después de Exists(self), solo lee su propio estado.
- Exists(self) verifica la carga de trabajo del jugador por separado del indicador solicitado. El mundo puede cambiar entre cheques.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-3-observe-el-cambio-de-estado-sin-esperar-indefinidamente---clase-de-script"></a>
#### 3. Observe el cambio de estado sin esperar indefinidamente - clase de script

**Parámetros y flujo de ejecución:**

- Las dos llamadas sin argumentos dicen self; UO.Wait(500) - pausa de medio segundo.
- Se comparan dos instantáneas de banderas. Se pueden omitir las transiciones entre planos; no es una suscripción a todos los eventos del servidor.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moving-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](ES-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](ES-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento. UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
