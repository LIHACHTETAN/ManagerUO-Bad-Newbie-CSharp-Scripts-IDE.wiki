# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).

## Sintaxis exacta

```text
UO.GlobalChatChannelsList() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Filas Array de nombres de canales, ordenados por nombre. Una tabla local vacía produce una matriz vacía.

## Comportamiento

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).

Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.

Filas Array de nombres de canales, ordenados por nombre. Una tabla local vacía produce una matriz vacía.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GlobalChatChannels`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).
#
# Filas Array de nombres de canales, ordenados por nombre. Una tabla local vacía produce un vacío
# matriz.

Sub Main()
    # Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).

### Opción explícita

```vb
# Opción explícita
#
# Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).
#
# Filas Array de nombres de canales, ordenados por nombre. Una tabla local vacía produce un vacío
# matriz.

Sub Main()
    # Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). La lista es conocida por el cliente y
    # Es posible que no esté completo hasta que se actualice el servidor.

    # Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name). El cliente conoce la lista y es posible que no esté completa hasta que el servidor se actualice.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Bridge devuelve ChatManager.Channels.Keys.OrderBy(name => name).
#
# Filas Array de nombres de canales, ordenados por nombre. Una tabla local vacía produce un vacío
# matriz.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
