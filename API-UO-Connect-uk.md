# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує підключення або перепідключення клієнтської сесії.

## Точний синтаксис

```text
UO.Connect() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- У менеджерській сесії викликає SessionControl.RequestConnect. У самостійному клієнті активне/підготовлюване з'єднання залишає без змін.
- Для GameScene планує збережене перепідключення, щоб не змінювати scene під час її Update. У LoginScene використовує поточний обліковий запис та збережений пароль, включає Reconnect і викликає Connect із запам'ятованим shard/character навіть при вимкненому автоматичному reconnect.
- Команда не чекає на вход у світ. Перевіряйте UO.Connected після окремого очікування, якщо подальші дії потребують з'єднання.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Запитує підключення або перепідключення клієнтської сесії. У цій стадії викликаються `ConnectClient`. У менеджерській сесії викликає SessionControl.RequestConnect. У самостійному клієнті активне/підготовлюване з'єднання залишає без змін. Для GameScene планує збережене перепідключення, щоб не змінювати scene під час її Update. У LoginScene використовує поточний обліковий запис та збережений пароль, включає Reconnect і викликає Connect із запам'ятованим shard/character навіть при вимкненому автоматичному reconnect. Команда не чекає на вход у світ. Перевіряйте UO.Connected після окремого очікування, якщо подальші дії потребують з'єднання.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

Метод `ConnectClient` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ConnectClient`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Підключитися

```vb
# Підключитися
#
# Запитує підключення або перепідключення клієнтської сесії.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Виклик лише ініціює підключення.

    # Виклик лише ініціює підключення.
    UO.Connect()
END SUB
```

**Пояснення параметрів і виконання:**

- Виклик лише ініціює підключення.

### Підключитися за відсутності з'єднання

```vb
# Підключитися за відсутності з'єднання
#
# Запитує підключення або перепідключення клієнтської сесії.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перевірка може уникнути повторного запиту.

    # Перевірка може уникнути повторного запиту.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка може уникнути повторного запиту.

### Перевірити стан пізніше

```vb
# Перевірити стан пізніше
#
# Запитує підключення або перепідключення клієнтської сесії.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очікування 1000 мс не гарантує вхід; висновок показує фактичний поточний прапор.

    # Очікування 1000 мс не гарантує вхід; висновок показує фактичний поточний прапор.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Пояснення параметрів і виконання:**

- Очікування 1000 мс не гарантує вхід; висновок показує фактичний поточний прапор.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
