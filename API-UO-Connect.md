# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает подключение или переподключение текущей клиентской сессии.

## Точный синтаксис

```text
UO.Connect() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- В менеджерской сессии вызывает SessionControl.RequestConnect. В самостоятельном клиенте активное/подготавливаемое соединение оставляет без изменений.
- Для GameScene планирует сохранённое переподключение, чтобы не менять scene во время её Update. В LoginScene использует текущую учётную запись и сохранённый пароль, включает Reconnect и вызывает Connect с запомнённым shard/character даже при выключенном автоматическом reconnect.
- Команда не ждёт входа в мир. Проверяйте UO.Connected после отдельного ожидания, если дальнейшие действия требуют соединения.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Запрашивает подключение или переподключение текущей клиентской сессии. В этой стадии вызываются `ConnectClient`. В менеджерской сессии вызывает SessionControl.RequestConnect. В самостоятельном клиенте активное/подготавливаемое соединение оставляет без изменений. Для GameScene планирует сохранённое переподключение, чтобы не менять scene во время её Update. В LoginScene использует текущую учётную запись и сохранённый пароль, включает Reconnect и вызывает Connect с запомнённым shard/character даже при выключенном автоматическом reconnect. Команда не ждёт входа в мир. Проверяйте UO.Connected после отдельного ожидания, если дальнейшие действия требуют соединения.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

Метод `ConnectClient` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ConnectClient`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Подключиться

```vb
# Подключиться
#
# Запрашивает подключение или переподключение текущей клиентской сессии.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Вызов только инициирует подключение.

    # Вызов только инициирует подключение.
    UO.Connect()
END SUB
```

**Разбор параметров и выполнения:**

- Вызов только инициирует подключение.

### Подключиться при отсутствии соединения

```vb
# Подключиться при отсутствии соединения
#
# Запрашивает подключение или переподключение текущей клиентской сессии.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Проверка может избежать повторного запроса.

    # Проверка может избежать повторного запроса.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Проверка может избежать повторного запроса.

### Проверить состояние позже

```vb
# Проверить состояние позже
#
# Запрашивает подключение или переподключение текущей клиентской сессии.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Ожидание 1000 мс не гарантирует вход; вывод показывает фактический текущий флаг.

    # Ожидание 1000 мс не гарантирует вход; вывод показывает фактический текущий флаг.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Разбор параметров и выполнения:**

- Ожидание 1000 мс не гарантирует вход; вывод показывает фактический текущий флаг.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
