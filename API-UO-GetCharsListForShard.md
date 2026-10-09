# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает известные клиенту имена персонажей текущего shard.

## Точный синтаксис

```text
UO.GetCharsListForShard() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array строк. Нет известных имён и текущего персонажа — пустой массив.

## Поведение

- В менеджерской сессии читается SessionControl.Characters. В standalone сначала используются LastCharacterManager для account/server; если список пуст, читается LoginScene.Characters без пустых имён; затем используется текущий Player.Name как единственный элемент.
- Это локальные известные имена; команда не запрашивает полный список у сервера и не гарантирует свежесть кэша.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Возвращает известные клиенту имена персонажей текущего shard. В этой стадии вызываются `GetCharactersForCurrentShard`. В менеджерской сессии читается SessionControl.Characters. В standalone сначала используются LastCharacterManager для account/server; если список пуст, читается LoginScene.Characters без пустых имён; затем используется текущий Player.Name как единственный элемент. Это локальные известные имена; команда не запрашивает полный список у сервера и не гарантирует свежесть кэша.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 3. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 4. GetCharactersForCurrentShard

Метод `GetCharactersForCurrentShard` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `ResolveProfileServerName`.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetCharactersForCurrentShard`.

Итог внешней команды: Array строк. Нет известных имён и текущего персонажа — пустой массив.


## Примеры

### Вывести имена

```vb
# Вывести имена
#
# Возвращает известные клиенту имена персонажей текущего shard.
#
# Array строк. Нет известных имён и текущего персонажа — пустой массив.

SUB Main()
    # Цикл работает с фактическим массивом известных имён.

    # Цикл работает с фактическим массивом известных имён.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Цикл работает с фактическим массивом известных имён.

### Первое известное имя

```vb
# Первое известное имя
#
# Возвращает известные клиенту имена персонажей текущего shard.
#
# Array строк. Нет известных имён и текущего персонажа — пустой массив.

SUB Main()
    # Индекс 0 используется только для непустого массива.

    # Индекс 0 используется только для непустого массива.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Индекс 0 используется только для непустого массива.

### Число имён

```vb
# Число имён
#
# Возвращает известные клиенту имена персонажей текущего shard.
#
# Array строк. Нет известных имён и текущего персонажа — пустой массив.

SUB Main()
    # Размер списка не сообщает число слотов аккаунта на сервере.

    # Размер списка не сообщает число слотов аккаунта на сервере.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Разбор параметров и выполнения:**

- Размер списка не сообщает число слотов аккаунта на сервере.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
