[Українська](API-UO-ClearFigures) · [Русский](RU-API-UO-ClearFigures) · [English](EN-API-UO-ClearFigures) · [Deutsch](DE-API-UO-ClearFigures) · [Français](FR-API-UO-ClearFigures) · [Italiano](IT-API-UO-ClearFigures) · [Español](ES-API-UO-ClearFigures) · [繁體中文](ZH-TW-API-UO-ClearFigures) · [日本語](JA-API-UO-ClearFigures) · [한국어](KO-API-UO-ClearFigures)

# UO.ClearFigures

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearFigures();
```

Удаляет все пользовательские фигуры карты и их записи runtime.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Очищает WorldMapGump.ClearYokoMapFigures и state.MapFigures. Базовая карта и UserStatics не изменяются.
- ClearYokoMapFigures очищает статическую коллекцию WorldMapGump в процессе, затем команда очищает MapFigures своего runtime state. Эта область очистки определяется общей клиентской коллекцией, а не только именем вызывающего скрипта.
- Обычные пользовательские метки карты (userMarkers.usr) сохраняются.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все пользовательские фигуры карты и их записи runtime.

```csharp
UO.ClearFigures();
```

### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```
