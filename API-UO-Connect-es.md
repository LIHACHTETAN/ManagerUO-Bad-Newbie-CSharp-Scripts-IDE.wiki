# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita conexión o reconexión de la sesión actual del cliente.

## Sintaxis exacta

```text
UO.Connect() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- En una sesión de administrador, llama a SessionControl.RequestConnect. En el cliente independiente, la conexión activa/preparada no se modifica.
- Para GameScene, planea una reconexión guardada para no cambiar scene durante su Update. En LoginScene, usa la cuenta actual y la contraseña guardada, activa Reconnect y llama a Connect con shard/character recordados incluso cuando el reconnect automático está desactivado.
- El equipo no está esperando a entrar al mundo. Verifique UO.Connected después de una espera separada si otras acciones requieren una conexión.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Solicita conexión o reconexión de la sesión actual del cliente. En esta etapa se llama `ConnectClient`. En una sesión de administrador, llama a SessionControl.RequestConnect. En el cliente independiente, la conexión activa/preparada no se modifica. Para GameScene, planea una reconexión guardada para no cambiar scene durante su Update. En LoginScene, utiliza la cuenta actual y la contraseña guardada, activa Reconnect y llama a Connect con shard/character guardados incluso cuando el reconnect automático está desactivado. El equipo no está esperando a entrar al mundo. Verifique el UO.Connected después de una espera separada si otras acciones requieren una conexión.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

El método `ConnectClient` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ConnectClient`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Conectar

```vb
# Conectar
#
# Solicita conexión o reconexión de la sesión actual del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La llamada sólo inicia una conexión.

    # La llamada sólo inicia una conexión.
    UO.Connect()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sólo inicia una conexión.

### Conectarse cuando no hay conexión

```vb
# Conectarse cuando no hay conexión
#
# Solicita conexión o reconexión de la sesión actual del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La verificación puede evitar una nueva solicitud.

    # La verificación puede evitar una nueva solicitud.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La verificación puede evitar una nueva solicitud.

### Verificar estado más tarde

```vb
# Verificar estado más tarde
#
# Solicita conexión o reconexión de la sesión actual del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Esperar 1000 ms no garantiza la entrada; la salida muestra la bandera actual real.

    # Esperar 1000 ms no garantiza la entrada; la salida muestra la bandera actual real.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Esperar 1000 ms no garantiza la entrada; la salida muestra la bandera actual real.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
