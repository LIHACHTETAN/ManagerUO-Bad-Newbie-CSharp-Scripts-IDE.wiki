# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Alterna la pausa manual de una ejecución activa conservando su estado.

## Sintaxis exacta

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## Parámetros

- `ScriptIndex` — ScriptIndex es obligatorio: índice actual de GetScriptsList, comenzando por 0, luego 1, 2… No es un serial, ruta ni resultado de StartScript. Un índice negativo o inexistente no cambia nada.

## Devuelve

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

## Comportamiento

- Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.
- Alterna una bandera manual; no significa siempre reanudar. La pausa manual y la de desconexión son independientes: la primera no elimina la segunda. El estado 2 no indica su causa. Un script que se pausa a sí mismo no alcanzará su reanudación: usar IDE, gestor u otro script.

### Funciones internas: de la llamada al resultado

Son métodos C# reales. FindNamedRun/FindFileRun son funciones Basic normales definidas por completo en los ejemplos.

#### 1. ExecuteClientApiCompatibility

El despachador convierte el índice a Integer y el nombre a String, llama al puente y devuelve Unit.

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

El puente dirige la acción al gestor de ejecuciones de esta sesión.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PauseResumeScript`.

#### 3. PauseResumeScript

Alterna una bandera manual; no significa siempre reanudar. La pausa manual y la de desconexión son independientes: la primera no elimina la segunda. El estado 2 no indica su causa. Un script que se pausa a sí mismo no alcanzará su reanudación: usar IDE, gestor u otro script.

Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause cambia ManualPaused bajo bloqueo; UpdateGate permite continuar únicamente cuando ninguna de las dos pausas está activa.

Alterna una bandera manual; no significa siempre reanudar. La pausa manual y la de desconexión son independientes: la primera no elimina la segunda. El estado 2 no indica su causa. Un script que se pausa a sí mismo no alcanzará su reanudación: usar IDE, gestor u otro script.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `ToggleManualPause`.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.


## Ejemplos

### Alternar por nombre

```vb
# Alternar por nombre
#
# Alterna la pausa manual de una ejecución activa conservando su estado.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # MineOre es un nombre de ejemplo. FindNamedRun devuelve el primer índice coincidente o -1.
    # Ejecutar desde otro controlador; una segunda llamada vuelve a alternar la pausa manual.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre es un nombre de ejemplo. FindNamedRun devuelve el primer índice coincidente o -1. Ejecutar desde otro controlador; una segunda llamada vuelve a alternar la pausa manual.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Pausar solo una ejecución en marcha

```vb
# Pausar solo una ejecución en marcha
#
# Alterna la pausa manual de una ejecución activa conservando su estado.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # La condición = 1 limita la acción a una ejecución en marcha. El estado 2 no indica que deba
    # reanudarse manualmente: puede deberse a una desconexión.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- La condición = 1 limita la acción a una ejecución en marcha. El estado 2 no indica que deba reanudarse manualmente: puede deberse a una desconexión.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Elegir por archivo fuente

```vb
# Elegir por archivo fuente
#
# Alterna la pausa manual de una ejecución activa conservando su estado.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # Sustituir la ruta absoluta. FindFileRun ignora mayúsculas y elige la primera ejecución del
    # archivo; puede haber varias rutinas activas en él.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- Sustituir la ruta absoluta. FindFileRun ignora mayúsculas y elige la primera ejecución del archivo; puede haber varias rutinas activas en él.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
