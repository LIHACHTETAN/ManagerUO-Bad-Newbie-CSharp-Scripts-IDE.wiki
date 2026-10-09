# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia la habilidad seleccionada del arma actual a través de UseAbility: llamar nuevamente a una habilidad ya seleccionada elimina la selección.

## Sintaxis exacta

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Parámetros

- `abilityName` — Cadena de nombre o número de habilidad resuelta por ResolveClassicUOAbilityId; el valor desconocido da 0.
- `abilityId` — Integer desde 1 hasta la longitud de catálogo AbilityData.Abilities; la habilidad debe coincidir con primary o secondary del personaje actual.

## Devuelve

Integer 1: el cliente llamó a la capacidad actual primary/secondary; 0: sin personaje, ID desconocido o la habilidad no coincide con el arma actual.

## Comportamiento

- 1 describe la aceptación de una solicitud de cliente, en lugar de un éxito o un drenaje de recursos por parte del servidor. ID, que no es la capacidad actual primary/secondary, devuelve 0 incluso si está en el catálogo.
- GameActions.UsePrimaryAbility/UseSecondaryAbility comprueba el bit 0x80. Cuando el bit esté apagado, deselecciona la otra opción y envía la habilidad seleccionada; cuando ya esté encendido, envíe ID 0 para apagarlo. Luego se cambia el bit. Al devolver 1 se confirma la llamada a esta rama del cliente, incluido el cierre.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. UseAbility

Activa la habilidad seleccionada del arma actual; Ambas formas utilizan el mismo UseAbility que UO.UseAbility. En esta etapa, se llama a `ResolveAbility`, `UseAbility`. 1 describe la aceptación de una solicitud de cliente, en lugar de un éxito o un drenaje de recursos por parte del servidor. ID, que no es la capacidad actual de primary/secondary, devuelve 0 incluso si está en el catálogo.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UseAbility`.

#### 2. UseAbility

El método `UseAbility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `UseAbility`.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UseAbility`.

#### 3. ResolveAbility

El método `ResolveAbility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResolveAbility`.

#### 4. UseAbility

El método `UseAbility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseAbility`.

#### 5. ResolveClassicUOAbilityId

El método `ResolveClassicUOAbilityId` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResolveClassicUOAbilityId`.

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility comprueba el bit 0x80. Cuando el bit esté apagado, deselecciona la otra opción y envía la habilidad seleccionada; cuando ya esté encendido, envíe ID 0 para apagarlo. Luego se cambia el bit. Al devolver 1 se confirma la llamada a esta rama del cliente, incluido el cierre.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility comprueba el bit 0x80. Cuando el bit esté apagado, deselecciona la otra opción y envía la habilidad seleccionada; cuando ya esté encendido, envíe ID 0 para apagarlo. Luego se cambia el bit. Al devolver 1 se confirma la llamada a esta rama del cliente, incluido el cierre.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `UseSecondaryAbility`.

Resultado del comando externo: Integer 1: el cliente llamó a la capacidad actual primary/secondary; 0: sin personaje, ID desconocido o la habilidad no coincide con el arma actual.


## Ejemplos

### Resolver el nombre de la habilidad

```vb
# Resolver el nombre de la habilidad
#
# Cambia la habilidad seleccionada del arma actual a través de UseAbility: llamar nuevamente a
# una habilidad ya seleccionada elimina la selección.
#
# Integer 1: el cliente llamó a la capacidad actual primary/secondary; 0: sin personaje, ID
# desconocido o la habilidad no coincide con el arma actual.

SUB Main()
    # La disponibilidad en el catálogo es independiente de la combinación de armas.

    # La disponibilidad en el catálogo es independiente de la combinación de armas.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La disponibilidad en el catálogo es independiente de la combinación de armas.

### Llamar por nombre

```vb
# Llamar por nombre
#
# Cambia la habilidad seleccionada del arma actual a través de UseAbility: llamar nuevamente a
# una habilidad ya seleccionada elimina la selección.
#
# Integer 1: el cliente llamó a la capacidad actual primary/secondary; 0: sin personaje, ID
# desconocido o la habilidad no coincide con el arma actual.

SUB Main()
    # El nombre se resuelve como ID y se compara con el arma actual.

    # El nombre se resuelve como ID y se compara con el arma actual.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nombre se resuelve como ID y se compara con el arma actual.

### ID no válido

```vb
# ID no válido
#
# Cambia la habilidad seleccionada del arma actual a través de UseAbility: llamar nuevamente a
# una habilidad ya seleccionada elimina la selección.
#
# Integer 1: el cliente llamó a la capacidad actual primary/secondary; 0: sin personaje, ID
# desconocido o la habilidad no coincide con el arma actual.

SUB Main()
    # Zero está fuera del directorio y devuelve 0 sin activación.

    # Zero está fuera del directorio y devuelve 0 sin activación.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Zero está fuera del directorio y devuelve 0 sin activación.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
