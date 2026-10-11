[Українська](API-UO-TargetPresent) · [Русский](RU-API-UO-TargetPresent) · [English](EN-API-UO-TargetPresent) · [Deutsch](DE-API-UO-TargetPresent) · [Français](FR-API-UO-TargetPresent) · [Italiano](IT-API-UO-TargetPresent) · [Español](ES-API-UO-TargetPresent) · [繁體中文](ZH-TW-API-UO-TargetPresent) · [日本語](JA-API-UO-TargetPresent) · [한국어](KO-API-UO-TargetPresent)

# UO.TargetPresent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.TargetPresent();
```

Перевіряє наявність активного курсора вибору мети клієнта.

## Параметри

Параметрів немає.

## Повернене значення

int 1 — TargetManager.IsTargeting встановлений; 0 — активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Читає стан один раз; не чекає появи курсору.
- Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

### 2. Скасувати відкритий курсор – функція сценарію

**Параметри та порядок виконання:**

- Умову перевіряє активний курсор.
- CancelTarget у цьому клієнті також очищає підготовлені відповіді.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Після запиту ігрової дії клас сценарію

**Параметри та порядок виконання:**

- UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
- TargetToObject відповідає лише на активний серверний target; при тайм-ауті гілка не виконується.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
