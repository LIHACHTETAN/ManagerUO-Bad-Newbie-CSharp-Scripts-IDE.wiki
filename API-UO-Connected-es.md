# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si la sesión actual ha entrado al mundo y mantiene abierta la conexión de juego. Úsela antes de una acción o mientras espera el acceso.

## Sintaxis exacta

```text
UO.Connected() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer. 1 requiere a la vez jugador, mapa cargado y socket de juego activo; en otro caso 0. Una ventana abierta, lista de personajes o TCP durante el acceso no bastan. Integer Boolean: 1 = TRUE, 0 = FALSE. Puede compararse con números o constantes lógicas sin comillas.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Sin parámetros: no pase serial, type, nombre ni IP. UO.Online(), UO.Connected() y UO.IsOnline() comprueban la misma condición de este propietario de sesión, no de otro perfil.
- Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La conexión puede cambiar después; 1 no garantiza la siguiente acción.
- WAIT recibe milisegundos. La pausa automática por desconexión y la manual retrasan estos ejemplos; los plazos se comprueban al reanudar. Estas consultas no reanudan scripts ni habilitan reconexión.

### Funciones internas: de la llamada al resultado

Estas son las etapas internas reales de C#. ReadState es una función auxiliar completamente definida en el ejemplo, no un comando integrado oculto.

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

Sin parámetros: no pase serial, type, nombre ni IP. UO.Online(), UO.Connected() y UO.IsOnline() comprueban la misma condición de este propietario de sesión, no de otro perfil.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline evalúa World.InGame && NetClient.Socket.IsConnected en el hilo de sesión. World.InGame requiere Player y Map. El resultado se convierte en 1 o 0.

Invoke lee en el hilo del juego; un hilo de trabajo espera el procesamiento del gestor. Cancelar el script interrumpe esa espera. No añade demoras ni consultas de red.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsOnline`.

Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La conexión puede cambiar después; 1 no garantiza la siguiente acción.


## Ejemplos

### No usar una habilidad sin conexión

```vb
# No usar una habilidad sin conexión
#
# Comprueba si la sesión actual ha entrado al mundo y mantiene abierta la conexión de juego.
# Úsela antes de una acción o mientras espera el acceso.
#
# Integer. 1 requiere a la vez jugador, mapa cargado y socket de juego activo; en otro caso 0.
# Una ventana abierta, lista de personajes o TCP durante el acceso no bastan. Integer Boolean: 1
# = TRUE, 0 = FALSE. Puede compararse con números o constantes lógicas sin comillas.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # FALSE equivale a 0. RETURN sale de Main antes de UseSkill. Hiding es su único argumento, el
    # nombre de habilidad. Con 1 solo se solicita usarla; personaje y servidor determinan el éxito.
    # Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La
    # conexión puede cambiar después; 1 no garantiza la siguiente acción.

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FALSE equivale a 0. RETURN sale de Main antes de UseSkill. Hiding es su único argumento, el nombre de habilidad. Con 1 solo se solicita usarla; personaje y servidor determinan el éxito.
- Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La conexión puede cambiar después; 1 no garantiza la siguiente acción.

### Solicitar conexión cuando está desconectado

```vb
# Solicitar conexión cuando está desconectado
#
# Comprueba si la sesión actual ha entrado al mundo y mantiene abierta la conexión de juego.
# Úsela antes de una acción o mientras espera el acceso.
#
# Integer. 1 requiere a la vez jugador, mapa cargado y socket de juego activo; en otro caso 0.
# Una ventana abierta, lista de personajes o TCP durante el acceso no bastan. Integer Boolean: 1
# = TRUE, 0 = FALSE. Puede compararse con números o constantes lógicas sin comillas.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # Comparar con 0 comprueba conexión, no el ajuste de reconexión automática. Connect sin
    # argumentos usa los ajustes guardados sin esperar a entrar. Repetir la petición durante el
    # acceso no debe crear otra sesión.
    # Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La
    # conexión puede cambiar después; 1 no garantiza la siguiente acción.

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Comparar con 0 comprueba conexión, no el ajuste de reconexión automática. Connect sin argumentos usa los ajustes guardados sin esperar a entrar. Repetir la petición durante el acceso no debe crear otra sesión.
- Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La conexión puede cambiar después; 1 no garantiza la siguiente acción.

### Esperar al mundo con un límite de tiempo

```vb
# Esperar al mundo con un límite de tiempo
#
# Comprueba si la sesión actual ha entrado al mundo y mantiene abierta la conexión de juego.
# Úsela antes de una acción o mientras espera el acceso.
#
# Integer. 1 requiere a la vez jugador, mapa cargado y socket de juego activo; en otro caso 0.
# Una ventana abierta, lista de personajes o TCP durante el acceso no bastan. Integer Boolean: 1
# = TRUE, 0 = FALSE. Puede compararse con números o constantes lógicas sin comillas.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # WaitForWorld(timeoutMs) es una función de usuario definida completa. 5000 es el presupuesto en
    # ms; WAIT(50), el intervalo. Valores negativos devuelven FALSE; 0 solo acepta un mundo ya
    # listo. Timer da segundos, de ahí multiplicar por 1000. Desactive antes la pausa automática o
    # Main termina. La función no llama a Connect ni cancela un acceso pendiente al agotar el plazo.
    # Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La
    # conexión puede cambiar después; 1 no garantiza la siguiente acción.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**Explicación de los parámetros y la ejecución:**

- WaitForWorld(timeoutMs) es una función de usuario definida completa. 5000 es el presupuesto en ms; WAIT(50), el intervalo. Valores negativos devuelven FALSE; 0 solo acepta un mundo ya listo. Timer da segundos, de ahí multiplicar por 1000. Desactive antes la pausa automática o Main termina. La función no llama a Connect ni cancela un acceso pendiente al agotar el plazo.
- Solo lee estado local. No envía ping, conecta, reanuda scripts ni comprueba Internet. La conexión puede cambiar después; 1 no garantiza la siguiente acción.

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
