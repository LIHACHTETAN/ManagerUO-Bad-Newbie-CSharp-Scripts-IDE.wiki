[Українська](API-UO-Follow) · [Русский](RU-API-UO-Follow) · [English](EN-API-UO-Follow) · [Deutsch](DE-API-UO-Follow) · [Français](FR-API-UO-Follow) · [Italiano](IT-API-UO-Follow) · [Español](ES-API-UO-Follow) · [繁體中文](ZH-TW-API-UO-Follow) · [日本語](JA-API-UO-Follow) · [한국어](KO-API-UO-Follow)

# UO.Follow

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Habilita el seguimiento en segundo plano del carácter cargado/NPC o el movimiento al punto X, Y, Z. Durante el movimiento, el cliente verifica las condiciones de parada transmitidas; el script continúa su ejecución inmediatamente después de la llamada.

## Parámetros

- `target` — Serie de caracteres/NPC: int, cadena hexadecimal/decimal, lasttarget o nombre guardado previamente mediante AddObject. Estos no son graphic/type ni coordenadas. No puedes seguirte a ti mismo ni a un objeto. 0 deja de seguir. Sin argumentos, Follow() también lo detiene; la vista no aparece.
- `distance` — Tolerancia X/Y en celdas: máxima |dx| y |dy|. Para el carácter int 1..18, el valor predeterminado es 1; La diferencia Z hasta 16 es aceptable. Para el punto int 0..18, se requiere el argumento: 0 requiere X/Y exacto, 2 permite detenerse dentro de dos celdas; Z debe coincidir exactamente. Un valor no válido no reemplaza el comportamiento anterior.
- `running` - valor compatible con bool: true/1 - correr, false/0 - caminar; el valor predeterminado es true. Los límites de velocidad del servidor, la resistencia, la parálisis y los obstáculos persisten. La bandera no acelera los pasos del servidor.
- `stopConditions` — Matriz opcional de condiciones de detención: cuarto argumento para carácter, sexto para coordenadas. Cada elemento es una matriz de exactamente tres valores [campo, comparación, umbral]. el campo y la comparación son cadenas, el umbral es int/double; para banderas true/false (1/0) son adecuadas. La activación de CUALQUIER condición finaliza Follow (OR). Una matriz vacía no agrega condiciones. El número de elementos no se limita a elementos fijos 3/5/10, sino que está limitado por la memoria; Las listas grandes se revisan en partes. Los campos y unidades permitidos se enumeran a continuación; un campo desconocido, un operador o un formulario de matriz no válido provoca un error antes de que se reemplace el antiguo Follow.
- `x`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `y`: solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump o serial. No hay transferencia a otra tarjeta.
- `z`: solo formularios con argumentos 5/6: altura mundial entera -128..127. Esta altura es necesaria para la finalización, así que especifique la Z de la superficie disponible del piso deseado. No hay valores separados de "cualquier Z" ni selección automática de altura.

## Valor devuelto

int 1 (true): el cliente ha aceptado el siguiente modo o se ha completado una solicitud de detención; int 0 (false): no hay ningún personaje adecuado cargado, el jugador no está disponible/muerto, el objetivo está fuera de la vista, la distancia es incorrecta o el cliente no apoya al equipo. Este no es el resultado de la llegada, ni serial, ni el número de pasos. En C# use if (resultado!= 0) o if (resultado == 1); El resultado es del tipo int, no bool. Los errores de tipo/nombre de objeto desconocido pueden provocar un error de secuencia de comandos. Para las coordenadas, 0 también significa X/Y/Z o tolerancia no válida. 1 significa aceptar solo la tarea en segundo plano; La llegada y la ocupación futura aún no se han confirmado.

## Comportamiento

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

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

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

### 5. Agregar condiciones a través de una lista sin un tamaño predefinido - función de script

**Parámetros y flujo de ejecución:**

- Nos detenemos si el objetivo ha desaparecido/muerto/ya no es un Aliado, no queda más de 5 de resistencia o la diferencia en Z ha excedido 16. false significa caminar. ToArray pasa una lista de líneas de condición; El tamaño no se especifica de antemano. Si el objetivo ya no es un aliado, el movimiento no comenzará.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 6. Siga hasta acercarse, luego apague el modo por completo - clase de escenario

**Parámetros y flujo de ejecución:**

- Distancia mantenida 1, condición de parada <=3; comprobar cada 250 ms puede notar un logro retrasado. El tiempo de espera de 15000 ms no permite el seguimiento indefinidamente. Devolver Follow sigue significando aceptación, sin llegar a tres casillas.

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

### 8. Expresiones propias al final del bucle UNTIL y una parada obligatoria en Finalmente - función de script

**Parámetros y flujo de ejecución:**

- StopEscort(líder, startedAt) devuelve bool compatible con 1/0: objetivo más allá de las celdas 12 O propio HP <=30 O 30 han pasado segundos. Añadir || (otra_condición); Para una combinación obligatoria de dos controles, utilice (condiciónA && condiciónB). El HP desconocido se puede leer como 0; el ejemplo luego se niega a comenzar. Mientras se ejecuta el script, verifica las expresiones aproximadamente cada 250 ms; pausar el script detiene estas comprobaciones. Finalmente envía una parada en caso de salida/error normal; La cancelación del propietario también es rastreada por el cliente. Si el objetivo ha desaparecido y el cliente ya se ha detenido Follow, este ciclo finalizará según sus propios términos, a más tardar en la verificación del tiempo de espera. Para trabajar después del final del método, utilice el cuarto argumento, como en los ejemplos anteriores.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 9. Ejecutar exactamente X, Y, Z - Clase de script

**Parámetros y flujo de ejecución:**

- Cinco argumentos: X=1445, Y=1690, Z=0, tolerancia X/Y=0, ejecutar. La devolución 1 significa aceptación, no llegada ya completada. Una vez allí, la tarea se apagará por completo. Para detenerse anticipadamente manualmente, llame al UO.Follow(0).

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

### 11. Ir al grano, pero acabar con la escolta tres celdas antes es función del guion

**Parámetros y flujo de ejecución:**

- distancia=0 en la llamada especifica una llegada exacta, pero la condición distancia<=3 finaliza la tarea antes, cuando la siguiente verificación detecta dicha distancia. false significa caminar. La diferencia Z>16 o 20000 ms también detiene la tarea. La dirección no garantiza la transitabilidad; reemplace el desplazamiento con su punto de ruta.

## Velocidad de conducción estándar

Intervalo mínimo de paso: caminar - caminar 400 ms, correr 200 ms; montar a caballo - caminar 200 ms, correr 100 ms.

Estos son límites de cliente estándar, no configuraciones definidas automáticamente para su fragmento. La velocidad del servidor y los modos de vuelo se cuentan por separado. Los temporizadores de guiones pueden ralentizar el movimiento, pero no reducen estos límites.

Los pasos, las rutas, Follow, los controles del mouse/teclas y el mapa utilizan la cola compartida del personaje. Reemplazar la ruta, girar o ajustar la posición por parte del servidor no cancela la pausa restante después de la solicitud del paso. Después del retraso, no hay una ráfaga rápida para compensar los fotogramas perdidos. La espera de confirmación, los obstáculos y la mala comunicación pueden ralentizar el movimiento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
