[Українська](API-UO-UsePrimaryAbility) · [Русский](RU-API-UO-UsePrimaryAbility) · [English](EN-API-UO-UsePrimaryAbility) · [Deutsch](DE-API-UO-UsePrimaryAbility) · [Français](FR-API-UO-UsePrimaryAbility) · [Italiano](IT-API-UO-UsePrimaryAbility) · [Español](ES-API-UO-UsePrimaryAbility) · [繁體中文](ZH-TW-API-UO-UsePrimaryAbility) · [日本語](JA-API-UO-UsePrimaryAbility) · [한국어](KO-API-UO-UsePrimaryAbility)

# UO.UsePrimaryAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.UsePrimaryAbility();
```

Викликає основну здатність зброї.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- UsePrimaryAbility передає GameActions.UsePrimaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
- GameActions перемикає біт вибору здатності 0x80. Вже обрана здатність посилає ID 0 та знімає вибір; інакше очищаються обидва біти вибору, посилається обраний ID, потім локально ставиться його біт. Тому повторний дзвінок може вимкнути здатність. Локальна зміна не означає успішного удару або підтвердження сервера.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Викликає основну здатність зброї.

```csharp
UO.UsePrimaryAbility();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- UsePrimaryAbility передає GameActions.UsePrimaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
