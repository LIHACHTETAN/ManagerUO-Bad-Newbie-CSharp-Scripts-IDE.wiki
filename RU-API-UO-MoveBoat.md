[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Запрашивает направление и скорость движения лодки.

## Параметры

- `Direction` — int, младшие 3 бита задают направление 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — int, ограничивается до 0..255 и приводится к byte; 0 — запрос остановки. Код протокола, не скорость в клетках/секунду.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.MoveBoat вызывает BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Текущая лодка и право управления определяются клиентом/сервером.
- Не перемещает персонажа по Pathfinder, не ждёт шага и не возвращает координаты лодки. Сервер может отклонить запрос.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает направление и скорость движения лодки.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.MoveBoat вызывает BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Текущая лодка и право управления определяются клиентом/сервером.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не перемещает персонажа по Pathfinder, не ждёт шага и не возвращает координаты лодки. Сервер может отклонить запрос.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
