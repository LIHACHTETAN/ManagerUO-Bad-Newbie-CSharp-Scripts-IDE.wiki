# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Invoca una habilidad de arma adicional.

## Sintaxis exacta

```text
UO.UseSecondaryAbility() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
- GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Invoca una habilidad de arma adicional.

UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UseSecondaryAbility`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Invoca una habilidad de arma adicional.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Invoca una habilidad de arma adicional.

    # Invoca una habilidad de arma adicional.
    UO.UseSecondaryAbility()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Invoca una habilidad de arma adicional.

### Opción explícita

```vb
# Opción explícita
#
# Invoca una habilidad de arma adicional.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke.
    # No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

    # UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- UseSecondaryAbility transmite GameActions.UseSecondaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Invoca una habilidad de arma adicional.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
