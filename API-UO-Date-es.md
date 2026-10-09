# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la fecha local del equipo como YYMMDD para etiquetar un lote diario o detectar un cambio de fecha.

## Sintaxis exacta

```text
UO.Date() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer YYMMDD: 2026-09-30 -> 260930. Sin separadores ni ceros iniciales conservados. No duración, tiempo Unix ni TRUE/FALSE.

## Comportamiento

- Sin parámetros ni formas con argumentos. Los paréntesis vacíos solo leen el reloj: no esperan, inician temporizadores ni envían paquetes.
- RealTimeSource.Now lee DateTime.Now: fecha/hora local del equipo, no UTC ni hora del shard o del juego. Zona horaria, horario de verano y cambios manuales influyen. Cada llamada captura su propio instante.
- Solo conserva las dos últimas cifras del año: 2000-01-01 y 2100-01-01 dan 101. No distingue siglos. Las llamadas separadas a Date y Time pueden cruzar medianoche.
- No reste códigos de calendario para medir demoras. Use dos lecturas Timer() de la misma ejecución. El reloj de calendario puede retroceder.

### Funciones internas: de la llamada al resultado

Pasos internos C# reales. Las funciones auxiliares de los ejemplos están completamente definidas; no son comandos adicionales del runtime.

#### 1. Date

Date lee timeSource.Now una vez y calcula (Year % 100) * 10000 + Month * 100 + Day.

Integer YYMMDD: 2026-09-30 -> 260930. Sin separadores ni ceros iniciales conservados. No duración, tiempo Unix ni TRUE/FALSE.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Date`.

RealTimeSource.Now lee DateTime.Now: fecha/hora local del equipo, no UTC ni hora del shard o del juego. Zona horaria, horario de verano y cambios manuales influyen. Cada llamada captura su propio instante. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Solo conserva las dos últimas cifras del año: 2000-01-01 y 2100-01-01 dan 101. No distingue siglos. Las llamadas separadas a Date y Time pueden cruzar medianoche.


## Ejemplos

### Etiquetar un lote diario de recolección

```vb
# Etiquetar un lote diario de recolección
#
# Lee la fecha local del equipo como YYMMDD para etiquetar un lote diario o detectar un cambio
# de fecha.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Sin separadores ni ceros iniciales conservados. No
# duración, tiempo Unix ni TRUE/FALSE.

SUB Main()
    # La llamada sin argumentos se guarda una vez; sessionLabel es una cadena como harvest-260930.
    # Print solo muestra la etiqueta: no crea archivos ni inicia la recolección.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se guarda una vez; sessionLabel es una cadena como harvest-260930. Print solo muestra la etiqueta: no crea archivos ni inicia la recolección.

### Finalizar un lote al cambiar el día local

```vb
# Finalizar un lote al cambiar el día local
#
# Lee la fecha local del equipo como YYMMDD para etiquetar un lote diario o detectar un cambio
# de fecha.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Sin separadores ni ceros iniciales conservados. No
# duración, tiempo Unix ni TRUE/FALSE.

SUB Main()
    # originalDate conserva la fecha inicial. Timer limita la observación a 60 segundos; WAIT(1000)
    # comprueba aproximadamente cada segundo. El cambio finaliza Main. No espera medianoche
    # indefinidamente ni afirma un cambio de día del servidor.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- originalDate conserva la fecha inicial. Timer limita la observación a 60 segundos; WAIT(1000) comprueba aproximadamente cada segundo. El cambio finaliza Main. No espera medianoche indefinidamente ni afirma un cambio de día del servidor.

### Extraer año, mes y día

```vb
# Extraer año, mes y día
#
# Lee la fecha local del equipo como YYMMDD para etiquetar un lote diario o detectar un cambio
# de fecha.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Sin separadores ni ceros iniciales conservados. No
# duración, tiempo Unix ni TRUE/FALSE.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) se incluye completa: división redondeada hacia abajo y MOD 100 extraen el
    # mes. day contiene las dos últimas cifras; shortYear no es el año completo. 260930 da 26, 9,
    # 30.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- MonthPart(stamp) se incluye completa: división redondeada hacia abajo y MOD 100 extraen el mes. day contiene las dos últimas cifras; shortYear no es el año completo. 260930 da 26, 9, 30.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
