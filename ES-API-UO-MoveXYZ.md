# UO.MoveXYZ

[Funciones internas y código fuente](ES-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-firmas-de-c"></a>
## Firmas de C#

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.

<a name="uo-movexyz-parámetros"></a>
## Parámetros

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
## Valor devuelto

int 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. int 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. No es la cantidad de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de volver a la normalidad 0.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

<a name="uo-movexyz-comportamiento"></a>
## Comportamiento

- Cómo funciona, paso 1: verifica coordenadas, conexión configurada y condiciones de resistencia. Si el personaje ya está dentro de accuracyXY y accuracyZ, regresa inmediatamente a 1 sin una nueva ruta.
- Paso 2: construye una ruta en el mapa actual teniendo en cuenta la altura de la superficie, los obstáculos y las condiciones de paso seleccionadas. El modo optimizado está habilitado dentro del comando aquí; No es necesario pasar dicho parámetro a MoveXYZ.
- Paso 3: comienza a caminar o correr por la ruta y espera el resultado en el procedimiento actual. La línea después de la llamada se ejecuta una vez completada; la interfaz del cliente continúa funcionando.
- Paso 4: Si un paso falla o aparece un nuevo obstáculo, el cliente puede recalcular la ruta desde la posición actual. Los intentos son limitados. Cuando ocurre un tiempo de espera o se alcanza el límite de movimientos observables más allá del objetivo, el movimiento se detiene con 0.
- Paso 5: Una vez finalizado el movimiento, compara el X/Y/Z real del cliente con el objetivo. Se requieren ambos abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY y abs(Z-z)<=accuracyZ. Por ejemplo, para el objetivo 1279/540/20 con tolerancias 1 y 2 X=1278..1280, Y=539..541 son adecuados, Z=18..22.
- La forma mínima contiene seis argumentos: UO.MoveXYZ(1279,540,20,1,2,true). Se agregan argumentos adicionales a la derecha del tiempo de espera del orden, maxSteps, avoidMobiles, openDoors. Para concretar openDoors también se deben pasar las posiciones anteriores; No se admiten espacios en blanco entre comas.
- El recorrido pertenece al procedimiento que lo inició: su parada de emergencia anula el recorrido automático restante. Si otra carrera o usuario ya ha reemplazado la ruta, cancelar el propietario anterior no afecta la nueva ruta. Los pasos ya enviados no se recuperan.
- SetBadLocation y SetBadObject se utilizan como una instantánea de las prohibiciones del tiempo de ejecución actual cuando se inicia la ruta. Se guardan durante su recálculo interno. Cambiar o borrar listas afecta a la siguiente ruta, en lugar de sobrescribir una que ya está en progreso.
- UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
- El tiempo de espera se cuenta después de que se acepta la solicitud e incluye partes posteriores de búsqueda y recálculo. El 1/0 final verifica las coordenadas reales, no solo la preparación del camino.
- El resultado tiene en cuenta la posición local del cliente; La corrección posterior del servidor aún es posible. Ejecutar comandos de movimiento competitivos de diferentes rutinas cambia la ruta general del personaje.
- Las configuraciones moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost y moveBetweenTwoCorners afectan el rendimiento. avoidMobiles/openDoors explícito anula los valores correspondientes para esta llamada.
- El resultado 0 no indica la causa exacta. Verifique las coordenadas, la conexión, la resistencia y el registro; No repitas el movimiento infinitamente sin UO.Wait y un límite de intentos.
- El puente principal registra el número de solicitud, las instancias de jugador/Pathfinder/mapa y el índice del mapa. Una nueva solicitud, cambio de contexto o rechazo final da 0; la verificación se repite después de leer las coordenadas. El tiempo de espera y maxSteps solo detienen la solicitud guardada, no una nueva ruta externa. El Bloqueado Temporal, mientras la recuperación sigue activa, no pierde la posesión: la espera continúa. Para el puente heredado externo sin IApiMovementOwnershipBridge, se conserva el mecanismo compatible anterior.
- Cuando quedan pasos en la ruta hacia el punto solicitado y el destino aún está por delante, el cliente mide el tiempo durante el que puede enviar un paso. Si durante 2 segundos en ese estado ningún paso entra en la cola de salida, el cliente recalcula la ruta desde su posición actual hacia el mismo destino. El tiempo cuenta cuando el ritmo de movimiento permite dar un paso y no hay pausa, resincronización, búsqueda de ruta, solicitudes de movimiento pendientes ni animaciones de paso en curso. Solo una respuesta real del servidor confirma o rechaza un paso enviado. El `timeout` configurado, el límite `maxSteps` o una detención manual pueden terminar el comando antes.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.

<a name="uo-movexyz-scripts-independientes-de-c"></a>
## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-movexyz-ejemplo-sencillo"></a>
### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-celda-vecina-a-la-misma-altura---guión-directo"></a>
### 1. Celda vecina a la misma altura - guión directo

**Parámetros y flujo de ejecución:**

- x/y/z es el punto objetivo. accuracyXY=0 y accuracyZ=0 requieren una posición precisa.
- corriendo=false - caminando. Si la superficie adyacente tiene una altura diferente, el resultado puede ser 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-acérquese-a-un-punto-a-la-altura-requerida-y-compruebe-el-resultado---función-de-script"></a>
### 2. Acérquese a un punto a la altura requerida y compruebe el resultado - función de script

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
### 3. Correr con límites y prohibición de abrir puertas - clase de escenario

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
### 4. Función lista para usar con comentarios dentro del script: script directo

**Parámetros y flujo de ejecución:**

- Las líneas con # son comentarios C#: se guardan durante la copia y no se ejecutan. El ejemplo contiene las dos partes necesarias: la función GoToPoint y el procedimiento ejecutable Main.
- Los seis parámetros GoToPoint se pasan a MoveXYZ sin modificaciones. Se especifican cuatro parámetros adicionales dentro de la función: 8000 ms, 100 cambios de posición observados, recorrido de caracteres y apertura de puerta.
- Para este propósito son adecuados 1279/540/20 con tolerancias 1/2 X=1278..1280, Y=539..541, Z=18..22. Un punto a otra altitud más allá de 18...22 no se considera alcanzado.
- Esta es una envoltura del comando real, y no una segunda implementación de búsqueda de rutas en el script. No llama a un GetPathArray adicional y no activa reintentos interminables. Si no se logra, el procedimiento de llamada recibe 0 y elige acciones adicionales.

<a name="uo-movexyz-velocidad-de-conducción-estándar"></a>
## Velocidad de conducción estándar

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
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
