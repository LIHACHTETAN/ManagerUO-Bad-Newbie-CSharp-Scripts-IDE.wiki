# UO.SubExists

[Русский](API-UO-SubExists) · [English](API-UO-SubExists-en) · [Українська](API-UO-SubExists-uk) · [Deutsch](API-UO-SubExists-de) · [Français](API-UO-SubExists-fr) · [Italiano](API-UO-SubExists-it) · [Español](API-UO-SubExists-es) · [繁體中文](API-UO-SubExists-zh-tw) · [日本語](API-UO-SubExists-ja) · [한국어](API-UO-SubExists-ko)

[UO.CallSub](API-UO-CallSub) · [UO.FunRunning](API-UO-FunRunning) · [UO.SubExists](API-UO-SubExists)

ClassicUO • Runtime API

<!-- yoko-locale: es -->

Busca una definición en el catálogo del gestor antes de iniciar un módulo opcional. Su presencia no implica ejecución ni que pueda iniciarse sin argumentos.

## Sintaxis exacta

```text
UO.SubExists(subrutineName:String) -> Integer
```

## Parámetros

- `subrutineName` — String subrutineName obligatorio: nombre Sub/Function del catálogo, por ejemplo WeightWatch. No es ruta, archivo, índice, código ni etiqueta cambiada con SetScriptName. Ignora mayúsculas, pero no recorta espacios. No permite pasar argumentos a la rutina.

## Devuelve

Integer: 1 (True) si existe la definición; 0 (False) en otro caso. Válidos If UO.SubExists(name), = 1 y = True; 0 corresponde a False. No comprueba archivo, validez ni ejecución activa.

## Comportamiento

- El Autoload seleccionado tiene prioridad cuando hay nombres iguales. Varias definiciones en ese archivo son ambiguas; un auxiliar cargado por separado necesita un nombre único. No se elige una copia por el orden de los archivos. SubExists y FunRunning usan el catálogo de declaraciones de la sesión, incluida la nueva instantánea tras Load/Reload; no releen el disco en cada llamada. Una declaración no demuestra que el archivo exista ni que pueda iniciarse tras borrarlo. FunRunning comprueba además la ejecución activa del procedimiento encontrado.
- CallSub proporciona cero argumentos. Private, errores sintácticos, parámetros obligatorios, Basic desactivado o la regla de una sola rutina pueden rechazar el inicio; revisar estado/errores IDE. Repetir la llamada no duplica ni reanuda una ejecución activa. Tras cancelar puede esperar su limpieza. El controlador no espera a que termine la tarea.
- FunRunning usa el nombre original y la clave, no una etiqueta renombrada. Pausar conserva la ejecución y devuelve 1. Cancelar devuelve 0 incluso durante la limpieza. Comprobación y llamada posterior no son atómicas: la tarea puede terminar entre ambas.
- SubExists puede devolver 1 para una definición Private o inválida. Detener o cerrar la pestaña no necesariamente elimina la entrada. Recargar un archivo modificado elimina definiciones obsoletas. Una función cargada solo en otro runtime puede no estar registrada en el gestor.

### Funciones internas: de la llamada al resultado

Son etapas reales de implementación; sus nombres C# no son comandos UO adicionales. Todas las funciones auxiliares Basic ejecutables aparecen completas.

#### 1. SubExists

String subrutineName obligatorio: nombre Sub/Function del catálogo, por ejemplo WeightWatch. No es ruta, archivo, índice, código ni etiqueta cambiada con SetScriptName. Ignora mayúsculas, pero no recorta espacios. No permite pasar argumentos a la rutina.

Integer: 1 (True) si existe la definición; 0 (False) en otro caso. Válidos If UO.SubExists(name), = 1 y = True; 0 corresponde a False. No comprueba archivo, validez ni ejecución activa.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SubExists`.

#### 2. FindProcedureByName

El Autoload seleccionado tiene prioridad cuando hay nombres iguales. Varias definiciones en ese archivo son ambiguas; un auxiliar cargado por separado necesita un nombre único. No se elige una copia por el orden de los archivos. SubExists y FunRunning usan el catálogo de declaraciones de la sesión, incluida la nueva instantánea tras Load/Reload; no releen el disco en cada llamada. Una declaración no demuestra que el archivo exista ni que pueda iniciarse tras borrarlo. FunRunning comprueba además la ejecución activa del procedimiento encontrado.

SubExists puede devolver 1 para una definición Private o inválida. Detener o cerrar la pestaña no necesariamente elimina la entrada. Recargar un archivo modificado elimina definiciones obsoletas. Una función cargada solo en otro runtime puede no estar registrada en el gestor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `FindProcedureByName`.

#### 3. SubExists

Busca una definición en el catálogo del gestor antes de iniciar un módulo opcional. Su presencia no implica ejecución ni que pueda iniciarse sin argumentos.

SubExists puede devolver 1 para una definición Private o inválida. Detener o cerrar la pestaña no necesariamente elimina la entrada. Recargar un archivo modificado elimina definiciones obsoletas. Una función cargada solo en otro runtime puede no estar registrada en el gestor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SubExists`.

Son etapas reales de implementación; sus nombres C# no son comandos UO adicionales. Todas las funciones auxiliares Basic ejecutables aparecen completas.


## Ejemplos

### Iniciar una rutina disponible

```vb
# Iniciar una rutina disponible
#
# Busca una definición en el catálogo del gestor antes de iniciar un módulo opcional. Su
# presencia no implica ejecución ni que pueda iniciarse sin argumentos.
#
# Integer: 1 (True) si existe la definición; 0 (False) en otro caso. Válidos If
# UO.SubExists(name), = 1 y = True; 0 corresponde a False. No comprueba archivo, validez ni
# ejecución activa.

SUB Main()
    # Para este resultado lógico, = True equivale a = 1. Cargar el archivo para registrar
    # WeightWatch definida abajo.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    If UO.SubExists("WeightWatch") = True Then
        UO.CallSub("WeightWatch")
    End If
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

- Para este resultado lógico, = True equivale a = 1. Cargar el archivo para registrar WeightWatch definida abajo.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.

### Elegir alternativa

```vb
# Elegir alternativa
#
# Busca una definición en el catálogo del gestor antes de iniciar un módulo opcional. Su
# presencia no implica ejecución ni que pueda iniciarse sin argumentos.
#
# Integer: 1 (True) si existe la definición; 0 (False) en otro caso. Válidos If
# UO.SubExists(name), = 1 y = True; 0 corresponde a False. No comprueba archivo, validez ni
# ejecución activa.

SUB Main()
    # WeightWatch puede venir de otro archivo. Si falta, se elige ManaWatch local. Un inicio
    # rechazado de la principal encontrada no activa la alternativa.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    If UO.SubExists("WeightWatch") = 1 Then
        UO.CallSub("WeightWatch")
    ElseIf UO.SubExists("ManaWatch") Then
        UO.CallSub("ManaWatch")
    End If
END SUB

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

- WeightWatch puede venir de otro archivo. Si falta, se elige ManaWatch local. Un inicio rechazado de la principal encontrada no activa la alternativa.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.

### Comprobar ambas definiciones

```vb
# Comprobar ambas definiciones
#
# Busca una definición en el catálogo del gestor antes de iniciar un módulo opcional. Su
# presencia no implica ejecución ni que pueda iniciarse sin argumentos.
#
# Integer: 1 (True) si existe la definición; 0 (False) en otro caso. Válidos If
# UO.SubExists(name), = 1 y = True; 0 corresponde a False. No comprueba archivo, validez ni
# ejecución activa.

SUB Main()
    # HaveMonitors usa AndAlso. Si falta un nombre, Main no inicia ninguna. No garantiza un inicio
    # simultáneo exitoso.
    # Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las
    # rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná,
    # Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan
    # el tiempo. Permitir rutinas simultáneas para las dos tareas.

    If HaveMonitors() Then
        UO.CallSub("WeightWatch")
        UO.CallSub("ManaWatch")
    End If
END SUB

Function HaveMonitors() As Boolean
    Return UO.SubExists("WeightWatch") AndAlso UO.SubExists("ManaWatch")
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

- HaveMonitors usa AndAlso. Si falta un nombre, Main no inicia ninguna. No garantiza un inicio simultáneo exitoso.
- Guardar cada ejemplo por separado, cargarlo en IDE/gestor e iniciar Main para registrar las rutinas. WeightWatch/ManaWatch están definidas por completo: tres muestras de peso/maná, Wait(1000) = 1000 ms, salida solo dentro del mundo. Son monitores finitos; las pausas alargan el tiempo. Permitir rutinas simultáneas para las dos tareas.
