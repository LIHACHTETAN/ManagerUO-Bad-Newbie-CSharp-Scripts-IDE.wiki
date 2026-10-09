# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Invoca la habilidad principal del arma.

## Sintaxis exacta

```text
UO.UsePrimaryAbility() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
- GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Invoca la habilidad principal del arma.

UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UsePrimaryAbility`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Invoca la habilidad principal del arma.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Invoca la habilidad principal del arma.

    # Invoca la habilidad principal del arma.
    UO.UsePrimaryAbility()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Invoca la habilidad principal del arma.

### Opción explícita

```vb
# Opción explícita
#
# Invoca la habilidad principal del arma.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. Retornable
    # no hay señal de aceptación; La capacidad activa se comprueba por separado.

    # UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Invoca la habilidad principal del arma.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
