[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Move();
```

Читает, есть ли автоматический маршрут или ещё не завершённые шаги персонажа.

## Параметры

Параметров нет.

## Возвращает

int 1 — активен Pathfinder либо в очереди анимации персонажа остаются шаги; 0 — оба отсутствуют или персонаж не загружен. Это не число шагов, не результат достижения предыдущей цели и не признак удержания мыши.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

## Поведение

- Команда только читает состояние. При ненулевом результате обновляется совместимый таймер TicksAnim. Учитываются и шаги, запрошенные мышью/клавишами, пока они остаются в очереди.
- Для остановки автоматического маршрута используйте MoverStop. MoveOff управляет другими, клавишными шагами.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Показать состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- 0 не доказывает, что цель достигнута: маршрут мог быть отменён.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2. Ограниченно дождаться остановки — функция сценария

**Параметры и ход выполнения:**

- 100 ожиданий по 50 мс задают приблизительный предел 5 секунд.
- Выполнение этой проверки само не запускает и не останавливает движение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Остановить активный маршрут — класс сценария

**Параметры и ход выполнения:**

- Move() проверяет активность, MoverStop() снимает маршрут.
- Уже отправленные пакеты могут ещё подтверждаться сервером.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
