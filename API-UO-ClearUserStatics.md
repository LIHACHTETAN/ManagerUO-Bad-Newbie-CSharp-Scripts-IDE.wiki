[Українська](API-UO-ClearUserStatics) · [Русский](RU-API-UO-ClearUserStatics) · [English](EN-API-UO-ClearUserStatics) · [Deutsch](DE-API-UO-ClearUserStatics) · [Français](FR-API-UO-ClearUserStatics) · [Italiano](IT-API-UO-ClearUserStatics) · [Español](ES-API-UO-ClearUserStatics) · [繁體中文](ZH-TW-API-UO-ClearUserStatics) · [日本語](JA-API-UO-ClearUserStatics) · [한국어](KO-API-UO-ClearUserStatics)

# UO.ClearUserStatics

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearUserStatics();
```

Видаляє всі власні static записи runtime і локальні статичні об'єкти менеджера.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- State.UserStatics та менеджерські об'єкти очищаються. Завантажені файли картки та реальні серверні предмети не видаляються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє всі власні static записи runtime і локальні статичні об'єкти менеджера.

```csharp
UO.ClearUserStatics();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Додати локальний статик на поточній клітці, потім видалити всі користувацькі статики.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```
