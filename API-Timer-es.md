# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee los segundos transcurridos del runtime, incluida la fracción, para medir duraciones y limitar esperas.

## Sintaxis exacta

```text
Timer() -> Decimal
```

## Parámetros

Sin parámetros.

## Devuelve

Decimal en segundos. 399 ms producen aproximadamente 0.399. No Integer, Boolean, fecha ni segundos desde medianoche.

## Comportamiento

- Sin parámetros ni formas con argumentos. Los paréntesis vacíos solo leen el reloj: no esperan, inician temporizadores ni envían paquetes.
- El origen pertenece a esta instancia del runtime. Un nuevo procedimiento iniciado puede recibir un reloj nuevo. No compare distintas ejecuciones ni guarde valores como fechas absolutas. El tiempo real avanza durante WAIT y la pausa del script.
- UO.Timer(): décimas de segundo; Now(): milisegundos; Timer(): segundos Decimal. Use la misma función para ambas lecturas. Su semántica difiere de las funciones homónimas de Visual Basic.
- Sin saturación Int32. La precisión depende del cronómetro monótono y de la representación flotante; no garantiza la precisión del planificador.
- Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

### Funciones internas: de la llamada al resultado

Pasos internos C# reales. Las funciones auxiliares de los ejemplos están completamente definidas; no son comandos adicionales del runtime.

#### 1. Register

Register enlaza Timer con timeSource.SinceStart.TotalSeconds y devuelve Decimal.

Decimal en segundos. 399 ms producen aproximadamente 0.399. No Integer, Boolean, fecha ni segundos desde medianoche.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

El constructor RealTimeSource inicia una Stopwatch. get_SinceStart devuelve tiempo monótono transcurrido, independiente de ajustes al reloj de calendario del equipo. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. El origen pertenece a esta instancia del runtime. Un nuevo procedimiento iniciado puede recibir un reloj nuevo. No compare distintas ejecuciones ni guarde valores como fechas absolutas. El tiempo real avanza durante WAIT y la pausa del script.


## Ejemplos

### Medir la duración de una operación

```vb
# Medir la duración de una operación
#
# Lee los segundos transcurridos del runtime, incluida la fracción, para medir duraciones y
# limitar esperas.
#
# Decimal en segundos. 399 ms producen aproximadamente 0.399. No Integer, Boolean, fecha ni
# segundos desde medianoche.

SUB Main()
    # WAIT(250) solicita 250 ms; la demora real puede ser mayor. Divida la diferencia de las
    # lecturas por 1.0 para obtener segundos. UO.Timer tiene una resolución de 100 ms.

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT(250) solicita 250 ms; la demora real puede ser mayor. Divida la diferencia de las lecturas por 1.0 para obtener segundos. UO.Timer tiene una resolución de 100 ms.

### Esperar aproximadamente tres segundos un cursor ya solicitado

```vb
# Esperar aproximadamente tres segundos un cursor ya solicitado
#
# Lee los segundos transcurridos del runtime, incluida la fracción, para medir duraciones y
# limitar esperas.
#
# Decimal en segundos. 399 ms producen aproximadamente 0.399. No Integer, Boolean, fecha ni
# segundos desde medianoche.

SUB Main()
    # El límite 3.0 usa las unidades de esta función. WAIT(50) cede la ejecución entre
    # comprobaciones. UO.Targeting consulta el cursor; el ejemplo no lanza hechizos ni selecciona
    # objetivos. Si el cursor no aparece, termina el bucle.
    # Las consultas y el planificador pueden prolongar la espera; el estado del cursor se vuelve a
    # leer al final.

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El límite 3.0 usa las unidades de esta función. WAIT(50) cede la ejecución entre comprobaciones. UO.Targeting consulta el cursor; el ejemplo no lanza hechizos ni selecciona objetivos. Si el cursor no aparece, termina el bucle.
- Las consultas y el planificador pueden prolongar la espera; el estado del cursor se vuelve a leer al final.

### Un intervalo reutilizable entre intentos

```vb
# Un intervalo reutilizable entre intentos
#
# Lee los segundos transcurridos del runtime, incluida la fracción, para medir duraciones y
# limitar esperas.
#
# Decimal en segundos. 399 ms producen aproximadamente 0.399. No Integer, Boolean, fecha ni
# segundos desde medianoche.

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) está definida debajo de Main. interval=0.5 representa
    # medio segundo. Un intervalo negativo, un reloj invertido o el tope Integer devuelven FALSE; el
    # límite del intervalo está incluido.
    # Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una
    # confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- IntervalPassed(started,current,interval) está definida debajo de Main. interval=0.5 representa medio segundo. Un intervalo negativo, un reloj invertido o el tope Integer devuelven FALSE; el límite del intervalo está incluido.
- Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
