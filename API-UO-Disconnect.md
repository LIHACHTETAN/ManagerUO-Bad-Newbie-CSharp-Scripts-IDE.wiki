# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.

## Точный синтаксис

```text
UO.Disconnect() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Если автоматический reconnect выключен, BeginScriptControlledDisconnect сохраняет выполняющий вызов worker для последующего UO.Connect. Менеджерская сессия получает RequestDisconnect.
- Самостоятельный клиент вызывает Socket.Disconnect и PrepareForReconnect. При включённом глобальном reconnect явно планирует сохранённый переход сцены. В LoginScene очищает popup и возвращает Main.
- Возврат Unit не сообщает результата переподключения. Состояние соединения читается отдельно; настройки автоматического reconnect могут инициировать новый вход.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению. В этой стадии вызываются `DisconnectClient`. Если автоматический reconnect выключен, BeginScriptControlledDisconnect сохраняет выполняющий вызов worker для последующего UO.Connect. Менеджерская сессия получает RequestDisconnect. Самостоятельный клиент вызывает Socket.Disconnect и PrepareForReconnect. При включённом глобальном reconnect явно планирует сохранённый переход сцены. В LoginScene очищает popup и возвращает Main. Возврат Unit не сообщает результата переподключения. Состояние соединения читается отдельно; настройки автоматического reconnect могут инициировать новый вход.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

Метод `DisconnectClient` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `BeginScriptControlledDisconnect`, `PrepareForReconnect`.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `DisconnectClient`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Отключить сессию

```vb
# Отключить сессию
#
# Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Команда отменяет и активный, и устанавливаемый транспорт.

    # Команда отменяет и активный, и устанавливаемый транспорт.
    UO.Disconnect()
END SUB
```

**Разбор параметров и выполнения:**

- Команда отменяет и активный, и устанавливаемый транспорт.

### Явное повторное подключение

```vb
# Явное повторное подключение
#
# Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # При выключенном AR вызывающий worker может сам дойти до Connect.

    # При выключенном AR вызывающий worker может сам дойти до Connect.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Разбор параметров и выполнения:**

- При выключенном AR вызывающий worker может сам дойти до Connect.

### Отключить только соединённую сессию

```vb
# Отключить только соединённую сессию
#
# Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Условие использует локальный флаг текущей сессии.

    # Условие использует локальный флаг текущей сессии.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Условие использует локальный флаг текущей сессии.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
