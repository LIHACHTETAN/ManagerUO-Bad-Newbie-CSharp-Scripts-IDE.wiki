[Українська](API-UO-moveBetweenTwoCorners) · [Русский](RU-API-UO-moveBetweenTwoCorners) · [English](EN-API-UO-moveBetweenTwoCorners) · [Deutsch](DE-API-UO-moveBetweenTwoCorners) · [Français](FR-API-UO-moveBetweenTwoCorners) · [Italiano](IT-API-UO-moveBetweenTwoCorners) · [Español](ES-API-UO-moveBetweenTwoCorners) · [繁體中文](ZH-TW-API-UO-moveBetweenTwoCorners) · [日本語](JA-API-UO-moveBetweenTwoCorners) · [한국어](KO-API-UO-moveBetweenTwoCorners)

# UO.moveBetweenTwoCorners

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? arg0);
```

Разрешение диагонали при двух заблокированных боковых клетках.

## Параметры

- `value` — Необязательное новое значение. 0 запрещает, ненулевое становится 1. Сервер может отвергнуть такой проход независимо от клиентской настройки.

## Возвращает

int — текущее сохранённое значение. Без аргумента только читает; с аргументом возвращает значение после применения правил выше. Это настройка, не результат движения.

## Поведение

- Настройка хранится в состоянии runtime и используется соответствующими командами при запуске; изменение не переписывает уже построенный путь автоматически.
- Возврат исходного значения показан для обычного завершения. После аварийной остановки следующие строки восстановления не выполняются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет, состояние не меняется.
- value — числовое значение этой настройки.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

### 2. Установить явное значение — функция сценария

**Параметры и ход выполнения:**

- value=0. 0 запрещает, ненулевое становится 1. Сервер может отвергнуть такой проход независимо от клиентской настройки.
- applied показывает сохранённое значение, а не успешное достижение цели.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Применить на один участок скрипта — класс сценария

**Параметры и ход выполнения:**

- previous хранит исходную настройку; NewMoveXY ограничен 3000 мс.
- Последняя команда восстанавливает настройку после обычного возврата движения.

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
