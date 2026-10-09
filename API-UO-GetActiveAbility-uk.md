# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ім'я активованої бойової здатності свого персонажа.

## Точний синтаксис

```text
UO.GetActiveAbility() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String – англійське ім'я активованої здатності, наприклад, Armor Ignore. Рядок "0", якщо жодна здатність не активована або відсутня персонаж. Це не Integer 0, не ID здібності та не підтвердження успішного удару.

## Поведінка

- Читаються прапори поточного персонажа PrimaryAbility/SecondaryAbility. Якщо обидва активні, вибирається первинна здатність. Прапор активності виключається із номера перед пошуком імені.
- Дані читаються локально; сам getter не активує здатність і не витрачає ману. Після атаки сервер може зняти активацію.
- Первинний довідник:  .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає ім'я активованої бойової здатності свого персонажа. У цій стадії викликаються `GetActiveAbility`. Читаються прапори поточного персонажа PrimaryAbility/SecondaryAbility. Якщо обидва активні, вибирається первинна здатність. Прапор активності виключається із номера перед пошуком імені. Дані читаються локально; сам getter не активує здатність та не витрачає ману. Після атаки сервер може зняти активацію. Первинний довідник:  .

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

Метод `GetActiveAbility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetActiveAbility`.

Підсумок зовнішньої команди: String – англійське ім'я активованої здатності, наприклад, Armor Ignore. Рядок "0", якщо жодна здатність не активована або відсутня персонаж. Це не Integer 0, не ID здібності та не підтвердження успішного удару.


## Приклади

### Показати активну здатність

```vb
# Показати активну здатність
#
# Читає ім'я активованої бойової здатності свого персонажа.
#
# String – англійське ім'я активованої здатності, наприклад, Armor Ignore. Рядок "0", якщо жодна
# здатність не активована або відсутня персонаж. Це не Integer 0, не ID здібності та не
# підтвердження успішного удару.

SUB Main()
    # Аргументів немає; читається символ поточного клієнта.
    # За відсутності активації друкується рядок 0.

    # Аргументів немає; читається символ поточного клієнта.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає; читається символ поточного клієнта.
- За відсутності активації друкується рядок 0.

### Активувати первинну здатність лише за відсутності активної

```vb
# Активувати первинну здатність лише за відсутності активної
#
# Читає ім'я активованої бойової здатності свого персонажа.
#
# String – англійське ім'я активованої здатності, наприклад, Armor Ignore. Рядок "0", якщо жодна
# здатність не активована або відсутня персонаж. Це не Integer 0, не ID здібності та не
# підтвердження успішного удару.

SUB Main()
    # Порівняння виконується з рядком 0. UsePrimaryAbility викликається окремо.
    # Це запит активації, а чи не доказ успішного удару. Доступність залежить від зброї та правил
    # сервера.

    # Порівняння виконується з рядком 0. UsePrimaryAbility викликається окремо.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порівняння виконується з рядком 0. UsePrimaryAbility викликається окремо.
- Це запит активації, а чи не доказ успішного удару. Доступність залежить від зброї та правил сервера.

### Перетворити ім'я в ID здібності

```vb
# Перетворити ім'я в ID здібності
#
# Читає ім'я активованої бойової здатності свого персонажа.
#
# String – англійське ім'я активованої здатності, наприклад, Armor Ignore. Рядок "0", якщо жодна
# здатність не активована або відсутня персонаж. Це не Integer 0, не ID здібності та не
# підтвердження успішного удару.

SUB Main()
    # GetAbilityID отримує ім'я, повернене getter.
    # Здібності ID не є serial зброї або персонажа. Спочатку виключається відсутність активної
    # спроможності.

    # GetAbilityID отримує ім'я, повернене getter.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetAbilityID отримує ім'я, повернене getter.
- Здібності ID не є serial зброї або персонажа. Спочатку виключається відсутність активної спроможності.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
