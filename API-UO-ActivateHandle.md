[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ActivateHandle();
```

Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план. Аргументів та результату немає. Це команда керування вікном, а не застосування предмета, навички чи мети; фактичний фокус залежить від віконної системи.

## Параметри

Параметрів немає.

## Повернене значення

`void`. Виклик лише запитує активацію вікна; він не підтверджує, що віконна система перевела його на передній план.

## Поведінка

- Клієнт піднімає вікно ігрового представлення через SDL. Команда не надсилає ігровий пакет і не виконує дії у світі. Згорнуте вікно або обмеження віконної системи можуть завадити фактичному фокусу.
- RequireGameView вимагає Client.Game. Якщо графічне вікно ClassicUO не відкрито, bridge викидає InvalidOperationException. SDL_RaiseWindow запитує підняття існуючого вікна; рішення про фокус залишається у віконної системи.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Запросити виведення вікна клієнта на передній план. - Прямий скрипт

**Параметри та порядок виконання:**

- Запросити виведення вікна клієнта на передній план.

```csharp
UO.ActivateHandle();
```

### 2. Не вимагати фокус вікна до підключення до гри. - Функція сценарію

**Параметри та порядок виконання:**

- Не вимагати фокус вікна до підключення до гри.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Обернути дію вікном у процедуру, що повторно використовується. - Клас сценарію

**Параметри та порядок виконання:**

- Обернути дію вікном у процедуру, що повторно використовується.
- Виконати запит за допомогою допоміжної процедури.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```
