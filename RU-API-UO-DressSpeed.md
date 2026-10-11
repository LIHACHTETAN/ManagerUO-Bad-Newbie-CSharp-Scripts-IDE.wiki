[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.

## Параметры

- `value` — Необязательные миллисекунды. Без аргумента — чтение; с аргументом значение ограничивается 10..10000. Исходное значение runtime может быть 0, если задержка ещё не задавалась; записать 0 через эту команду нельзя.

## Возвращает

Без аргумента: int, текущие миллисекунды. С аргументом: null, возвращаемого значения нет; затем отдельно прочитайте UO.DressSpeed(). Это не bool.

## Поведение

- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- [UO.EquipItems](RU-API-UO-EquipItems) · [UO.UnequipItems](RU-API-UO-UnequipItems) · [UO.DressSpeed](RU-API-UO-DressSpeed) · [UO.DropDelay](RU-API-UO-DropDelay) · [UO.ObjAtLayerEx](RU-API-UO-ObjAtLayerEx)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. DressSpeed — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Прочитать текущую паузу и выбрать минимум для следующего набора; 0 означает ещё не заданную задержку.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — функция сценария

**Параметры и ход выполнения:**

- Задать 350 мс и отдельно проверить сохранённое значение. Присваивать результат setter переменной нельзя: setter возвращает Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed — 3 — класс сценария

**Параметры и ход выполнения:**

- ConfigureDressDelay принимает настройку скрипта. 15000 ограничивается до 10000 мс; помощник возвращает реально сохранённые миллисекунды.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
