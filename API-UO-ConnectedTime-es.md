# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la fecha de la última entrada correcta al mundo. Permite detectar otra conexión tras una espera o pausa antes de continuar una tarea.

## Sintaxis exacta

```text
UO.ConnectedTime() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Decimal: días desde 1899-12-30; fracción = hora del día (OLE Automation date). 0 significa que este proceso de sesión nunca ha entrado al mundo. Conserva la última entrada tras desconectarse. No es Boolean ni segundos transcurridos.

## Comportamiento

- Sin argumentos. Todos los scripts de un propietario de sesión comparten el historial; inicio tardío, pausa y cierre del IDE no lo cambian. Un proceso nuevo comienza otro historial; no es un registro completo.
- Un acceso fallido sin entrar al mundo no cuenta como conexión correcta. Las consultas repetidas sin conexión no cambian la fecha de pérdida. Use UO.Connected() para el estado actual, no una fecha distinta de cero.
- Reloj local del equipo. Diferencia por 86400 = segundos de calendario; cambios del reloj o zona horaria pueden alterarla. Use Timer() monotónico para plazos. Llamadas separadas no son una captura atómica; la fecha no es un ID único.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Funciones internas: de la llamada al resultado

Etapas internas reales de C#. Las funciones de usuario se definen completas en los ejemplos.

#### 1. EnterWorld

EnterWorld registra la entrada; Update detecta la pérdida de transporte; Clear registra la salida antes de limpiar el mundo y conserva el historial.

Sin argumentos. Todos los scripts de un propietario de sesión comparten el historial; inicio tardío, pausa y cierre del IDE no lo cambian. Un proceso nuevo comienza otro historial; no es un registro completo.

Código del proyecto: `src/ClassicUO.Client/Network/PacketHandlers.cs`; función `EnterWorld`.

#### 2. Update

EnterWorld registra la entrada; Update detecta la pérdida de transporte; Clear registra la salida antes de limpiar el mundo y conserva el historial.

Sin argumentos. Todos los scripts de un propietario de sesión comparten el historial; inicio tardío, pausa y cierre del IDE no lo cambian. Un proceso nuevo comienza otro historial; no es un registro completo.

Código del proyecto: `src/ClassicUO.Client/Game/World.cs`; función `Update`.

#### 3. Clear

EnterWorld registra la entrada; Update detecta la pérdida de transporte; Clear registra la salida antes de limpiar el mundo y conserva el historial.

Un acceso fallido sin entrar al mundo no cuenta como conexión correcta. Las consultas repetidas sin conexión no cambian la fecha de pérdida. Use UO.Connected() para el estado actual, no una fecha distinta de cero.

Código del proyecto: `src/ClassicUO.Client/Game/World.cs`; función `Clear`.

#### 4. Observe

Observe cambia la fecha solo al pasar entre conectado y desconectado. El constructor inicializa la fecha de pérdida y deja vacía la de entrada.

Un acceso fallido sin entrar al mundo no cuenta como conexión correcta. Las consultas repetidas sin conexión no cambian la fecha de pérdida. Use UO.Connected() para el estado actual, no una fecha distinta de cero.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; función `Observe`.

#### 5. GetConnectionTimes

El puente lee ambas fechas en el hilo de sesión. Runtime reemplaza el estado antiguo del script restaurado con este historial y convierte DateTime mediante ToOADate.

Sin argumentos. Todos los scripts de un propietario de sesión comparten el historial; inicio tardío, pausa y cierre del IDE no lo cambian. Un proceso nuevo comienza otro historial; no es un registro completo.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetConnectionTimes`.

#### 6. UpdateConnectionState

El puente lee ambas fechas en el hilo de sesión. Runtime reemplaza el estado antiguo del script restaurado con este historial y convierte DateTime mediante ToOADate.

Decimal: días desde 1899-12-30; fracción = hora del día (OLE Automation date). 0 significa que este proceso de sesión nunca ha entrado al mundo. Conserva la última entrada tras desconectarse. No es Boolean ni segundos transcurridos.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UpdateConnectionState`.

Reloj local del equipo. Diferencia por 86400 = segundos de calendario; cambios del reloj o zona horaria pueden alterarla. Use Timer() monotónico para plazos. Llamadas separadas no son una captura atómica; la fecha no es un ID único.


## Ejemplos

### Solicitar el primer acceso

```vb
# Solicitar el primer acceso
#
# Devuelve la fecha de la última entrada correcta al mundo. Permite detectar otra conexión tras
# una espera o pausa antes de continuar una tarea.
#
# Decimal: días desde 1899-12-30; fracción = hora del día (OLE Automation date). 0 significa que
# este proceso de sesión nunca ha entrado al mundo. Conserva la última entrada tras
# desconectarse. No es Boolean ni segundos transcurridos.

SUB Main()
    # 0 comprueba que no hubo entradas en este proceso. Connect solo solicita acceso con el perfil
    # guardado. El ejemplo no restablece una conexión ya terminada.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 comprueba que no hubo entradas en este proceso. Connect solo solicita acceso con el perfil guardado. El ejemplo no restablece una conexión ya terminada.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Cancelar un objetivo pendiente tras otra entrada

```vb
# Cancelar un objetivo pendiente tras otra entrada
#
# Devuelve la fecha de la última entrada correcta al mundo. Permite detectar otra conexión tras
# una espera o pausa antes de continuar una tarea.
#
# Decimal: días desde 1899-12-30; fracción = hora del día (OLE Automation date). 0 significa que
# este proceso de sesión nunca ha entrado al mundo. Conserva la última entrada tras
# desconectarse. No es Boolean ni segundos transcurridos.

SUB Main()
    # 30.0 es el presupuesto Timer en segundos; 250 es WAIT en ms. Al cambiar la fecha de entrada,
    # CancelWaitTarget elimina el objetivo pendiente anterior. Sin nueva entrada termina sin esa
    # acción.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 30.0 es el presupuesto Timer en segundos; 250 es WAIT en ms. Al cambiar la fecha de entrada, CancelWaitTarget elimina el objetivo pendiente anterior. Sin nueva entrada termina sin esa acción.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Comprobar conexión antes de continuar

```vb
# Comprobar conexión antes de continuar
#
# Devuelve la fecha de la última entrada correcta al mundo. Permite detectar otra conexión tras
# una espera o pausa antes de continuar una tarea.
#
# Decimal: días desde 1899-12-30; fracción = hora del día (OLE Automation date). 0 significa que
# este proceso de sesión nunca ha entrado al mundo. Conserva la última entrada tras
# desconectarse. No es Boolean ni segundos transcurridos.

SUB Main()
    # SameConnection(login) devuelve Boolean. Guarda la fecha, espera 500 ms y no continúa si está
    # desconectado o cambió la entrada. Es otra comprobación, no garantía de disponibilidad futura.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**Explicación de los parámetros y la ejecución:**

- SameConnection(login) devuelve Boolean. Guarda la fecha, espera 500 ms y no continúa si está desconectado o cambió la entrada. Es otra comprobación, no garantía de disponibilidad futura.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
