# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la fecha de la última desconexión del juego. Sirve para diagnóstico y para estimar la duración de una conexión terminada, no para contar intentos.

## Sintaxis exacta

```text
UO.DisconnectedTime() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Decimal: días desde 1899-12-30 con fracción del día. Tras una pérdida: momento en que el cliente la detecta; antes de la primera pérdida: creación del propietario de sesión. No es una bandera sin conexión ni milisegundos.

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

Decimal: días desde 1899-12-30 con fracción del día. Tras una pérdida: momento en que el cliente la detecta; antes de la primera pérdida: creación del propietario de sesión. No es una bandera sin conexión ni milisegundos.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UpdateConnectionState`.

Reloj local del equipo. Diferencia por 86400 = segundos de calendario; cambios del reloj o zona horaria pueden alterarla. Use Timer() monotónico para plazos. Llamadas separadas no son una captura atómica; la fecha no es un ID único.


## Ejemplos

### Estimar una conexión terminada

```vb
# Estimar una conexión terminada
#
# Devuelve la fecha de la última desconexión del juego. Sirve para diagnóstico y para estimar la
# duración de una conexión terminada, no para contar intentos.
#
# Decimal: días desde 1899-12-30 con fracción del día. Tras una pérdida: momento en que el
# cliente la detecta; antes de la primera pérdida: creación del propietario de sesión. No es una
# bandera sin conexión ni milisegundos.

SUB Main()
    # CompletedConnectionSeconds() devuelve segundos o -1 si no hay conexión terminada o la entrada
    # cambió entre lecturas. 86400 = segundos por día. Solo utiliza el último par entrada/pérdida,
    # no acumula el historial.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**Explicación de los parámetros y la ejecución:**

- CompletedConnectionSeconds() devuelve segundos o -1 si no hay conexión terminada o la entrada cambió entre lecturas. 86400 = segundos por día. Solo utiliza el último par entrada/pérdida, no acumula el historial.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Solicitar acceso tras una breve espera desconectado

```vb
# Solicitar acceso tras una breve espera desconectado
#
# Devuelve la fecha de la última desconexión del juego. Sirve para diagnóstico y para estimar la
# duración de una conexión terminada, no para contar intentos.
#
# Decimal: días desde 1899-12-30 con fracción del día. Tras una pérdida: momento en que el
# cliente la detecta; antes de la primera pérdida: creación del propietario de sesión. No es una
# bandera sin conexión ni milisegundos.

SUB Main()
    # Este controlador sale si está activa la pausa automática; desactívela antes para ejecutar sin
    # conexión. Tras WAIT(1000), vuelve a comprobar estado y fecha de pérdida. Connect no garantiza
    # éxito ni sustituye la configuración de reconexión.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Este controlador sale si está activa la pausa automática; desactívela antes para ejecutar sin conexión. Tras WAIT(1000), vuelve a comprobar estado y fecha de pérdida. Connect no garantiza éxito ni sustituye la configuración de reconexión.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Detectar una pérdida entre comprobaciones

```vb
# Detectar una pérdida entre comprobaciones
#
# Devuelve la fecha de la última desconexión del juego. Sirve para diagnóstico y para estimar la
# duración de una conexión terminada, no para contar intentos.
#
# Decimal: días desde 1899-12-30 con fracción del día. Tras una pérdida: momento en que el
# cliente la detecta; antes de la primera pérdida: creación del propietario de sesión. No es una
# bandera sin conexión ni milisegundos.

SUB Main()
    # previousLoss detecta una pérdida incluso tras reconectar. El presupuesto de 30 segundos
    # requiere que pueda ejecutarse el script; WAIT(250) cede el hilo. Varias pérdidas pueden
    # producir una sola notificación.
    # WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos
    # ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni
    # habilitan reconexión.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previousLoss detecta una pérdida incluso tras reconectar. El presupuesto de 30 segundos requiere que pueda ejecutarse el script; WAIT(250) cede el hilo. Varias pérdidas pueden producir una sola notificación.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
