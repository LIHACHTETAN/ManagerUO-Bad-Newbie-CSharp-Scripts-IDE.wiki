# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía un mensaje privado a un miembro del grupo.

## Sintaxis exacta

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Parámetros

- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `Msg` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) dirige el mensaje al serial transmitido. El orden es primero ObjID, luego Msg.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Envía un mensaje privado a un miembro del grupo.

PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) dirige el mensaje al serial transmitido. El orden es primero ObjID, luego Msg.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) dirige el mensaje al serial transmitido. El orden es primero ObjID, luego Msg.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartySay`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Envía un mensaje privado a un miembro del grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía un mensaje privado a un miembro del grupo.

    # Envía un mensaje privado a un miembro del grupo.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía un mensaje privado a un miembro del grupo.

### Opción explícita

```vb
# Opción explícita
#
# Envía un mensaje privado a un miembro del grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) aborda el mensaje
    # transmitido por serial. El orden es primero ObjID, luego Msg.

    # PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) dirige el mensaje al serial transmitido. El orden es primero ObjID, luego Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartySay recibe Text(1) y Arg(0); GameActions.SayParty(text, serial) dirige el mensaje al serial transmitido. El orden es primero ObjID, luego Msg.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Envía un mensaje privado a un miembro del grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID debe hacer referencia al miembro correcto del grupo.
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
