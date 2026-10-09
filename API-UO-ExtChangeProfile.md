# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.

## Точный синтаксис

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## Параметры

- `ProfileName` — Имя сохранённого профиля/персонажа, разрешаемое TryResolveProfileCharacter для выбранного shard. Пустое/неизвестное имя даёт -4.
- `ShardName` — Необязательное имя shard. Пустое значение использует CurrentProfile.ServerName, World.ServerName или LastServerName.
- `CharName` — Необязательное имя персонажа. Пустое значение использует сохранённое имя профиля.

## Возвращает

Integer: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны; -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

## Поведение

- ChangeProfile передаёт пустые shard/character; ExtChangeProfile допускает явный shard и character. В менеджерской сессии нужно выбрать другую сессию в ClassicUO Manager — работающая сессия сохраняет свой профиль.
- При успехе сохраняет и выгружает текущий профиль, меняет LastServerName, сохраняет настройки и назначает следующий character. Само подключение не начинается; для него отдельно вызывается Connect.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена. В этой стадии вызываются `ChangeProfileSelection`. ChangeProfile передаёт пустые shard/character; ExtChangeProfile допускает явный shard и character. В менеджерской сессии нужно выбрать другую сессию в ClassicUO Manager — работающая сессия сохраняет свой профиль. При успехе сохраняет и выгружает текущий профиль, меняет LastServerName, сохраняет настройки и назначает следующий character. Само подключение не начинается; для него отдельно вызывается Connect.

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

Метод `ChangeProfileSelection` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ChangeProfileSelection`.

Итог внешней команды: Integer: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны; -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.


## Примеры

### Проверить код отказа

```vb
# Проверить код отказа
#
# Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия
# отключена.
#
# Integer: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны;
# -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

SUB Main()
    # Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.

    # Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Разбор параметров и выполнения:**

- Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.

### Пустое имя

```vb
# Пустое имя
#
# Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия
# отключена.
#
# Integer: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны;
# -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

SUB Main()
    # Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.

    # Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Разбор параметров и выполнения:**

- Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.

### Подключение после успешного выбора

```vb
# Подключение после успешного выбора
#
# Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия
# отключена.
#
# Integer: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны;
# -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

SUB Main()
    # Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.

    # Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
