# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicitudes para abandonar el canal de chat global.

## Sintaxis exacta

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicitudes para abandonar el canal de chat global.

GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GlobalChatLeave`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicitudes para abandonar el canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicitudes para abandonar el canal de chat global.

    # Solicitudes para abandonar el canal de chat global.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicitudes para abandonar el canal de chat global.

### Opción explícita

```vb
# Opción explícita
#
# Solicitudes para abandonar el canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después
    # procesar datos de chat.

    # GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- GlobalChatLeave envía Send_ChatLeaveChannelCommand. El nombre del canal local cambiará después de que se procesen los datos del chat.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicitudes para abandonar el canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
