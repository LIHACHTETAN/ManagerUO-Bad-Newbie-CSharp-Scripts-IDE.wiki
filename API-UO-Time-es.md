# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la hora local del equipo como HHMMSS para elegir una franja horaria, no medir duraciones.

## Sintaxis exacta

```text
UO.Time() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0. Cero es una hora válida, no un error ni indicador FALSE.

## Comportamiento

- Sin parámetros ni formas con argumentos. Los paréntesis vacíos solo leen el reloj: no esperan, inician temporizadores ni envían paquetes.
- RealTimeSource.Now lee DateTime.Now: fecha/hora local del equipo, no UTC ni hora del shard o del juego. Zona horaria, horario de verano y cambios manuales influyen. Cada llamada captura su propio instante.
- No conserva ceros iniciales ni incluye milisegundos. 13:00:00 menos 12:59:59 da numéricamente 4041 aunque pasó un segundo. A medianoche el valor vuelve a cero.
- No reste códigos de calendario para medir demoras. Use dos lecturas Timer() de la misma ejecución. El reloj de calendario puede retroceder.

### Funciones internas: de la llamada al resultado

Pasos internos C# reales. Las funciones auxiliares de los ejemplos están completamente definidas; no son comandos adicionales del runtime.

#### 1. Time

Time lee timeSource.Now una vez y calcula Hour * 10000 + Minute * 100 + Second.

Integer HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0. Cero es una hora válida, no un error ni indicador FALSE.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Time`.

RealTimeSource.Now lee DateTime.Now: fecha/hora local del equipo, no UTC ni hora del shard o del juego. Zona horaria, horario de verano y cambios manuales influyen. Cada llamada captura su propio instante. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. No conserva ceros iniciales ni incluye milisegundos. 13:00:00 menos 12:59:59 da numéricamente 4041 aunque pasó un segundo. A medianoche el valor vuelve a cero.


## Ejemplos

### Mostrar los campos horarios por separado

```vb
# Mostrar los campos horarios por separado
#
# Lee la hora local del equipo como HHMMSS para elegir una franja horaria, no medir duraciones.
#
# Integer HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0.
# Cero es una hora válida, no un error ni indicador FALSE.

SUB Main()
    # stamp se lee una vez. Int(stamp/10000) obtiene las horas; Int(stamp/100) MOD 100 los minutos;
    # MOD 100 los segundos. Esta presentación sencilla no rellena con ceros.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- stamp se lee una vez. Int(stamp/10000) obtiene las horas; Int(stamp/100) MOD 100 los minutos; MOD 100 los segundos. Esta presentación sencilla no rellena con ceros.

### Permitir un lote solo por la tarde

```vb
# Permitir un lote solo por la tarde
#
# Lee la hora local del equipo como HHMMSS para elegir una franja horaria, no medir duraciones.
#
# Integer HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0.
# Cero es una hora válida, no un error ni indicador FALSE.

SUB Main()
    # 180000 significa 18:00:00 incluido; 220000 significa 22:00:00 excluido. Una lectura decide si
    # continúa Main. No registra horarios ni inicia lotes automáticamente.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 180000 significa 18:00:00 incluido; 220000 significa 22:00:00 excluido. Una lectura decide si continúa Main. No registra horarios ni inicia lotes automáticamente.

### Tratar una franja que cruza medianoche

```vb
# Tratar una franja que cruza medianoche
#
# Lee la hora local del equipo como HHMMSS para elegir una franja horaria, no medir duraciones.
#
# Integer HHMMSS, 0..235959 con minutos y segundos válidos. 07:29:35 -> 72935; medianoche -> 0.
# Cero es una hora válida, no un error ni indicador FALSE.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) recibe HHMMSS válidos. 230000..20000 significa desde 23:00
    # incluido hasta 02:00 excluido; OR trata medianoche. Límites iguales significan una franja
    # vacía. Main termina durante el periodo tranquilo; se incluye la función completa.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ClockInWindow(stamp,first,last) recibe HHMMSS válidos. 230000..20000 significa desde 23:00 incluido hasta 02:00 excluido; OR trata medianoche. Límites iguales significan una franja vacía. Main termina durante el periodo tranquilo; se incluye la función completa.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
