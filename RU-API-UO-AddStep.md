[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddStep(object? arg0);
```

## Параметры

- `directions` — значение, которое runtime преобразует в текст и добавляет в compatibility-список `AddStep`. Направление само по себе не интерпретируется.

## Возвращает

`void`. Вызов не возвращает значение и не подтверждает перемещение.

## Поведение

- Каждый вызов добавляет строковое представление аргумента в список `AddStep` текущего состояния runtime. Эта legacy-запись не отправляет команду движения и не имеет публичного getter в текущей реализации.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Записать значение в legacy-список; персонаж не перемещается. — прямой скрипт

**Параметры и ход выполнения:**

- Записать значение в legacy-список; персонаж не перемещается.

```csharp
UO.AddStep(2);
```

### 2. Передать текстовое значение: оно сохраняется как запись, а не выполняется как направление. — функция сценария

**Параметры и ход выполнения:**

- Передать текстовое значение: оно сохраняется как запись, а не выполняется как направление.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3. Каждый вызов добавляет отдельную запись в AddStep текущего runtime. — класс сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет отдельную запись в AddStep текущего runtime.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
