[Українська](API-UO-MenuPresent) · [Русский](RU-API-UO-MenuPresent) · [English](EN-API-UO-MenuPresent) · [Deutsch](DE-API-UO-MenuPresent) · [Français](FR-API-UO-MenuPresent) · [Italiano](IT-API-UO-MenuPresent) · [Español](ES-API-UO-MenuPresent) · [繁體中文](ZH-TW-API-UO-MenuPresent) · [日本語](JA-API-UO-MenuPresent) · [한국어](KO-API-UO-MenuPresent)

# UO.MenuPresent

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.MenuPresent();
```

MenuPresent прямо вызывает WaitingMenu.

## Параметры

Параметров нет.

## Возвращает

Числовой флаг int: 1 — есть server menu, 0 — нет.

## Поведение

- MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- MenuPresent прямо вызывает WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
