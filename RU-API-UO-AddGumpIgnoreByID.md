[Українська](API-UO-AddGumpIgnoreByID) · [Русский](RU-API-UO-AddGumpIgnoreByID) · [English](EN-API-UO-AddGumpIgnoreByID) · [Deutsch](DE-API-UO-AddGumpIgnoreByID) · [Français](FR-API-UO-AddGumpIgnoreByID) · [Italiano](IT-API-UO-AddGumpIgnoreByID) · [Español](ES-API-UO-AddGumpIgnoreByID) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreByID) · [日本語](JA-API-UO-AddGumpIgnoreByID) · [한국어](KO-API-UO-AddGumpIgnoreByID)

# UO.AddGumpIgnoreByID

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.

## Параметры

- `ID` — числовой ID gump, который возвращает `UO.GetGumpInfo`.

## Возвращает

`void`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

## Поведение

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Исключить gump с ID 123 из результата UO.GetGumpInfo. — прямой скрипт

**Параметры и ход выполнения:**

- Исключить gump с ID 123 из результата UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

### 2. Хранить ID в переменной, прежде чем добавить исключение. — функция сценария

**Параметры и ход выполнения:**

- Хранить ID в переменной, прежде чем добавить исключение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

### 3. Добавить несколько ID; каждое исключение действует на GetGumpInfo. — класс сценария

**Параметры и ход выполнения:**

- Добавить несколько ID; каждое исключение действует на GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```
