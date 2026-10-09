# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el menú de ayuda del servidor.

## Sintaxis exacta

```text
UO.HelpRequest() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility llama a HelpRequest, que transmite GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita el menú de ayuda del servidor.

ExecuteClientApiCompatibility llama a HelpRequest, que transmite GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility llama a HelpRequest, que transmite GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `HelpRequest`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita el menú de ayuda del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita el menú de ayuda del servidor.

    # Solicita el menú de ayuda del servidor.
    UO.HelpRequest()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita el menú de ayuda del servidor.

### Opción explícita

```vb
# Opción explícita
#
# Solicita el menú de ayuda del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteClientApiCompatibility llama a HelpRequest, que transmite a través de Invoke
    # GameActions.RequestHelp. El contenido del menú lo determina el servidor.

    # ExecuteClientApiCompatibility llama a HelpRequest, que transmite GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility llama a HelpRequest, que transmite GameActions.RequestHelp a través de Invoke. El contenido del menú lo determina el servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita el menú de ayuda del servidor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
