# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la latencia del servidor de juego: sin argumento, última medida; con tiempo límite, una nueva respuesta.

## Sintaxis exacta

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## Parámetros

- `timeout` — timeout / timeoutMS: espera por intento en milisegundos, convertida a Integer con mínimo 0. Con 0 puede enviarse una petición, pero no se espera; no es un límite infinito.

## Devuelve

Integer en milisegundos: >= 0 es una medida, incluso 0 ms. -1 significa no disponible; con límite, petición imposible o respuesta tardía. No es Boolean: 0 no es fallo y -1 no es éxito.

## Comportamiento

- GetPing() no envía nada y lee el último ServerPing de inmediato. Una medida antigua no demuestra una conexión sana ahora. Es echo del servidor, no la indicación suavizada/TCP de respaldo ni ICMP Ping(host). GetPing(timeout) espera una nueva respuesta y lee la última medida del servidor.
- Esperar retrasa el script, sin confirmar acciones del juego. No reconecta ni cambia ajustes de red. El servidor puede ignorar echo; fallar no demuestra desconexión. La planificación afecta a la duración. Evite comprobar cada fotograma; detener el script interrumpe la espera.
- [UO.GetPing](API-UO-GetPing-es) · [UO.CheckLag](API-UO-CheckLag-es) · [UO.IsOnline](API-UO-IsOnline-es)

### Funciones internas: de la llamada al resultado

Lee la latencia del servidor de juego: sin argumento, última medida; con tiempo límite, una nueva respuesta.

#### 1. GetPing

timeout

GetPing() no envía nada y lee el último ServerPing de inmediato. Una medida antigua no demuestra una conexión sana ahora. Es echo del servidor, no la indicación suavizada/TCP de respaldo ni ICMP Ping(host). GetPing(timeout) espera una nueva respuesta y lee la última medida del servidor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetPing`.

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

### GetPing — 1

```vb
# GetPing — 1
#
# Lee la latencia del servidor de juego: sin argumento, última medida; con tiempo límite, una
# nueva respuesta.
#
# Integer en milisegundos: >= 0 es una medida, incluso 0 ms. -1 significa no disponible; con
# límite, petición imposible o respuesta tardía. No es Boolean: 0 no es fallo y -1 no es éxito.

SUB Main()
    # Caché sin tráfico nuevo: umbral de 250 ms, espera del script de 50 o 200 ms. Se trata por
    # separado la medida desconocida. Son ejemplos, no límites universales del servidor.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Caché sin tráfico nuevo: umbral de 250 ms, espera del script de 50 o 200 ms. Se trata por separado la medida desconocida. Son ejemplos, no límites universales del servidor.

### GetPing — 2

```vb
# GetPing — 2
#
# Lee la latencia del servidor de juego: sin argumento, última medida; con tiempo límite, una
# nueva respuesta.
#
# Integer en milisegundos: >= 0 es una medida, incluso 0 ms. -1 significa no disponible; con
# límite, petición imposible o respuesta tardía. No es Boolean: 0 no es fallo y -1 no es éxito.

SUB Main()
    # 1000 es la espera en milisegundos. -1 termina el procedimiento. Una medida válida permite
    # solicitar Hiding aparte, pero no confirma su éxito.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1000 es la espera en milisegundos. -1 termina el procedimiento. Una medida válida permite solicitar Hiding aparte, pero no confirma su éxito.

### GetPing — 3

```vb
# GetPing — 3
#
# Lee la latencia del servidor de juego: sin argumento, última medida; con tiempo límite, una
# nueva respuesta.
#
# Integer en milisegundos: >= 0 es una medida, incluso 0 ms. -1 significa no disponible; con
# límite, petición imposible o respuesta tardía. No es Boolean: 0 no es fallo y -1 no es éxito.

SUB Main()
    # MeanPing(samples, timeoutMs) completa: tres intentos de 500 ms; fallos excluidos del promedio,
    # -1 sin éxitos. samples: 1–10; WAIT(100) separa las peticiones.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- MeanPing(samples, timeoutMs) completa: tres intentos de 500 ms; fallos excluidos del promedio, -1 sin éxitos. samples: 1–10; WAIT(100) separa las peticiones.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
