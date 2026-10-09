# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.

## Sintaxis exacta

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## Parámetros

- `direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `run` — TRUE/1 - ejecutar solicitud, FALSE/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout` — Tiempo de espera de cola opcional en ms. 0/negativo no espera la publicación; con waitForAck=TRUE y timeout=0 se espera la confirmación antes de 10000 ms. Si el valor es positivo, la espera de confirmación recibe un período separado de la misma duración.
- `queue` — Bandera opcional, predeterminada TRUE. FALSE envía forcePacket al solicitar un paso; no anula las restricciones del servidor ni borra la cola acumulada.
- `waitForAck` — FALSE/absence: devuelve el resultado de la declaración inmediatamente. TRUE: espere la confirmación/rechazo del paso enviado.

## Devuelve

Integer sin waitForAck: 0..255 - sequence de la solicitud enviada, incluido el 0 válido; 256 - solo giro; -2 - obstáculo para el cliente; -1: falla general/cola llena/apagado/resistencia. Con waitForAck=TRUE: 7 - confirmación, 5 - fallo del servidor, 4 - tiempo de espera; -1/-2/256 conservan el significado anterior. El número 7 en el formulario sin espera es sequence, no es una confirmación. Verificar IF result no es suficiente.

## Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y WAIT: la cola de movimiento y la velocidad del servidor son limitadas.
- Sin esperar, el comando no confirma el cambio de posición. LastStepQUsedDoor muestra un intento de abrir la puerta, no el resultado del paso.
- QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Register

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.

Formularios registrados:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.

Fragmento probado C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 2. QueueStep

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `QueueStep`.

#### 3. StepControlled

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StepControlled`.

Integer sin waitForAck: 0..255 - sequence de la solicitud enviada, incluido el 0 válido; 256 - solo giro; -2 - obstáculo para el cliente; -1: falla general/cola llena/apagado/resistencia. Con waitForAck=TRUE: 7 - confirmación, 5 - fallo del servidor, 4 - tiempo de espera; -1/-2/256 conservan el significado anterior. El número 7 en el formulario sin espera es sequence, no es una confirmación. Verificar IF result no es suficiente.


## Ejemplos

### Obtenga sequence sin esperas

```vb
# Obtenga sequence sin esperas
#
# Solicita un paso en la cola; el formulario adicional puede esperar a que la cola se libere y
# confirmación.
#
# Integer sin waitForAck: 0..255 - sequence de la solicitud enviada, incluido el 0 válido; 256—
# solo girar; -2 - obstáculo para el cliente; -1 - fallo general/completo
# cola/corte/resistencia. Con waitForAck=TRUE: 7 - confirmación, 5 - fallo del servidor, 4 -
# tiempo muerto; -1/-2/256 conservan el significado anterior. El número 7 en el formulario sin espera es sequence, no
# confirmación. Verificar IF result no es suficiente.

SUB Main()
    # direction=2 - E, run=FALSE. Dos argumentos significa configuración normal sin esperar
    # confirmación.
    # sequence=0 es un éxito de puesta en escena aceptable; sequence=256 significa girar.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- direction=2 - E, run=FALSE. Dos argumentos significa configuración normal sin esperar confirmación.
- sequence=0 es un éxito de puesta en escena aceptable; sequence=256 significa girar.

### Esperar confirmación

```vb
# Esperar confirmación
#
# Solicita un paso en la cola; el formulario adicional puede esperar a que la cola se libere y
# confirmación.
#
# Integer sin waitForAck: 0..255 - sequence de la solicitud enviada, incluido el 0 válido; 256—
# solo girar; -2 - obstáculo para el cliente; -1 - fallo general/completo
# cola/corte/resistencia. Con waitForAck=TRUE: 7 - confirmación, 5 - fallo del servidor, 4 -
# tiempo muerto; -1/-2/256 conservan el significado anterior. El número 7 en el formulario sin espera es sequence, no
# confirmación. Verificar IF result no es suficiente.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # La espera de un asiento y luego la confirmación puede tardar hasta dos intervalos de 1500 ms. 256 requiere
    # contabilidad separada de la rotación.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- La espera de un asiento y luego la confirmación puede tardar hasta dos intervalos de 1500 ms. 256 requiere una consideración separada de la rotación.

### Trate por separado la pared local.

```vb
# Trate por separado la pared local.
#
# Solicita un paso en la cola; el formulario adicional puede esperar a que la cola se libere y
# confirmación.
#
# Integer sin waitForAck: 0..255 - sequence de la solicitud enviada, incluido el 0 válido; 256—
# solo girar; -2 - obstáculo para el cliente; -1 - fallo general/completo
# cola/corte/resistencia. Con waitForAck=TRUE: 7 - confirmación, 5 - fallo del servidor, 4 -
# tiempo muerto; -1/-2/256 conservan el significado anterior. El número 7 en el formulario sin espera es sequence, no
# confirmación. Verificar IF result no es suficiente.

SUB Main()
    # direction=6 - W, run=FALSE; timeout=0 no espera en la fila; queue=FALSE solicita forcePacket,
    # waitForAck=FALSE.
    # ForcePacket no da derecho a atravesar el muro. Para -2, calcule una ruta diferente.
    # reenviando al mismo celular.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- direction=6 - W, run=FALSE; timeout=0 no espera en la fila; queue=FALSE solicita forcePacket, waitForAck=FALSE.
- ForcePacket no da derecho a atravesar el muro. Con -2, calcula una ruta diferente en lugar de enviarla nuevamente a la misma plaza.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
