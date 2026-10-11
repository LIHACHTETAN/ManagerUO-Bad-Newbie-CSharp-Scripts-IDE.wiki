[Українська](API-UO-CloseMenu) · [Русский](RU-API-UO-CloseMenu) · [English](EN-API-UO-CloseMenu) · [Deutsch](DE-API-UO-CloseMenu) · [Français](FR-API-UO-CloseMenu) · [Italiano](IT-API-UO-CloseMenu) · [Español](ES-API-UO-CloseMenu) · [繁體中文](ZH-TW-API-UO-CloseMenu) · [日本語](JA-API-UO-CloseMenu) · [한국어](KO-API-UO-CloseMenu)

# UO.CloseMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.CloseMenu();
```

Отменяет все активные старые серверные меню через CancelForYoko.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Перебирает снимок ServerMenus и отменяет каждую модель. Не удаляет автоматические menu hooks и не закрывает произвольные gump/interface окна.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Отменить открытые меню — прямой скрипт

**Параметры и ход выполнения:**

- Отмена относится к старым MenuGump/серверным меню.

```csharp
UO.CloseMenu();
```

### 2. Удалить hooks и отменить меню — функция сценария

**Параметры и ход выполнения:**

- Набор автоматического выбора и открытые меню обрабатываются отдельными командами.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

### 3. Отменить после просмотра — класс сценария

**Параметры и ход выполнения:**

- Снимок списка сохраняется в items даже после отмены меню.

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
