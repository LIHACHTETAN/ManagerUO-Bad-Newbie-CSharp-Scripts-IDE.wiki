# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee ChatManager.CurrentChannelName.

## Sintaxis exacta

```text
UO.GlobalChatActiveChannel() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String - CurrentChannelName o una línea vacía si el canal no está seleccionado.

## Comportamiento

- Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee ChatManager.CurrentChannelName.

Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.

String - CurrentChannelName o una línea vacía si el canal no está seleccionado.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GlobalChatActiveChannel`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una línea vacía si el canal no está seleccionado.

Sub Main()
    # Lee ChatManager.CurrentChannelName.

    # Lee ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee ChatManager.CurrentChannelName.

### Opción explícita

```vb
# Opción explícita
#
# Lee ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una línea vacía si el canal no está seleccionado.

Sub Main()
    # Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; entrada a
    # el canal en sí no se ejecuta.

    # Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee ChatManager.CurrentChannelName. Línea vacía: sin nombre, sin código de error; el canal en sí no se ingresa.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una línea vacía si el canal no está seleccionado.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
