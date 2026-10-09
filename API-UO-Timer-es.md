# UO.Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el tiempo transcurrido del runtime en décimas de segundo para pausas locales y marcas de acciones.

## Sintaxis exacta

```text
UO.Timer() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 0..2147483647; una unidad = 100 ms. 399 ms producen 3. Una lectura de tiempo, no Boolean ni recuperación restante.

## Comportamiento

- Sin parámetros ni formas con argumentos. Los paréntesis vacíos solo leen el reloj: no esperan, inician temporizadores ni envían paquetes.
- El origen pertenece a esta instancia del runtime. Un nuevo procedimiento iniciado puede recibir un reloj nuevo. No compare distintas ejecuciones ni guarde valores como fechas absolutas. El tiempo real avanza durante WAIT y la pausa del script.
- UO.Timer(): décimas de segundo; Now(): milisegundos; Timer(): segundos Decimal. Use la misma función para ambas lecturas. Su semántica difiere de las funciones homónimas de Visual Basic.
- Se truncan las fracciones de décima. Tras unos 2485.5 días, el valor permanece en 2147483647 sin desbordarse.
- Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

### Funciones internas: de la llamada al resultado

Pasos internos C# reales. Las funciones auxiliares de los ejemplos están completamente definidas; no son comandos adicionales del runtime.

#### 1. Timer

floor(max(0, min(2147483647, milisegundos / 100))).

Integer 0..2147483647; una unidad = 100 ms. 399 ms producen 3. Una lectura de tiempo, no Boolean ni recuperación restante.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Timer`.

El constructor RealTimeSource inicia una Stopwatch. get_SinceStart devuelve tiempo monótono transcurrido, independiente de ajustes al reloj de calendario del equipo. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. El origen pertenece a esta instancia del runtime. Un nuevo procedimiento iniciado puede recibir un reloj nuevo. No compare distintas ejecuciones ni guarde valores como fechas absolutas. El tiempo real avanza durante WAIT y la pausa del script.


## Ejemplos

### Medir la duración de una operación

```vb
# Medir la duración de una operación
#
# Lee el tiempo transcurrido del runtime en décimas de segundo para pausas locales y marcas de
# acciones.
#
# Integer 0..2147483647; una unidad = 100 ms. 399 ms producen 3. Una lectura de tiempo, no
# Boolean ni recuperación restante.

SUB Main()
    # WAIT(250) solicita 250 ms; la demora real puede ser mayor. Divida la diferencia de las
    # lecturas por 10.0 para obtener segundos. UO.Timer tiene una resolución de 100 ms.

    VAR started = UO.Timer()
    WAIT(250)
    VAR elapsed = UO.Timer() - started
    VAR seconds = elapsed / 10.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT(250) solicita 250 ms; la demora real puede ser mayor. Divida la diferencia de las lecturas por 10.0 para obtener segundos. UO.Timer tiene una resolución de 100 ms.

### Esperar aproximadamente tres segundos un cursor ya solicitado

```vb
# Esperar aproximadamente tres segundos un cursor ya solicitado
#
# Lee el tiempo transcurrido del runtime en décimas de segundo para pausas locales y marcas de
# acciones.
#
# Integer 0..2147483647; una unidad = 100 ms. 399 ms producen 3. Una lectura de tiempo, no
# Boolean ni recuperación restante.

SUB Main()
    # El límite 30 usa las unidades de esta función. WAIT(50) cede la ejecución entre
    # comprobaciones. UO.Targeting consulta el cursor; el ejemplo no lanza hechizos ni selecciona
    # objetivos. Si el cursor no aparece, termina el bucle.
    # La comprobación adicional del tope termina la espera incluso si el contador Integer está
    # saturado. El estado final del cursor se vuelve a leer y puede cambiar entre lecturas.

    VAR started = UO.Timer()
    WHILE UO.Timer() - started < 30 AND NOT UO.Targeting()
        IF UO.Timer() >= 2147483647 THEN
            EXIT WHILE
        END IF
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

- El límite 30 usa las unidades de esta función. WAIT(50) cede la ejecución entre comprobaciones. UO.Targeting consulta el cursor; el ejemplo no lanza hechizos ni selecciona objetivos. Si el cursor no aparece, termina el bucle.
- La comprobación adicional del tope termina la espera incluso si el contador Integer está saturado. El estado final del cursor se vuelve a leer y puede cambiar entre lecturas.

### Un intervalo reutilizable entre intentos

```vb
# Un intervalo reutilizable entre intentos
#
# Lee el tiempo transcurrido del runtime en décimas de segundo para pausas locales y marcas de
# acciones.
#
# Integer 0..2147483647; una unidad = 100 ms. 399 ms producen 3. Una lectura de tiempo, no
# Boolean ni recuperación restante.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) está definida debajo de Main. interval=5 representa
    # medio segundo. Un intervalo negativo, un reloj invertido o el tope Integer devuelven FALSE; el
    # límite del intervalo está incluido.
    # Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una
    # confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

    VAR started = UO.Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, UO.Timer(), 5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- IntervalPassed(started,current,interval) está definida debajo de Main. interval=5 representa medio segundo. Un intervalo negativo, un reloj invertido o el tope Integer devuelven FALSE; el límite del intervalo está incluido.
- Es su propia demora, no la recuperación de habilidades/hechizos del servidor ni una confirmación de éxito. No evita restricciones del servidor para movimiento o scripts.

---

[ru](API-UO-Timer) · [en](API-UO-Timer-en) · [uk](API-UO-Timer-uk) · [de](API-UO-Timer-de) · [fr](API-UO-Timer-fr) · [it](API-UO-Timer-it) · [es](API-UO-Timer-es) · [zh-tw](API-UO-Timer-zh-tw) · [ja](API-UO-Timer-ja) · [ko](API-UO-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
