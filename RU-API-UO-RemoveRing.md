[Українська](API-UO-RemoveRing) · [Русский](RU-API-UO-RemoveRing) · [English](EN-API-UO-RemoveRing) · [Deutsch](DE-API-UO-RemoveRing) · [Français](FR-API-UO-RemoveRing) · [Italiano](IT-API-UO-RemoveRing) · [Español](ES-API-UO-RemoveRing) · [繁體中文](ZH-TW-API-UO-RemoveRing) · [日本語](JA-API-UO-RemoveRing) · [한국어](KO-API-UO-RemoveRing)

# UO.RemoveRing

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.RemoveRing();
```

Запрашивает снятие предмета со слоя Ring.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает Unequip("Ring"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает снятие предмета со слоя Ring.

```csharp
UO.RemoveRing();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает Unequip("Ring"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```
