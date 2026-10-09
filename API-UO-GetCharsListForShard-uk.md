# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає відомі клієнту імена персонажів поточного shard.

## Точний синтаксис

```text
UO.GetCharsListForShard() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

## Поведінка

- У менеджерській сесії читається SessionControl.Characters. У standalone спочатку використовуються LastCharacterManager для account/server; якщо список порожній, читається LoginScene.Characters без пустих імен; потім використовується поточний Player.Name як єдиний елемент.
- Це відомі локальні імена; команда не вимагає повного списку сервера і не гарантує свіжість кеша.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає відомі клієнту імена персонажів поточного shard. У цій стадії викликаються `GetCharactersForCurrentShard`. У менеджерській сесії читається SessionControl.Characters. У standalone спочатку використовуються LastCharacterManager для account/server; якщо список порожній, читається LoginScene.Characters без пустих імен; потім використовується поточний Player.Name як єдиний елемент. Це відомі локальні імена; команда не вимагає повного списку сервера і не гарантує свіжість кеша.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. StringArray

Метод `StringArray` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `StringArray`.

#### 3. StringArray

Метод `StringArray` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `StringArray`.

#### 4. GetCharactersForCurrentShard

Метод `GetCharactersForCurrentShard` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `ResolveProfileServerName`.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetCharactersForCurrentShard`.

Підсумок зовнішньої команди: Array рядків. Немає відомих імен та поточного персонажа – порожній масив.


## Приклади

### Вивести імена

```vb
# Вивести імена
#
# Повертає відомі клієнту імена персонажів поточного shard.
#
# Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

SUB Main()
    # Цикл працює із фактичним масивом відомих імен.

    # Цикл працює із фактичним масивом відомих імен.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Цикл працює із фактичним масивом відомих імен.

### Перше відоме ім'я

```vb
# Перше відоме ім'я
#
# Повертає відомі клієнту імена персонажів поточного shard.
#
# Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

SUB Main()
    # Індекс 0 використовується лише для непустого масиву.

    # Індекс 0 використовується лише для непустого масиву.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 0 використовується лише для непустого масиву.

### Число імен

```vb
# Число імен
#
# Повертає відомі клієнту імена персонажів поточного shard.
#
# Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

SUB Main()
    # Розмір списку не повідомляє кількість слотів облікового запису на сервері.

    # Розмір списку не повідомляє кількість слотів облікового запису на сервері.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Пояснення параметрів і виконання:**

- Розмір списку не повідомляє кількість слотів облікового запису на сервері.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
