[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Timer();
```

Читает время работы текущего runtime в десятых долях секунды. Подходит для собственных задержек и отметок действий.

## Параметры

Параметров нет.

## Возвращает

int 0..2147483647; единица — 100 мс. При 399 мс вернётся 3. Это показание часов, а не true/false и не остаток перезарядки.

## Поведение

- Параметров нет, форм с аргументами нет. Пустые скобки только читают время: вызов не ждёт, не запускает таймер и не отправляет пакеты в игру.
- Начало отсчёта принадлежит этому экземпляру runtime. Новая запущенная процедура может получить новые часы; нельзя сравнивать значения разных запусков или сохранять их как абсолютную дату. Во время UO.Wait и паузы скрипта реальное время продолжает идти.
- Дробная часть десятых отбрасывается. Примерно через 2485.5 суток число достигает 2147483647 и остаётся таким, не переполняясь.
- Это ваша задержка, а не серверная перезарядка навыка/заклинания и не подтверждение успеха. Команда не позволяет обходить ограничения сервера на движение, заклинания или скрипты.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Измерить длительность операции — прямой скрипт

**Параметры и ход выполнения:**

- WaitAsync(250) запрашивает 250 мс; фактическая задержка может быть больше. Разность двух отметок делится на 10.0 для получения секунд. Шаг показаний UO.Timer — 100 мс.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Ограничить ожидание уже запрошенного прицела тремя секундами — функция сценария

**Параметры и ход выполнения:**

- Предел 30 задан в единицах этой функции. UO.Wait(50) освобождает выполнение между проверками. UO.Targeting читает наличие прицела; пример не кастует и не выбирает цель. Если прицел не появился, цикл заканчивается.
- Дополнительная проверка верхней границы завершает ожидание даже при остановившемся на пределе int счётчике. Статус прицела читается повторно и может измениться между чтениями.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Собственная функция интервала между попытками — класс сценария

**Параметры и ход выполнения:**

- IntervalPassed(started,current,interval) полностью определена под Main. interval=5 — половина секунды в единицах этих часов. Отрицательный интервал, обратный ход и int на верхней границе дают false; точное достижение интервала даёт true.
- Это ваша задержка, а не серверная перезарядка навыка/заклинания и не подтверждение успеха. Команда не позволяет обходить ограничения сервера на движение, заклинания или скрипты.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
