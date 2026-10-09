# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita al personaje actual que abandone el grupo.

## Sintaxis exacta

```text
UO.PartyLeave() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player no envía nada.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita al personaje actual que abandone el grupo.

PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player no envía nada.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player no envía nada.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyLeave`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita al personaje actual que abandone el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita al personaje actual que abandone el grupo.

    # Solicita al personaje actual que abandone el grupo.
    UO.PartyLeave()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita al personaje actual que abandone el grupo.

### Opción explícita

```vb
# Opción explícita
#
# Solicita al personaje actual que abandone el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player
    # no envía nada.

    # PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player no envía nada.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyLeave en presencia de Player provoca GameActions.RequestPartyQuit(_world.Player); sin Player no envía nada.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita al personaje actual que abandone el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
