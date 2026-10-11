[Українська](API-UO-RemoveEarrings) · [Русский](RU-API-UO-RemoveEarrings) · [English](EN-API-UO-RemoveEarrings) · [Deutsch](DE-API-UO-RemoveEarrings) · [Français](FR-API-UO-RemoveEarrings) · [Italiano](IT-API-UO-RemoveEarrings) · [Español](ES-API-UO-RemoveEarrings) · [繁體中文](ZH-TW-API-UO-RemoveEarrings) · [日本語](JA-API-UO-RemoveEarrings) · [한국어](KO-API-UO-RemoveEarrings)

# UO.RemoveEarrings

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.RemoveEarrings();
```

Запрашивает снятие предмета со слоя Ear.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает снятие предмета со слоя Ear.

```csharp
UO.RemoveEarrings();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```
