# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.

## Sintaxis exacta

```text
UO.Disconnect() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Si el reconnect automático está desactivado, BeginScriptControlledDisconnect guarda el worker que llama para el UO.Connect posterior. La sesión del administrador recibe RequestDisconnect.
- El cliente independiente llama a Socket.Disconnect y PrepareForReconnect. Cuando global está habilitado, reconnect programa explícitamente la transición de la escena guardada. El LoginScene borra popup y devuelve Main.
- Devolver Unit no informa el resultado de la reconexión. El estado de la conexión se lee por separado; La configuración automática de reconnect puede iniciar una nueva entrada.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión. En esta etapa se llama `DisconnectClient`. Si el reconnect automático está desactivado, BeginScriptControlledDisconnect guarda el worker que llama para el UO.Connect posterior. La sesión del administrador recibe RequestDisconnect. El cliente independiente llama a Socket.Disconnect y PrepareForReconnect. Cuando global está habilitado, reconnect programa explícitamente la transición de la escena guardada. El LoginScene borra el popup y devuelve el Main. Return Unit no informa el resultado de la reconexión. El estado de la conexión se lee por separado; La configuración automática del reconnect puede iniciar una nueva entrada.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

El método `DisconnectClient` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `BeginScriptControlledDisconnect`, `PrepareForReconnect`.

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `DisconnectClient`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Desactivar sesión

```vb
# Desactivar sesión
#
# Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El comando cancela tanto el transporte activo como el instalado.

    # El comando cancela tanto el transporte activo como el instalado.
    UO.Disconnect()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El comando cancela tanto el transporte activo como el instalado.

### Reconexión explícita

```vb
# Reconexión explícita
#
# Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Cuando AR está apagado, la persona que llama a worker puede comunicarse con Connect él mismo.

    # Cuando AR está apagado, la persona que llama a worker puede comunicarse con Connect él mismo.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cuando AR está apagado, la persona que llama a worker puede comunicarse con Connect él mismo.

### Desconectar solo la sesión conectada

```vb
# Desconectar solo la sesión conectada
#
# Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La condición utiliza una bandera local para la sesión actual.

    # La condición utiliza una bandera local para la sesión actual.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La condición utiliza una bandera local para la sesión actual.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
