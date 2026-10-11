[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.UseAbility(object? arg0);
```

Запитує здатність, доступну поточній зброї.

## Параметри

- `abilityName` — Ім'я можливості чи int ID 1..AbilityData.Abilities.Length. Імена нормалізуються: зберігаються лише літери/цифри та порівнюються у верхньому регістрі. Числовий текст означає ID.
- `abilityId` — Ім'я можливості чи int ID 1..AbilityData.Abilities.Length. Імена нормалізуються: зберігаються лише літери/цифри та порівнюються у верхньому регістрі. Числовий текст означає ID.

## Повернене значення

Числовий прапор int: 1 — ID збігся з основною/додатковою здатністю поточного Player і відповідний GameActions викликаний; 0 - немає Player, невідомий ID/ім'я або здатність не належить поточній зброї.

## Поведінка

- Рядкова форма використовує ResolveAbility; числова відразу bridge. UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.
- Це прийняття локального запиту, не підтвердження влучення, витрати mana або активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.
- GameActions перемикає біт вибору здатності 0x80. Вже обрана здатність посилає ID 0 та знімає вибір; інакше очищаються обидва біти вибору, посилається обраний ID, потім локально ставиться його біт. Тому повторний дзвінок може вимкнути здатність. Локальна зміна не означає успішного удару або підтвердження сервера.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує здатність, доступну поточній зброї.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Рядкова форма використовує ResolveAbility; числова відразу bridge. UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це прийняття локального запиту, не підтвердження влучення, витрати mana або активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
