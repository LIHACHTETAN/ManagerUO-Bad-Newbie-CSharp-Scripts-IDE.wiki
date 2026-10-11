[Українська](API-UO-StepQ) · [Русский](RU-API-UO-StepQ) · [English](EN-API-UO-StepQ) · [Deutsch](DE-API-UO-StepQ) · [Français](FR-API-UO-StepQ) · [Italiano](IT-API-UO-StepQ) · [Español](ES-API-UO-StepQ) · [繁體中文](ZH-TW-API-UO-StepQ) · [日本語](JA-API-UO-StepQ) · [한국어](KO-API-UO-StepQ)

# UO.StepQ

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Запрашивает один шаг через очередь; дополнительная форма может ждать освобождения очереди и подтверждения.

## Параметры

- `direction` — Направление 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реализация применяет побитовое &7; используйте 0..7 для ясности.
- `run` — true/1 — запрос бега, false/0 — шаг. Серверные задержки движения сохраняются; это не множитель скорости.
- `timeout` — Необязательный срок ожидания очереди в мс. 0/отрицательное не ждёт освобождения; при waitForAck=true и timeout=0 подтверждение ожидается до 10000 мс. При положительном значении ожидание подтверждения получает отдельный такой же срок.
- `queue` — Необязательный флаг, по умолчанию true. false передаёт forcePacket при запросе шага; не отменяет серверные ограничения и не очищает накопленную очередь.
- `waitForAck` — false/отсутствие — вернуть результат постановки сразу. true — для отправленного шага ждать подтверждения/отказа.

## Возвращает

int без waitForAck: 0..255 — sequence отправленного запроса, включая допустимый 0; 256 — только поворот; -2 — препятствие на клиенте; -1 — общий отказ/полная очередь/отключение/выносливость. С waitForAck=true: 7 — подтверждение, 5 — отказ сервера, 4 — тайм-аут; -1/-2/256 сохраняют предыдущий смысл. Число 7 в форме без ожидания — sequence, а не подтверждение. Проверяйте конкретные числовые коды; if (result) для int в C# недопустимо.

## Поведение

- Одна команда может сначала повернуть персонажа; это не обязательно перемещение на следующую клетку.
- Учитываются moveCheckStamina, moveExitOnDisconnect и moveOpenDoor. Серверный запрет и локальное препятствие различаются.
- Не повторяйте команду в цикле без анализа результата и UO.Wait: очередь движения и скорость сервера ограничены.
- Без ожидания команда не подтверждает изменение позиции. LastStepQUsedDoor показывает попытку открытия двери, не результат шага.
- QueueStep на игровом потоке проверяет игрока, соединение, направление, очередь, темп и локальную проходимость. Перед Player.Walk каждый вызов отдельно фиксирует поколения Confirm/Deny своего sequence и Walker; затем возвращает Result вместе с этим снимком. Step и ожидающий StepControlled проверяют только эту сохранённую пару, а не общие поля следующего запроса; замена игрока/Walker прекращает ожидание общим отказом. Подтверждение другой очередной команды не подтверждает этот шаг. Поворот без перемещения остаётся отдельным случаем.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Получить sequence без ожидания — прямой скрипт

**Параметры и ход выполнения:**

- direction=2 — E, run=false. Два аргумента означают обычную постановку без ожидания подтверждения.
- sequence=0 является допустимым успехом постановки; sequence=256 означает поворот.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Дождаться подтверждения — функция сценария

**Параметры и ход выполнения:**

- direction=4 — S, run=true, timeout=1500 мс. queue=true, waitForAck=true.
- Ожидание места и затем подтверждения может занять до двух интервалов по 1500 мс. 256 требует отдельного учёта поворота.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Отдельно обработать локальную стену — класс сценария

**Параметры и ход выполнения:**

- direction=6 — W, run=false; timeout=0 не ждёт очередь; queue=false запрашивает forcePacket, waitForAck=false.
- ForcePacket не даёт права пройти через стену. При -2 рассчитывайте другой маршрут вместо повторной отправки в ту же клетку.

## Стандартная скорость движения

Минимальный интервал шага: пешком — ходьба 400 мс, бег 200 мс; верхом — ходьба 200 мс, бег 100 мс.

Это стандартные пределы клиента, а не автоматически определённые настройки вашего шарда. Серверные режимы скорости и полёт учитываются отдельно. Таймеры скрипта могут замедлить движение, но не уменьшить эти пределы.

Шаги, маршруты, Follow, управление мышью/клавишами и карта используют общую очередь персонажа. Замена маршрута, поворот или коррекция позиции сервером не отменяют оставшуюся паузу после запроса шага. После задержки нет ускоренной серии для компенсации пропущенных кадров. Ожидание подтверждения, препятствия и плохая связь могут замедлить движение.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
