[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Регистрирует одноразовый выбор пункта контекстного меню.

## Параметры

- `MenuID` — Serial объекта меню, приводится к uint; 0 подходит любому serial. Это не server gump ID.
- `EntryNumber` — Нулевой индекс пункта; отрицательное значение выключает ожидающий context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.
- Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Регистрирует одноразовый выбор пункта контекстного меню.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
