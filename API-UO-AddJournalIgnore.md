[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Додає локальний фільтр для записів ігрового журналу ClassicUO.

## Параметри

- `Convert.ToString` - непустий текстовий фрагмент для пошуку в тексті запису журналу.

## Повернене значення

`void`. Команда не повертає кількість збігів.

## Поведінка

- Текст обрізається з обох боків; порожній рядок не додається. Під час перевірки запису пошук підрядка виконується без урахування регістру. Збіг записується локально в журналі клієнта; сервер не одержує фільтр. `UO.ClearJournalIgnore()` очищає всі додані текстові фільтри. Вже відображені записи не відновлюються під час очищення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Приховувати нові записи, які містять фразу. - Прямий скрипт

**Параметри та порядок виконання:**

- Приховувати нові записи, які містять фразу.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. Фільтр шукає підрядок без урахування регістру. - Функція сценарію

**Параметри та порядок виконання:**

- Фільтр шукає підрядок без урахування регістру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Кілька дзвінків додають незалежні текстові фільтри. - Клас сценарію

**Параметри та порядок виконання:**

- Кілька дзвінків додають незалежні текстові фільтри.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
