[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Читает сохранённую последнюю tile-цель.

## Параметры

- `index` — Необязательный int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Вне диапазона — 0. Без индекса возвращается строка всей записи.

## Возвращает

Без аргументов string "graphic X Y Z" с десятичными полями; с index — int одного поля. Отсутствующая/короткая запись дополняется нулями.

## Поведение

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.
- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую последнюю tile-цель.

```csharp
UO.Print(UO.LastTile());
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
