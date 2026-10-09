# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la habilidad disponible para el arma actual.

## Sintaxis exacta

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Parámetros

- `abilityName` — El nombre de la habilidad es Integer ID 1..AbilityData.Abilities.Length. Los nombres están normalizados: solo se almacenan y comparan letras/números en mayúsculas. El texto numérico significa ID.
- `abilityId` — El nombre de la habilidad es Integer ID 1..AbilityData.Abilities.Length. Los nombres están normalizados: solo se almacenan y comparan letras/números en mayúsculas. El texto numérico significa ID.

## Devuelve

Integer Boolean: 1 - ID coincide con la habilidad principal/secundaria del Player actual y se invoca el GameActions correspondiente; 0: no hay Player, ID/nombre desconocido o la habilidad no pertenece al arma actual.

## Comportamiento

- La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge enmascara a 0x80 de dos habilidades actuales y coincide con ID, luego invoca a UsePrimaryAbility o UseSecondaryAbility.
- Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.
- GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UseAbility

Solicita la habilidad disponible para el arma actual.

La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge enmascara a 0x80 de dos habilidades actuales y coincide con ID, luego invoca a UsePrimaryAbility o UseSecondaryAbility.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UseAbility`.

#### 2. ResolveClassicUOAbilityId

La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge enmascara a 0x80 de dos habilidades actuales y coincide con ID, luego invoca a UsePrimaryAbility o UseSecondaryAbility.

Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.

Integer Boolean: 1 - ID coincide con la habilidad principal/secundaria del Player actual y se invoca el GameActions correspondiente; 0: no hay Player, ID/nombre desconocido o la habilidad no pertenece al arma actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseAbility`.

#### 4. UsePrimaryAbility

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

GameActions alterna el bit de selección 0x80. Si la habilidad ya está seleccionada, envía ID 0 y la deselecciona; de lo contrario borra ambos bits, envía el ID elegido y lo selecciona localmente. Repetir la llamada puede desactivarla. Este cambio local no confirma un golpe ni la aceptación del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UseSecondaryAbility`.

Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la habilidad disponible para el arma actual.
#
# Integer Boolean: 1 - ID coincidía con la capacidad principal/secundaria del actual Player y
# se llama al GameActions correspondiente; 0 - no Player, ID desconocido/nombre o habilidad no
# Pertenece al arma actual.

Sub Main()
    # Solicita la habilidad disponible para el arma actual.

    # Solicita la habilidad disponible para el arma actual.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la habilidad disponible para el arma actual.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la habilidad disponible para el arma actual.
#
# Integer Boolean: 1 - ID coincidía con la capacidad principal/secundaria del actual Player y
# se llama al GameActions correspondiente; 0 - no Player, ID desconocido/nombre o habilidad no
# Pertenece al arma actual.

Sub Main()
    # La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge mascarillas
    # 0x80 en dos habilidades actuales y coincide con ID, luego llama a UsePrimaryAbility o
    # UseSecondaryAbility.

    # La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge enmascara a 0x80 de dos habilidades actuales y coincide con ID, luego invoca a UsePrimaryAbility o UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La forma de cadena utiliza ResolveAbility; numérico inmediatamente bridge.UseAbility. Bridge enmascara a 0x80 de dos habilidades actuales y coincide con ID, luego invoca a UsePrimaryAbility o UseSecondaryAbility.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la habilidad disponible para el arma actual.
#
# Integer Boolean: 1 - ID coincidía con la capacidad principal/secundaria del actual Player y
# se llama al GameActions correspondiente; 0 - no Player, ID desconocido/nombre o habilidad no
# Pertenece al arma actual.

Sub Main()
    # Esto es una aceptación de una solicitud local, no una confirmación de una visita, gasto mana o activación.
    # servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.

    # Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Se trata de una aceptación de una solicitud local, no de una confirmación de un acierto, de un gasto de mana o de una activación por parte del servidor. Disponible ID lea GetWeaponAbilities, el nombre activo es GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
