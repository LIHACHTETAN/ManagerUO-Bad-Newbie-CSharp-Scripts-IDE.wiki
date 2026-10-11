[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.ConnectedTime();
```

Возвращает календарную отметку последнего успешного входа персонажа в мир. Помогает понять, изменилось ли подключение за время ожидания или паузы, прежде чем продолжать прежнюю задачу.

## Параметры

Параметров нет.

## Возвращает

double: число дней от 1899-12-30, дробная часть — время суток (OLE Automation date). 0 означает, что этот владелец сеанса ещё не входил в мир. После отключения последняя отметка входа сохраняется. Это не bool и не длительность в секундах.

## Поведение

- Аргументов нет. История общая для скриптов одного владельца сеанса: поздний запуск, пауза и закрытие IDE не меняют отметки. Новый процесс сеанса начинает новую историю; это не журнал всех подключений.
- Неудачная попытка входа без появления персонажа в мире не считается успешным подключением. Повторные проверки офлайн не меняют время отключения. Для текущего состояния используйте UO.Connected(), а не ненулевую дату.
- Отметки берутся по локальным часам компьютера. Разность, умноженная на 86400, даёт календарные секунды; изменение часов/часового пояса может исказить результат. Для таймаутов используйте монотонный Timer(). Отдельные вызовы не образуют атомарный снимок; одинаковая отметка не является уникальным ID подключения.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Запросить самый первый вход — прямой скрипт

**Параметры и ход выполнения:**

- 0 проверяет отсутствие входов именно в этом процессе. Connect использует сохранённый профиль и лишь запрашивает вход. Этот пример намеренно не восстанавливает уже завершённое подключение.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Сбросить ожидаемую цель после нового входа — функция сценария

**Параметры и ход выполнения:**

- 30.0 — бюджет наблюдения в секундах Timer; 250 — интервал UO.Wait в мс. После изменения отметки входа CancelWaitTarget очищает прежнюю отложенную цель. При отсутствии нового входа цикл заканчивается без этого действия.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Проверить подключение перед продолжением — класс сценария

**Параметры и ход выполнения:**

- SameConnection(login) возвращает bool. Сохраняем отметку, ждём 500 мс, затем запрещаем продолжение при отсутствии связи или смене входа. Это повторная проверка, а не гарантия будущей доступности сервера.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
