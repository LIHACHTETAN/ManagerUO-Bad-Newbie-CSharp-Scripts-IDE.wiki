# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.

## Точний синтаксис

```text
UO.Disconnect() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Якщо автоматичний reconnect вимкнений, BeginScriptControlledDisconnect зберігає виклик worker для наступного UO.Connect. Менеджерська сесія отримує RequestDisconnect.
- Самостійний клієнт викликає Socket.Disconnect та PrepareForReconnect. При увімкненому глобальному reconnect явно планує збережений перехід сцени. У LoginScene очищає popup та повертає Main.
- Повернення Unit не повідомляє результату перепідключення. Стан з'єднання читається окремо; Налаштування автоматичного reconnect можуть ініціювати новий вхід.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення. У цій стадії викликаються `DisconnectClient`. Якщо автоматичний reconnect вимкнено, BeginScriptControlledDisconnect зберігає виклик worker для наступного UO.Connect. Менеджерська сесiя отримує RequestDisconnect. Самостійний клієнт викликає Socket.Disconnect та PrepareForReconnect. При увімкненому глобальному reconnect явно планує збережений перехід сцени. У LoginScene очищає popup та повертає Main. Повернення Unit не повідомляє результату перепідключення. Стан з'єднання читається окремо; Налаштування автоматичного reconnect можуть ініціювати новий вхід.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

Метод `DisconnectClient` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `BeginScriptControlledDisconnect`, `PrepareForReconnect`.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DisconnectClient`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Вимкнути сесію

```vb
# Вимкнути сесію
#
# Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Команда скасовує і активний, і транспорт, що встановлюється.

    # Команда скасовує і активний, і транспорт, що встановлюється.
    UO.Disconnect()
END SUB
```

**Пояснення параметрів і виконання:**

- Команда скасовує і активний, і транспорт, що встановлюється.

### Явне повторне підключення

```vb
# Явне повторне підключення
#
# Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # При вимкненому AR зухвалий worker може сам дійти до Connect.

    # При вимкненому AR зухвалий worker може сам дійти до Connect.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Пояснення параметрів і виконання:**

- При вимкненому AR зухвалий worker може сам дійти до Connect.

### Вимкнути лише сполучену сесію

```vb
# Вимкнути лише сполучену сесію
#
# Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Умова використовує локальний прапор поточної сесії.

    # Умова використовує локальний прапор поточної сесії.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Умова використовує локальний прапор поточної сесії.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
