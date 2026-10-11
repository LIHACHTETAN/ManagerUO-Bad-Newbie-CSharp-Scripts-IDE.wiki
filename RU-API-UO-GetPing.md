[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

Читает задержку ответа игрового сервера. Без аргумента использует последнее измерение; с тайм-аутом запрашивает свежий ответ.

## Параметры

- `timeout` — timeout / timeoutMS — время ожидания одной попытки в миллисекундах, преобразуется в int. Отрицательное значение ограничивается нулём. При 0 запрос может быть отправлен, но ожидания ответа нет; это не бесконечный тайм-аут.

## Возвращает

int, миллисекунды. Значение >= 0 — измерение; 0 мс тоже допустимы. -1 — измерения нет: для формы с аргументом запрос не выполнен или ответ не получен вовремя. Это НЕ bool; нельзя считать 0 неудачей, а -1 успехом.

## Поведение

- GetPing() ничего не отправляет и немедленно читает последнее ServerPing. Старое значение само по себе не доказывает, что связь сейчас исправна. Это последнее серверное echo-измерение, а не сглаженный/резервный TCP ping индикатора и не ICMP Ping(host). GetPing(timeout) ждёт новый ответ и затем читает последнее серверное измерение.
- Ожидание задерживает вызывающий скрипт, а не подтверждает игровое действие. Команда не переподключается и не меняет настройки сети. Сервер может не отвечать на echo: неудача сама по себе не доказывает разрыв связи. Срок зависит также от планирования потоков; не вызывайте активную проверку на каждом кадре. Остановка скрипта прерывает ожидание.
- [UO.GetPing](RU-API-UO-GetPing) · [UO.CheckLag](RU-API-UO-CheckLag) · [UO.IsOnline](RU-API-UO-IsOnline)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. GetPing — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Чтение кэша без нового сетевого запроса. Пример выбирает 50 или 200 мс ожидания самого скрипта при пороге 250 мс. Неизвестное измерение обрабатывается отдельно. Эти числа — пример настройки, не универсальное ограничение сервера.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GetPing — 2 — функция сценария

**Параметры и ход выполнения:**

- 1000 — максимум ожидания свежего ответа в миллисекундах. При -1 процедура заканчивается. При успешном измерении запрашивается Hiding; ответ echo не доказывает успешное применение навыка.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetPing — 3 — класс сценария

**Параметры и ход выполнения:**

- MeanPing(samples, timeoutMs) показана полностью: 3 попытки по 500 мс; неудачные измерения исключаются из среднего. При отсутствии успешных возвращается -1. samples ограничено 1–10; UO.Wait(100) между попытками уменьшает частоту запросов.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
