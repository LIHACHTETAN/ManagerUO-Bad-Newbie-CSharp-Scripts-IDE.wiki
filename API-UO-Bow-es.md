# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía la acción del personaje bow a través de GameActions.EmoteAction.

## Sintaxis exacta

```text
UO.Bow() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Esta es la animación/acción del personaje. El comando no devuelve una confirmación del servidor y no espera a que finalice la animación.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Envía la acción del personaje bow a través de GameActions.EmoteAction. En esta etapa se llama `Bow`. Esta es la animación/acción del personaje. El comando no devuelve una confirmación del servidor y no espera a que finalice la animación.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Bow

El método `Bow` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Bow`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### arco

```vb
# arco
#
# Envía la acción del personaje bow a través de GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Envía una reverencia.

    # Envía una reverencia.
    UO.Bow()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Envía una reverencia.

### Inclinarse en la conexión

```vb
# Inclinarse en la conexión
#
# Envía la acción del personaje bow a través de GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La verificación de la conexión precede al envío de la acción.

    # La verificación de la conexión precede al envío de la acción.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La verificación de la conexión precede al envío de la acción.

### Procedimiento de bienvenida

```vb
# Procedimiento de bienvenida
#
# Envía la acción del personaje bow a través de GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Greet()
    # Envía una reverencia sin esperar animación.
    UO.Bow()
END SUB

SUB Main()
    # El procedimiento completamente declarado envía la misma acción.

    Greet()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El procedimiento completamente declarado envía la misma acción.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
