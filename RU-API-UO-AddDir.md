[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddDir(object? arg0);
```

## Параметры

- `directions` — строка, сохраняемая в legacy-списке. Смысл и формат значения зависят от совместимого скрипта, который его использует.

## Возвращает

`void`. Добавленная запись не является подтверждением движения.

## Поведение

- Значение добавляется в список `AddDir` текущего состояния runtime. Сам вызов не передаёт пакет движения, не двигает персонажа и не имеет документированного публичного getter для чтения этого списка.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Сохранить направление как совместимую legacy-запись, не двигая персонажа. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить направление как совместимую legacy-запись, не двигая персонажа.

```csharp
UO.AddDir("E");
```

### 2. Передать значение из переменной в legacy-список AddDir. — функция сценария

**Параметры и ход выполнения:**

- Передать значение из переменной в legacy-список AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3. Каждый вызов добавляет ещё одну строковую запись в состояние runtime. — класс сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет ещё одну строковую запись в состояние runtime.
- Вспомогательная процедура также не отправляет команду движения.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
