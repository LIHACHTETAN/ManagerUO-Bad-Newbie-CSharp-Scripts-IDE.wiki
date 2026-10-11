[Українська](API-UO-CloseMenu) · [Русский](RU-API-UO-CloseMenu) · [English](EN-API-UO-CloseMenu) · [Deutsch](DE-API-UO-CloseMenu) · [Français](FR-API-UO-CloseMenu) · [Italiano](IT-API-UO-CloseMenu) · [Español](ES-API-UO-CloseMenu) · [繁體中文](ZH-TW-API-UO-CloseMenu) · [日本語](JA-API-UO-CloseMenu) · [한국어](KO-API-UO-CloseMenu)

# UO.CloseMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.CloseMenu();
```

Скасує всі активні старі серверні меню через CancelForYoko.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Перебирає знімок ServerMenus та скасовує кожну модель. Не видаляє автоматичні menu hooks та не закриває довільні gump/interface вікна.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Скасувати відкриті меню – прямий скрипт

**Параметри та порядок виконання:**

- Скасування стосується старих MenuGump/серверних меню.

```csharp
UO.CloseMenu();
```

### 2. Видалити hooks та скасувати меню – функція сценарію

**Параметри та порядок виконання:**

- Набір автоматичного вибору та відкриті меню обробляються окремими командами.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

### 3. Скасувати після перегляду – клас сценарію

**Параметри та порядок виконання:**

- Знімок списку зберігається в items навіть після скасування меню.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
