[Українська](API-UO-AddGumpIgnoreBySerial) · [Русский](RU-API-UO-AddGumpIgnoreBySerial) · [English](EN-API-UO-AddGumpIgnoreBySerial) · [Deutsch](DE-API-UO-AddGumpIgnoreBySerial) · [Français](FR-API-UO-AddGumpIgnoreBySerial) · [Italiano](IT-API-UO-AddGumpIgnoreBySerial) · [Español](ES-API-UO-AddGumpIgnoreBySerial) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [日本語](JA-API-UO-AddGumpIgnoreBySerial) · [한국어](KO-API-UO-AddGumpIgnoreBySerial)

# UO.AddGumpIgnoreBySerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.

## Параметры

- `Serial` — числовой serial gump, который возвращает `UO.GetGumpInfo`.

## Возвращает

`void`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.

## Поведение

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Исключить gump с serial 1073741824 из результата UO.GetGumpInfo. — прямой скрипт

**Параметры и ход выполнения:**

- Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

### 2. Передать serial из переменной. — функция сценария

**Параметры и ход выполнения:**

- Передать serial из переменной.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

### 3. Исключить два serial gump из выдачи GetGumpInfo. — класс сценария

**Параметры и ход выполнения:**

- Исключить два serial gump из выдачи GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```
