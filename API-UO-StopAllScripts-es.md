# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Detiene todas las ejecuciones Basic de esta sesión, incluido el script que llama.

## Sintaxis exacta

```text
UO.StopAllScripts() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

## Comportamiento

- Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.
- Sin argumentos. Cancela ejecuciones activas o pausadas, solicitudes de inicio preparadas y reinicios en cola. También cancela al llamante: guardar lo necesario antes. No afecta a otros perfiles o procesos.

### Funciones internas: de la llamada al resultado

Son métodos C# reales. FindNamedRun/FindFileRun son funciones Basic normales definidas por completo en los ejemplos.

#### 1. ExecuteClientApiCompatibility

El despachador convierte el índice a Integer y el nombre a String, llama al puente y devuelve Unit.

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

El puente dirige la acción al gestor de ejecuciones de esta sesión.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StopAllScripts`.

#### 3. StopAll

Sin argumentos. Cancela ejecuciones activas o pausadas, solicitudes de inicio preparadas y reinicios en cola. También cancela al llamante: guardar lo necesario antes. No afecta a otros perfiles o procesos.

Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") cancela ejecuciones e inicios preparados sin solicitar un Disconnect de red.

Sin argumentos. Cancela ejecuciones activas o pausadas, solicitudes de inicio preparadas y reinicios en cola. También cancela al llamante: guardar lo necesario antes. No afecta a otros perfiles o procesos.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `TerminateProcedures`.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.


## Ejemplos

### Detener todo inmediatamente

```vb
# Detener todo inmediatamente
#
# Detiene todas las ejecuciones Basic de esta sesión, incluido el script que llama.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # Los paréntesis están vacíos. Guardar antes los datos necesarios: también se detendrá el
    # controlador.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    UO.StopAllScripts()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los paréntesis están vacíos. Guardar antes los datos necesarios: también se detendrá el controlador.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Detener al morir el personaje

```vb
# Detener al morir el personaje
#
# Detiene todas las ejecuciones Basic de esta sesión, incluido el script que llama.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # Connected comprueba la entrada al mundo y Dead la muerte. Ambas condiciones se comprueban una
    # sola vez.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Connected comprueba la entrada al mundo y Dead la muerte. Ambas condiciones se comprueban una sola vez.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Detener después de cinco segundos

```vb
# Detener después de cinco segundos
#
# Detiene todas las ejecuciones Basic de esta sesión, incluido el script que llama.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # 5000 es la duración de Wait en milisegundos, no un argumento de StopAllScripts. Una pausa del
    # controlador puede retrasar la acción; no es un temporizador independiente.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 5000 es la duración de Wait en milisegundos, no un argumento de StopAllScripts. Una pausa del controlador puede retrasar la acción; no es un temporizador independiente.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
