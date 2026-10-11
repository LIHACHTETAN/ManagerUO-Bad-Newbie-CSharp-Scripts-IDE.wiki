[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Читає або змінює налаштування постійного бігу поточного профілю ClassicUO.

## Параметри

- `enabled` - `0` відключає постійний біг; будь-яке ненульове значення включає його.

## Повернене значення

Форма без аргументів повертає `1`, якщо налаштування увімкнено, інакше `0`. Форма з аргументом повертає `null`.

## Поведінка

- Значення читається із поточного профілю. Установка змінює `AlwaysRun` та зберігає поточний профіль. Без активного профілю getter повертає `0`, а setter повідомляє про помилку в клієнтський журнал і не змінює настроювання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати налаштування; 1 означає, що постійний біг увімкнено. - Прямий скрипт

**Параметри та порядок виконання:**

- Прочитати налаштування; 1 означає, що постійний біг увімкнено.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Увімкнути постійний біг і зберегти налаштування поточного профілю. - Функція сценарію

**Параметри та порядок виконання:**

- Увімкнути постійний біг і зберегти налаштування поточного профілю.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Вимкнути постійний біг, тільки якщо він зараз увімкнений. - Клас сценарію

**Параметри та порядок виконання:**

- Вимкнути постійний біг, тільки якщо він зараз увімкнений.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
