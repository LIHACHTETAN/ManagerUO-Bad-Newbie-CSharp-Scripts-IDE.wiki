# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el nombre de la habilidad de un arma desde su directorio ID.

## Sintaxis exacta

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Parámetros

- `abilityId` — Integer: la indexación de ID comienza desde 1; bridge lee AbilityData.Abilities[abilityId-1].

## Devuelve

Nombre del directorio String. Para ID menor que 1 o mayor que la longitud del directorio, se devuelve una cadena vacía.

## Comportamiento

- La lectura es local y no activa la habilidad. ID del catálogo no significa que la habilidad esté presente en el arma actual.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetAbilityName

Devuelve el nombre de la habilidad de un arma desde su directorio ID. En esta etapa se llama `GetAbilityName`. La lectura es local y no activa la habilidad. ID del catálogo no significa que la habilidad esté presente en el arma actual.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetAbilityName`.

#### 2. GetAbilityName

El método `GetAbilityName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetAbilityName`.

Resultado del comando externo: nombre del directorio String. Para ID menor que 1 o mayor que la longitud del directorio, se devuelve una cadena vacía.


## Ejemplos

### nombre

```vb
# nombre
#
# Devuelve el nombre de la habilidad de un arma desde su directorio ID.
#
# Nombre del directorio String. Para ID menor que 1 o mayor que la longitud del directorio, se
# devuelve una cadena vacía.

SUB Main()
    # ID 1 coincide con el primer elemento del directorio.

    # ID 1 coincide con el primer elemento del directorio.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID 1 coincide con el primer elemento del directorio.

### Resolución inversa

```vb
# Resolución inversa
#
# Devuelve el nombre de la habilidad de un arma desde su directorio ID.
#
# Nombre del directorio String. Para ID menor que 1 o mayor que la longitud del directorio, se
# devuelve una cadena vacía.

SUB Main()
    # El nombre se devuelve según ID encontrado por el solucionador.

    # El nombre se devuelve según ID encontrado por el solucionador.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nombre se devuelve según ID encontrado por el solucionador.

### ID no válido

```vb
# ID no válido
#
# Devuelve el nombre de la habilidad de un arma desde su directorio ID.
#
# Nombre del directorio String. Para ID menor que 1 o mayor que la longitud del directorio, se
# devuelve una cadena vacía.

SUB Main()
    # ID 0 devuelve una cadena de longitud 0.

    # ID 0 devuelve una cadena de longitud 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID 0 devuelve una cadena de longitud 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
