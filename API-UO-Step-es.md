# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.

## Sintaxis exacta

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## Parámetros

- `Direction` — Dirección 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. La implementación aplica un bit a bit &7; utilice 0..7 para mayor claridad.
- `Running` — TRUE/1 - ejecutar solicitud, FALSE/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.

## Devuelve

Integer: 7 - se confirma el paso o solo se realiza un giro; 5: el servidor rechazó el paso; 4: tiempo de espera agotado para la confirmación (hasta 10000 ms); 3 - paso bloqueado por el cliente; 2: la cola está llena; 0: falla general, parada o resistencia insuficiente. Esto no es true/false: por ejemplo, un código distinto de cero 5 significa falla.

## Comportamiento

- Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.
- Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.
- No repita el comando en bucle sin analizar el resultado y WAIT: la cola de movimiento y la velocidad del servidor son limitadas.
- QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.

Formularios registrados:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

Un equipo puede rotar al personaje primero; Esto no significa necesariamente pasar al siguiente cuadrado.

Fragmento probado C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsOnline

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se tienen en cuenta moveCheckStamina, moveExitOnDisconnect y moveOpenDoor. La prohibición del servidor y la prohibición local son diferentes.

Fragmento probado C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsOnline`.

#### 3. OpenDoor

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

No repita el comando en bucle sin analizar el resultado y WAIT: la cola de movimiento y la velocidad del servidor son limitadas.

Fragmento probado C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `OpenDoor`.

#### 4. Step

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Step`.

#### 5. QueueStep

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `QueueStep`.

Integer: 7 - se confirma el paso o solo se realiza un giro; 5: el servidor rechazó el paso; 4: tiempo de espera agotado para la confirmación (hasta 10000 ms); 3 - paso bloqueado por el cliente; 2: la cola está llena; 0: falla general, parada o resistencia insuficiente. Esto no es true/false: por ejemplo, un código distinto de cero 5 significa falla.


## Ejemplos

### Paso al este

```vb
# Paso al este
#
# Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.
#
# Integer: 7 - se confirma el paso o solo se realiza un giro; 5: el servidor rechazó el paso; 4—
# tiempo de espera agotado para la confirmación (hasta 10000 ms); 3 - paso bloqueado por el cliente; 2 - cola
# superpoblado; 0: falla general, parada o resistencia insuficiente. Esto no es true/false:
# por ejemplo, un código distinto de cero 5 significa falla.

SUB Main()
    # Direction=2 - E, Running=FALSE - paso.
    # Se verifica el código exacto 7; Para confirmar el movimiento, compare X/Y antes y después.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Direction=2 - E, Running=FALSE - paso.
- Se verifica el código exacto 7; Para confirmar el movimiento, compare X/Y antes y después.

### Distinguir la rotación de la traducción.

```vb
# Distinguir la rotación de la traducción.
#
# Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.
#
# Integer: 7 - se confirma el paso o solo se realiza un giro; 5: el servidor rechazó el paso; 4—
# tiempo de espera agotado para la confirmación (hasta 10000 ms); 3 - paso bloqueado por el cliente; 2 - cola
# superpoblado; 0: falla general, parada o resistencia insuficiente. Esto no es true/false:
# por ejemplo, un código distinto de cero 5 significa falla.

SUB Main()
    # Direction=0 - N. Las coordenadas se leen antes y después de la llamada.
    # Es posible una posición constante al girar o fallar, por lo que se necesita result por separado.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Direction=0 - N. Las coordenadas se leen antes y después de la llamada.
- Es posible una posición constante al girar o fallar, por lo que se necesita result por separado.

### Manejar la falla del servidor cuando se ejecuta

```vb
# Manejar la falla del servidor cuando se ejecuta
#
# Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.
#
# Integer: 7 - se confirma el paso o solo se realiza un giro; 5: el servidor rechazó el paso; 4—
# tiempo de espera agotado para la confirmación (hasta 10000 ms); 3 - paso bloqueado por el cliente; 2 - cola
# superpoblado; 0: falla general, parada o resistencia insuficiente. Esto no es true/false:
# por ejemplo, un código distinto de cero 5 significa falla.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # Código 5: falla del servidor. WAIT=250 ms especifica una pausa del script y no garantiza que la siguiente
    # el intento tendrá éxito.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Direction=4 — S, Running=TRUE.
- Código 5: falla del servidor. WAIT=250 ms pausa el script y no garantiza que el siguiente intento sea exitoso.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
