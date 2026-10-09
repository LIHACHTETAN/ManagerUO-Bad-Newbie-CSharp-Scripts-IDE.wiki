# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia el nombre visible de una ejecución activa para distinguirla en la lista y mediante GetScriptName.

## Sintaxis exacta

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## Parámetros

- `ScriptIndex` — ScriptIndex es obligatorio: índice actual de GetScriptsList, comenzando por 0, luego 1, 2… No es un serial, ruta ni resultado de StartScript. Un índice negativo o inexistente no cambia nada.
- `Value` — Value es obligatorio y se convierte en String. Admite espacios y cadenas vacías. Cambia la etiqueta de la ejecución, no el archivo ni la declaración de la rutina.

## Devuelve

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

## Comportamiento

- Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.
- Solo renombra la ejecución actual. Un nuevo inicio vuelve a usar el nombre de la rutina. Archivo, código Sub, ruta y clave no cambian. Se permiten nombres vacíos o repetidos; usar la ruta para distinguirlos. La palabra paused en el nombre no activa una pausa.

### Funciones internas: de la llamada al resultado

Son métodos C# reales. FindNamedRun/FindFileRun son funciones Basic normales definidas por completo en los ejemplos.

#### 1. ExecuteClientApiCompatibility

El despachador convierte el índice a Integer y el nombre a String, llama al puente y devuelve Unit.

Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0 ausente, 1 ejecutándose, 2 pausado.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

El puente dirige la acción al gestor de ejecuciones de esta sesión.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetScriptName`.

#### 3. SetScriptName

Solo renombra la ejecución actual. Un nuevo inicio vuelve a usar el nombre de la rutina. Archivo, código Sub, ruta y clave no cambian. Se permiten nombres vacíos o repetidos; usar la ruta para distinguirlos. La palabra paused en el nombre no activa una pausa.

Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged incrementa la revisión tras cambiar el nombre para actualizar la etiqueta de la interfaz.

Solo renombra la ejecución actual. Un nuevo inicio vuelve a usar el nombre de la rutina. Archivo, código Sub, ruta y clave no cambian. Se permiten nombres vacíos o repetidos; usar la ruta para distinguirlos. La palabra paused en el nombre no activa una pausa.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `MarkRuntimeStateChanged`.

Solo afecta a ejecuciones de esta sesión. Una pestaña abierta sin ejecución no es una tarea activa. Detener no borra archivos ni desconecta del servidor.


## Ejemplos

### Nombrar una tarea

```vb
# Nombrar una tarea
#
# Cambia el nombre visible de una ejecución activa para distinguirla en la lista y mediante
# GetScriptName.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # MineOre se busca entre las ejecuciones activas; Mining es la nueva etiqueta. Los nombres de
    # ejemplo entre comillas se pueden sustituir.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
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

- MineOre se busca entre las ejecuciones activas; Mining es la nueva etiqueta. Los nombres de ejemplo entre comillas se pueden sustituir.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Distinguir por archivo

```vb
# Distinguir por archivo
#
# Cambia el nombre visible de una ejecución activa para distinguirla en la lista y mediante
# GetScriptName.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # Sustituir wantedPath por la ruta absoluta propia. Solo se renombra la primera ejecución; el
    # archivo permanece en su ubicación.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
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

- Sustituir wantedPath por la ruta absoluta propia. Solo se renombra la primera ejecución; el archivo permanece en su ubicación.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

### Añadir el estado al nombre

```vb
# Añadir el estado al nombre
#
# Cambia el nombre visible de una ejecución activa para distinguirla en la lista y mediante
# GetScriptName.
#
# Unit: no devuelve valor; no comparar con TRUE/1. Consultar GetScriptState por separado: 0
# ausente, 1 ejecutándose, 2 pausado.

SUB Main()
    # El estado 2 añade paused al nombre. Es una etiqueta puntual: no se actualiza al reanudar ni
    # controla la pausa.
    # Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación
    # atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes
    # de actuar y no conservar índices a través de Wait.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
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

- El estado 2 añade paused al nombre. Es una etiqueta puntual: no se actualiza al reanudar ni controla la pausa.
- Los índices cambian cuando terminan otras ejecuciones. Varias llamadas no forman una operación atómica. Los ejemplos presuponen una lista estable durante la selección: buscar de nuevo antes de actuar y no conservar índices a través de Wait.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
