# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba una respuesta nueva del servidor a tiempo, por ejemplo antes de continuar tras una demora de red.

## Sintaxis exacta

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Parámetros

- `timeout` — timeout / timeoutMS: espera por intento en milisegundos, convertida a Integer con mínimo 0. Con 0 puede enviarse una petición, pero no se espera; no es un límite infinito.
- `timeoutMS` — timeout / timeoutMS: espera por intento en milisegundos, convertida a Integer con mínimo 0. Con 0 puede enviarse una petición, pero no se espera; no es un límite infinito.
- `retries` — retries es el TOTAL de intentos, no repeticiones adicionales. Integer, mínimo 1. (250, 3): hasta tres intentos de 250 ms, terminando al primer éxito.

## Devuelve

Integer Boolean: 1 = TRUE para respuesta nueva; 0 = FALSE si petición imposible o tiempo agotado. La forma Any de un argumento también devuelve este Integer, no latencia ni cantidad de intentos.

## Comportamiento

- CheckLag(): un intento de hasta 10000 ms. CheckLag(timeoutMS): un intento con esa espera. CheckLag(timeout, retries): hasta el éxito o agotar el total.
- Esperar retrasa el script, sin confirmar acciones del juego. No reconecta ni cambia ajustes de red. El servidor puede ignorar echo; fallar no demuestra desconexión. La planificación afecta a la duración. Evite comprobar cada fotograma; detener el script interrumpe la espera.
- [UO.GetPing](API-UO-GetPing-es) · [UO.CheckLag](API-UO-CheckLag-es) · [UO.IsOnline](API-UO-IsOnline-es)

### Funciones internas: de la llamada al resultado

Comprueba una respuesta nueva del servidor a tiempo, por ejemplo antes de continuar tras una demora de red.

#### 1. CheckLag

timeout, retries

CheckLag(): un intento de hasta 10000 ms. CheckLag(timeoutMS): un intento con esa espera. CheckLag(timeout, retries): hasta el éxito o agotar el total.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing comprueba mundo y conexión en el hilo del juego, envía un token con SendPingProbe y espera su nuevo echo con Wait de hasta 10 ms. PingReceived actualiza ServerPing. Un timeout no reutiliza una medida antigua exitosa.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing comprueba mundo y conexión en el hilo del juego, envía un token con SendPingProbe y espera su nuevo echo con Wait de hasta 10 ms. PingReceived actualiza ServerPing. Un timeout no reutiliza una medida antigua exitosa.

Código del proyecto: `src/ClassicUO.Client/Network/NetStatistics.cs`; función `PingReceived`.

Esperar retrasa el script, sin confirmar acciones del juego. No reconecta ni cambia ajustes de red. El servidor puede ignorar echo; fallar no demuestra desconexión. La planificación afecta a la duración. Evite comprobar cada fotograma; detener el script interrumpe la espera.


## Ejemplos

### CheckLag — 1

```vb
# CheckLag — 1
#
# Comprueba una respuesta nueva del servidor a tiempo, por ejemplo antes de continuar tras una
# demora de red.
#
# Integer Boolean: 1 = TRUE para respuesta nueva; 0 = FALSE si petición imposible o tiempo
# agotado. La forma Any de un argumento también devuelve este Integer, no latencia ni cantidad
# de intentos.

SUB Main()
    # Sin parámetros puede esperar diez segundos. TRUE significa echo nuevo. Hiding se solicita
    # aparte y las reglas del juego pueden rechazarlo.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin parámetros puede esperar diez segundos. TRUE significa echo nuevo. Hiding se solicita aparte y las reglas del juego pueden rechazarlo.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Comprueba una respuesta nueva del servidor a tiempo, por ejemplo antes de continuar tras una
# demora de red.
#
# Integer Boolean: 1 = TRUE para respuesta nueva; 0 = FALSE si petición imposible o tiempo
# agotado. La forma Any de un argumento también devuelve este Integer, no latencia ni cantidad
# de intentos.

SUB Main()
    # 250 es la espera por intento y 3 el total. El éxito detiene los intentos y 0 impide continuar.
    # No es una medida de 250 ms ni tres intentos adicionales.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 250 es la espera por intento y 3 el total. El éxito detiene los intentos y 0 impide continuar. No es una medida de 250 ms ni tres intentos adicionales.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Comprueba una respuesta nueva del servidor a tiempo, por ejemplo antes de continuar tras una
# demora de red.
#
# Integer Boolean: 1 = TRUE para respuesta nueva; 0 = FALSE si petición imposible o tiempo
# agotado. La forma Any de un argumento también devuelve este Integer, no latencia ni cantidad
# de intentos.

SUB Main()
    # CanContinue(timeoutMs, attempts) comprueba UO.IsOnline y una respuesta nueva. Aquí FALSE = 0.
    # 500 ms y dos intentos son parámetros separados; no reconecta automáticamente.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- CanContinue(timeoutMs, attempts) comprueba UO.IsOnline y una respuesta nueva. Aquí FALSE = 0. 500 ms y dos intentos son parámetros separados; no reconecta automáticamente.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
