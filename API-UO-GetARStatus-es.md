# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el indicador para la reconexión automática de la sesión actual del administrador o del cliente global.

## Sintaxis exacta

```text
UO.GetARStatus() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 — reconnect automático está habilitado; 0 - deshabilitado.

## Comportamiento

- SessionControl.AutoReconnect tiene prioridad. Si falta SessionControl, se utiliza Settings.GlobalSettings.Reconnect. Esta es una configuración, no el estado de la conexión actual o el número de intentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el indicador para la reconexión automática de la sesión actual del administrador o del cliente global. En esta etapa se llama `GetAutoReconnect`. SessionControl.AutoReconnect tiene prioridad. Si SessionControl no está disponible, se utiliza Settings.GlobalSettings.Reconnect. Esta es una configuración, no el estado de la conexión actual o el número de intentos.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

El método `GetAutoReconnect` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetAutoReconnect`.

Resultado del comando externo: Integer 1 - reconnect automático está habilitado; 0 - deshabilitado.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Lee el indicador para la reconexión automática de la sesión actual del administrador o del
# cliente global.
#
# Integer 1 — reconnect automático está habilitado; 0 - deshabilitado.

SUB Main()
    # La lectura no se conecta.

    # La lectura no se conecta.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La lectura no se conecta.

### Coincidir con la conexión

```vb
# Coincidir con la conexión
#
# Lee el indicador para la reconexión automática de la sesión actual del administrador o del
# cliente global.
#
# Integer 1 — reconnect automático está habilitado; 0 - deshabilitado.

SUB Main()
    # La configuración AR y la conexión real son dos valores separados.

    # La configuración AR y la conexión real son dos valores separados.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La configuración AR y la conexión real son dos valores separados.

### Conexión manual cuando AR está apagado

```vb
# Conexión manual cuando AR está apagado
#
# Lee el indicador para la reconexión automática de la sesión actual del administrador o del
# cliente global.
#
# Integer 1 — reconnect automático está habilitado; 0 - deshabilitado.

SUB Main()
    # Se permite Connect manualmente cuando el reconnect automático está deshabilitado.

    # Se permite Connect manualmente cuando el reconnect automático está deshabilitado.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se permite Connect manualmente cuando el reconnect automático está deshabilitado.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
