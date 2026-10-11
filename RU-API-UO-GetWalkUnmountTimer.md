[Українська](API-UO-GetWalkUnmountTimer) · [Русский](RU-API-UO-GetWalkUnmountTimer) · [English](EN-API-UO-GetWalkUnmountTimer) · [Deutsch](DE-API-UO-GetWalkUnmountTimer) · [Français](FR-API-UO-GetWalkUnmountTimer) · [Italiano](IT-API-UO-GetWalkUnmountTimer) · [Español](ES-API-UO-GetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-GetWalkUnmountTimer) · [日本語](JA-API-UO-GetWalkUnmountTimer) · [한국어](KO-API-UO-GetWalkUnmountTimer)

# UO.GetWalkUnmountTimer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

## Параметры

Параметров нет.

## Возвращает

int от 400 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 400. Это число времени, не true/false, не ID и не количество пройденных клеток.

## Поведение

- Настройка относится к режиму ходьбы пешком. Стандартное и минимально разрешённое значение — 400 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetWalkUnmountTimer() вызывается без аргументов. delayMs — интервал именно ходьбы пешком; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 400 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
