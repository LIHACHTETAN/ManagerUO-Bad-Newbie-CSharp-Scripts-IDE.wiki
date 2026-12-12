# UO.Follow

[Funciones internas y código fuente](ES-Runtime-Movement-Internals#follow-request)

Follow aplica UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners y una instantánea de SetBadLocation/SetBadObject. La distancia de aproximación 0 también es válida para personajes y es independiente de UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-firmas-de-c"></a>
## Firmas de C#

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
## Parámetros

- `target` — Serie de caracteres/NPC: int, cadena hexadecimal/decimal, lasttarget o nombre guardado previamente mediante AddObject. Estos no son graphic/type ni coordenadas. No puedes seguirte a ti mismo ni a un objeto. 0 deja de seguir. Sin argumentos, Follow() también lo detiene; la vista no aparece.
- `distance` — Tolerancia X/Y en celdas: máxima |dx| y |dy|. Para el carácter int 0..18, el valor predeterminado es 1; [UO.FollowAccuracyZ](ES-API-UO-FollowAccuracyZ) fija la tolerancia Z, que por defecto vale 16. Para el punto int 0..18, se requiere el argumento: 0 requiere X/Y exacto, 2 permite detenerse dentro de dos celdas; Z debe coincidir exactamente. Un valor no válido no reemplaza el comportamiento anterior.
- `running` - valor compatible con bool: true/1 - correr, false/0 - caminar; el valor predeterminado es true. Los límites de velocidad del servidor, la resistencia, la parálisis y los obstáculos persisten. La bandera no acelera los pasos del servidor.
- `stopConditions` — Matriz opcional de condiciones de detención: cuarto argumento para carácter, sexto para coordenadas. Cada elemento es una matriz de exactamente tres valores [campo, comparación, umbral]. el campo y la comparación son cadenas, el umbral es int/double; para banderas true/false (1/0) son adecuadas. La activación de CUALQUIER condición finaliza Follow (OR). Una matriz vacía no agrega condiciones. El número de elementos no se limita a elementos fijos 3/5/10, sino que está limitado por la memoria; Las listas grandes se revisan en partes. Los campos y unidades permitidos se enumeran a continuación; un campo desconocido, un operador o un formulario de matriz no válido provoca un error antes de que se reemplace el antiguo Follow.
- `x`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `y`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `z` — Pasa `"all"` como `z` para aceptar cualquier altura alcanzable dentro de la distancia indicada de X e Y. Un Z numérico fija la altura de destino. La tolerancia `height` solo se aplica a un Z numérico.

<a name="uo-follow-valor-devuelto"></a>
## Valor devuelto

int 1 (true): el cliente ha aceptado el siguiente modo o se ha completado una solicitud de detención; int 0 (false): no hay ningún personaje adecuado cargado, el jugador no está disponible/muerto, el objetivo está fuera de la vista, la distancia es incorrecta o el cliente no apoya al equipo. Este no es el resultado de la llegada, ni serial, ni el número de pasos. En C# use if (resultado!= 0) o if (resultado == 1); El resultado es del tipo int, no bool. Los errores de tipo/nombre de objeto desconocido pueden provocar un error de secuencia de comandos. Para las coordenadas, 0 también significa X/Y/Z o tolerancia no válida. 1 significa aceptar solo la tarea en segundo plano; La llegada y la ocupación futura aún no se han confirmado.

<a name="uo-follow-comportamiento"></a>
## Comportamiento

- Exactamente un modo Follow por cliente: carácter o coordenadas. Una llamada exitosa reemplaza nuevamente el objetivo y los parámetros. Un desafío fallido no anula el objetivo anterior. Para seguir a un personaje, este ya debe estar en la lista de Móviles cargados dentro de ClientViewRange; el punto de coordenadas puede estar más lejos que la vista.
- Al alcanzar una distancia cercana al personaje, la marcha se detiene, pero el modo permanece activado y reanuda el movimiento cuando el objetivo se aleja. Cerca del punto de referencia, la tarea se completa si se cumplen la tolerancia X/Y y la Z exacta. El comando no informa una accesibilidad garantizada de la ruta cuando se inicia.
- Una llamada a `UO.Follow()` o `UO.Follow(0)` detiene la tarea en curso. Los obstáculos se registran al iniciar una ruta. Los pasos ya enviados al servidor todavía pueden completarse.
- Follow(), Follow(0), MoverStop(), el movimiento manual del mouse/flecha, una nueva ruta de script o el seguimiento de un cliente estándar detendrán este modo. TerminateAll/Terminate("all") también lo detiene. Cancelar un script de propietario que aún se está ejecutando lo detiene Follow.
- Cambiar de mapa o personaje, o morir, finaliza ambos modos. La pérdida de conexión suspende el `Follow` iniciado por el script. Puede reanudarse en el mismo mapa con el mismo personaje vivo si el script sigue activo y conserva el control del movimiento. Tras iniciar sesión, el cliente busca el objetivo ausente por ID aproximadamente cada 250 ms durante hasta 5 segundos. Una vez cargado, el objetivo debe estar dentro del alcance visual. Si el objetivo desaparece con la conexión activa, vuelve a llamar a `Follow`.
- La finalización normal o la cancelación del script que inició `Follow` detiene el seguimiento. El movimiento puede continuar si cierras el IDE o pausas el script. Para detenerlo antes de la pausa, llama a `UO.Follow(0)`.
- Pathfinder calcula la ruta en fragmentos en la transmisión del juego; una búsqueda incompleta no se reinicia. Para mobile la actualización de ruta normal se limita a 500 ms. Después de un fallo o terminación de una ruta sin aproximación, los primeros tres retrasos de reintento son 1000 ms, luego 2000, 4000 y un máximo de 5000 ms. El contador de rebotes se reinicia cuando cambia el jugador o el objetivo X/Y/Z; cambiar el objetivo puede reducir la espera hasta 500 ms. No hay un límite general en el número de repeticiones para un objetivo mobile disponible: el modo puede permanecer activo sin moverse, así que configúrelo en transcurrido o deténgalo explícitamente. La tarea de coordenadas finaliza cuando la ruta falla por completo.
- Campos de distancia/tiempo: distancia: distancia actual al objetivo en celdas max(abs(dx),abs(dy)); altura — diferencia absoluta Z en unidades mundiales; transcurrido: milisegundos desde que se aceptó este Follow. distancia > 12 se detiene cuando se mueve más de 12 celdas, transcurrida >= 30000 - después de 30 segundos. Un éxito repetido Follow inicia la cuenta regresiva nuevamente.
- El estado de tu personaje: self.hp / self.mana / self.stam - valores actuales; self.hppercent / self.manapercent / self.stampercent - porcentajes 0..100 del máximo correspondiente. Máximo desconocido (<=0) significa valor desconocido: la condición para esta característica no se activa, en lugar de recibir el 0 ficticio.
- Campos lógicos para tu personaje: self.poisoned (envenenado), self.paralyzed (paralizado), self.hidden (oculto). Valores 1/0. En la matriz de condiciones Follow, la regla para el campo "self.paralyzed" con el operador "=" y el valor true deja de seguirse cuando se paraliza. Este es el nombre de cadena del campo de regla, no la variable C# self.
- Campos de destino: target.dead - muerto mobile, target.hidden - oculto, target.visible - visible para el cliente (no CheckLOS), target.hp / target.hppercent - cargado HP/percent. Si se desconoce HP max, la condición HP falla. El servidor puede enviar la escala relativa HP del personaje de otra persona, por lo que hppercent le resulta más conveniente.
- Campos de destino adicionales: target.notoriety - estado 0..7 (0 desconocido, 1 Inocente, 2 Aliado, 3 Gris, 4 Criminal, 5 Enemigo, 6 Asesino, 7 Invulnerable); objetivo.body - numérico graphic del cuerpo. Ésta no es ropa type. Por ejemplo, target.notoriety != 2 deja de rastrear cuando se pierde el estado de Aliado.
- Cuando se llama, se captura una copia de las condiciones, incluidos los umbrales numéricos. Cambiar la matriz/variable de origen no actualiza el modo; repita Follow con la nueva matriz. El modo cancelado no se reanuda cuando ya no se cumple la condición.
- Las condiciones se verifican tanto durante el movimiento como cuando el personaje ya está cerca del objetivo. Se verifica una lista regular de hasta elementos 64 en un cuadro de juego, la siguiente verificación no es antes que después de 250 ms. Una lista más grande: 64 elementos por cuadro, luego una pausa 250 ms. El campo transcurrido puede detenerse más tarde del umbral durante la duración de la verificación/cuadro: no es un cronómetro preciso.
- Hasta que no se complete la primera comprobación de toda la lista no se inicia una nueva ruta. Si la condición ya se cumple, Follow devolverá 1 para la solicitud aceptada y luego se detendrá en la actualización sin el primer paso. Es posible que ya se hayan enviado paquetes de pasos del movimiento anterior.
- Las nuevas condiciones no desactivan los motivos de detención obligatoria: pérdida de objetivo/jugador/mapa, muerte del jugador, cancelación del propietario, Terminate todos y movimientos manuales/de otro tipo. El código de script no se ejecuta en el hilo del juego; Solo se verifican los valores locales enumerados.
- Formas de coordenadas: Follow(x,y,z,distancia,corriendo) y Follow(x,y,z,distancia,corriendo,stopConditions). Los primeros cinco argumentos son obligatorios. Follow(x,y,z) no es una notación abreviada para coordenadas: los tres argumentos todavía significan objetivo, distancia, carrera.
- En el modo de coordenadas, la distancia en la condición significa la distancia restante a lo largo de X/Y hasta el punto, la altura es la diferencia absoluta con respecto a su Z; transcurrido y todo self.* funciona como de costumbre. Los campos target.* no son válidos: el punto no tiene HP, cuerpo ni estado. Intentar pasarlos provoca un error de secuencia de comandos hasta que se reemplaza el modo anterior.
- Las condiciones se comprueban antes de la primera ruta, durante su cálculo y mientras el personaje se mueve. La activación de cualquier condición elimina la tarea y cancela la ruta que le pertenece. La frecuencia y el procesamiento de listas grandes es el mismo que seguir a un personaje; Es posible que se completen los pasos ya enviados al servidor.
- La tarea de coordenadas finaliza cuando se alcanza el punto o la búsqueda y movimiento falla/finaliza sin llegar a él. No se activan infinitos reintentos a un punto inalcanzable. Se conservan los recálculos internos normales de Pathfinder para obstáculos. Una vez completado, abandonar la ubicación no reanuda la tarea.
- Si Pathfinder ya envió los últimos pasos y completó la ruta, pero esos pasos aún se están ejecutando/esperando confirmación, la tarea continúa verificando las condiciones. La cola de pasos enviados en sí no se borra: debe ser procesada mediante el mecanismo normal de movimiento y confirmación del servidor.
- La lista se puede ensamblar a través de List.Add al DO... final del ciclo o FOR y luego pasar una vez a checks.ToArray() como último argumento del formulario apropiado. No es necesario volver a llamar a Follow en cada iteración: esto reemplaza el modo y restablece el tiempo transcurrido. El número de filas no se limita a un número pequeño, sino que el conjunto de campos admitidos se limita a los campos enumerados anteriormente.
- Después de 2000 ms sin cambiar el X/Y/Z del jugador, mobile-Follow puede volver a solicitar la ruta al objetivo estacionario. La verificación se realiza solo cuando llega la próxima fecha límite, fuera de la búsqueda, después de que se liberan Player.Steps y la cola de Walker, y cuando se permite el siguiente paso. No tiene ningún coste moverse a un ritmo lento y esperar confirmaciones; Los pasos enviados no se borran. Coordinate Follow no desencadena una repetición externa interminable: la restauración de su ruta está a cargo del Pathfinder limitado.
- Cuando quedan pasos en una ruta hacia un personaje o un punto X/Y/Z y el destino aún está por delante, el cliente mide el tiempo durante el que puede enviar un paso. Si durante 2 segundos en ese estado ningún paso entra en la cola de salida, el cliente recalcula la ruta desde su posición actual hacia el mismo destino. El tiempo cuenta cuando el ritmo de movimiento permite dar un paso y no hay pausa, resincronización, búsqueda de ruta, solicitudes de movimiento pendientes ni animaciones de paso en curso. El cliente procesa por separado el rechazo de un paso por parte del servidor.
- El Pathfinder general almacena hasta 8 prohibiciones direccionales X/Y/Z temporales durante 2000 ms, solo en caso de movimiento rechazado de la solicitud activa correspondiente. La rotación, la secuencia desconocida, la resincronización y la solicitud antigua/extraña no crean dicha prohibición. Una nueva solicitud externa y la pérdida del contexto del mapa/jugador los borra. La búsqueda de geometría cargada intenta omitir la transición; es no conocer todos los obstáculos del servidor. Sin cambiar el X/Y/Z del reproductor, se permiten hasta 8 recálculos internos con una pausa de al menos 40 ms. No existe un camino completo o este presupuesto se ha agotado: la ruta termina. Luego, la tarea coordinada se completa después de procesar los pasos enviados; mobile-Follow puede intentarlo nuevamente debido a su retraso.
- El controlador compara el número de su propia solicitud de movimiento, no el hecho AutoWalking: el final natural del camino no se considera un comando extraño. StopOwnedPath transfiere el número almacenado a StopAutoWalkIfRequestGeneration. La nueva solicitud externa finaliza la antigua Follow; detenerlo no cancela la nueva ruta de otra persona.

<a name="uo-follow-scripts-independientes-de-c"></a>
## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-follow-ejemplo-sencillo"></a>
### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-ejecutar-después-del-último-objetivo-script-directo"></a>
### 1. Ejecutar después del último objetivo: script directo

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
### 2. Camine tres casillas y luego deténgase: función de script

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
### 3. Limite el tiempo de viaje y garantice apagarlo - clase de escenario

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
### 4. Deténgase por distancia, su HP o tiempo - guión directo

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
### 5. Agregar condiciones a través de una lista sin un tamaño predefinido - función de script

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
### 6. Siga hasta acercarse, luego apague el modo por completo - clase de escenario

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
### 7. Recopilar condiciones en DO... fin de ciclo: detenerse en el estado 5 o 6 - script directo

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
### 8. Expresiones propias al final del bucle UNTIL y una parada obligatoria en Finalmente - función de script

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
### 9. Ejecutar exactamente X, Y, Z - Clase de script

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
### 10. Hasta un punto con parada según tu HP, parálisis o tiempo - un guión directo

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
### 11. Ir al grano, pero acabar con la escolta tres celdas antes es función del guion

**Parámetros y flujo de ejecución:**

- distancia=0 en la llamada especifica una llegada exacta, pero la condición distancia<=3 finaliza la tarea antes, cuando la siguiente verificación detecta dicha distancia. false significa caminar. La diferencia Z>16 o 20000 ms también detiene la tarea. La dirección no garantiza la transitabilidad; reemplace el desplazamiento con su punto de ruta.

<a name="uo-follow-velocidad-de-conducción-estándar"></a>
## Velocidad de conducción estándar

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
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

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
### `UO.Follow(target)` — `UO.Follow(Any)`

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
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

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
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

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
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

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
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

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
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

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

## Altura automática

Pasa `"all"` como `z` para aceptar cualquier altura alcanzable dentro de la distancia indicada de X e Y. Un Z numérico fija la altura de destino. La tolerancia `height` solo se aplica a un Z numérico.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
