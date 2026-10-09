# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía una solicitud para resincronizar el mundo.

## Sintaxis exacta

```text
UO.Resend() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Envía una solicitud para resincronizar el mundo.

Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Resync`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Envía una solicitud para resincronizar el mundo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía una solicitud para resincronizar el mundo.

    # Envía una solicitud para resincronizar el mundo.
    UO.Resend()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía una solicitud para resincronizar el mundo.

### Opción explícita

```vb
# Opción explícita
#
# Envía una solicitud para resincronizar el mundo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no
    # reconexión y falta de confirmación de recepción de datos.

    # Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Resync envía NetClient.Socket.Send_Resync en la transmisión del juego. Esta es una solicitud de actualización, no una reconexión ni un reconocimiento de que se han recibido datos.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Envía una solicitud para resincronizar el mundo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
