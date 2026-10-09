# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita que se abra la puerta para el personaje.

## Sintaxis exacta

```text
UO.OpenDoor() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; Las reglas de búsqueda y apertura pertenecen a GameActions/servidor.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita que se abra la puerta para el personaje.

OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; Las reglas de búsqueda y apertura pertenecen a GameActions/servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; Las reglas de búsqueda y apertura pertenecen a GameActions/servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `OpenDoor`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita que se abra la puerta para el personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita que se abra la puerta para el personaje.

    # Solicita que se abra la puerta para el personaje.
    UO.OpenDoor()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita que se abra la puerta para el personaje.

### Opción explícita

```vb
# Opción explícita
#
# Solicita que se abra la puerta para el personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; buscar y
    # Las reglas de apertura pertenecen a GameActions/servidor.

    # OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; Las reglas de búsqueda y apertura pertenecen a GameActions/servidor.
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- OpenDoor llama a GameActions.OpenDoor a través de Invoke. No se aceptan puertas Serial; Las reglas de búsqueda y apertura pertenecen a GameActions/servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita que se abra la puerta para el personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
