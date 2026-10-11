[Українська](API-UO-IsWaterTile) · [Русский](RU-API-UO-IsWaterTile) · [English](EN-API-UO-IsWaterTile) · [Deutsch](DE-API-UO-IsWaterTile) · [Français](FR-API-UO-IsWaterTile) · [Italiano](IT-API-UO-IsWaterTile) · [Español](ES-API-UO-IsWaterTile) · [繁體中文](ZH-TW-API-UO-IsWaterTile) · [日本語](JA-API-UO-IsWaterTile) · [한국어](KO-API-UO-IsWaterTile)

# UO.IsWaterTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.IsWaterTile(object? arg0, object? arg1);
```

Проверяет признаки клетки по локальным данным карты.

## Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

## Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

## Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```
