# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Desactiva permitir un mayor movimiento del script a través de MoveOff.

## Sintaxis exacta

```text
UO.CancelMove() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Llama a MoveOff, lo que coloca a runtime/manager en el estado MoveEnabled=false. Para habilitar el movimiento nuevamente, se necesita MoveOn. El comando no revierte los pasos que ya se han enviado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Deshabilita el permitir un mayor movimiento por parte del script a través de MoveOff. Llama a MoveOff, lo que coloca a runtime/manager en el estado MoveEnabled=false. Para habilitar el movimiento nuevamente, se necesita MoveOn. El comando no revierte los pasos que ya se han enviado.

```csharp
case "cancelmove": MoveOff(); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. MoveOff

El método `MoveOff` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `EnableMove`.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveOff`.

#### 3. EnableMove

El método `EnableMove` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `MoveEnabled` es leído o cambiado.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `EnableMove`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Negar movimiento

```vb
# Negar movimiento
#
# Desactiva permitir un mayor movimiento del script a través de MoveOff.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Los siguientes comandos de movimiento respetan la resolución que se desactiva.

    # Los siguientes comandos de movimiento respetan la resolución que se desactiva.
    UO.CancelMove()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los siguientes comandos de movimiento respetan la resolución que se desactiva.

### Permitir el movimiento nuevamente

```vb
# Permitir el movimiento nuevamente
#
# Desactiva permitir un mayor movimiento del script a través de MoveOff.
#
# Unit: no hay valor de retorno.

SUB Main()
    # MoveOn restaura claramente la resolución.

    # MoveOn restaura claramente la resolución.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MoveOn restaura claramente la resolución.

### Parada de protección cuando no hay conexión

```vb
# Parada de protección cuando no hay conexión
#
# Desactiva permitir un mayor movimiento del script a través de MoveOff.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Una conexión desconectada se utiliza como condición para prohibir pasos posteriores.

    # Una conexión desconectada se utiliza como condición para prohibir pasos posteriores.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una conexión desconectada se utiliza como condición para prohibir pasos posteriores.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
