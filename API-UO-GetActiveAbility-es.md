# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre de la habilidad de combate activada de tu personaje.

## Sintaxis exacta

```text
UO.GetActiveAbility() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0" si no hay ninguna habilidad activada o falta un personaje. Esto no es Integer 0, ni habilidades de ID, ni es una confirmación de un golpe exitoso.

## Comportamiento

- Se leen las banderas PrimaryAbility/SecondaryAbility del carácter actual. Si ambas están activas, se elige la habilidad principal. La bandera de actividad se elimina del número antes de buscar el nombre.
- Los datos se leen localmente; getter por sí solo no activa la habilidad y no consume maná. Después del ataque, el servidor puede eliminar la activación.
- Directorio principal: 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el nombre de la habilidad de combate activada de tu personaje. En esta etapa se llama `GetActiveAbility`. Se leen los indicadores PrimaryAbility/SecondaryAbility del carácter actual. Si ambas están activas, se elige la habilidad principal. La bandera de actividad se elimina del número antes de buscar el nombre. Los datos se leen localmente; getter por sí solo no activa la habilidad y no consume maná. Después del ataque, el servidor puede eliminar la activación. Directorio principal: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

El método `GetActiveAbility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetActiveAbility`.

Resumen de comando externo: String es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0" si no hay ninguna habilidad activada o falta un personaje. Esto no es Integer 0, ni habilidades de ID, ni es una confirmación de un golpe exitoso.


## Ejemplos

### Mostrar habilidad activa

```vb
# Mostrar habilidad activa
#
# Lee el nombre de la habilidad de combate activada de tu personaje.
#
# String es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0"
# si no hay ninguna habilidad activada o falta un personaje. Esto no es Integer 0, ni
# habilidades de ID, ni es una confirmación de un golpe exitoso.

SUB Main()
    # No hay argumentos; Se lee el carácter del cliente actual.
    # Si no hay activación, se imprime la cadena 0.

    # No hay argumentos; Se lee el carácter del cliente actual.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; Se lee el carácter del cliente actual.
- Si no hay activación, se imprime la cadena 0.

### Activar una habilidad principal solo cuando no haya ninguna activa

```vb
# Activar una habilidad principal solo cuando no haya ninguna activa
#
# Lee el nombre de la habilidad de combate activada de tu personaje.
#
# String es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0"
# si no hay ninguna habilidad activada o falta un personaje. Esto no es Integer 0, ni
# habilidades de ID, ni es una confirmación de un golpe exitoso.

SUB Main()
    # La comparación se realiza con la cadena 0. UsePrimaryAbility se llama por separado.
    # Esta es una solicitud de activación, no una prueba de una huelga exitosa. La disponibilidad
    # depende de las armas y las reglas del servidor.

    # La comparación se realiza con la cadena 0. UsePrimaryAbility se llama por separado.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La comparación se realiza con la cadena 0. UsePrimaryAbility se llama por separado.
- Esta es una solicitud de activación, no una prueba de una huelga exitosa. La disponibilidad depende de las armas y las reglas del servidor.

### Convertir nombre a habilidad ID

```vb
# Convertir nombre a habilidad ID
#
# Lee el nombre de la habilidad de combate activada de tu personaje.
#
# String es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0"
# si no hay ninguna habilidad activada o falta un personaje. Esto no es Integer 0, ni
# habilidades de ID, ni es una confirmación de un golpe exitoso.

SUB Main()
    # GetAbilityID recibe el nombre devuelto por getter.
    # La habilidad ID no es un arma o personaje serial. En primer lugar, se descarta la ausencia de
    # una habilidad activa.

    # GetAbilityID recibe el nombre devuelto por getter.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetAbilityID recibe el nombre devuelto por getter.
- La habilidad ID no es un arma o personaje serial. En primer lugar, se descarta la ausencia de una habilidad activa.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
