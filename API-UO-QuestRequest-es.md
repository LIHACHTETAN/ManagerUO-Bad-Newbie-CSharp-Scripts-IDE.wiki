# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el menú de tareas del servidor.

## Sintaxis exacta

```text
UO.QuestRequest() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita el menú de tareas del servidor.

QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `QuestRequest`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita el menú de tareas del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita el menú de tareas del servidor.

    # Solicita el menú de tareas del servidor.
    UO.QuestRequest()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita el menú de tareas del servidor.

### Opción explícita

```vb
# Opción explícita
#
# Solicita el menú de tareas del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee
    # y no crea tareas.

    # QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- QuestRequest transmite GameActions.RequestQuestMenu(_world) a la transmisión del juego. El equipo no lee ni crea tareas.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita el menú de tareas del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
