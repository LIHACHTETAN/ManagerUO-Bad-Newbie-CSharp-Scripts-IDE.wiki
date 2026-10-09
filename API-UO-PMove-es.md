# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de segundos 30.

## Sintaxis exacta

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Parámetros

- `targetX` — Mundo objetivo X.
- `x` — Mundo objetivo X.
- `targetY` — Mundo objetivo Y.
- `y` — Mundo objetivo Y.
- `z` — El tercer argumento compatible se acepta pero se ignora. Para control de altura utilice MoveXYZ.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- Se trata de un movimiento simple hacia el objetivo con una pausa 75 ms entre intentos, sin una búsqueda completa de un desvío. Para nuevos escenarios con obstáculos, utilice NewMoveXY.
- Si no se alcanza el X/Y exacto en 30 segundos, se muestra un mensaje. El éxito no se puede derivar del resultado Unit; comparar coordenadas.
- MoveOff deshabilita los pasos clave de este comando, MoveOn lo habilita nuevamente. PMove con el movimiento apagado todavía puede esperar hasta el límite.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. PMove

Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de segundos 30.

Formularios registrados:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

Se trata de un simple movimiento hacia el objetivo con una pausa de 75 ms entre intentos, sin una búsqueda completa de un desvío. Para nuevos escenarios con obstáculos, utilice NewMoveXY.

Fragmento probado C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `PMove`.

#### 2. PMove

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

si por 30 segundos exactos X/Y no se alcanza, se muestra un mensaje. Del resultado Unit no puedes conseguir el éxito; comparar coordenadas.

Fragmento verificado C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `PMove`.

#### 3. MakeStepByKey

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

MoveOff deshabilita los pasos clave de este comando, MoveOn lo habilita nuevamente. PMove con el movimiento apagado todavía puede esperar hasta el límite.

Fragmento probado C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MakeStepByKey`.

#### 4. Wait

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

MoveOff deshabilita los pasos clave de este comando, MoveOn lo habilita nuevamente. PMove con el movimiento apagado todavía puede esperar hasta el límite.

Fragmento probado C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Wait`.

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Pasa la siguiente casilla

```vb
# Pasa la siguiente casilla
#
# Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de segundos 30.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # x/y establece el destino. MoveOn habilita los pasos del teclado.
    # PMove no devuelve un número: la posición se lee por separado.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y establece el destino. MoveOn habilita los pasos del teclado.
- PMove no devuelve un número: la posición se lee por separado.

### Comprueba el resultado por coordenadas.

```vb
# Comprueba el resultado por coordenadas.
#
# Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de segundos 30.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # Reemplace 1445/1690 con su punto accesible.
    # La verificación compara ambas coordenadas; Unit no es compatible con IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Reemplace 1445/1690 con su punto accesible.
- La verificación compara ambas coordenadas; Unit no es compatible con IF UO.PMove(...).

### Forma compatible con el tercer argumento.

```vb
# Forma compatible con el tercer argumento.
#
# Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de segundos 30.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # X/Y coinciden con los actuales, por lo que no es necesario desplazarse.
    # z=20 se ignora y no sube al último piso. Para esto necesitas MoveXYZ con un punto real.
    # escaleras.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X/Y coinciden con los actuales, por lo que no es necesario desplazarse.
- z=20 se ignora y no sube al último piso. Para ello necesitas MoveXYZ con un punto de escalera real.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
