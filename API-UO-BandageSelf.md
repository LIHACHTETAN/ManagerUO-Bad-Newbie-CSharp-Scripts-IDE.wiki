[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.BandageSelf();
```

Ставить персонажа як UO.Wait-target і використовує на собі бинт типу `0x0E21`, вибраний з рюкзака. Операція надсилається клієнтом і виконується сервером асинхронно.

## Параметри

Параметрів немає.

## Повернене значення

`void`. Метод не повертає статус лікування та не чекає завершення бинтування.

## Поведінка

- Runtime ставить мету `Self`, потім шукає в рюкзаку найближчий відповідний предмет типу `0x0E21` з будь-яким hue і використовує його. Якщо бинт не знайдено, пошук повідомляє про це системний журнал; результат пошуку не повертається скрипту, що викликає. Можливість та результат лікування залежать від серверного стану персонажа.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Одноразово використати знайдений у рюкзаку бинт на собі. - Прямий скрипт

**Параметри та порядок виконання:**

- Одноразово використати знайдений у рюкзаку бинт на собі.

```csharp
UO.BandageSelf();
```

### 2. Спочатку перевірити з'єднання, потім відправити дію; виклик не чекає на закінчення лікування. - Функція сценарію

**Параметри та порядок виконання:**

- Спочатку перевірити з'єднання, потім відправити дію; виклик не чекає на закінчення лікування.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура тільки надсилає використання бинта і не повідомляє про успіх лікування. - Клас сценарію

**Параметри та порядок виконання:**

- Процедура тільки надсилає використання бинта і не повідомляє про успіх лікування.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
