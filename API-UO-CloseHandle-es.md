# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.

## Sintaxis exacta

```text
UO.CloseHandle() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- CloseUO se envía al mismo bridge.CloseHandle. Exit se ejecuta en el hilo del juego; si falta Client.Game, no hay acción. El comando no cierra un gump separado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. CloseHandle

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit. En esta etapa se llama `CloseHandle`. CloseUO se envía al mismo bridge.CloseHandle. Exit se ejecuta en el hilo del juego; si falta Client.Game, no hay acción. El comando no cierra un gump separado.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CloseHandle`.

#### 2. CloseHandle

El método `CloseHandle` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CloseHandle`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Terminar cliente

```vb
# Terminar cliente
#
# Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La llamada solicita la finalización de la aplicación del cliente.

    # La llamada solicita la finalización de la aplicación del cliente.
    UO.CloseHandle()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada solicita la finalización de la aplicación del cliente.

### Condición de terminación explícita

```vb
# Condición de terminación explícita
#
# Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El ejemplo muestra una condición controlada; el valor 0 mantiene abierto al cliente.

    # El ejemplo muestra una condición controlada; el valor 0 mantiene abierto al cliente.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El ejemplo muestra una condición controlada; el valor 0 mantiene abierto al cliente.

### Procedimiento de finalización

```vb
# Procedimiento de finalización
#
# Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.
#
# Unit: no hay valor de retorno.

SUB FinishClient(enabled)
    # La salida se envía solo cuando enabled es distinto de cero.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # Un helper completamente declarado permite habilitar explícitamente la salida.

    FinishClient(0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un helper completamente declarado permite habilitar explícitamente la salida.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
