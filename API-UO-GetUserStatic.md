[Українська](API-UO-GetUserStatic) · [Русский](RU-API-UO-GetUserStatic) · [English](EN-API-UO-GetUserStatic) · [Deutsch](DE-API-UO-GetUserStatic) · [Français](FR-API-UO-GetUserStatic) · [Italiano](IT-API-UO-GetUserStatic) · [Español](ES-API-UO-GetUserStatic) · [繁體中文](ZH-TW-API-UO-GetUserStatic) · [日本語](JA-API-UO-GetUserStatic) · [한국어](KO-API-UO-GetUserStatic)

# UO.GetUserStatic

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetUserStatic(object? arg0);
```

Читає збережений користувача static-запис.

## Параметри

- `id` — int ID, отриманий AddUserStatic; не graphic/type і не serial світу.

## Повернене значення

string - збережена серіалізована запис; невідомий ID дає порожній рядок.

## Поведінка

- state.UserStatics.TryGetValue повертає рядок без його розбору. Геометричний запис - "graphic|x|y|z|hue|map"; старі текстові записи можуть бути іншим текстом.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережений користувача static-запис.

```csharp
UO.Print(UO.GetUserStatic(1));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- state.UserStatics.TryGetValue повертає рядок без його розбору. Геометричний запис - "graphic|x|y|z|hue|map"; старі текстові записи можуть бути іншим текстом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
