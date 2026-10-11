[Українська](API-UO-WaitGumpEntry) · [Русский](RU-API-UO-WaitGumpEntry) · [English](EN-API-UO-WaitGumpEntry) · [Deutsch](DE-API-UO-WaitGumpEntry) · [Français](FR-API-UO-WaitGumpEntry) · [Italiano](IT-API-UO-WaitGumpEntry) · [Español](ES-API-UO-WaitGumpEntry) · [繁體中文](ZH-TW-API-UO-WaitGumpEntry) · [日本語](JA-API-UO-WaitGumpEntry) · [한국어](KO-API-UO-WaitGumpEntry)

# UO.WaitGumpEntry

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Змінює до трьох полів текстовогоцентру у поточного gump.

## Параметри

- `index` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index2` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index3` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `state` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "textentry", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.
- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює до трьох полів текстовогоцентру у поточного gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "textentry", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
