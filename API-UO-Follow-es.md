# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Habilita el seguimiento en segundo plano del personaje cargado/NPC o el movimiento al punto X, Y, Z. Mientras conduce, el cliente comprueba las condiciones de parada transmitidas; el script continúa su ejecución inmediatamente después de la llamada.

## Sintaxis exacta

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## Parámetros

- `target` — Carácter Serial/NPC: Integer, hex/cadena decimal, lasttarget o un nombre previamente guardado a través de AddObject. Estos no son graphic/type ni coordenadas. No puedes seguirte a ti mismo ni a un objeto. 0 deja de seguir. Sin argumentos, Follow() también lo detiene; la vista no aparece.
- `distance` — Tolerancia para X/Y en celdas: máxima |dx| y |dy|. Para el carácter Integer 1..18, valor predeterminado 1; la diferencia entre Z y 16 es aceptable. Para el punto Integer 0..18, el argumento es obligatorio: 0 requiere X/Y exacto, 2 permite detenerse dentro de dos celdas; Z debe coincidir exactamente. Un valor no válido no reemplaza el comportamiento anterior.
- `running` — Valor compatible con Boolean: true/1 - correr, false/0 - caminar; predeterminado true. Los límites de velocidad del servidor, la resistencia, la parálisis y los obstáculos persisten. La bandera no acelera los pasos del servidor.
- `stopConditions` — Matriz opcional de condiciones de detención: cuarto argumento para carácter, sexto para coordenadas. Cada elemento es una matriz de exactamente tres valores [field, comparison, threshold]. field y comparison - líneas, threshold - Integer/Decimal; true/false (1/0) son adecuados para banderas. La activación de CUALQUIER condición finaliza con Follow (OR). Una matriz vacía no agrega condiciones. El número de elementos no está limitado por los elementos fijos 3/5/10, sino que está limitado por la memoria; Las listas grandes se revisan en partes. Los campos y unidades permitidos se enumeran a continuación; un campo desconocido, un operador o un formulario de matriz no válido provoca un error antes de reemplazar el antiguo Follow.
- `x` — Solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump ni serial. No hay transferencia a otra tarjeta.
- `y` — Solo formularios con argumentos 5/6: coordenadas mundiales enteras en el mapa actual, 0..65535 y dentro de los límites del mapa cargado. Estas no son coordenadas de ventana/gump ni serial. No hay transferencia a otra tarjeta.
- `z` — Sólo formularios con argumentos 5/6: entero altura mundial -128..127. Esta altura es necesaria para la finalización, así que especifique Z de la superficie disponible del piso deseado. No hay valores separados “cualquier Z” ni selección automática de altura.

## Devuelve

Integer 1 (true): el cliente aceptó el siguiente modo o se completó una solicitud de detención; Integer 0 (false): no hay ningún personaje adecuado cargado, el jugador no está disponible/muerto, el objetivo está fuera de la vista, la distancia es incorrecta o el cliente no apoya al equipo. Este no es el resultado de la llegada, ni serial, ni el número de pasos. Permitido IF result = 1 y IF result = true. Los errores de tipo/nombre de objeto desconocido pueden provocar un error de secuencia de comandos. Para las coordenadas, 0 también significa X/Y/Z o tolerancia no válida. 1 significa aceptar solo la tarea en segundo plano; La llegada y la ocupación futura aún no se han confirmado.

## Comportamiento

- Exactamente un modo Follow por cliente: carácter o coordenadas. Una llamada exitosa reemplaza nuevamente el objetivo y los parámetros. Un desafío fallido no anula el objetivo anterior. Para seguir a un personaje, este ya debe estar en la lista cargada Mobiles dentro de ClientViewRange; el punto de coordenadas puede estar más lejos que la vista.
- Al llegar a distance cerca del personaje, la marcha se detiene, pero el modo permanece habilitado y reanuda el movimiento cuando el objetivo se aleja. Cerca del punto de coordenadas, la tarea se completa por completo si se cumplen la tolerancia X/Y y la tolerancia exacta Z. El comando no informa la accesibilidad garantizada de la ruta al inicio.
- Follow(), Follow(0), MoverStop(), el movimiento manual del mouse/flecha, una nueva ruta de script o el seguimiento de un cliente estándar detendrán este modo. TerminateAll/Terminate("all") también lo detiene. Al cancelar el script del propietario que aún se está ejecutando, se detiene Follow.
- Ambos modos terminan cuando el mapa o el personaje cambian, el jugador muere o se desconecta la conexión. Seguir al personaje también se detiene cuando el objetivo desaparece de la memoria/vista. La aparición posterior de un objetivo no activa automáticamente el modo: se necesita un nuevo Follow.
- Cerrar IDE no detiene el modo. La finalización normal del script en ejecución deja Follow habilitado. Una pausa de script no es en sí misma una pausa para ese modo de cliente; antes de hacer una pausa, utilice Follow(0) cuando sea necesario detener el movimiento.
- Pathfinder busca el camino por bloques en el hilo del juego; una búsqueda pendiente no se reinicia. Los cambios normales de ruta hacia un mobile se espacian al menos 500 ms. Tras un rechazo o terminar una ruta sin acercarse, las primeras tres esperas son de 1000 ms, luego 2000, 4000 y como máximo 5000 ms. Los cambios en X/Y/Z del jugador o del objetivo reinician el contador de fallos; mover el objetivo puede reducir la espera a 500 ms. No hay un límite total de intentos para un mobile válido: el modo puede permanecer activo sin movimiento. Use elapsed o deténgalo explícitamente. Una tarea de coordenadas termina tras un fallo definitivo de la ruta.
- Follow no inicia la búsqueda de un objetivo perdido, no se teletransporta ni abre puertas por sí solo. Los pasos ya enviados al servidor pueden finalizar después de un comando de parada. En la opción Classic sin Basic IDE el comando script no está disponible.
- Campos de distancia/tiempo: distance — distancia actual al objetivo en las celdas max(abs(dx),abs(dy)); height es la diferencia absoluta Z en unidades mundiales; elapsed: milisegundos desde la adopción de este Follow. distance > 12 se detiene cuando se mueve más allá de las celdas 12, elapsed >= 30000 - después de 30 segundos. El Follow repetido y exitoso comienza a contar nuevamente.
- El estado de tu personaje: self.hp / self.mana / self.stam - valores actuales; self.hppercent / self.manapercent / self.stampercent - porcentajes de 0..100 del máximo correspondiente. Máximo desconocido (<=0) significa valor desconocido: la condición para esta característica no funciona y no recibe el 0 ficticio.
- Campos lógicos de tu personaje: self.poisoned (envenenado), self.paralyzed (paralizado), self.hidden (oculto). Valores 1/0. Por ejemplo, self.paralyzed = true deja de seguir cuando está paralizado.
- Campos de destino: target.dead - mobile muerto, target.hidden - oculto, target.visible - visible para el cliente (no CheckLOS), target.hp / target.hppercent - HP/interés cargado. Si se desconoce HP max, la condición HP no se activa. El servidor puede enviar la escala relativa HP del personaje de otra persona, por lo que hppercent es más conveniente para ella.
- Campos de destino adicionales: target.notoriety - estado 0..7 (0 desconocido, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — graphic numérico del cuerpo. Esta no es ropa type. Por ejemplo, target.notoriety <> 2 deja de admitir cuando se pierde el estado de Ally.
- Operadores: "=", "<>", "<", "<=", ">", ">=". La igualdad es exacta; para intereses normalmente necesita un umbral de <= o >=. Los campos no distinguen entre mayúsculas y minúsculas. Las condiciones son datos, no ejecutables por líneas BASIC: no se llaman comandos arbitrarios o nombres de funciones en field.
- Cuando se llama, se captura una copia de las condiciones, incluidos los umbrales numéricos. Cambiar la matriz/variable de origen no actualiza el modo; repita Follow con la nueva matriz. Un modo cancelado no se reanuda cuando ya no se cumple la condición.
- Las condiciones se verifican tanto durante el movimiento como cuando el personaje ya está cerca del objetivo. Se verifica una lista regular de hasta elementos 64 en un cuadro de juego, la siguiente verificación no es anterior a 250 ms. La lista más grande contiene elementos 64 por cuadro, luego una pausa de 250 ms. El campo elapsed puede detenerse más tarde del umbral durante la duración de la verificación/cuadro: no es un cronómetro preciso.
- Hasta que no se complete la primera comprobación de toda la lista no se inicia una nueva ruta. Si la condición ya se cumple, Follow devolverá 1 para la solicitud aceptada y luego dejará de actualizar sin el primer paso. Es posible que ya se hayan enviado paquetes de pasos del movimiento anterior.
- Las nuevas condiciones no desactivan los motivos de parada obligatoria: pérdida de objetivo/jugador/tarjeta/conexión, muerte del jugador, cancelación del propietario, Terminate all y movimiento manual/de otro tipo. El código de script no se ejecuta en el hilo del juego; Solo se verifican los valores locales enumerados.
- Formas de coordenadas: Follow(x,y,z,distance,running) y Follow(x,y,z,distance,running,stopConditions). Los primeros cinco argumentos son obligatorios. Follow(x,y,z) no es una notación de coordenadas abreviada: los tres argumentos todavía significan target,distance,running.
- En modo de coordenadas, distance en la condición significa la distancia restante a lo largo de X/Y hasta el punto, height es la diferencia absoluta con su Z; elapsed y todos los self.* funcionan como de costumbre. Los campos target.* no son válidos: el punto no tiene HP, cuerpo ni estado. Intentar pasarlos provoca un error de secuencia de comandos hasta que se reemplaza el modo anterior.
- Las condiciones se comprueban antes de la primera ruta, durante su cálculo y mientras el personaje se mueve. La activación de cualquier condición elimina la tarea y cancela la ruta que le pertenece. La frecuencia y el procesamiento de listas grandes es el mismo que seguir a un personaje; Es posible que se completen los pasos ya enviados al servidor.
- La tarea de coordenadas finaliza cuando se alcanza el punto o la búsqueda y movimiento falla/finaliza sin llegar a él. No se activan infinitos reintentos a un punto inalcanzable. Se conservan los recálculos internos habituales de Pathfinder en caso de obstáculos. Una vez completado, abandonar la ubicación no reanuda la tarea.
- Si Pathfinder ya envió los últimos pasos y completó la ruta, pero estos pasos aún se están ejecutando/esperando confirmación, la tarea continúa verificando las condiciones. La cola de pasos enviados en sí no se borra: debe ser procesada mediante el mecanismo normal de movimiento y confirmación del servidor.
- La lista se puede ensamblar mediante List.Add en DO...LOOP o FOR, y luego pasar una vez a checks.ToArray() como último argumento del formulario apropiado. No es necesario volver a llamar a Follow en cada iteración: esto reemplaza el modo y restablece elapsed. La cantidad de filas no se limita a una cantidad pequeña, pero el conjunto de field admitidos se limita a los campos enumerados anteriormente.
- Para sus propios cálculos y combinaciones Y/O, utilice el bucle habitual BASIC: LOOP UNTIL (condición1) OrElse (condición2), y para ejecución simultánea - AndAlso y paréntesis. LOOP solo termina el ciclo, por lo que después llama explícitamente a UO.Follow(0), preferiblemente en Finally. Este bucle y sus comprobaciones existen mientras se ejecuta el script; El propio cliente comprueba la matriz stopConditions incluso después de la finalización normal del script.
- Tras 2000 ms sin cambios en X/Y/Z del jugador, Follow hacia un mobile puede pedir otra ruta al objetivo inmóvil. Solo lo comprueba cuando vence el siguiente intento, fuera de una búsqueda, después de vaciar Player.Steps y la cola Walker, y cuando se permite otro paso. Respeta el movimiento lento y las confirmaciones pendientes; no borra pasos enviados. Follow a coordenadas no inicia esta repetición externa indefinida: la recuperación corresponde al Pathfinder limitado.
- El Pathfinder compartido conserva como máximo 8 exclusiones temporales de transiciones dirigidas X/Y/Z durante 2000 ms, solo a partir de pasos de desplazamiento rechazados de la petición activa. Los giros, secuencias desconocidas, resincronizaciones y peticiones antiguas o ajenas no crean esa pista. Una nueva petición externa o invalidar el contexto del mapa/jugador la borra. La búsqueda en geometría cargada intenta rodear el paso, sin conocer todos los obstáculos del servidor. Sin progreso en X/Y/Z del jugador permite hasta 8 recálculos internos, separados al menos 40 ms. La falta de una ruta completa o agotar el presupuesto termina la ruta. La tarea de coordenadas finaliza tras procesar los pasos enviados; Follow hacia un mobile puede reintentar tras su espera.
- El controlador compara el identificador de su petición de movimiento, no solo AutoWalking: terminar normalmente una ruta no se considera una orden ajena. StopOwnedPath pasa el identificador guardado a StopAutoWalkIfRequestGeneration. Una nueva petición externa termina el Follow anterior; detenerlo no cancela la nueva ruta ajena.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. InjectionApiUO

El constructor registra siete formas de UO.Follow: argumento 0..4 para carácter/parada, 5/6 para punto. En formularios 4/6, verifica una variedad de condiciones.

A través de IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge transmite una solicitud al cliente y devuelve Integer 1 / 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

En el hilo del juego, verifica la disponibilidad de Basic e inicia el controlador.

Desactiva el seguimiento predeterminado anterior después de aceptar un nuevo objetivo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

Comprueba el objetivo y la distancia, recuerda la tarjeta, el jugador y el propietario.

Reemplaza el modo anterior solo después de una verificación exitosa.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder busca el camino por bloques en el hilo del juego; una búsqueda pendiente no se reinicia. Los cambios normales de ruta hacia un mobile se espacian al menos 500 ms. Tras un rechazo o terminar una ruta sin acercarse, las primeras tres esperas son de 1000 ms, luego 2000, 4000 y como máximo 5000 ms. Los cambios en X/Y/Z del jugador o del objetivo reinician el contador de fallos; mover el objetivo puede reducir la espera a 500 ms. No hay un límite total de intentos para un mobile válido: el modo puede permanecer activo sin movimiento. Use elapsed o deténgalo explícitamente. Una tarea de coordenadas termina tras un fallo definitivo de la ruta.

Tras 2000 ms sin cambios en X/Y/Z del jugador, Follow hacia un mobile puede pedir otra ruta al objetivo inmóvil. Solo lo comprueba cuando vence el siguiente intento, fuera de una búsqueda, después de vaciar Player.Steps y la cola Walker, y cuando se permite otro paso. Respeta el movimiento lento y las confirmaciones pendientes; no borra pasos enviados. Follow a coordenadas no inicia esta repetición externa indefinida: la recuperación corresponde al Pathfinder limitado.

Cerca del objetivo, detiene el camino y espera su próximo movimiento, manteniendo el modo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

Invoca a StopOwnedPath y purifica al objetivo/propietario.

El controlador compara el identificador de su petición de movimiento, no solo AutoWalking: terminar normalmente una ruta no se considera una orden ajena. StopOwnedPath pasa el identificador guardado a StopAutoWalkIfRequestGeneration. Una nueva petición externa termina el Follow anterior; detenerlo no cancela la nueva ruta ajena.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

En el hilo del script, verifica una serie de cadenas, nombres de campos, operadores y umbrales numéricos.

Crea condiciones inmutables; el error no reemplaza el modo anterior.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

Antes de planificar el movimiento, no verifica más de las condiciones 64 por cuadro; después de un pase completo, espera 250 ms.

El primer partido anuncia Stop; Las listas grandes no se procesan completamente en un solo cuadro.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

Comprueba coordenadas, tolerancia, condición del jugador y compatibilidad de condiciones; guarda un punto en el mapa actual.

Devuelve una señal de aceptación de la tarea; Esto aún no ha llegado al punto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

Comprueba las condiciones antes de planificar y durante el viaje activo. Transmite Pathfinder exacto Z y tolerancia X/Y.

Cuando se alcanza, se detiene o falla una ruta, borra la tarea; El número de seguimiento protege el nuevo movimiento.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

Incrementa _failedPlans hasta 32; limita el contador, no los intentos. Los tres primeros fallos dan 1000 ms, luego 2000, 4000 y 5000 ms. Guarda _nextPlan = now + delay sin buscar caminos ni enviar pasos.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

Recibe el StepInfo guardado antes de vaciar la cola. Solo un desplazamiento rechazado de la petición actual y del mismo jugador/mapa añade una transición XYZ dirigida a la lista de hasta 8 entradas durante 2000 ms. Marca _replanRequested si AutoWalking; la búsqueda y el envío se realizan después.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

Rechaza la ausencia del jugador o 8 intentos sin progreso X/Y/Z. Conserva destino/reglas, reinicia la búsqueda, actualiza el inicio, incrementa el contador y espera al menos 40 ms antes del próximo recálculo. true acepta una búsqueda por bloques, no una ruta completa; false rechaza reconstruir o la búsqueda síncrona.

true acepta una búsqueda por bloques, no una ruta completa; false rechaza reconstruir o la búsqueda síncrona.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

No se crean nuevos hilos ni bucles de espera para cada Follow. El controlador se actualiza junto con el administrador de scripts, independientemente de la ventana IDE abierta.


## Ejemplos

### Corre tras el último objetivo.

```vb
SUB Main()
    # Primero, selecciona el personaje/NPC con un objetivo de juego normal.
    VAR leader = UO.GetSerial("lasttarget")
    # Sólo target: distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- leader - serial del último objetivo. La unidad confirma la aceptación del régimen, no la llegada. Después de END SUB, el modo continúa funcionando hasta que el objetivo se detiene o se pierde.

### Camine tres cuadrados y luego deténgase.

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader, distance=3 celdas, running=false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # El guión es libre para hacer otros trabajos. Aquí esperamos los segundos 10.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT se mide en milisegundos. Follow(0) desactiva el siguiente modo general; Los movimientos posteriores del objetivo ya no causan movimiento.

### Limite el tiempo de viaje y garantice apagarlo.

```vb
SUB Main()
    # El nombre leader se almacena previamente a través de AddObject.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # No volvemos a lanzar Follow en un ciclo: el modo ya está observando el objetivo.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # Sin argumentos, detente. Esto no es elegir una nueva meta.
        UO.Follow()
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- distance=2, running=true; expectativas máximas de 20 para 500 ms. Exists comprueba la presencia de un objeto, pero no la accesibilidad de la ruta. FINALLY detiene el modo en caso de salida normal/error; La cancelación de emergencia del propietario también corre a cargo del cliente.

### Para por distancia, tu HP o por tiempo

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # Tres condiciones: índices 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 aquí está la distancia de seguimiento, no el límite 12 es mayor.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # El guión finaliza, el cliente continúa con el soporte y las comprobaciones.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Detenerse por CUALQUIER condición: el objetivo está más lejos que las celdas 12 O nuestro HP no está más que 40% O 30 han pasado segundos. Este no es AND. StopWhen se proporciona en su totalidad, se puede mover a Include. Uno significa aceptación, no llegada.

### Agregar condiciones a través de una lista sin un tamaño predefinido

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # Puede agregar checks.Add(...) para otras condiciones/umbrales.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Nos detenemos si el objetivo ha desaparecido/muerto/ya no es Ally, no queda más resistencia que 5 o la diferencia en Z ha excedido 16. false significa caminar. ToArray pasa una lista de líneas de condición; El tamaño no se especifica de antemano. Si el objetivo ya no es Ally, el movimiento no comenzará.

### Siga hasta acercarse, luego apague el modo por completo

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # El Follow normal cerca del objetivo permanece activo. Condición distance<=3
    # apaga completamente el modo: ya no seguimos la partida del objetivo.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Distancia mantenida 1, condición de parada <=3; Al comprobar cada ms de 250 es posible que se note el logro con un retraso. El tiempo de espera de ms de 15000 no permite soporte indefinidamente. Devolver Follow sigue significando aceptación, sin llegar a tres casillas.

### Recopilar condiciones en DO... LOOP: detenerse en el estado 5 o 6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # Edite la lista: aquí hay dos estados, pero puede agregar otros.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # Agregamos condiciones de otro tipo a la lista construida.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Una llamada configura toda la lista, no sólo la última línea.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DO WHILE recopila una condición separada para cada elemento de statuses. Deténgase en el estado 5 O 6, propio HP <=40% O después de 30000 ms. Un statuses vacío omitirá el ciclo, pero las dos condiciones siguientes permanecerán. Agregue nuevas líneas hasta Follow; un cambio posterior a List no cambia la copia ya instalada. Para las comprobaciones background, no es necesario repetir el cuerpo del bucle.

### Expresiones propias en LOOP UNTIL y parada obligatoria en Finally

```vb
FUNCTION StopEscort(leader, startedAt)
    # Función de script, no cadena de campo stopConditions.
    # HP aquí está en unidades de salud, no como porcentaje.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # Milisegundos; no UO.Timer().
    # También comprobamos antes del primer paso/espera.
    # GetSerial devuelve la cadena hex, por lo que la comparamos con la cadena cero.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # No encuestamos el juego continuamente sin esperar.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # Salir de LOOP no desactiva por sí solo el seguimiento en segundo plano.
        UO.Follow(0)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- StopEscort(leader, startedAt) devuelve 1/0 compatible con Boolean: el objetivo está más lejos que las celdas 12 O sus propios segundos HP <=30 O 30. Agregue OrElse (otra_condición); para una combinación obligatoria de dos comprobaciones, utilice (condiciónA AndAlso condiciónB). El HP desconocido se puede leer como 0; el ejemplo luego se niega a comenzar. Mientras se ejecuta el script, comprueba las expresiones aproximadamente cada 250 ms; pausar el script detiene estas comprobaciones. Finally envía una parada en caso de salida/error normal; La cancelación del propietario también es rastreada por el cliente. Si el objetivo ha desaparecido y el cliente ya ha detenido Follow, este ciclo finalizará según sus condiciones, a más tardar en la verificación del tiempo de espera. Para trabajar después de END SUB, utilice el cuarto argumento como en los ejemplos anteriores.

### Ejecute exactamente hasta X, Y, Z

```vb
SUB Main()
    # Reemplace las coordenadas y Z con un punto accesible en su mapa.
    # distance=0: exacto X/Y; running=true: en ejecución.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cinco argumentos: X=1445, Y=1690, Z=0, tolerancia X/Y=0, ejecutar. La devolución de 1 indica aceptación y llegada no completada. Una vez allí, la tarea se apagará por completo. Para detenerlo manualmente antes de tiempo, llame a UO.Follow(0).

### Al punto con parada según tu HP, parálisis o tiempo

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Un desafío: apuntar, acceder a dos celdas, ejecutar, todo el conjunto de condiciones.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB no desactiva las comprobaciones de clientes durante el viaje.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- En HP <=40%, parálisis, o después de 30 segundos, el cliente detiene la ruta actual. De lo contrario, la tarea finalizará dentro de dos celdas X/Y de (1445,1690), estrictamente en Z=0. Las comprobaciones continúan tanto durante la búsqueda de caminos como durante el movimiento; Esta no es una verificación única antes del inicio. target.* no se aplica aquí.

### Ve al punto, pero termina la escolta tres celdas antes.

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Función personalizada: crea una única fila de condición.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # El punto está diez celdas al este de la posición actual.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**Explicación de los parámetros y la ejecución:**

- distance=0 en la llamada especifica una llegada exacta, pero la condición distance<=3 finaliza la tarea antes, cuando la siguiente verificación detecta dicha distancia. false significa caminar. La diferencia Z>16 o 20000 ms también detiene la tarea. La dirección no garantiza la transitabilidad; reemplace el desplazamiento con su punto de ruta.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
