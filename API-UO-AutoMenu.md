[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Реєструє постійний menu hook: з появою серверного меню з підписом клієнт вибирає відповідний пункт. Виклик не відкриває меню і не чекає на нього синхронно.

## Параметри

- `prompt` — підстроювання заголовка серверного меню.
- `choice` — підстроювання підпису пункту меню.

## Повернене значення

`void`. Виклик лише реєструє hook і не повідомляє, чи знайдено меню чи успішно вибрано пункт.

## Поведінка

- Під час кожного оновлення клієнта hook шукає ще не закрите серверне меню, заголовок якого містить `prompt`. Якщо знайдено пункт, підпис якого містить `choice`, клієнт вибирає його. Hook залишається зареєстрованим після вибору, тому спрацює й на наступних відповідних меню. Видалити hooks можна через `UO.CancelMenu()`.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очікувати меню із заголовком "Choose material" та вибирати пункт із текстом "Copper". - Прямий скрипт

**Параметри та порядок виконання:**

- Очікувати меню із заголовком "Choose material" та вибирати пункт із текстом "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Підрядки порівнюються без урахування регістру; hook діє і наступні збіглися меню. - Функція сценарію

**Параметри та порядок виконання:**

- Підрядки порівнюються без урахування регістру; hook діє і наступні збіглися меню.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Зареєструвати hook на час цієї задачі, потім видалити всі hooks цього клієнта. - Клас сценарію

**Параметри та порядок виконання:**

- Зареєструвати hook на час цієї задачі, потім видалити всі hooks цього клієнта.
- Інші дії скрипту можуть виконуватися до появи меню.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
