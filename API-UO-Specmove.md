[Українська](API-UO-Specmove) · [Русский](RU-API-UO-Specmove) · [English](EN-API-UO-Specmove) · [Deutsch](DE-API-UO-Specmove) · [Français](FR-API-UO-Specmove) · [Italiano](IT-API-UO-Specmove) · [Español](ES-API-UO-Specmove) · [繁體中文](ZH-TW-API-UO-Specmove) · [日本語](JA-API-UO-Specmove) · [한국어](KO-API-UO-Specmove)

# UO.Specmove

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Specmove(object? arg0);
void UO.Specmove(object? arg0, object? arg1);
```

Передає один крок кроку безпосередньо bridge.

## Параметри

- `direction` — int; напрямок & 7 daët 0..7 N, NE,E, SE,S, SW,W, NW.
- `running` — Необов'язковий Числовий прапор int: 0/відсутність — ходьба, ненульове — біг.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає bridge.Step(direction & 7, running != 0) і відкидає весь код результату 0/2/3/4/5/7; назовні повертається void. Це один крок/поворот, не маршрут. Очікування всередині Step до 10000 мс зберігається, але скрипт не отримує коду підтвердження, відмови або тайм-ауту.
- Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor з UO.Step. Сам bridge/Player.Walk та сервер все одно перевіряють рух.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Передає один крок кроку безпосередньо bridge.

```csharp
UO.Specmove(0);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає bridge.Step(direction&7,running!=0), потім відкидає повертається 1/0. Це один крок, не шлях до координати.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Specmove(2, 1);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor з UO.Step. Сам bridge/Player.Walk та сервер все одно перевіряють рух.

## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```
