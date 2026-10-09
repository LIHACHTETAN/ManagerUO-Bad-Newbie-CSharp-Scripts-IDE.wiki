# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

## Точний синтаксис

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## Параметри

- `ProfileName` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.
- `ShardName` — Необов'язкове ім'я shard. Порожнє значення використовує CurrentProfile.ServerName, World.ServerName або LastServerName.
- `CharName` — Необов'язкове ім'я персонажа. Порожнє значення використовує збережене ім'я профілю.

## Повертає

Integer: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 – ім'я профілю/shard не дозволяється.

## Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard і character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager - Діюча сесія зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; йому окремо викликається Connect.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена. У цій стадії викликаються `ChangeProfileSelection`. ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard і character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager - Діюча сесія зберігає свій профіль. При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

Метод `ChangeProfileSelection` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ChangeProfileSelection`.

Підсумок зовнішньої команди: Integer: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 – ім'я профілю/shard не дозволяється.


## Приклади

### Перевірити код відмови

```vb
# Перевірити код відмови
#
# Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
#
# Integer: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ
# активні; -3 - виконується більше одного скрипта; -4 – ім'я профілю/shard не дозволяється.

SUB Main()
    # Використовуйте фактичне збережене ім'я профілю; негативний код визначає відмову.

    # Використовуйте фактичне збережене ім'я профілю; негативний код визначає відмову.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Пояснення параметрів і виконання:**

- Використовуйте фактичне збережене ім'я профілю; негативний код визначає відмову.

### Порожнє ім'я

```vb
# Порожнє ім'я
#
# Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
#
# Integer: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ
# активні; -3 - виконується більше одного скрипта; -4 – ім'я профілю/shard не дозволяється.

SUB Main()
    # Відключений клієнт standalone без іншого порушення повертає -4 для порожнього імені.

    # Відключений клієнт standalone без іншого порушення повертає -4 для порожнього імені.
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Пояснення параметрів і виконання:**

- Відключений клієнт standalone без іншого порушення повертає -4 для порожнього імені.

### Підключення після успішного вибору

```vb
# Підключення після успішного вибору
#
# Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
#
# Integer: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ
# активні; -3 - виконується більше одного скрипта; -4 – ім'я профілю/shard не дозволяється.

SUB Main()
    # Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

    # Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
