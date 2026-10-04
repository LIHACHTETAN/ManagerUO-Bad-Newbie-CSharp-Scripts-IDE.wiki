# UO.CallSub

[Русский](API-UO-CallSub) · [English](API-UO-CallSub-en) · [Українська](API-UO-CallSub-uk) · [Deutsch](API-UO-CallSub-de) · [Français](API-UO-CallSub-fr) · [Italiano](API-UO-CallSub-it) · [Español](API-UO-CallSub-es) · [繁體中文](API-UO-CallSub-zh-tw) · [日本語](API-UO-CallSub-ja) · [한국어](API-UO-CallSub-ko)

[UO.CallSub](API-UO-CallSub) · [UO.FunRunning](API-UO-FunRunning) · [UO.SubExists](API-UO-SubExists)

ClassicUO • Runtime API

<!-- yoko-locale: es -->

Solicita una tarea separada para una rutina conocida por el gestor, por ejemplo un monitor independiente. El inicio es asíncrono, distinto de una llamada Basic normal que espera el resultado.

## Sintaxis exacta

```text
UO.CallSub(subrutineName:String) -> Unit
```

## Parámetros

- `subrutineName` — String subrutineName obligatorio: nombre Sub/Function del catálogo, por ejemplo WeightWatch. No es ruta, archivo, índice, código ni etiqueta cambiada con SetScriptName. Ignora mayúsculas, pero no recorta espacios. No permite pasar argumentos a la rutina.

## Devuelve

Unit: sin valor, resultado de función ni confirmación de inicio. Un nombre desconocido no inicia nada. Para ejecución síncrona usar una llamada Basic normal MyFunction(...).

## Comportamiento

- El Autoload seleccionado tiene prioridad cuando hay nombres iguales. Varias definiciones en ese archivo son ambiguas; un auxiliar cargado por separado necesita un nombre único. No se elige una copia por el orden de los archivos. CallSub, como UO.Exec("exec Nombre"), lee del disco el Autoload seleccionado antes de iniciar su procedimiento. Reemplazarlo afecta a la siguiente llamada; un archivo vacío o eliminado muestra un error en vez de ejecutar código anterior o una copia. Los auxiliares únicos cargados por separado conservan su propia vía de inicio. La llamada espera la decisión de admisión, no el final de la tarea hija.
- CallSub proporciona cero argumentos. Private, errores sintácticos, parámetros obligatorios, Basic desactivado o la regla de una sola rutina pueden rechazar el inicio; revisar estado/errores IDE. Repetir la llamada no duplica ni reanuda una ejecución activa. Tras cancelar puede esperar su limpieza. El controlador no espera a que termine la tarea.
- FunRunning usa el nombre original y la clave, no una etiqueta renombrada. Pausar conserva la ejecución y devuelve 1. Cancelar devuelve 0 incluso durante la limpieza. Comprobación y llamada posterior no son atómicas: la tarea puede terminar entre ambas.
- SubExists puede devolver 1 para una definición Private o inválida. Detener o cerrar la pestaña no necesariamente elimina la entrada. Recargar un archivo modificado elimina definiciones obsoletas. Una función cargada solo en otro runtime puede no estar registrada en el gestor.

### Funciones internas: de la llamada al resultado

Son etapas reales de implementación; sus nombres C# no son comandos UO adicionales. Todas las funciones auxiliares Basic ejecutables aparecen completas.

#### 1. CallSub

String subrutineName obligatorio: nombre Sub/Function del catálogo, por ejemplo WeightWatch. No es ruta, archivo, índice, código ni etiqueta cambiada con SetScriptName. Ignora mayúsculas, pero no recorta espacios. No permite pasar argumentos a la rutina.

Unit: sin valor, resultado de función ni confirmación de inicio. Un nombre desconocido no inicia nada. Para ejecución síncrona usar una llamada Basic normal MyFunction(...).

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CallSub`.

#### 2. RunNamedProcedure

El Autoload seleccionado tiene prioridad cuando hay nombres iguales. Varias definiciones en ese archivo son ambiguas; un auxiliar cargado por separado necesita un nombre único. No se elige una copia por el orden de los archivos. CallSub, como UO.Exec("exec Nombre"), lee del disco el Autoload seleccionado antes de iniciar su procedimiento. Reemplazarlo afecta a la siguiente llamada; un archivo vacío o eliminado muestra un error en vez de ejecutar código anterior o una copia. Los auxiliares únicos cargados por separado conservan su propia vía de inicio. La llamada espera la decisión de admisión, no el final de la tarea hija.

SubExists puede devolver 1 para una definición Private o inválida. Detener o cerrar la pestaña no necesariamente elimina la entrada. Recargar un archivo modificado elimina definiciones obsoletas. Una función cargada solo en otro runtime puede no estar registrada en el gestor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `RunNamedProcedure`.

#### 3. Exec

Solicita una tarea separada para una rutina conocida por el gestor, por ejemplo un monitor independiente. El inicio es asíncrono, distinto de una llamada Basic normal que espera el resultado.

CallSub proporciona cero argumentos. Private, errores sintácticos, parámetros obligatorios, Basic desactivado o la regla de una sola rutina pueden rechazar el inicio; revisar estado/errores IDE. Repetir la llamada no duplica ni reanuda una ejecución activa. Tras cancelar puede esperar su limpieza. El controlador no espera a que termine la tarea.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Exec`.

Son etapas reales de implementación; sus nombres C# no son comandos UO adicionales. Todas las funciones auxiliares Basic ejecutables aparecen completas.


## Ejemplos

### Iniciar y continuar Main

```vb
# Iniciar y continuar Main
#
# Solicita una tarea separada para una rutina conocida por el gestor, por ejemplo un monitor
# independiente. El inicio es asíncrono, distinto de una llamada Basic normal que espera el
# resultado.
#
# Unit: sin valor, resultado de función ni confirmación de inicio. Un nombre desconocido no
# inicia nada. Para ejecución síncrona usar una llamada Basic normal MyFunction(...).

SUB Main()
    # WeightWatch está definida abajo. Main devuelve 77 sin esperar las tres muestras; 77 pertenece
    # a Main, no a CallSub.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    UO.CallSub("WeightWatch")
    Return 77
END SUB

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Explicación de los parámetros y la ejecución:**

- WeightWatch está definida abajo. Main devuelve 77 sin esperar las tres muestras; 77 pertenece a Main, no a CallSub.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.

### Conservar una tarea existente

```vb
# Conservar una tarea existente
#
# Solicita una tarea separada para una rutina conocida por el gestor, por ejemplo un monitor
# independiente. El inicio es asíncrono, distinto de una llamada Basic normal que espera el
# resultado.
#
# Unit: sin valor, resultado de función ni confirmación de inicio. Un nombre desconocido no
# inicia nada. Para ejecución síncrona usar una llamada Basic normal MyFunction(...).

SUB Main()
    # StartIfIdle comprueba definición y actividad. False: no envió solicitud; True: solo solicitó
    # CallSub, no confirma inicio ni finalización.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    Return StartIfIdle("WeightWatch")
END SUB

Function StartIfIdle(name) As Boolean
    If Not UO.SubExists(name) Then
        Return False
    End If
    If UO.FunRunning(name) Then
        Return False
    End If
    UO.CallSub(name)
    Return True
End Function

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Explicación de los parámetros y la ejecución:**

- StartIfIdle comprueba definición y actividad. False: no envió solicitud; True: solo solicitó CallSub, no confirma inicio ni finalización.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.

### Dos monitores independientes

```vb
# Dos monitores independientes
#
# Solicita una tarea separada para una rutina conocida por el gestor, por ejemplo un monitor
# independiente. El inicio es asíncrono, distinto de una llamada Basic normal que espera el
# resultado.
#
# Unit: sin valor, resultado de función ni confirmación de inicio. Un nombre desconocido no
# inicia nada. Para ejecución síncrona usar una llamada Basic normal MyFunction(...).

SUB Main()
    # WeightWatch y ManaWatch no comparten variables locales. El orden de los mensajes no está
    # garantizado.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    UO.CallSub("WeightWatch")
    UO.CallSub("ManaWatch")
END SUB

Sub WeightWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Weight: " & CStr(UO.Weight()))
        End If
        UO.Wait(1000)
    Next
End Sub

Sub ManaWatch()
    Dim sample
    For sample = 1 To 3
        If UO.Connected() Then
            UO.Print("Mana: " & CStr(UO.Mana()))
        End If
        UO.Wait(1000)
    Next
End Sub
```

**Explicación de los parámetros y la ejecución:**

- WeightWatch y ManaWatch no comparten variables locales. El orden de los mensajes no está garantizado.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.
