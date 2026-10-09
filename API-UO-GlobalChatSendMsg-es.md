# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía un mensaje al chat global.

## Sintaxis exacta

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## Parámetros

- `MsgText` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Envía un mensaje al chat global.

Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GlobalChatSend`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Envía un mensaje al chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía un mensaje al chat global.

    # Envía un mensaje al chat global.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía un mensaje al chat global.

### Opción explícita

```vb
# Opción explícita
#
# Envía un mensaje al chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat.
    # cliente/servidor; el equipo no elige el canal por sí mismo.

    # Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía Send_ChatMessageCommand con el texto transmitido. El canal utiliza el estado de chat cliente/servidor; el equipo no elige el canal por sí mismo.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Envía un mensaje al chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    SendText("Hello")
End Sub

Sub SendText(message)
    # El ejemplo omite aquí la línea vacía, no API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
