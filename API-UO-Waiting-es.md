# UO.Waiting

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si las respuestas preparadas permanecen en la cola target.

## Sintaxis exacta

```text
UO.Waiting() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1: hay un objetivo retrasado no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0: la cola está vacía. Es no tener un cursor abierto; para el cursor utilice TargetPresent/Targeting.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee toda la cola del cliente. Si se ejecutan varios procedimientos simultáneamente, se tienen en cuenta las respuestas de cada uno de ellos.
- Cero sólo significa que no hay respuesta pendiente. No confirma el uso exitoso de una habilidad o hechizo en el servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Waiting

Comprueba si las respuestas preparadas permanecen en la cola target.

Formularios registrados:
```text
UO.Waiting() -> Integer
```

Se lee toda la cola del cliente. Si se ejecutan varios procedimientos simultáneamente, se tienen en cuenta las respuestas de cada uno de ellos.

Fragmento probado C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Waiting`.

#### 2. GetWaitTargetQueue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Cero sólo significa que no hay respuesta pendiente. No confirma el uso exitoso de una habilidad o hechizo en el servidor.

Fragmento probado C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWaitTargetQueue`.

Integer 1: hay un objetivo retrasado no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0: la cola está vacía. Es no tener un cursor abierto; para el cursor utilice TargetPresent/Targeting.


## Ejemplos

### Comprobar preparación

```vb
# Comprobar preparación
#
# Comprueba si las respuestas preparadas permanecen en la cola target.
#
# Integer 1: hay un objetivo retrasado no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0
# — la cola está vacía. Es no tener un cursor abierto; para uso del cursor
# TargetPresent/Targeting.

SUB Main()
    # Después de WaitTargetSelf y antes del servidor target, se espera 1.
    # CancelWaitTarget elimina la cola; la próxima comprobación dará 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.Waiting()))
    UO.CancelWaitTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de WaitTargetSelf y antes del servidor target, se espera 1.
- CancelWaitTarget elimina la cola; la próxima comprobación dará 0.

### Obligado a esperar a que se gaste la respuesta.

```vb
# Obligado a esperar a que se gaste la respuesta.
#
# Comprueba si las respuestas preparadas permanecen en la cola target.
#
# Integer 1: hay un objetivo retrasado no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0
# — la cola está vacía. Es no tener un cursor abierto; para uso del cursor
# TargetPresent/Targeting.

SUB Main()
    # El cheque no tiene parámetros. WAIT=50 ms, expectativas máximas de 20.
    # Si la respuesta permanece, se cancela. Agregue una verificación para el resultado de la acción del servidor.
    # por separado.

    VAR attempts = 0
    WHILE UO.Waiting() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.Waiting() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El cheque no tiene parámetros. WAIT=50 ms, expectativas máximas de 20.
- Si la respuesta permanece, se cancela. Agregue una verificación del resultado de la acción del servidor por separado.

### Muestra la diferencia entre una ráfaga y una vista.

```vb
# Muestra la diferencia entre una ráfaga y una vista.
#
# Comprueba si las respuestas preparadas permanecen en la cola target.
#
# Integer 1: hay un objetivo retrasado no cancelado de un objeto, mosaico o cancelación de la siguiente vista; 0
# — la cola está vacía. Es no tener un cursor abierto; para uso del cursor
# TargetPresent/Targeting.

SUB Main()
    # La primera línea muestra las respuestas diferidas, la segunda, el estado de la vista.
    # Son posibles una cola sin cursor y un cursor sin cola; Estos valores no son intercambiables.

    UO.Print('Queued: ' + STR(UO.Waiting()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera línea muestra las respuestas diferidas, la segunda, el estado de la vista.
- Son posibles una cola sin cursor y un cursor sin cola; Estos valores no son intercambiables.

---

[ru](API-UO-Waiting) · [en](API-UO-Waiting-en) · [uk](API-UO-Waiting-uk) · [de](API-UO-Waiting-de) · [fr](API-UO-Waiting-fr) · [it](API-UO-Waiting-it) · [es](API-UO-Waiting-es) · [zh-tw](API-UO-Waiting-zh-tw) · [ja](API-UO-Waiting-ja) · [ko](API-UO-Waiting-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
