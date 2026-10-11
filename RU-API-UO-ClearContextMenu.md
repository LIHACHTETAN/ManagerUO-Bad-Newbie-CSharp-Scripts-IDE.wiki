[Українська](API-UO-ClearContextMenu) · [Русский](RU-API-UO-ClearContextMenu) · [English](EN-API-UO-ClearContextMenu) · [Deutsch](DE-API-UO-ClearContextMenu) · [Français](FR-API-UO-ClearContextMenu) · [Italiano](IT-API-UO-ClearContextMenu) · [Español](ES-API-UO-ClearContextMenu) · [繁體中文](ZH-TW-API-UO-ClearContextMenu) · [日本語](JA-API-UO-ClearContextMenu) · [한국어](KO-API-UO-ClearContextMenu)

# UO.ClearContextMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearContextMenu();
```

Удаляет текущую локальную модель контекстного меню.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Вызывает Dispose у ServerMenus.Context, если модель есть; новое серверное меню может появиться после следующего запроса. Это не CloseMenu.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет текущую локальную модель контекстного меню.

```csharp
UO.ClearContextMenu();
```

### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снять локальное контекстное меню после чтения снимка.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```
