# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita una invitación para que un personaje se una al grupo.

## Sintaxis exacta

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyInvite pasa serial a través de _manager.QueueTarget y luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita una invitación para que un personaje se una al grupo.

PartyInvite pasa serial a través de _manager.QueueTarget y luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite pasa serial a través de _manager.QueueTarget y luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyInvite`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita una invitación para que un personaje se una al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita una invitación para que un personaje se una al grupo.

    # Solicita una invitación para que un personaje se una al grupo.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita una invitación para que un personaje se una al grupo.

### Opción explícita

```vb
# Opción explícita
#
# Solicita una invitación para que un personaje se una al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyInvite pasa serial a través de _manager.QueueTarget, luego llama
    # RequestPartyInviteByTarget. Primero se prepara la cola del objetivo y luego se envía la solicitud.
    # invitaciones.

    # PartyInvite pasa serial a través de _manager.QueueTarget y luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyInvite pasa serial a través de _manager.QueueTarget y luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita una invitación para que un personaje se una al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists solo verifica la carga de objetos locales
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
