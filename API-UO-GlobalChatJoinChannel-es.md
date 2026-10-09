# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la entrada al canal de chat global.

## Sintaxis exacta

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## Parámetros

- `ChName` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Envía Send_ChatJoinCommand con el nombre del canal ingresado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita la entrada al canal de chat global.

Envía Send_ChatJoinCommand con el nombre del canal ingresado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

Envía Send_ChatJoinCommand con el nombre del canal ingresado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GlobalChatJoin`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la entrada al canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita la entrada al canal de chat global.

    # Solicita la entrada al canal de chat global.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la entrada al canal de chat global.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la entrada al canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía Send_ChatJoinCommand con el nombre del canal ingresado. Disponibilidad del canal y permiso de entrada
    # define el servidor. El nombre del canal activo local se lee por separado.

    # Envía Send_ChatJoinCommand con el nombre del canal ingresado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía Send_ChatJoinCommand con el nombre del canal ingresado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la entrada al canal de chat global.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    SendText("General")
End Sub

Sub SendText(message)
    # El ejemplo omite aquí la línea vacía, no API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
