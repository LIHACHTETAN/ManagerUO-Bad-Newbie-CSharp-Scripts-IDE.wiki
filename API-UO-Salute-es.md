# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita una animación de saludo.

## Sintaxis exacta

```text
UO.Salute() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es la acción del personaje, no el texto de UO.Say.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita una animación de saludo.

Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es la acción del personaje, no el texto de UO.Say.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es la acción del personaje, no el texto de UO.Say.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Salute`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita una animación de saludo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita una animación de saludo.

    # Solicita una animación de saludo.
    UO.Salute()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita una animación de saludo.

### Opción explícita

```vb
# Opción explícita
#
# Solicita una animación de saludo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es una acción de personaje, no
    # texto UO.Say.

    # Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es la acción del personaje, no el texto de UO.Say.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Salute llama a GameActions.EmoteAction("salute") a través de Invoke. Esta es la acción del personaje, no el texto de UO.Say.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita una animación de saludo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
