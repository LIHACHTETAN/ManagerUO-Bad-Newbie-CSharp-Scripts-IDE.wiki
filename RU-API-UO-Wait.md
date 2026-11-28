[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Wait(object? waitTimeMS);
```

Приостанавливает текущий скрипт на заданное число миллисекунд. Полезно между повторными проверками состояния, чтобы скрипт не крутил непрерывный цикл.

## Параметры

- `waitTimeMS` — Целое время в миллисекундах: 1000 = одна секунда. Используйте 0..2147483647. Это не число шагов, не секунды и не таймаут подтверждения сервера.

## Возвращает

void — результата нет. Вызывайте отдельной строкой. Окончание задержки не означает, что предмет переместился, заклинание завершилось или соединение установлено: нужное состояние проверяйте отдельно.

## Поведение

- Ноль не создаёт реальной задержки и не подходит как пауза в быстром цикле. Отрицательное время не означает бесконечность: UO.Wait сводит его к 0; UO.Wait/sleep могут отклонить его при активных callback, а в клиентском мосте без них оно не ждёт. Для переносимого скрипта используйте только неотрицательное время.

## Пример .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1. UO.Wait — 1 — прямой скрипт

**Параметры и ход выполнения:**

- 250 — четверть секунды. Следующая строка выполняется после ожидания; сообщение Delay complete — текст примера, а не возвращённый результат.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — функция сценария

**Параметры и ход выполнения:**

- WaitForOnline полностью объявлена в этом скрипте. Аргумент 20 означает максимум двадцать пауз по 250 мс. Соединение проверяется перед паузами и ещё раз после последней. Помощник возвращает состояние Connected (1/0); сама команда ожидания ничего не возвращает и не подключается к серверу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait — 3 — класс сценария

**Параметры и ход выполнения:**

- Цикл делает ровно три чтения веса. Между чтениями есть две паузы по 500 мс, после последнего паузы нет. Сообщение печатается при первом чтении и при изменении веса. Переменная previous хранит сравниваемое значение, а не настраивает игровой вес.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**Параметры:** `waitTimeMS` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](RU-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](RU-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
