# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la configuración de pausa del script cuando el administrador está deshabilitado.

## Sintaxis exacta

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 — PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.

## Comportamiento

- Lee la bandera del administrador, no la pausa actual de un script individual. La llamada en sí no se detiene ni se reanuda.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee la configuración de pausa del script cuando el administrador está deshabilitado. En esta etapa se llama `GetPauseScriptOnDisconnectStatus`. Lee la bandera del administrador, no la pausa actual de un script individual. La llamada en sí no se detiene ni se reanuda.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

El método `GetPauseScriptOnDisconnectStatus` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetPauseScriptOnDisconnectStatus`.

Resultado del comando externo: Integer 1 - PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Lee la configuración de pausa del script cuando el administrador está deshabilitado.
#
# Integer 1 — PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.

SUB Main()
    # El valor describe la configuración del administrador.

    # El valor describe la configuración del administrador.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor describe la configuración del administrador.

### Verifique la conexión por separado

```vb
# Verifique la conexión por separado
#
# Lee la configuración de pausa del script cuando el administrador está deshabilitado.
#
# Integer 1 — PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.

SUB Main()
    # El indicador de configuración y la conexión se leen de forma independiente.

    # El indicador de configuración y la conexión se leen de forma independiente.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El indicador de configuración y la conexión se leen de forma independiente.

### Guardar valor

```vb
# Guardar valor
#
# Lee la configuración de pausa del script cuando el administrador está deshabilitado.
#
# Integer 1 — PauseScriptsOnDisconnect habilitado; 0 - deshabilitado.

SUB Main()
    # La variable contiene una instantánea de la configuración en el momento de la lectura.

    # La variable contiene una instantánea de la configuración en el momento de la lectura.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La variable contiene una instantánea de la configuración en el momento de la lectura.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
