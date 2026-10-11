[Українська](API-UO-MoveOff) · [Русский](RU-API-UO-MoveOff) · [English](EN-API-UO-MoveOff) · [Deutsch](DE-API-UO-MoveOff) · [Français](FR-API-UO-MoveOff) · [Italiano](IT-API-UO-MoveOff) · [Español](ES-API-UO-MoveOff) · [繁體中文](ZH-TW-API-UO-MoveOff) · [日本語](JA-API-UO-MoveOff) · [한국어](KO-API-UO-MoveOff)

# UO.MoveOff

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.MoveOff();
```

Запрещает совместимые клавишные шаги PMove.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

## Поведение

- Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: NewMoveXY, MoveXYZ, Step и мышь не управляются этим флагом.
- MoveOff не останавливает уже работающий Pathfinder; для него нужна MoverStop.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Изменить разрешение клавишных шагов — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- Изменяется флаг PMove, без возвращаемого значения.

```csharp
UO.MoveOff();
```

### 2. Явно разрешить следующий PMove — функция сценария

**Параметры и ход выполнения:**

- MoveOn включает клавишные шаги перед PMove; MoveOff выключает после его обычного завершения.
- Это последовательные команды; выключенный флаг не является аварийной остановкой всех процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3. Выключить шаги и отдельно снять автоматический маршрут — класс сценария

**Параметры и ход выполнения:**

- Две команды управляют разными механизмами движения.
- Move() читает автоматический маршрут; не считайте его проверкой MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```
