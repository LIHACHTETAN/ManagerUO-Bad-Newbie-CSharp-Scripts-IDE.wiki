# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita cancelar una ejecución activa, incluso pausada. Sirve para terminarla, no para reanudarla después.

## Sintaxis exacta

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## Parámetros

- `ScriptIndex` — ScriptIndex es obligatorio: índice actual de GetScriptsList, comenzando por 0, luego 1, 2… No es un serial, ruta ni resultado de StartScript. Un índice negativo o inexistente no cambia nada.

## Devuelve

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

## Comportamiento

- Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.
- Cancelación cooperativa: despierta la espera de pausa y el motor la comprueba. No revierte acciones ya enviadas al servidor. La ejecución sale inmediatamente de la lista activa aunque aún se estén liberando recursos. Su índice anterior puede identificar otra ejecución.

### Funciones internas: de la llamada al resultado

Son métodos C# reales. FindNamedRun/FindFileRun son funciones Basic normales definidas por completo en los ejemplos.

#### 1. ExecuteClientApiCompatibility

El despachador convierte el índice a Integer y el nombre a String, llama al puente y devuelve Unit.

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StopScript

El puente dirige la acción al gestor de ejecuciones de esta sesión.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StopScript`.

#### 3. StopScript

Cancelación cooperativa: despierta la espera de pausa y el motor la comprueba. No revierte acciones ya enviadas al servidor. La ejecución sale inmediatamente de la lista activa aunque aún se estén liberando recursos. Su índice anterior puede identificar otra ejecución.

Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `StopScript`.

#### 4. TryStop

TryStop solicita la cancelación y abre PauseGate para que finalice la ejecución pausada.

Cancelación cooperativa: despierta la espera de pausa y el motor la comprueba. No revierte acciones ya enviadas al servidor. La ejecución sale inmediatamente de la lista activa aunque aún se estén liberando recursos. Su índice anterior puede identificar otra ejecución.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `TryStop`.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.


## Ejemplos

### Detener una rutina

```vb
# Detener una rutina
#
# Solicita cancelar una ejecución activa, incluso pausada. Sirve para terminarla, no para
# reanudarla después.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # MineOre identifica la ejecución. No se pasa -1 ni se reutiliza el índice anterior después de
    # StopScript.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explicación de los parámetros y la ejecución:**

- MineOre identifica la ejecución. No se pasa -1 ni se reutiliza el índice anterior después de StopScript.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Cancelar una ejecución pausada

```vb
# Cancelar una ejecución pausada
#
# Solicita cancelar una ejecución activa, incluso pausada. Sirve para terminarla, no para
# reanudarla después.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # El estado 2 indica pausa. StopScript termina la ejecución en lugar de reanudarla; las demás
    # tareas continúan.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explicación de los parámetros y la ejecución:**

- El estado 2 indica pausa. StopScript termina la ejecución en lugar de reanudarla; las demás tareas continúan.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Detener según el archivo

```vb
# Detener según el archivo
#
# Solicita cancelar una ejecución activa, incluso pausada. Sirve para terminarla, no para
# reanudarla después.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # La ruta absoluta selecciona la primera ejecución activa. No borra el archivo ni detiene todas
    # sus rutinas.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explicación de los parámetros y la ejecución:**

- La ruta absoluta selecciona la primera ejecución activa. No borra el archivo ni detiene todas sus rutinas.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
