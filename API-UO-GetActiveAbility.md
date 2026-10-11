[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetActiveAbility();
```

Читає ім'я активованої бойової здатності свого персонажа.

## Параметри

Параметрів немає.

## Повернене значення

string - англійське ім'я активованої здібності, наприклад Armor Ignore. Рядок "0", якщо жодна здатність не активована або персонаж відсутня. Це не int 0, не ID здібності та не підтвердження успішного удару.

## Поведінка

- Читаються прапори PrimaryAbility/SecondaryAbility поточного персонажа. Якщо обидва активні, вибирається первинна здатність. Прапор активності виключається із номера перед пошуком імені.
- Дані читаються локально; сам getter не активує здатність і не витрачає ману. Після атаки сервер може зняти активацію.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати активну здатність – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; читається символ поточного клієнта.
- За відсутності активації друкується рядок 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Активувати первинну здатність лише за відсутності активної – функція сценарію

**Параметри та порядок виконання:**

- Порівняння виконується з рядком 0. UsePrimaryAbility викликається окремо.
- Це запит активації, а чи не доказ успішного удару. Доступність залежить від зброї та правил сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перетворити ім'я на ID здібності — клас сценарію

**Параметри та порядок виконання:**

- GetAbilityID отримує ім'я, повернене getter.
- ID здібності не є serial зброї чи персонажа. Спочатку виключається відсутність активної спроможності.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
