[Українська](API-UO-PartyMembersList) · [Русский](RU-API-UO-PartyMembersList) · [English](EN-API-UO-PartyMembersList) · [Deutsch](DE-API-UO-PartyMembersList) · [Français](FR-API-UO-PartyMembersList) · [Italiano](IT-API-UO-PartyMembersList) · [Español](ES-API-UO-PartyMembersList) · [繁體中文](ZH-TW-API-UO-PartyMembersList) · [日本語](JA-API-UO-PartyMembersList) · [한국어](KO-API-UO-PartyMembersList)

# UO.PartyMembersList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.PartyMembersList();
```

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

## Параметри

Параметрів немає.

## Повернене значення

Array int serial учасників із локального Party.Members. Порожні записи/Serial=0 виключаються. Масив може бути порожнім.

## Поведінка

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
