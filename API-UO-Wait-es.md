# UO.Wait

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Pausa el script actual durante un número de milisegundos. Úsalo entre comprobaciones repetidas para evitar un bucle sin descanso.

## Sintaxis exacta

```text
UO.Wait(WaitTimeMS:Any) -> Unit
```

## Parámetros

- `WaitTimeMS` — Milisegundos enteros: 1000 es un segundo. Usa 0..2147483647. No son pasos, segundos ni un plazo de confirmación del servidor.

## Devuelve

Unit: no devuelve resultado. Llama en una línea independiente. Acabar la espera no prueba que un objeto se moviera, un hechizo terminara o la conexión funcionara; comprueba ese estado por separado.

## Comportamiento

- Espera el procedimiento actual, mientras el juego y otros scripts siguen funcionando. Cancelar el script interrumpe la espera mediante su token. La planificación del sistema y los manejadores pueden alargar la duración real; no garantiza tiempos exactos de fotogramas. Basic también ofrece Delay con Await para tareas asíncronas.
- UO.Wait divide un tiempo positivo en intervalos de hasta 25 ms y comprueba eventos UO entre ellos. wait y sleep llaman a la misma función Basic y atienden temporizadores y callbacks presentes, pero no despachan directamente los eventos UO antiguos. Con UO.SetEvent no son completamente intercambiables.
- Cero no crea una pausa real ni sirve para regular un bucle rápido. Un tiempo negativo no significa infinito: UO.Wait lo limita a 0; wait/sleep pueden rechazarlo con callbacks activos, mientras que el puente cliente sin ellos no espera. Usa solo tiempos no negativos.
- [Basic.WaitUntil](API-Basic-WaitUntil) · [Basic.Timers](API-Basic-Timers) · [Delay](API-Delay)

### Funciones internas: de la llamada al resultado

Pausa el script actual durante un número de milisegundos. Úsalo entre comprobaciones repetidas para evitar un bucle sin descanso.

#### 1. WaitWithEvents

Milisegundos enteros: 1000 es un segundo. Usa 0..2147483647. No son pasos, segundos ni un plazo de confirmación del servidor.

UO.Wait divide un tiempo positivo en intervalos de hasta 25 ms y comprueba eventos UO entre ellos. wait y sleep llaman a la misma función Basic y atienden temporizadores y callbacks presentes, pero no despachan directamente los eventos UO antiguos. Con UO.SetEvent no son completamente intercambiables.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitWithEvents`.

#### 2. Wait

Milisegundos enteros: 1000 es un segundo. Usa 0..2147483647. No son pasos, segundos ni un plazo de confirmación del servidor.

UO.Wait divide un tiempo positivo en intervalos de hasta 25 ms y comprueba eventos UO entre ellos. wait y sleep llaman a la misma función Basic y atienden temporizadores y callbacks presentes, pero no despachan directamente los eventos UO antiguos. Con UO.SetEvent no son completamente intercambiables.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Wait`.

#### 3. WaitWithTimers

Espera el procedimiento actual, mientras el juego y otros scripts siguen funcionando. Cancelar el script interrumpe la espera mediante su token. La planificación del sistema y los manejadores pueden alargar la duración real; no garantiza tiempos exactos de fotogramas. Basic también ofrece Delay con Await para tareas asíncronas.

Cero no crea una pausa real ni sirve para regular un bucle rápido. Un tiempo negativo no significa infinito: UO.Wait lo limita a 0; wait/sleep pueden rechazarlo con callbacks activos, mientras que el puente cliente sin ellos no espera. Usa solo tiempos no negativos.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/Interpreter.Timers.cs`; función `WaitWithTimers`.

#### 4. Wait

Milisegundos enteros: 1000 es un segundo. Usa 0..2147483647. No son pasos, segundos ni un plazo de confirmación del servidor.

Espera el procedimiento actual, mientras el juego y otros scripts siguen funcionando. Cancelar el script interrumpe la espera mediante su token. La planificación del sistema y los manejadores pueden alargar la duración real; no garantiza tiempos exactos de fotogramas. Basic también ofrece Delay con Await para tareas asíncronas.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Wait`.




## Ejemplos

### UO.Wait — 1

```vb
# UO.Wait — 1
#
# Pausa el script actual durante un número de milisegundos. Úsalo entre comprobaciones repetidas
# para evitar un bucle sin descanso.
#
# Unit: no devuelve resultado. Llama en una línea independiente. Acabar la espera no prueba que
# un objeto se moviera, un hechizo terminara o la conexión funcionara; comprueba ese estado por
# separado.

SUB Main()
    # 250 es un cuarto de segundo. La siguiente instrucción se ejecuta tras la espera; Delay
    # complete es texto de ejemplo, no un resultado devuelto.

    UO.Wait(250)
    UO.Print("Delay complete")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 250 es un cuarto de segundo. La siguiente instrucción se ejecuta tras la espera; Delay complete es texto de ejemplo, no un resultado devuelto.

### UO.Wait — 2

```vb
# UO.Wait — 2
#
# Pausa el script actual durante un número de milisegundos. Úsalo entre comprobaciones repetidas
# para evitar un bucle sin descanso.
#
# Unit: no devuelve resultado. Llama en una línea independiente. Acabar la espera no prueba que
# un objeto se moviera, un hechizo terminara o la conexión funcionara; comprueba ese estado por
# separado.

SUB Main()
    # WaitForOnline está definida por completo. 20 permite hasta veinte pausas de 250 ms. Comprueba
    # la conexión antes de las pausas y después de la última. El auxiliar devuelve Connected (1/0);
    # la espera no devuelve nada ni conecta al servidor.

    RETURN WaitForOnline(20)
END SUB

SUB WaitForOnline(checks)
    WHILE checks > 0
        IF UO.Connected() THEN
            RETURN 1
        END IF
        UO.Wait(250)
        checks = checks - 1
    WEND
    RETURN UO.Connected()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WaitForOnline está definida por completo. 20 permite hasta veinte pausas de 250 ms. Comprueba la conexión antes de las pausas y después de la última. El auxiliar devuelve Connected (1/0); la espera no devuelve nada ni conecta al servidor.

### UO.Wait — 3

```vb
# UO.Wait — 3
#
# Pausa el script actual durante un número de milisegundos. Úsalo entre comprobaciones repetidas
# para evitar un bucle sin descanso.
#
# Unit: no devuelve resultado. Llama en una línea independiente. Acabar la espera no prueba que
# un objeto se moviera, un hechizo terminara o la conexión funcionara; comprueba ese estado por
# separado.

SUB Main()
    # El bucle lee el peso exactamente tres veces, con dos pausas de 500 ms entre lecturas y ninguna
    # al final. Imprime la primera lectura y los cambios. previous guarda el valor para comparar,
    # sin modificar el peso del juego.

    VAR previous = -1
    VAR checks = 0
    WHILE checks < 3
        VAR weight = UO.Weight()
        IF weight <> previous THEN
            UO.Print("Weight: " + CStr(weight))
            previous = weight
        END IF
        checks = checks + 1
        IF checks < 3 THEN
            UO.Wait(500)
        END IF
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El bucle lee el peso exactamente tres veces, con dos pausas de 500 ms entre lecturas y ninguna al final. Imprime la primera lectura y los cambios. previous guarda el valor para comparar, sin modificar el peso del juego.

[Русский](API-UO-Wait) · [English](API-UO-Wait-en) · [Українська](API-UO-Wait-uk) · [Deutsch](API-UO-Wait-de) · [Français](API-UO-Wait-fr) · [Italiano](API-UO-Wait-it) · [Español](API-UO-Wait-es) · [繁體中文](API-UO-Wait-zh-tw) · [日本語](API-UO-Wait-ja) · [한국어](API-UO-Wait-ko)
