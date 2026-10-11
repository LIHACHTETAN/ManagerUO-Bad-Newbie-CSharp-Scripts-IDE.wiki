[Українська](API-UO-TicksSpell) · [Русский](RU-API-UO-TicksSpell) · [English](EN-API-UO-TicksSpell) · [Deutsch](DE-API-UO-TicksSpell) · [Français](FR-API-UO-TicksSpell) · [Italiano](IT-API-UO-TicksSpell) · [Español](ES-API-UO-TicksSpell) · [繁體中文](ZH-TW-API-UO-TicksSpell) · [日本語](JA-API-UO-TicksSpell) · [한국어](KO-API-UO-TicksSpell)

# UO.TicksSpell

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.TicksSpell();
```

Читает сохранённую отметку TicksSpell.

## Параметры

Параметров нет.

## Возвращает

int — отметка UO.Timer в десятых долях секунды от старта runtime. 0 — отметка ещё не установлена либо событие было в первую десятую секунды; это не миллисекунды и не календарное время.

## Поведение

- Возвращает поле ticksSpell. Его обновляет успешно принятый Cast/CastAtTarget; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.
- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую отметку TicksSpell.

```csharp
var stamp = UO.TicksSpell();
UO.Print(stamp);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Возвращает поле ticksSpell. Его обновляет успешно принятый Cast/CastAtTarget; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksSpell();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

## Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var before = UO.TicksSpell();
        UO.Wait(250);
        var after = UO.TicksSpell();
        UO.Print(before = after);
        return null;
    }
}
```
