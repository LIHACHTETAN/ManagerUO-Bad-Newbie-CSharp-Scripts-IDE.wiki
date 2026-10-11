[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Connect();
```

Запитує підключення або перепідключення клієнтської сесії.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- У менеджерській сесії викликає SessionControl.RequestConnect. У самостійному клієнті активне/підготовлюване з'єднання залишає без змін.
- Для GameScene планує збережене перепідключення, щоб не змінювати scene під час її Update. У LoginScene використовує поточний обліковий запис та збережений пароль, включає Reconnect і викликає Connect із запам'ятованим shard/character навіть при вимкненому автоматичному reconnect.
- Команда не чекає на вход у світ. Перевіряйте UO.Connected після окремого очікування, якщо подальші дії потребують з'єднання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Підключитися – прямий скрипт

**Параметри та порядок виконання:**

- Виклик лише ініціює підключення.

```csharp
UO.Connect();
```

### 2. Підключитися за відсутності з'єднання — функція сценарію

**Параметри та порядок виконання:**

- Перевірка може уникнути повторного запиту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити стан пізніше - клас сценарію

**Параметри та порядок виконання:**

- Очікування 1000 мс не гарантує вхід; висновок показує фактичний поточний прапор.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
