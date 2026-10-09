# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resuelve una cadena de número o nombre de habilidad de arma en el directorio del cliente ID.

## Sintaxis exacta

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Parámetros

- `abilityName` — String: nombre AbilityData, nombre enum Ability o decimal ID. Los espacios/puntuación se eliminan al comparar nombres y no distinguen entre mayúsculas y minúsculas.

## Devuelve

Integer 1..AbilityData.Abilities.Length - habilidad conocida; 0: nombre desconocido, cadena normalizada vacía o ID numérico fuera del directorio.

## Comportamiento

- ResolveClassicUOAbilityId primero analiza el decimal int, luego compara los nombres de directorio normalizados y enum. El comando no activa la habilidad ni verifica la compatibilidad con el arma actual.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetAbilityID

Resuelve una cadena de número o nombre de habilidad de arma en el directorio del cliente ID. En esta etapa se llama `ResolveAbility`. ResolveClassicUOAbilityId primero analiza el decimal int, luego compara los nombres de directorio normalizados y enum. El comando no activa la habilidad ni verifica la compatibilidad con el arma actual.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetAbilityID`.

#### 2. ResolveAbility

El método `ResolveAbility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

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

Resultado del comando externo: Integer 1..AbilityData.Abilities.Length - habilidad conocida; 0: nombre desconocido, cadena normalizada vacía o ID numérico fuera del directorio.


## Ejemplos

### resolver nombre

```vb
# resolver nombre
#
# Resuelve una cadena de número o nombre de habilidad de arma en el directorio del cliente ID.
#
# Integer 1..AbilityData.Abilities.Length - habilidad conocida; 0: nombre desconocido, cadena
# normalizada vacía o ID numérico fuera del directorio.

SUB Main()
    # El número representa ID del catálogo, no el uso de la habilidad.

    # El número representa ID del catálogo, no el uso de la habilidad.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El número representa ID del catálogo, no el uso de la habilidad.

### Cadena numérica

```vb
# Cadena numérica
#
# Resuelve una cadena de número o nombre de habilidad de arma en el directorio del cliente ID.
#
# Integer 1..AbilityData.Abilities.Length - habilidad conocida; 0: nombre desconocido, cadena
# normalizada vacía o ID numérico fuera del directorio.

SUB Main()
    # La cadena 1 pasa por la ruta numérica del solucionador.

    # La cadena 1 pasa por la ruta numérica del solucionador.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cadena 1 pasa por la ruta numérica del solucionador.

### Nombre desconocido

```vb
# Nombre desconocido
#
# Resuelve una cadena de número o nombre de habilidad de arma en el directorio del cliente ID.
#
# Integer 1..AbilityData.Abilities.Length - habilidad conocida; 0: nombre desconocido, cadena
# normalizada vacía o ID numérico fuera del directorio.

SUB Main()
    # Un nombre faltante devuelve 0.

    # Un nombre faltante devuelve 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un nombre faltante devuelve 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
