# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Pasa la solicitud de un paso directamente a bridge.

## Sintaxis exacta

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Parámetros

- `direction` — Integer; direction y 7 dan 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Opcional Integer Boolean: 0/none - caminar, distinto de cero - correr.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a bridge.Step(direction & 7, running != 0) y descarta todo el estado 0/2/3/4/5/7; devuelve Unit. Es un paso/giro, no una ruta. La espera interna de Step de hasta 10000 ms se conserva, pero el script no recibe códigos de confirmación/rechazo/tiempo agotado.
- La sucursal no cumple con las condiciones runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor desde UO.Step. El propio bridge/Player.Walk y el servidor aún verifican el movimiento.
- QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias llama a bridge.Step(direction & 7, running != 0) y descarta todo el estado 0/2/3/4/5/7; devuelve Unit. Es un paso/giro, no una ruta. La espera interna de Step de hasta 10000 ms se conserva, pero el script no recibe códigos de confirmación/rechazo/tiempo agotado.

ExecuteLegacyManualAlias llama a bridge.Step(direction&7,running!=0), luego descarta el 1/0 devuelto. Este es un paso, no un camino hacia una coordenada.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Step`.

#### 3. QueueStep

QueueStep comprueba jugador, conexión, dirección, cola, ritmo y paso local en el hilo del juego. Cada llamada guarda las generaciones Confirm/Deny de su sequence y Walker antes de Player.Walk y luego devuelve Result con esa instantánea. Step y StepControlled en espera comparan esa pareja, no campos compartidos sobrescritos por otra petición; sustituir jugador/Walker termina la espera con fallo general. Confirmar otro comando no confirma este paso. Un giro sin desplazamiento sigue siendo un caso distinto.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `QueueStep`.

La sucursal no cumple con las condiciones runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor desde UO.Step. El propio bridge/Player.Walk y el servidor aún verifican el movimiento.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Pasa la solicitud de un paso directamente a bridge.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Pasa la solicitud de un paso directamente a bridge.

    # Pasa la solicitud de un paso directamente a bridge.
    UO.Specmove(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Pasa la solicitud de un paso directamente a bridge.

### Opción explícita

```vb
# Opción explícita
#
# Pasa la solicitud de un paso directamente a bridge.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a bridge.Step(direction&7,running!=0), luego descarta
    # devolvió 1/0. Este es un paso, no un camino hacia una coordenada.

    # ExecuteLegacyManualAlias llama a bridge.Step(direction&7,running!=0), luego descarta el 1/0 devuelto. Este es un paso, no un camino hacia una coordenada.
    UO.Specmove(2, 1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a bridge.Step(direction&7,running!=0), luego descarta el 1/0 devuelto. Este es un paso, no un camino hacia una coordenada.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Pasa la solicitud de un paso directamente a bridge.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La sucursal no cumple las condiciones runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de
    # UO.Step. El propio bridge/Player.Walk y el servidor aún verifican el movimiento.

    # La sucursal no cumple con las condiciones runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor desde UO.Step. El propio bridge/Player.Walk y el servidor aún verifican el movimiento.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La sucursal no cumple con las condiciones runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor desde UO.Step. El propio bridge/Player.Walk y el servidor aún verifican el movimiento.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
