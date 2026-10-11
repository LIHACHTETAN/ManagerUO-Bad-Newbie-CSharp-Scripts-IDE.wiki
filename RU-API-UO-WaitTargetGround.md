[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

## Параметры

- `type` — Graphic/type int, hex-строка либо установленный именованный type. Это не serial предмета.
- `color` — Необязательный int hue; по умолчанию -1 — любой цвет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Область: ground/container selector 1 без рекурсивного поиска. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.
- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Область: ground/container selector 1 без рекурсивного поиска. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
