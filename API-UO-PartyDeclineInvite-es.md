# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Rechaza una invitación de grupo guardada.

## Sintaxis exacta

```text
UO.PartyDeclineInvite() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Rechaza una invitación de grupo guardada.

PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyDeclineInvite`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Rechaza una invitación de grupo guardada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Rechaza una invitación de grupo guardada.

    # Rechaza una invitación de grupo guardada.
    UO.PartyDeclineInvite()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Rechaza una invitación de grupo guardada.

### Opción explícita

```vb
# Opción explícita
#
# Rechaza una invitación de grupo guardada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter.
    # Sin invitación no hay acción.

    # PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyDeclineInvite si Party.Inviter es distinto de cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Rechaza una invitación de grupo guardada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
