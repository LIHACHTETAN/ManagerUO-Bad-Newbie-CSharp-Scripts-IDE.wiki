# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Acepta la invitación guardada al grupo.

## Sintaxis exacta

```text
UO.PartyAcceptInvite() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyAcceptInvite si Party.Inviter es distinto de cero, envía RequestPartyAccept, asigna localmente Leader=Inviter y borra Inviter. Sin invitación no hay acción.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Acepta la invitación guardada al grupo.

PartyAcceptInvite si Party.Inviter es distinto de cero, envía RequestPartyAccept, asigna localmente Leader=Inviter y borra Inviter. Sin invitación no hay acción.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite si Party.Inviter es distinto de cero, envía RequestPartyAccept, asigna localmente Leader=Inviter y borra Inviter. Sin invitación no hay acción.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyAcceptInvite`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Acepta la invitación guardada al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Acepta la invitación guardada al grupo.

    # Acepta la invitación guardada al grupo.
    UO.PartyAcceptInvite()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Acepta la invitación guardada al grupo.

### Opción explícita

```vb
# Opción explícita
#
# Acepta la invitación guardada al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyAcceptInvite si Party.Inviter es distinto de cero envía RequestPartyAccept, localmente
    # asigna Leader=Inviter y borra Inviter. Sin invitación no hay acción.

    # PartyAcceptInvite si Party.Inviter es distinto de cero, envía RequestPartyAccept, asigna localmente Leader=Inviter y borra Inviter. Sin invitación no hay acción.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyAcceptInvite si Party.Inviter es distinto de cero, envía RequestPartyAccept, asigna localmente Leader=Inviter y borra Inviter. Sin invitación no hay acción.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Acepta la invitación guardada al grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
