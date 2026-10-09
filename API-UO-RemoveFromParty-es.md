# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la eliminación de un miembro del grupo por parte de serial.

## Sintaxis exacta

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyRemove llama a RequestPartyRemoveMember. La resolución depende del rol del personaje y del servidor actual; La lista de participantes no se modifica sincrónicamente con este comando.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita la eliminación de un miembro del grupo por parte de serial.

PartyRemove llama a RequestPartyRemoveMember. La resolución depende del rol del personaje y del servidor actual; La lista de participantes no se modifica sincrónicamente con este comando.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove llama a RequestPartyRemoveMember. La resolución depende del rol del personaje y del servidor actual; La lista de participantes no se modifica sincrónicamente con este comando.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyRemove`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la eliminación de un miembro del grupo por parte de serial.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita la eliminación de un miembro del grupo por parte de serial.

    # Solicita la eliminación de un miembro del grupo por parte de serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la eliminación de un miembro del grupo por parte de serial.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la eliminación de un miembro del grupo por parte de serial.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyRemove llama a RequestPartyRemoveMember. La resolución depende del papel del personaje actual y
    # servidores; La lista de participantes no se modifica sincrónicamente con este comando.

    # PartyRemove llama a RequestPartyRemoveMember. La resolución depende del rol del personaje y del servidor actual; La lista de participantes no se modifica sincrónicamente con este comando.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyRemove llama a RequestPartyRemoveMember. La resolución depende del rol del personaje y del servidor actual; La lista de participantes no se modifica sincrónicamente con este comando.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la eliminación de un miembro del grupo por parte de serial.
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
