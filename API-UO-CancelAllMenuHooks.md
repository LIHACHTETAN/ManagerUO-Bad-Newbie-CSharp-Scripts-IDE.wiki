[Українська](API-UO-CancelAllMenuHooks) · [Русский](RU-API-UO-CancelAllMenuHooks) · [English](EN-API-UO-CancelAllMenuHooks) · [Deutsch](DE-API-UO-CancelAllMenuHooks) · [Français](FR-API-UO-CancelAllMenuHooks) · [Italiano](IT-API-UO-CancelAllMenuHooks) · [Español](ES-API-UO-CancelAllMenuHooks) · [繁體中文](ZH-TW-API-UO-CancelAllMenuHooks) · [日本語](JA-API-UO-CancelAllMenuHooks) · [한국어](KO-API-UO-CancelAllMenuHooks)

# UO.CancelAllMenuHooks

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.CancelAllMenuHooks();
```

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Викликає ClearMenuHooks менеджера. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього служить CloseMenu.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зняти всі hooks - прямий скрипт

**Параметри та порядок виконання:**

- Видалення відноситься до всього набору menu hooks клієнта.

```csharp
UO.CancelAllMenuHooks();
```

### 2. Обмежити дію AutoMenu - функція сценарію

**Параметри та порядок виконання:**

- Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

### 3. Зупинити автоматичний вибір та закрити меню – клас сценарію

**Параметри та порядок виконання:**

- Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```
